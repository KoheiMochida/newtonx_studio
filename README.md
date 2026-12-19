# NewtonX Studio（仮称）

NewtonX の本番基盤（Azure）上に配置し、**Web 専門アプリ群・チャット常駐ボット・ネイティブアプリ共通のバックエンド基盤**を担うモノレポである。

既存のデスクトップ版・モバイル版リポジトリは廃止せずそのまま維持し、本リポジトリと並行して開発を進める（案 1：独立プラットフォームリポジトリ方式）。

---

## プラットフォーム全体像（4 本柱 ＋ 共通ランタイム＆ハーネス層）

| 柱 / 層 | 役割 |
|---|---|
| **1. アプリケーション群** | ・**チャット型薄いラッパー**（ポータル統合チャット / Teams・Slack ボット）：AI が全アプリをツールとして自律呼び出し<br>・**Web 専門アプリ**（Slides / Sheets / Docs / Reader / Minutes）：人間が直接開いて作成・編集・一括レビュー<br>・**ネイティブ連携**（iOS / Android / macOS / Windows / Minutes） |
| **2. スケジューラ** | 定時実行（週次集計・定例資料の初稿準備等）、外部イベント駆動、非同期ジョブ制御＋統一通知によるプロアクティブ実行 |
| **3. ストレージ** | NewtonX クラウド正本（個人・チーム共有・会社公式のワークスペース Blob + DB）＋ ブラウザ/端末キャッシュ（OPFS / SQLite によるオフライン 0ms 編集） |
| **4. 外部接続** | OneDrive / SharePoint / Google Drive の API ベース擬似マウント（VFS）、および業務システム連携コネクタ |
| **共通ランタイム＆ハーネス層** | 認証・権限委譲、Apps 専用トークン統制、NewtonX 内部 LLM API、隔離計算プール（Dynamic Sessions / Playwright）、**エージェントハーネス（Rules / Skills / Profiles・短期記憶[作業記憶]再現・ナレッジコネクト長期記憶連携）** |

---

## 既存リポジトリとの関係（並行開発）

| リポジトリ | 役割 | 本プラットフォームとの関係 |
|---|---|---|
| `newtonx-slide-studio` | デスクトップ版 NewtonX Studio（Electron + ローカル Python） | 完全オフライン運用・既存 Office 編集を継続。スライド生成規約・Visual QA・`html2pptx` 等の純粋ロジックを Web 版 `/slides`・`/docs`・`/sheets` と共有 |
| `newtonx_docent` | デスクトップ版・Chrome 拡張版 NewtonX Reader | `DocentApi` 境界と PDF 解析資産を活かし、Web 版 `/reader` としてポータルへ統合 |
| `newtonx_minutes` | デスクトップ版 議事録アプリ | 議事録生成・資料添付・清書パイプラインを共通の Minutes API へ段階移行 |
| `NewtonXDesktop` | ネイティブ版 NewtonX（macOS / iOS、Swift） | 議事録の端末間閲覧・清書チャンク・HTML 成果物・通知の無理なチャット流用実装を共通 API へ段階置換 |
| `newtonx-client-windows` | ネイティブ版 NewtonX（Windows、C# / WinUI 3） | 同上（成果物・議事録・会話／ジョブ通知の共通 API 化） |
| `newtonx-client-android` | ネイティブ版 NewtonX（Android、Kotlin / Compose） | 同上（録音・端末内文字起こしは端末内に残し、生成・清書・共有を共通 API へ移行） |

---

## フォルダ構成

```text
newtonx_studio/
├── docs/                           # 設計ドキュメント（正本）
│   ├── 01_azure_architecture.md    # Azure 現行調査結果と推奨クラウド構成
│   ├── 02_native_apps_simplification.md # ネイティブ各アプリ・議事録・成果物の素直な再設計
│   └── 03_principles_and_roadmap.md     # 設計原則（初稿一気通貫・通知・素材・ロードマップ）
├── apps/                           # Web フロントエンド（同一オリジン・パス分割 PWA/SPA）
│   ├── portal/                     # /apps/         ポータル・横断履歴・統一通知トレイ
│   ├── slides/                     # /apps/slides   スライド新規作成・一括レビュー・発表
│   ├── sheets/                     # /apps/sheets   表計算・Excel/CSV 自律データ分析
│   ├── docs/                       # /apps/docs     文書・構成案の新規作成
│   ├── reader/                     # /apps/reader   PDF/Office/Web 対訳読解・QA・図解
│   └── minutes/                    # /apps/minutes  議事録の閲覧・編集・清書・他アプリ連携
├── packages/                       # フロント共通パッケージ
│   ├── ui/                         # NewtonX デザインシステム・共通ヘッダー・通知トレイ
│   ├── contracts/                  # ジョブ・通知・成果物・議事録・素材の型定義
│   ├── local-store/                # OPFS / IndexedDB 永続化・単一アーカイブ入出力
│   ├── notifications/              # SSE 購読・BroadcastChannel・Web Push クライアント
│   └── slide-core/                 # Visual QA・Mermaid・HTML-for-PPTX 規約
├── services/                       # Azure クラウド側（Python）
│   ├── shared/                     # 内部 LLM クライアント・一時処理・通知・共通モデル
│   ├── harness/                    # エージェントハーネス（Rules / Skills[SKILL.md] / Profiles 管理・注入）
│   ├── orchestrator/               # 共通 API・認証委譲・スケジューラ・外部ストレージVFS・各アプリフロー
│   ├── render-worker/              # Playwright + Headless Chrome（html2pptx / PDF / GIF / 画像化）
│   ├── sandbox-runner/             # Azure Dynamic Sessions 連携（Excel 分析・新規 Office 生成）
│   └── bot-adapters/
│       ├── teams/                  # Microsoft Teams（Azure Bot Service / Adaptive Cards）
│       └── slack/                  # Slack（Events API / Block Kit）
└── infra/
    └── azure/                      # Bicep / Terraform 等の Azure 構成定義
```

---

## 最初に読むドキュメント

1. [`docs/01_azure_architecture.md`](docs/01_azure_architecture.md) — 現行 Azure サブスクリプション（`newton-prod` / `newton-dev`）の実構成と、それに合わせた推奨アーキテクチャ
2. [`docs/02_native_apps_simplification.md`](docs/02_native_apps_simplification.md) — macOS / iOS / Windows / Android / NewtonXMinutes の現行課題と、議事録・成果物の共通 API 設計
3. [`docs/03_principles_and_roadmap.md`](docs/03_principles_and_roadmap.md) — 設計原則・統一通知・2 層素材ライブラリ・段階的ロードマップ
4. [`docs/04_cost_estimate.md`](docs/04_cost_estimate.md) — Azure 増分運用費用の見積もり（`japaneast` 公式単価ベース）とコスト上の注意点
5. [`docs/05_product_and_token_quota.md`](docs/05_product_and_token_quota.md) — プロダクトネーミング案・スタンダードプランバンドル・独立 Apps トークン（組織／部署プール・個人リミット・無制限モデル消費）設計
