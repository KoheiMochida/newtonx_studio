# Azure 現行構成の調査結果と推奨アーキテクチャ

調査日: 2026-12-17  
対象サブスクリプション: `newton`（主対象: `newton-prod` / `newton-dev`、リージョン: `japaneast`）

---

## 1. 現行 Azure 構成の調査結果（確認できた事実）

`az` CLI による読み取り調査で確認した、本番（`newton-prod`）および開発（`newton-dev`）の主要リソース構成は以下の通りである。

### 1.1 入口・ネットワーク（`newton-prod`）
- **Application Gateway（`appgw-newton-prod`, `WAF_v2` + `newton-prod-waf-policy`）**
  - ワイルドカードリスナー `*.newton-x.net`（`pythonCoreBackendListener`）がすでに HTTPS を終端している。
  - パス振り分け（`pythonCoreBackendUrlPathMap`）により、`/api/*` と `/account/*`（`redirectadlogin` / `oauth/native-token` 等）を `newton-prod-core-backend` へ、それ以外を `newton-prod-frontend` へ送っている。
- **VNet（`newton-prod-vnet`: `10.0.0.0/24`, `172.16.0.0/16`）**
  - 使用中サブネット:
    - `default`（`10.0.0.0/24`, MySQL Flexible Server）
    - `newton-subnet`（`172.16.0.0/24`, App Service）
    - `newton-container-subnet`（`172.16.1.0/24`, `Microsoft.App/environments`）
    - `newton-private-endpoint`（`172.16.2.0/24`）
    - `frontend-subnet`（`172.16.3.0/24`, App Service）
    - `newton-apim`（`172.16.4.0/24`）
    - `redis-subnet`（`172.16.5.0/24`）
    - `newton-pg`（`172.16.10.0/24`, PostgreSQL Flexible Server）
    - `appgw-subnet`（`172.16.11.0/24`）
    - `newton-python-subnet`（`172.16.20.0/24`, App Service）
  - `172.16.0.0/16` には未使用の `/24` 空間が十分に空いている（例: `172.16.30.0/24` 以降）。

### 1.2 バックエンド・LLM ゲートウェイ
- **Web App（VNet 統合済み）**:
  - `newton-prod-core-backend`（`P1v3`, Python Core Backend）
  - `newton-prod-ai-backend`（`P1v3`）
  - `newton-backend-prod`（`P2v2`）
  - `newton-prod-frontend`（`P0v3`）
- **API Management（`newton-apim-prod`, `StandardV2`）**:
  - すでに `azure-openai-api`（`/openai`）、`images`（`/images`）、`vertex-openai-gateway`（`/vertex-openai-gateway`）の 3 系統が配置されている。
  - 複数リージョンの Azure OpenAI / AI Foundry と接続する構成が稼働中。

### 1.3 コンテナ・非同期・Python サンドボックス
- **Container Apps Environment（`newton-container-env-prod`, Consumption, Japan East）**:
  - すでに `newton-ai-search-indexer-prod`、`newton-pdf-conversion-prod`、`newton-celery-prod`（外部公開なし）、`newton-flower-prod` が稼働している。
  - **セキュリティ上の注意点**: 現行の `newton-container-env-prod` は `vnetConfiguration.internal: false` になっており、一部アプリが `*.azurecontainerapps.io` で外部公開されている。
- **Dynamic Sessions（`newton-dev` で先行検証済み）**:
  - `newton-dev` に **`code-interpreter-pool-test`**（`Microsoft.App/sessionPools`, `japaneast`, `containerType: "PythonLTS"`, `poolManagementType: "Dynamic"`, `maxConcurrentSessions: 100`, **`sessionNetworkConfiguration.status: "EgressDisabled"`**）がすでに構築されている。
  - 本番 `newton-prod` には未作成だが、開発環境で同一リージョン・外向き通信遮断の構成が実証済みである点は極めて大きい。

