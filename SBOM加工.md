ただし、単純に components から削除するだけでは、SBOM内部の参照関係が壊れる可能性があります。
# 1. 推奨する処理の流れ

* Apptainerコンテナ container.sif を例にします。
* Syftで元のSBOMを生成する。
* file コンポーネントを除外したSBOMを作成する。
* 削除されたコンポーネントへの参照も整理する。
* Grypeで脆弱性をスキャンする。
* GrypeのSARIF形式の結果をDefectDojoに取り込む。
* 元のSBOMは必ず保存しておきます。


# 2. 運用方針

次の運用が適していると思います。。


| 用途	| 使用するデータ | 
| --- | --- |
| 完全なSBOMの保存	| Syft生成の元のSBOM |
| Grypeによる脆弱性検出	| file 除外後のSBOM |
| DefectDojoによる脆弱性管理	| GrypeのSARIF | 
| コンテナ更新時の確認	| 元のSBOMと加工後のSBOM |


# 3. 操作手順

## 1. 完全なSBOMの作成

`syft` コマンドで、全てのコンポーネントの情報を取り出します。

```shell
syft container.sif -o cyclonedx-json > sbom.json
```

## 2. 完全なSBOMファイルからfile compoment を削除したSBOMファイルを作成する。

`jq` を使用して、file component を削除したSBOMを作成します。

```shell
jq '
  [.components[] | select(.type == "file") | ."bom-ref"] as $removed
  | .components |= map(select(.type != "file"))
  | .dependencies |= (
      if . == null then .
      else
        map(
          select(.ref as $r | ($removed | index($r)) == null)
          | .dependsOn |= map(
              select(. as $r | ($removed | index($r)) == null)
            )
        )
      end
    )
' sbom.json > sbom-no-files.json
```

## 3. 作成された結果の確認

最初に、syft / grype を実行する際に、問題がないか、確認するのが望ましいです。
（２回目以降は不要と思われます。）

### 3-1. 

削除前後のコンポーネントの比較を行います。

```shell
jq '.components | length' sbom.json
jq '.components | length' sbom-no-files.json
```

### 3-2. file コンポーネントが残っていないことの確認

```shell
jq '[.components[] | select(.type == "file")] | length'　sbom-no-files.json
```

### 3-3. パッケージ種別ごとの件数を確認

以下の `jq` を使用して、sbom.json と sbom-no-files.json の場合の出力を比較し、file 以外のコンポーネントの数が同じかどうか、確認します。

```shell
jq -r '
.components[]
| (.purl // "" | try capture("^pkg:(?<type>[^/]+)").type catch "unknown")
' sbom.json | sort | uniq -c | sort -nr

jq -r '
.components[]
| (.purl // "" | try capture("^pkg:(?<type>[^/]+)").type catch "unknown")
' sbom-no-files.json | sort | uniq -c | sort -nr
```

### 3-5. 脆弱性情報が変更されないことを確認

```shell
grype sbom:sbom.json -o json > grype-original.json
grype sbom:sbom-no-files.json -o json > grype-filtered.json

jq '.matches | length' grype-original.json
jq '.matches | length' grype-filtered.json
```

### Tips

下記の方法で、最初に作成されたSBOMと、file コンポーネントを削除したSBOMについて、脆弱性IDと対象パッケージを比較することが可能です。

```shell
diff \
  <(jq -r '.matches[] | [.vulnerability.id, .artifact.name, .artifact.version] | @tsv' grype-sbom.json | sort) \
  <(jq -r '.matches[] | [.vulnerability.id, .artifact.name, .artifact.version] | @tsv' grype-sbom-no-files.json | sort)

```

また、テキストファイル（CSV)などで脆弱性を知りたい場合には、下記の方法でCSVファイルを作成することも可能です。

```shell
jq -r ' ["CVE/GHSA", "Severity", "Package", "Version", "Fixed Version"], ( .matches[] | select(.vulnerability.severity == "Critical" or .vulnerability.severity == "High") | [ .vulnerability.id, .vulnerability.severity, .artifact.name, .artifact.version, (.vulnerability.fix.versions[0] // "N/A") ]) | @csv ' grype-filtered.json  |sort | uniq > $f.csv
```

## 4. 脆弱性のスキャン

fileコンポーネントを削除したSBOMに対して、脆弱性のスキャンを行います。

```shell
grype sbom:sbom-no-files.json -o sarif > grype-sbom-no-files.sarif

```

## 5. 脆弱性管理ツールへの取り込み

Step 2 で作成されたSBOM `sbom-no-files.json`　と　Step 4 で作成された脆弱性情報ファイル`grype-sbom-no-files.sarif` を脆弱性管理ツールに取り込んで管理することが可能です。

２回目以降は、Step 4を繰り返し、通常の import ではなく、Reimport を行うことで、重複の管理が可能となります。

SBOM に変更がなければ、Step 4 と 5 を繰り返すことで管理が可能になります。
