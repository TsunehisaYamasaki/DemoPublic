# SalesLT Workshop データ

Azure SQL Database → Microsoft Fabric ミラーリングの Workshop 用 BACPAC と、Lakehouse／OneLake カタログ演習用の補助 CSV を配布しています。
BACPAC は AdventureWorksLT の SalesLT サンプルをもとに、ミラーリング向けの型・計算列の変換を行ったスナップショットです。

## 1. ダウンロード

**[SalesLT_20261206.bacpac をダウンロード](https://raw.githubusercontent.com/TsunehisaYamasaki/DemoPublic/main/SalesLTWorkshop/SalesLT_20261206.bacpac)**

- ファイルサイズ：391,616 バイト（約382 KiB）
- [SHA256SUMS](./SHA256SUMS) でダウンロード後の一致を確認できます。
- `main` は更新される可能性があります。Workshop の配布版を固定する場合は、URL の `main` を当該コミットの完全な SHA に置き換えてください。
- ファイル名と `SalesLT` スキーマ／テーブル名は共通のまま使用します。

## 2. 最も簡単なインポート：SSMS ウィザード

1. SQL Server Management Studio（SSMS）で、承認済みの接続経路から**自分の Azure SQL 論理サーバー**へ接続します。
2. 「データベース」を右クリック →「データ層アプリケーションのインポート」。
3. 「ローカルディスクからインポート」でダウンロードした BACPAC を指定します。
4. 新しい DB 名（例 `ty01_sqldb_saleslt`）と、承認されたサービス階層・サイズを指定して実行します。
5. 「3. 内容と確認 SQL」で SalesLT の10表・件数を確認します。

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

- Azure ポータルの Cloud Shell を **Bash** で開き、以下の1〜4を**同じセッション**で順番に実行します。エラーが出たら次へ進まないでください。
- Azure CLI で対象リソースを確認する読み取り権限と、SQL の Entra 管理者など既存 DB へのインポートに必要な SQL 権限が必要です。Azure の IAM ロールだけでは SQL 内の権限は付きません。
- Cloud Shell から SQL サーバーへの名前解決・TCP 1433 の到達性が必要です。通常の Cloud Shell が private endpoint に到達できるとは限りません。公開接続が禁止されている場合は、管理者と承認済みの VNet 接続 Cloud Shell 等を準備します。ポリシー解除・証明書検証の無効化は行いません。
- 既存の Azure SQL 論理サーバーと、**作成済みの空 DB** を使用します。サーバー・DB の新規作成やサービス階層変更は行いません。既存リソースの課金は継続します。
- 取り込み先には、テーブル・ビュー・ストアドプロシージャ・ユーザー定義型などのユーザー定義オブジェクトが存在しないことが必要です。AdventureWorks サンプル付き DB や業務 DB への追加・マージには使えません。

#### 1. 自分の接続先を設定する

以下を貼り付けると、4項目の入力を求められます。自分が利用権限を持つ接続先を指定してください。

| 入力項目 | 指定する内容 |
|---|---|
| サブスクリプション ID | 対象の Azure サブスクリプション ID |
| リソースグループ名 | SQL 論理サーバーが所属する既存リソースグループ |
| SQL サーバー名 | 既存の論理サーバーの短い名前（`.database.windows.net` は付けない） |
| 既存の空 DB 名 | 作成済みで、ユーザー定義オブジェクトのない取り込み先 DB |

```bash
set -euo pipefail
read -r -p "サブスクリプション ID: " subscriptionId
read -r -p "既存リソースグループ名: " resourceGroup
read -r -p "既存 SQL サーバー名（短い名前）: " server
read -r -p "取り込み先の既存の空 DB 名: " database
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
az sql db show \
  --resource-group "$resourceGroup" --server "$server" --name "$database" \
  --query "{database:name,status:status,serviceObjective:currentServiceObjectiveName}" \
  --output json
```

表示されたテナント・アカウント・サーバーが自分の対象であることと、SQL の Entra 管理者設定をポータルで確認します。
上の `administratorLogin` は SQL 認証の管理者欄であり、Entra 管理者を表示するものではありません。
`az sql db show` は指定した DB の存在・状態の確認であり、空であることの確認ではありません。

**インポート前に**、ポータルのクエリエディターや SSMS で取り込み先の既存 DB に接続し、DB 全体のメタデータを参照できる権限で以下を実行します。両方が0であることを確認し、ユーザー定義オブジェクトがある場合は停止してください。既存オブジェクトの削除はこの手順では行いません。

```sql
SELECT COUNT_BIG(*) AS UserObjectCount
FROM sys.objects
WHERE is_ms_shipped = 0;

SELECT COUNT_BIG(*) AS UserDefinedTypeCount
FROM sys.types
WHERE is_user_defined = 1;
```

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

起動エラーや依存ライブラリ不足の場合は、[公式インストール手順](https://learn.microsoft.com/ja-jp/sql/tools/sqlpackage/sqlpackage-download)で対応 OS・依存関係を確認します。正常に起動できたら、指定済みの既存の空 DB へのインポートに進みます。

#### 4. Entra トークンでインポートする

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

正常終了後、自分の DB に接続し、「3. 内容と確認 SQL」で10表・計4,276行を照合します。
インポート途中で失敗した DB にそのまま再実行せず、管理者と状態を確認して新しい空 DB を準備してください。
**後続の Fabric 接続の DB 名には、手順1で `database` に設定した取り込み先の既存 DB 名を指定します。**
Fabric のミラー項目名は、利用する環境の命名規則に従って別途指定します。

この代替手順はコマンドの構文・エラー分岐を検証した手順であり、実際の Cloud Shell からのインポート試験は未実施です。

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

## 4. Lakehouse／OneLake カタログ演習用 CSV

**[SalesLT_Product_Catalog_Exercise.csv をダウンロード](https://raw.githubusercontent.com/TsunehisaYamasaki/DemoPublic/main/SalesLTWorkshop/SalesLT_Product_Catalog_Exercise.csv)**

リンク先で CSV がブラウザーに表示される場合は、ページを保存して `.csv` ファイルとして取得します。HTML の GitHub 閲覧ページを保存しないでください。

| 項目 | 内容 |
|---|---|
| 用途 | Fabric Lakehouse の Delta 表作成と OneLake カタログ操作 |
| 元データ | AdventureWorksLT の `SalesLT.Product` から抽出した補助サンプル |
| データ行数／列数 | **295行・6列**（別途ヘッダー1行） |
| 列名 | `ProductID`, `Name`, `ProductNumber`, `StandardCost`, `ListPrice`, `ProductCategoryID` |
| ファイル形式 | UTF-8（BOMなし）、カンマ区切り、ヘッダーあり、二重引用符でフィールドを囲む CSV |
| ファイルサイズ | 20,663 バイト |
| SHA256 | `ed7a5bcc7db9087e932504e74f9952f4a325bf676227aee3bc5fc1cda24c758d` |

[SHA256SUMS](./SHA256SUMS) にもチェックサムを掲載しています。`main` を当該コミットの完全な SHA に置き換えると、CSV の配布版も固定できます。

**Fabric への取り込み**

1. 自分のワークスペースの Lakehouse を開きます。新規作成する場合、Workshop の命名例は `P_01_lakehouse_saleslt`（P は個人識別子）です。
2. `Files` → アップロード → ファイルから、取得した `SalesLT_Product_Catalog_Exercise.csv` をアップロードします。共通ファイル名は変更不要です。
3. アップロードした CSV の「…」→「テーブルに読み込む」→「新しいテーブル」を選択します。
4. スキーマ有効の Lakehouse でスキーマ `dbo`、テーブル `product_catalog` を指定します。ヘッダーあり・カンマ区切りを確認し、読み込みを実行します。
5. `Tables` → `dbo` → `product_catalog` で **6列・295行** を確認します。CSV の型推論は元の Azure SQL の型と同じとは限らないため、推論された列型も確認します。
6. 同じ Lakehouse の SQL 分析エンドポイントで、次の SQL を実行します。反映には時間がかかる場合があります。

```sql
SELECT COUNT_BIG(*) AS ProductCount
FROM dbo.product_catalog;
```

期待値は **295** です。表作成後は OneLake カタログから自分の Lakehouse を検索し、説明・昇格などの演習に利用できます。

> この CSV は、SQL の接続準備待ちでもカタログ操作を学べる別ルートの補助データです。BACPAC の代替ではなく、CSV の読み込み成功を Azure SQL へのインポート／Fabric ミラーリングの成功とは扱いません。`ListPrice` は定価であり実売上ではありません。

## 5. 演習用データ辞書 Notebook のダウンロード

**[SalesLT_Terms_Lab.ipynb をダウンロード](https://raw.githubusercontent.com/TsunehisaYamasaki/DemoPublic/main/SalesLTWorkshop/SalesLT_Terms_Lab.ipynb)**

リンク先で JSON がブラウザーに表示される場合は、拡張子を `.ipynb` のまま保存します。GitHub の HTML 閲覧ページを保存しないでください。

この Notebook は、第4章の `dbo.product_catalog` の6列について、日本語の定義と利用上の注意をまとめた演習用データ辞書です。**Markdown セル1つだけで構成され、Spark コードの実行は不要**です。

- 対象の用語：`ProductID`, `Name`, `ProductNumber`, `StandardCost`, `ListPrice`, `ProductCategoryID`
- ファイルサイズ：2,290 バイト
- SHA256：`739d30a19a49dea019102b4c0d7a4d092b4e433f911e9a9faf961f7ed33a57ff`（[SHA256SUMS](./SHA256SUMS) にも掲載）
- 配布版を固定する場合は、ダウンロード URL の `main` を当該コミットの完全な SHA に置き換えます。

**Fabric へのインポート**

1. CSV を取り込んだ自分のワークスペースで「インポート」→「ノートブック」→「コンピューターから」を選択します。
2. Upload から、ダウンロードした `SalesLT_Terms_Lab.ipynb` を選択します。
3. インポート後、ワークスペース一覧のアイテムの「…」→「名前の変更」で、利用する環境の命名規則に合わせます。Workshop の例は `P_04_notebook_saleslt_terms`（P は個人識別子）です。
4. Notebook を開き、Markdown セルの鉛筆から編集します。冒頭の「対象：」にある `lh_saleslt_catalog_lab` を**自分の Lakehouse 名**に変更し、保存します。後半の `dbo.product_catalog` と列名は共通のままです。
5. 6用語の定義を表示して確認します。「すべて実行」などで Spark セッションを起動する必要はありません。OneLake カタログでは Notebook 名で検索し、開いて本文を参照します。

> 正式な Purview Glossary ではなく、Notebook による用語共有の近似例です。用語 ID・階層・承認／公開フロー・用語と資産の正式な関連付けは提供しません。本文の各用語が独立したカタログ項目として検索できることも保証しません。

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