### 1.4 データストア・キャッシュ・ストレージ（`newton-prod`）
- **キャッシュ / キュー**: `newton-prod-redis`（**Standard C1 / 1 GB**, Private Endpoint 接続）。現行の Celery 等と共用中。
- **DB**: 稼働中のインスタンスは `newton-prod-mysql`（`Standard_D2ads_v5`）および `newton-prod-cosmosdb`（`GlobalDocumentDB`）。PostgreSQL 用のサブネット `newton-pg` と Private DNS ゾーン（`newton-pg-prod.private.postgres.database.azure.com`）は用意済みだが、Flexible Server インスタンス自体は未稼働。
- **Blob Storage（`allowBlobPublicAccess: False` が基本）**:
  - `newtonstorageaccountprod`、`newtongeneratedfilesprod`、`newtonchatimageprod`、`newtonconvertedprod`、`newtonchunkprod`、`newtonxadkstore`。
  - （参考: `newtonproda705` のみ `allowBlobPublicAccess: True`）

---

## 2. 現行構成を踏まえた推奨アーキテクチャ

既存の `appgw-newton-prod`・`newton-prod-vnet`・`newton-apim-prod`・Dynamic Sessions 実績を最大限に活かしつつ、**「クラウド（NewtonX 基盤）を正本として端末・アプリ・ボット間でシームレスに共有し、ブラウザはオフラインキャッシュとして軽快に動かす」**構成を採る。

```text
ユーザー（Web PWA / macOS / iOS / Windows / Android / Teams / Slack）
  │
  ▼ HTTPS（https://<tenant>.newton-x.net/apps/*  &  /apps-api/*）
┌─────────────────────────────────────────────────────────────────────────┐
│ appgw-newton-prod（既存 WAF_v2・*.newton-x.net・顧客 IP 制限をそのまま継承）│
└───────────────────┬─────────────────────────────────┬───────────────────┘
                    │ /apps/*                         │ /apps-api/*
                    ▼                                 ▼
     ┌────────────────────────────┐   ┌──────────────────────────────────────────┐
     │ Web 静的配信（PWA/SPA）     │   │ 新設：内部専用 Container Apps Env         │
     │ ・/apps/ (Portal)          │   │   newton-apps-env-prod (internal: true)  │
     │ ・/apps/slides             │   │   専用サブネット: 172.16.30.0/24 等       │
     │ ・/apps/sheets             │   │                                          │
     │ ・/apps/docs               │   │  [1] apps-orchestrator (FastAPI)         │
     │ ・/apps/reader             │   │       ・認証検証＆ユーザー権限委譲        │
     │ ・/apps/minutes            │   │       ・非同期ジョブ・統一通知 (SSE/Push) │
     │ （Blob静的/SWA/Front連携）  │   │       ・Minutes / Artifacts / Bot API    │
     └────────────────────────────┘   │                                          │
                                      │  [2] apps-worker (非同期オーケストレータ) │
                                      │       ・Slides/Sheets/Reader/Minutes実行 │
                                      │                                          │
                                      │  [3] render-worker (内部限定・認証なし)   │
                                      │       ・Playwright + Headless Chrome     │
                                      │       ・html2pptx / PDF / GIF / 画像化    │
                                      └─────────┬─────────────────┬──────────────┘
                                                │                 │
                       VNet 内部通信            │                 │ Hyper-V 隔離
                                                ▼                 ▼
       ┌──────────────────────────────────────────┐  ┌─────────────────────────────┐
       │ NewtonX 内部推論＆統制層                  │  │ newton-apps-session-pool-prod│
       │  newton-prod-core-backend（権限・上限・監査）│  │ Dynamic Sessions (PythonLTS)│
       │   → newton-apim-prod                     │  │ ・EgressDisabled（外向き遮断）│
       │     (/openai, /images, /vertex-openai)   │  │ ・認証情報ゼロ              │
       └──────────────────────────────────────────┘  └─────────────────────────────┘
                                                │
                                                ▼ Private Endpoint
       ┌─────────────────────────────────────────────────────────────────────────┐
       │ データ＆ワークスペース領域（用途別に厳密分離・テナント隔離）              │
       │  ・ワークスペース永続 Blob (newtonappsstoreprod, PublicAccess=False)    │
       │      → 成果物（スライド/書類/表/議事録）・素材ライブラリ（個人/共有/公式）│
       │      → 一時音声・処理中ファイルのみ完了後即削除（＋ソフト削除・暗号化）  │
       │  ・ジョブキュー                                                         │
       │      → Azure Service Bus Standard または Storage Queue（PE 付き）       │
       │  ・メタデータ DB（成果物・案件・素材索引・ジョブ状態・統一通知）          │
       │      → 専用 PostgreSQL Flexible Server（`newton-pg` サブネット）        │
       │      （※既存の 1GB Redis C1 へ重いデータを流さない）                      │
       └─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. 現行 Azure 構成に対する 7 つの重要な設計判断

### 判断 1：URL は `https://<tenant>.newton-x.net/apps/*`（AppGW パス追加）を第一候補にする
- `appgw-newton-prod` がすでに `*.newton-x.net` を受けているため、別ドメインを新設するより **同一オリジン配下のパス分割** にする利点が圧倒的に大きい。
  - **顧客ごとの IP 制限・TLS 証明書・WAF・SSO セッションをそのまま継承できる**。
  - CORS の複雑な調整が不要になり、顧客のセキュリティ審査でも「既存の NewtonX の機能拡張」として通りやすい。
  - Portal / Slides / Sheets / Docs / Reader / Minutes がすべて同一オリジンになるため、**ブラウザ内 OPFS / IndexedDB を全アプリで共有**できる。
