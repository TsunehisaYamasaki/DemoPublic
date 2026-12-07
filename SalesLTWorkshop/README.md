# SalesLT Workshop データ

Azure SQL Database → Microsoft Fabric ミラーリングの Workshop 用 BACPAC です。
AdventureWorksLT の SalesLT サンプルをもとに、ミラーリング向けの型・計算列の変換を行ったスナップショットです。

## 1. ダウンロード

**[SalesLT_20261206.bacpac をダウンロード](https://raw.githubusercontent.com/TsunehisaYamasaki/DemoPublic/main/SalesLTWorkshop/SalesLT_20261206.bacpac)**

- ファイルサイズ：391,616 バイト（約382 KiB）
- [SHA256SUMS](./SHA256SUMS) でダウンロード後の一致を確認できます。
- `main` は更新される可能性があります。Workshop の配布版を固定する場合は、URL の `main` を当該コミットの完全な SHA に置き換えてください。
- ファイル名と `SalesLT` スキーマ／テーブル名は共通のまま使用します。

### Windows PowerShell

ダウンロード先のディレクトリで実行します。同名ファイルがある場合は上書きせず停止します。

```powershell
$ErrorActionPreference = 'Stop'
$file = Join-Path (Get-Location) 'SalesLT_20261206.bacpac'
if (Test-Path -LiteralPath $file) {
    throw "同名ファイルが存在します。別の保存先を選んでください: $file"
}
Invoke-WebRequest `
    -Uri 'https://raw.githubusercontent.com/TsunehisaYamasaki/DemoPublic/main/SalesLTWorkshop/SalesLT_20261206.bacpac' `
    -OutFile $file
$expected = '67736A52F718007953182B6961E12D9FD157D4613E9F9F5E1A1B87F2644BBA81'
if ((Get-FileHash -LiteralPath $file -Algorithm SHA256).Hash -ne $expected) {
    throw 'SHA256 が一致しません。インポートを中止してください。'
}
Write-Output "ダウンロードと SHA256 確認が完了しました: $file"
```

### Bash / Azure Cloud Shell

一時ディレクトリに取得します。この手順はダウンロードだけで、DB の作成・インポートは行いません。

```bash
set -euo pipefail
workdir="$(mktemp -d)"
bacpac="$workdir/SalesLT_20261206.bacpac"
curl --fail --location --retry 3 \
  "https://raw.githubusercontent.com/TsunehisaYamasaki/DemoPublic/main/SalesLTWorkshop/SalesLT_20261206.bacpac" \
  --output "$bacpac"
printf '%s  %s\n' \
  '67736a52f718007953182b6961e12d9fd157d4613e9f9f5e1a1b87f2644bba81' \
  "$bacpac" | sha256sum --check -
printf '保存先: %s\n' "$bacpac"
```

## 2. 最も簡単なインポート：SSMS ウィザード

1. SQL Server Management Studio（SSMS）で、承認済みの接続経路から**自分の Azure SQL 論理サーバー**へ接続します。
2. 「データベース」を右クリック →「データ層アプリケーションのインポート」。
3. 「ローカルディスクからインポート」でダウンロードした BACPAC を指定します。
4. 新しい DB 名（例 `ty01_sqldb_saleslt`）と、承認されたサービス階層・サイズを指定して実行します。
5. 下の SQL で SalesLT の10表・件数を確認します。

この方法では、空の DB を先に作る必要はありません。既存の業務 DB を取り込み先にしないでください。
DB の作成権限・認証・ネットワーク到達性が必要で、Azure の費用が発生します。

空の DB を先に作成する Workshop 手順では、[SqlPackage Import](https://learn.microsoft.com/ja-jp/sql/tools/sqlpackage/sqlpackage-import) を使用できます。
ユーザー定義オブジェクトが存在しない空 DB を対象にし、接続先を各自のものに指定してください。
**この配布ファイルの公開は、取り込み先へのインポートやミラーリングの成功を保証するものではありません。新 DB への実インポート試験は未実施です。**

### 個人別の名前

`P = [英小文字のイニシャル][2桁の参加者番号]`（例 `ty01`）を重複しないように決めます。

| 対象 | 例 |
|---|---|
| リソースグループ | `ty01_rg_saleslt` |
| Azure SQL サーバー | `ty01-sql-saleslt-261207b` |
| Azure SQL Database | `ty01_sqldb_saleslt` |
| Fabric ワークスペース | `ty01_fabric_saleslt` |
| Fabric ミラー項目 | `ty01_02_mirror_saleslt` |

`ty01` は自分の P に置換します。SQL サーバー名は `_` が使えないため `-` 区切りとし、末尾も変更してグローバル一意を確認します。
内部の `SalesLT` スキーマ・テーブル・列名は変更しません。

## 3. 内容と確認 SQL

データは次の10表・計4,276行です。DB 全体のスキーマ定義も含み、`dbo.BuildVersion`・`dbo.ErrorLog` は定義のみでデータを含みません。
主キー・外部キー・インデックス・既定値・シーケンス・依存ビュー／関数／プロシージャ等も含まれます。

| SalesLT テーブル | 初期行数 |
|---|---:|
| Address | 450 |
| Customer | 847 |
| CustomerAddress | 417 |
| Product | 295 |
| ProductCategory | 41 |
| ProductDescription | 762 |
| ProductModel | 128 |
| ProductModelProductDescription | 762 |
| SalesOrderDetail | 542 |
| SalesOrderHeader | 32 |
| **合計** | **4,276** |

インポート後の自分の DB、ミラー作成後はその SQL 分析エンドポイントで実行します。
更新がない初期状態の期待値です。

```sql
SELECT 'Address' AS TableName, COUNT_BIG(*) AS RowCount FROM SalesLT.Address
UNION ALL SELECT 'Customer', COUNT_BIG(*) FROM SalesLT.Customer
UNION ALL SELECT 'CustomerAddress', COUNT_BIG(*) FROM SalesLT.CustomerAddress
UNION ALL SELECT 'Product', COUNT_BIG(*) FROM SalesLT.Product
UNION ALL SELECT 'ProductCategory', COUNT_BIG(*) FROM SalesLT.ProductCategory
UNION ALL SELECT 'ProductDescription', COUNT_BIG(*) FROM SalesLT.ProductDescription
UNION ALL SELECT 'ProductModel', COUNT_BIG(*) FROM SalesLT.ProductModel
UNION ALL SELECT 'ProductModelProductDescription', COUNT_BIG(*) FROM SalesLT.ProductModelProductDescription
UNION ALL SELECT 'SalesOrderDetail', COUNT_BIG(*) FROM SalesLT.SalesOrderDetail
UNION ALL SELECT 'SalesOrderHeader', COUNT_BIG(*) FROM SalesLT.SalesOrderHeader
ORDER BY TableName;
```

## 注意事項

- 元の AdventureWorksLT から、ユーザー定義型・XML 型を組み込み型へ変換し、3つの計算列を通常列へ変換しています。元サンプルと完全に同じスキーマではありません。
- `LineTotal`、`SalesOrderNumber`、`TotalDue` の再計算を担当する2つのトリガーを含みます。更新を行う場合は無効化しないでください。
- Fabric ミラーリングの接続・権限・SQL のマネージド ID・対応 SKU・gateway／ネットワーク等は別途準備します。Basic はミラー非対応で、DTU 構成は Standard S3（100 DTU）以上など、公式の対応条件を確認します。
- 組織のネットワークポリシーを回避する手順ではありません。公開接続が禁止されている場合は、承認された private route 等を準備します。
- サンプル用です。本番データや認証情報をこの公開フォルダーへ追加しないでください。BACPAC は Azure SQL の自動バックアップ／PITR の代替ではありません。

## 出典・ライセンス

元データ：Microsoft [AdventureWorks サンプルデータベース](https://learn.microsoft.com/ja-jp/sql/samples/adventureworks-install-configure)（AdventureWorksLT / SalesLT）。
Microsoft SQL Server samples の [MIT ライセンス](https://github.com/microsoft/sql-server-samples/blob/master/license.txt) の表示を [LICENSE](./LICENSE) に同梱しています。

- [Azure SQL Database の作成](https://learn.microsoft.com/ja-jp/azure/azure-sql/database/single-database-create-quickstart)
- [SqlPackage Import](https://learn.microsoft.com/ja-jp/sql/tools/sqlpackage/sqlpackage-import)
- [Fabric Azure SQL Database ミラーリングの条件](https://learn.microsoft.com/ja-jp/fabric/mirroring/azure-sql-database)
- [Azure リソースの命名制限](https://learn.microsoft.com/ja-jp/azure/azure-resource-manager/management/resource-name-rules#microsoftsql)
