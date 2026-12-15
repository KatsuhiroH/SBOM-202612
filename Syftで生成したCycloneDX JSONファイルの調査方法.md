# Syftで生成したCycloneDX JSONファイルの調査方法

## 1. 概要

Syftで生成したCycloneDX形式のSBOMを、
jqコマンドを使用して調査する方法をまとめる。

対象ファイル：

- sbom.json：CycloneDX形式のSBOM　　SBOMの標準形式として保存・管理に使用される。
- syft.json：Syft独自形式のSBOM. 詳細なパッケージ情報やファイル情報の調査に便利。



## 2. JSONファイルの基本操作

| 操作	| コマンド| 
|---|---|
| JSONを整形表示	| jq '.' sbom.json| 
| JSONの構文チェック	| jq empty sbom.json| 
| トップレベルのキー一覧	| jq 'keys' sbom.json| 
| 特定フィールドを表示	| jq '.metadata' sbom.json| 
| 配列の要素数	| jq '.components | length' sbom.json| 
| 配列の最初の要素	| jq '.components[0]' sbom.json| 
| 最初の5要素	| jq '.components[:5]' sbom.json| 


## 3. SBOMの基本情報

### CycloneDX仕様バージョン

```bash
jq '.specVersion' sbom.json
```

### SBOM生成日時

```bash
jq '.metadata.timestamp' sbom.json
```

### SBOM生成ツール

```bash
jq '.metadata.tools' sbom.json
```

### SBOM識別子

```bash
jq '.serialNumber' sbom.json
```

## 4. コンポーネントの調査

### コンポーネント総数

```bash
jq '.components | length' sbom.json
```

### パッケージ名一覧

```bash
jq -r '.components[].name' sbom.json
```

### パッケージ名とバージョン

```bash
jq -r '
.components[]
| [.name, .version]
| @tsv
' sbom.json
```

### 特定パッケージの検索

```bash
jq '
.components[]
| select(.name == "numpy")
' sbom.json
```

### 部分一致検索

```bash
jq '
.components[]
| select(.name | test("numpy"; "i"))
' sbom.json
```

## 5. パッケージの種類

CycloneDXではPackage URL（PURL）を使用して
パッケージを識別する。

例：

- pkg:pypi/numpy@1.26.4
- pkg:deb/ubuntu/bash@5.2
- pkg:npm/react@18.2.0

### PURLの種類別件数

```bash
jq -r '
.components[]
| .purl // empty
| capture("^pkg:(?<type>[^/]+)").type
' sbom.json | sort | uniq -c
```

### Pythonパッケージ一覧

```bash
jq -r '
.components[]
| select(.purl // "" | startswith("pkg:pypi/"))
| [.name, .version]
| @tsv
' sbom.json
```

### Debianパッケージ一覧

```bash
jq -r '
.components[]
| select(.purl // "" | startswith("pkg:deb/"))
| [.name, .version]
| @tsv
' sbom.json
```

## 6. ライセンス情報

### ライセンス情報を持つコンポーネント

```bash
jq '
.components[]
| select(.licenses != null and (.licenses | length > 0))
| {
    name,
    version,
    licenses
  }
' sbom.json
```

### ライセンス情報がないコンポーネント数

```bash
jq '
[
  .components[]
  | select(.licenses == null or (.licenses | length == 0))
] | length
' sbom.json
```

注意：

ライセンス情報が記録されていないことは、
ライセンスが存在しないことを意味しない。

## 7. 依存関係の調査

### 依存関係の件数

```bash
jq '.dependencies // [] | length' sbom.json
```

### 最初の5件

```bash
jq '(.dependencies // [])[:5]' sbom.json
```

### numpyの依存関係

```bash
jq '
  . as $bom
  | [
      .components[]
      | select(.name == "numpy")
      | ."bom-ref"
    ] as $refs
  | [
      $bom.dependencies[]?
      | select(.ref as $r | $refs | index($r))
    ]
' sbom.json
```

注意：

Syftが生成したCycloneDX JSONには、
依存関係が含まれない場合がある。

## 8. インストールパスの調査

### propertiesの確認

```bash
jq '
.components[]
| select(.properties != null)
| {
    name,
    properties
  }
' sbom.json
```

### /opt/ を含む情報を検索

```bash
jq '
.components[]
| select(
    (.properties // [] | tostring)
    | contains("/opt/")
  )
' sbom.json
```

注意：

CycloneDX JSONには、パッケージの
インストール先が必ず記録されるわけではない。

インストール場所の調査には、
Syft独自形式のJSONも利用する。

### Syft JSONの生成

```bash
syft container.sif -o syft-json > syft.json
```

### Syft JSONの構造確認

```bash
jq 'keys' syft.json
```

### パッケージ一覧

```bash
jq '.artifacts | length' syft.json
```

### パッケージの詳細

```bash
jq '.artifacts[0]' syft.json
```

## 9. SBOMのバージョン比較

比較対象：

- sbom-old.json
- sbom-new.json

### パッケージ構成の差分

```bash
diff \
  <(jq -r '.components[] | [.name,.version] | @tsv' sbom-old.json | sort) \
  <(jq -r '.components[] | [.name,.version] | @tsv' sbom-new.json | sort)
```

### 追加されたパッケージ

```bash
comm -13 \
  <(jq -r '.components[] | [.name,.version] | @tsv' sbom-old.json | sort -u) \
  <(jq -r '.components[] | [.name,.version] | @tsv' sbom-new.json | sort -u)
```

### 削除されたパッケージ

```bash
comm -23 \
  <(jq -r '.components[] | [.name,.version] | @tsv' sbom-old.json | sort -u) \
  <(jq -r '.components[] | [.name,.version] | @tsv' sbom-new.json | sort -u)
```

注意：

バージョン変更は、旧バージョンの削除と
新バージョンの追加として表示される。

同名の別パッケージを区別する場合は、
PURLを比較キーに使用することが望ましい。

## 10. 主な調査項目の一覧

| 調査項目 | jqフィルター |
|---|---|
| JSONのキー | `keys` |
| CycloneDX仕様 | `.specVersion` |
| 生成日時 | `.metadata.timestamp` |
| 生成ツール | `.metadata.tools` |
| コンポーネント数 | `.components \| length` |
| パッケージ名 | `.components[].name` |
| バージョン | `.components[].version` |
| PURL | `.components[].purl` |
| ライセンス | `.components[].licenses` |
| 依存関係 | `.dependencies` |
| 追加情報 | `.components[].properties` |

## 11. SBOM運用での確認項目

ApptainerコンテナのSBOM管理では、
以下の項目を重点的に確認する。

1. パッケージの種類
2. パッケージ名とバージョン
3. インストール場所
4. ベンダ管理領域と自組織管理領域の区分
5. コンテナ更新時のパッケージ構成の変化
6. ライセンス情報
7. 依存関係