- **WAF に関する実務上の注意**:
  - `newtonx-client-windows` の仕様書（`SPECS.md`）でも記録されているとおり、`appgw-newton-prod` の `WAF_v2` は HTML 断片や Python コードを含むリクエストを誤検知して HTML の `403` を返すことがある。
  - `/apps-api/*` に対しては、HTML-for-PPTX や分析用スクリプト本文を誤ブロックしないよう WAF の除外ルール（または Base64／JSON 構造化送信と合わせた調整）を立ち上げ時に必ず検証する。

### 判断 2：Apps Platform 用の Container Apps Environment は `internal: true` で新設する
- 既存の `newton-container-env-prod` は `internal: false` で外部公開 FQDN が付与されている。
- 新設する `apps-orchestrator`・`apps-worker`・`render-worker` は、**`newton-prod-vnet` の空きサブネット（例: `172.16.30.0/24`）に `internal: true` の専用 Container Apps Environment（`newton-apps-env-prod`）を作って配置**し、外からの入口を `appgw-newton-prod` だけに限定する。
- これにより、WAF やテナント IP 制限を迂回する直接アクセスを構造的に遮断でき、Playwright ワーカーの負荷で既存の `newton-ai-search-indexer-prod` や `newton-celery-prod` を巻き込むことも防げる。
- なお `render-worker` はメモリ消費が大きいため、Workload Profiles で **Dedicated（必要時スケール）または高メモリ Consumption 枠** を割り当てられる構成にしておく。

### 判断 3：Python サンドボックスは `newton-dev` で実証済みの Dynamic Sessions を本番化する
- `newton-dev` の `code-interpreter-pool-test` と同じ設計（`PythonLTS`, `japaneast`, `EgressDisabled`）を `newton-prod` に `newton-apps-session-pool-prod` として配備する。
- Hyper-V 隔離・認証情報ゼロ・外向き通信完全遮断をインフラ側で強制できるため、LLM が動的に生成した Excel 分析用 Python コードを安全に実行できる。
- 実行後のセッションは自動破棄され、一時ファイルが残らない。

### 判断 4：内部 LLM 呼び出しは `newton-prod-core-backend`＋`newton-apim-prod` の既存統制に乗せる
- `newton-apim-prod` にはすでに OpenAI・画像生成・Vertex（Gemini）の 3 系統が並んでいる。
- Apps Platform から直接 APIM を叩いてしまうと、ユーザー別のモデル利用権限・トークン上限・監査ログを迂回してしまう。
- そのため、**VNet 内部限定で `newton-prod-core-backend`（または `newton-prod-ai-backend`）側に Apps 向けステートレス推論エンドポイントを設ける**のが最適である。
  - 利用可能モデル確認・Apps 専用トークン上限判定（通常チャットとは別枠の組織／部署プール・個人リミット、無制限モデルでも基準モデル倍率で消費）・消費量記録・監査ログを一元管理する（詳細は `docs/05_product_and_token_quota.md`）。
  - アプリ側には `system` ロール分離・ネイティブ Tool Calling・Structured Outputs（JSON Schema）を解放し、使い捨てチャットの作成・削除を不要にする。

