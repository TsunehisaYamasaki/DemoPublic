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

### 代替手順：Cloud Shell の Bash から SqlPackage と Entra アクセストークンでインポートする

SSMS を利用できない場合の代替です。[参照元の Cloud Shell 手順](https://github.com/Liminghao0922/hands-on-labs-fabric-with-foundry/blob/6a5744cc573f64b142198f77517e5305d56bf69d/day1-hands-on-fabric.md) の流れを、本ページで配布する BACPAC 向けに再構成しています。
特定の利用者・テナント・参加者番号・命名規則には依存せず、利用する環境の接続先を入力して実行します。

**前提と注意**

- Azure ポータルの Cloud Shell を **Bash** で開き、以下の1〜5を**同じセッション**で順番に実行します。エラーが出たら次へ進まないでください。
- Azure の DB 作成権限と、SQL の Entra 管理者などインポートに必要な SQL 権限が必要です。Azure の IAM ロールだけでは SQL 内の権限は付きません。
- Cloud Shell から SQL サーバーへの名前解決・TCP 1433 の到達性が必要です。通常の Cloud Shell が private endpoint に到達できるとは限りません。公開接続が禁止されている場合は、管理者と承認済みの VNet 接続 Cloud Shell 等を準備します。ポリシー解除・証明書検証の無効化は行いません。
- 既存の Azure SQL 論理サーバーと、そのリソースグループを使用します。サーバー自体を新規作成する手順ではありません。
- 本例は**未使用名の新しい空 DB** を Standard S3（100 DTU）／最大10 GBで作成します。既存 DB への追加・マージではありません。**有料リソースを追加する操作**のため、先に所属組織の承認と見積を確認してください。サービス階層・最大サイズは利用要件に合わせて見直します。

#### 1. 自分の接続先を設定する

以下を貼り付けると、4項目の入力を求められます。自分が利用権限を持つ接続先を指定してください。

| 入力項目 | 指定する内容 |
|---|---|
| サブスクリプション ID | 対象の Azure サブスクリプション ID |
| リソースグループ名 | SQL 論理サーバーが所属する既存リソースグループ |
| SQL サーバー名 | 既存の論理サーバーの短い名前（`.database.windows.net` は付けない） |
| 新しい DB 名 | そのサーバーで未使用の名前。既存の業務 DB 名は指定しない |

```bash
set -euo pipefail
read -r -p "サブスクリプション ID: " subscriptionId
read -r -p "既存リソースグループ名: " resourceGroup
read -r -p "既存 SQL サーバー名（短い名前）: " server
read -r -p "新しく作成する未使用の DB 名: " database
for variable in subscriptionId resourceGroup server database; do
  if [ -z "${!variable}" ]; then
    printf '入力が空です: %s\n' "$variable" >&2
    exit 1
  fi
done

az account set --subscription "$subscriptionId"
az account show --query "{tenant:tenantId,user:user.name}" --output json
az sql server show \
  --resource-group "$resourceGroup" --name "$server" \
  --query "{server:name,administrator:administratorLogin,publicAccess:publicNetworkAccess}" \
  --output json
```

表示されたテナント・アカウント・サーバーが自分の対象であることと、SQL の Entra 管理者設定をポータルで確認します。
上の `administratorLogin` は SQL 認証の管理者欄であり、Entra 管理者を表示するものではありません。

#### 2. BACPAC を取得して検証する

HTML の閲覧ページではなく、版固定の raw URL から取得します。SHA256 と ZIP 整合性が一致してから進みます。

```bash
workdir="$(mktemp -d)"
bacpac="$workdir/SalesLT_20261206.bacpac"
curl --fail --location --retry 3 \
  "https://raw.githubusercontent.com/TsunehisaYamasaki/DemoPublic/6232773cc512771e400680b2f60771ce5505f3f6/SalesLTWorkshop/SalesLT_20261206.bacpac" \
  --output "$bacpac"
printf '%s  %s\n' \
  '67736a52f718007953182b6961e12d9fd157d4613e9f9f5e1a1b87f2644bba81' \
  "$bacpac" | sha256sum --check -
unzip -t "$bacpac"
```

#### 3. SqlPackage を準備する

導入済みならそのコマンドを使用し、未導入なら Microsoft 公式の Linux 版を一時ディレクトリへ取得します。

```bash
if command -v sqlpackage >/dev/null 2>&1; then
  sqlpackageBin="$(command -v sqlpackage)"
else
  curl --fail --location --retry 3 \
    "https://aka.ms/sqlpackage-linux" \
    --output "$workdir/sqlpackage.zip"
  unzip -q "$workdir/sqlpackage.zip" -d "$workdir/sqlpackage"
  chmod u+x "$workdir/sqlpackage/sqlpackage"
  sqlpackageBin="$workdir/sqlpackage/sqlpackage"
fi
"$sqlpackageBin" /Version
```

起動エラーや依存ライブラリ不足の場合は、[公式インストール手順](https://learn.microsoft.com/ja-jp/sql/tools/sqlpackage/sqlpackage-download)で対応 OS・依存関係を確認します。起動確認前に DB を作成しないでください。

#### 4. 未使用名を確認し、新しい空 DB を作成する

DB 一覧の取得に失敗した場合、または同名 DB がある場合は停止します。既存の空 DB もこの例では再利用せず、`database` を別の未使用名へ変更してから実行します。
複数人で同じ名前を同時に使用しないでください。

```bash
existingDatabases="$(az sql db list \
  --resource-group "$resourceGroup" --server "$server" \
  --query "[].name" --output tsv)"
printf '既存 DB:\n%s\n' "$existingDatabases"
if printf '%s\n' "$existingDatabases" | grep -Fxiq -- "$database"; then
  printf '同名 DB が存在します。未使用名に変更してください: %s\n' "$database" >&2
  exit 1
fi
az sql db create \
  --resource-group "$resourceGroup" \
  --server "$server" \
  --name "$database" \
  --edition Standard \
  --service-objective S3 \
  --max-size 10GB
```

この時点から SQL DB の費用が発生します。以後エラーで止まっても DB は残ります。再実行前に状態を確認し、無条件に作成・削除しないでください。

#### 5. Entra トークンでインポートする

トークンは SQL 用リソース `https://database.windows.net/` に対して取得します。
トークンを表示・ファイル保存・共有せず、`set -x`（コマンド追跡）を使用しないでください。`/AccessToken` は実行中のプロセス引数になるため、自分の Cloud Shell セッションで実行し、プロセス一覧や診断ログも共有しません。

```bash
(
  set +x
  set -euo pipefail
  trap 'unset token' EXIT
  token="$(az account get-access-token \
    --resource https://database.windows.net/ \
    --query accessToken --output tsv)"
  if [ -z "$token" ]; then
    printf '%s\n' 'SQL 用アクセストークンが空です。アカウントと権限を確認してください。' >&2
    exit 1
  fi
  "$sqlpackageBin" \
    /Action:Import \
    /SourceFile:"$bacpac" \
    /TargetServerName:"tcp:$server.database.windows.net,1433" \
    /TargetDatabaseName:"$database" \
    /AccessToken:"$token" \
    /TargetEncryptConnection:True \
    /TargetTrustServerCertificate:False \
    /TargetTimeout:60
)
printf 'インポートが正常終了しました。次に件数を確認してください: %s\n' "$database"
```

トークンは子シェル内だけで使用し、成功・失敗どちらの場合も終了時に変数を解除します。
Azure CLI または SqlPackage が失敗した場合はエラー終了し、正常終了のメッセージは表示しません。
トークン期限切れの場合は状態を確認し、再取得が必要です。

正常終了後、自分の DB に接続し、次節の SQL で10表・計4,276行を照合します。
インポート途中で失敗した DB にそのまま再実行せず、管理者と状態を確認して新しい空 DB を準備してください。
**後続の Fabric 接続の DB 名には、手順1で `database` に設定して実際に作成した名前を指定します。**
Fabric のミラー項目名は、利用する環境の命名規則に従って別途指定します。

この代替手順はコマンドの構文・エラー分岐を検証した手順であり、実際の Cloud Shell からの DB 作成・インポート試験は未実施です。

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
