ただし、単純に components から削除するだけでは、SBOM内部の参照関係が壊れる可能性があります。
# 1. 推奨する処理の流れ

* Apptainerコンテナ container.sif を例にします。
* Syftで元のSBOMを生成する。
* file コンポーネントを除外したSBOMを作成する。
* 削除されたコンポーネントへの参照も整理する。
* Grypeで脆弱性をスキャンする。
* GrypeのSARIF形式の結果をDefectDojoに取り込む。
* 元のSBOMは必ず保存しておきます。

# 2. fileコンポーネントを除外する

まず、元のSBOMを生成します。
syft container.sif -o cyclonedx-json > sbom.json
 
次に、jq で file コンポーネントを除外します。
```json
jq '
  [.components[] | select(.type == "file") | ."bom-ref"] as $removed
  | .components |= map(select(.type != "file"))
  | .dependencies |= (
      if . == null then .
      else
        map(
          select(.ref as $r | ($removed | index($r)) == null)
          | .dependsOn |= map(. as $r | ($removed | index($r)) == null)
        )
      end
    )
' sbom.json > sbom-no-files.json
```

この処理では、以下を行います。
- type: "file" のコンポーネントを削除
- 削除対象の bom-ref を記録
- dependencies 内の削除対象への参照を削除

ただし、dependencies 以外のフィールドに存在する参照までは整理しません。したがって、この処理だけでCycloneDX仕様への完全な適合性が保証されるわけではありません。

# 3. 削除結果を確認する

削除前後のコンポーネント数
```shell
jq '.components | length' sbom.json
jq '.components | length' sbom-no-files.json
```
fileが残っていないことを確認
```shell
jq '[.components[] | select(.type == "file")] | length' \
  sbom-no-files.json
```

結果が 0 であれば、file コンポーネントは除外されています。
パッケージ種類別の件数

```shell
jq -r '
.components[]
| (.purl // "" | try capture("^pkg:(?<type>[^/]+)").type catch "unknown")
' sbom-no-files.json | sort | uniq -c | sort -nr
```

# 4. Grypeで脆弱性をスキャンする

加工したSBOMをGrypeに入力します。

```shell
grype sbom:sbom-no-files.json -o table
```

SARIF形式で出力する場合は、

```shell
grype sbom:sbom-no-files.json \
  -o sarif > grype-results.sarif
```

これをDefectDojoのSARIFインポート機能で取り込みます。
重要な注意点
- file コンポーネントを削除すると、Grypeの検出結果が変わる可能性があります。
- 例えば、ファイルとして検出されたソフトウェアに関連する脆弱性が、スキャン対象から外れる可能性があります。
- そのため、初回は次の比較をおすすめします。

```shell
grype sbom:sbom.json -o json > grype-original.json
 
grype sbom:sbom-no-files.json -o json > grype-filtered.json
```

検出件数を比較します。

```shell
jq '.matches | length' grype-original.json
jq '.matches | length' grype-filtered.json
```


さらに、CVE/GHSAと対象パッケージを比較すると、削除によって失われた検出事項を確認できます。

# 5. 私のおすすめ


今回の目的であれば、次のように運用するのがよいと思います。


| 用途	| 使用するデータ |
| --- | --- | 
| 完全な構成情報の保存 |	元のSyft SBOM |
| パッケージ管理	| file除外後のSBOM |
| 脆弱性検出	| Grype |
| 脆弱性対応管理 | 	DefectDojo |
| スキャン結果の比較 | 	Grype JSON | 


ただし、脆弱性検出の網羅性を優先するなら、Grypeには元のSBOMを使用する方が安全です。