### 判断 5：既存の `newton-prod-redis`（C1 / 1 GB）にジョブ本体や大容量データを載せない
- 本番の `newton-prod-redis` は Standard C1（1 GB）で、既存 Celery と共用されている。
- ここにスライド HTML や候補画像、長文文字起こし、SSE バッファを積むとメモリ逼迫で既存本番チャットへ悪影響が出る。
- 役割を明確に分ける：
  - **重い成果物・素材ライブラリ・添付ファイル**: 専用 Blob（`newtonappsstoreprod`, Private Endpoint, `PublicAccess: False`, バージョニング＋論理削除有効）。音声一時ファイルなど中間生成物のみ完了後即削除する。
  - **ジョブキュー**: **Azure Service Bus（Standard）** または **Private Endpoint 付き Storage Queue**（メッセージ配信・リトライ管理を Redis から分離し、既存 Redis を圧迫しない。※Service Bus Premium は高額になるため避ける）。
  - **メタデータ DB（成果物・素材索引・案件/グループ・ジョブ状態・統一通知）**: 既存の `newton-pg` サブネットへ **PostgreSQL Flexible Server（`B1ms`〜）** を専用新設し、テナント境界・リビジョン管理・全文検索を担う（小規模検証時は既存 MySQL 共用も可）。

### 判断 6：認証委譲はブラウザ・ネイティブ・ボットで共通の内部ユーザーコンテキストへ揃える
- **Web アプリ（`/apps/*`）**: 同一オリジン上の NewtonX ログインセッション（または BFF の HttpOnly Cookie）からユーザーを特定し、ジョブ投入時にジョブ専用の短命委譲トークンを発行して `apps-worker` へ渡す。
- **ネイティブアプリ（macOS / iOS / Windows / Android / Minutes）**: 既存の Native OAuth（`/account/oauth/native-token` で発行される Bearer トークン）をそのまま `/apps-api/*` でも受け入れられるようにする。
- **Teams / Slack ボット**:
  - Teams は Azure Bot Service ＋ Entra ID SSO で NewtonX ユーザーへ紐付け（`newtonx.onmicrosoft.com` 等の既存 Entra 基盤と親和性が高い）。
  - Slack は初回 OAuth でユーザー紐付け。

### 判断 7：開発環境（`newton-dev`）でそのまま全構成を先行検証できる
- `newton-dev` にはすでに `newton-dev-vnet`、`appgw-newton-dev`、`newton-apim-dev`、`newton-container-env-vnet-dev`、そして **`code-interpreter-pool-test`（Dynamic Sessions）** が揃っている。
- したがって、本番へ触れる前に `newton-dev` 上で **AppGW `/apps/*` ルーティング ＋ 内部 Container Apps ＋ Dynamic Sessions ＋ ワークスペース永続 Blob** の通し検証を完結させられる。

### 判断 8：外部クラウドストレージ（OneDrive / SharePoint / Google Drive）は「API ベースの擬似マウント（VFS）」で接続する
- **OS レベルの FUSE マウントは使わない**: Container Apps や Dynamic Sessions（`EgressDisabled`）ではコンテナ権限やユーザー別 OAuth 境界の面で不向きなため、`apps-orchestrator` 内に **Microsoft Graph API / Google Drive API を抽象化する `StorageConnector`（仮想ファイルシステム）** を設ける。
- **計算ワーカーの閉域性は維持**: サンドボックスや Playwright へファイルが必要なときだけ、`apps-worker` がユーザー本人の OAuth トークンで API 経由取得し、処理中メモリ／作業領域へ渡して終了時に破棄する。
- **速度・API 制限対策としての棲み分け**:
  - 編集中の一時状態・自動保存（0ms 応答）・検索索引・ジョブ状態は **ブラウザ（OPFS）＋ NewtonX ワークスペース DB/Blob** に置く。
  - 原材料（社内 Excel / PDF / 参考資料）・完成成果物（`.pptx`/`.xlsx`/`.docx`/`.pdf`/議事録）・公式素材フォルダは **会社の OneDrive / SharePoint / Google Drive** を直接読み書きする。必要に応じて編集完了時に単一パッケージとしてクラウドドライブへ自動書き戻し（Sync-back）する。
- **企業導入時の権限設計**:
  - M365（Entra ID）は Teams 連携等と合わせた管理者同意（Admin Consent）を基本とし、許可が難しい企業向けには **File Picker 連携** をフォールバックに用意する。
  - Google Drive は審査負担とリスクを抑えるため最小権限の **`drive.file` スコープ**（Picker 選択またはアプリ作成ファイルのみ）を優先採用する。
