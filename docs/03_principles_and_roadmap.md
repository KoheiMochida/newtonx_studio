# 設計原則・共通体験・段階的ロードマップ

作成日: 2026-12-17

---

## 1. プラットフォーム共通の 5 原則

1. **クラウド正本＋ローカルキャッシュ（Offline-Ready Cloud-First）**
   - 顧客にとって NewtonX はすでに信頼できるデータ保管プラットフォーム（ナレコネ等で重要データを預ける先）であるため、**成果物・素材・議事録・作業状態の正本（Single Source of Truth）は NewtonX 基盤（Azure）上に保存**する。
   - 同時に、オフライン時や低速回線でも LLM 以外の閲覧・編集・Visual QA・発表者ビューがストレスなく動くよう、ブラウザ内（OPFS / IndexedDB）およびネイティブ端末に**ローカルキャッシュと未送信編集キュー**を持つ（編集は 0ms でローカル反映し、裏でクラウドへ同期）。
   - クラウド正本化により、「未回収だと 24 時間で消える」制約やブラウザ終了時のデータ消失（VDI / 共用 PC）の不安をなくし、どの端末・どのアプリ・ボットからでも常に続きから作業できる。
   - クラウド側のアクセスログや監視に本文・プロンプト・認証トークンを出さない原則と、テナント分離・論理削除・バックアップは厳守する。
2. **初稿一気通貫＋一括赤入れ（First-Draft-First + Batch Review）**
   - 文字だけの構成案や分析計画で人間を止めない。実際のスライド・グラフ・初稿を見て初めて全体を見渡せるため、裏で一気に「見える初稿（画像化＋見た目自動修正済み）」まで作り切る。
   - 人間は初稿全体を見ながら気になる箇所へレビューメモを溜め、「まとめて AI 修正」で一気に仕上げる（`newtonx-slide-studio` Issue #145 の思想を全アプリ標準にする）。
   - 構成案の事前編集は任意オプションに留める。
3. **重い計算は Azure 隔離プールへ逃がす**
   - Playwright 描画（`html2pptx`・PDF・アニメーション GIF・全ページ画像化）と Python 実行（Excel/CSV 分析・新規 Office 生成）は Azure の隔離計算プールで実行する。
   - 計算ワーカーには認証情報を渡さず、Python サンドボックスは `EgressDisabled` で外向き通信を完全遮断する。
4. **同一オリジンの専門アプリ群＋共通ボット入口**
   - `https://<tenant>.newton-x.net/apps/` 配下に `portal` / `slides` / `sheets` / `docs` / `reader` / `minutes` をパス分割で配置し、ローカル保存（OPFS / IndexedDB）をアプリ間で共有する。
   - Teams / Slack 常駐ボットも独立実装せず、同じ `apps-orchestrator` にチャネルアダプタを接続して動かす。
5. **デスクトップ・モバイル版を捨てず、3 層分離で並行開発する**
   - **純粋コア層**（プロンプト、HTML-for-PPTX 規約、Visual QA、Mermaid、Office XML、`html2pptx`）を共有。
   - **アダプタ層**（`StorageAdapter` / `ComputeAdapter` / `AuthAdapter`）でローカル実行とクラウド非同期実行を切り替える。
   - **シェル層**（Electron / Swift / WinUI / Android Compose / PWA / Bot）は各配布形態に閉じる。

---

## 2. 共通機能の設計要点

### 2.1 統一通知（4 種・内容非含有）
- 通知イベント種別は全アプリ・全端末・ボット共通で **`running` / `action_required` / `completed` / `failed`** の 4 種に統一する（クラウド正本化により「未回収・期限切れ警告（`expiring_soon`）」は不要）。
- `action_required` は構成案チェック等の途中関所には使わず、**本当に人間の操作が必須な場面だけ**（パスワード保護ファイルの復号入力、外部システム書き込みの最終承認、明示的な段階確認モード時）に限定する。
- Web Push / APNs / FCM / WNS 等の外部中継を通る通知データには、文書名・議事録タイトル・本文を一切入れない。

### 2.2 統一クラウド素材ライブラリ（マイ素材 / チーム共有 / 会社公式）
- 素材ライブラリ全体（画像・グラフ・ロゴ・インフォグラフィック・動く図解 GIF・ブランドテーマ CSS）を **NewtonX クラウド上にテナント・ユーザー境界で保存**し、ブラウザ（OPFS）にはよく使う素材・表示中素材のキャッシュを持つ。
- これにより、以下の UX が自然に実現する。
  - **ジョブ投入時の画像再アップロードが不要**: バックグラウンドの Playwright 全ページ画像化・Vision チェック・PPTX ビルドは、クラウド上の素材をそのまま参照して無停止で完走する。
  - **端末・アプリ・ボットをまたいだ自動共有**: iPhone で録った議事録、Sheets で描いた分析グラフ、Reader で作ったインフォグラフィックが、どの PC の Slides からも即座に素材候補に出る。Teams / Slack ボットからも同じ素材ライブラリを参照できる。
  - **3 段階の公開範囲**: 「マイ素材（個人）」／「案件・チーム共有素材」／「会社公式ブランド素材（ロゴ・公式図版・登壇者プロフィール）」を同じ UI でシームレスに扱える。

### 2.3 オフライン耐性とバックアップ書き出し
- ネット切断時も、直近開いていたデッキ・書類・表・議事録はブラウザ内 OPFS / IndexedDB キャッシュから即座に開いて編集でき、再接続時に自動同期する。
- 社外共有やローカル保管向けには、単一アーカイブファイルや各種ファイル（PPTX / PDF / DOCX / XLSX / Markdown）としていつでも書き出せる。

### 2.4 チャット常駐ボット（Teams / Slack）
- **アプリ連携ボット**: チャットに Excel・PDF・会議メモを貼って分析やスライド初稿を依頼し、結果（グラフ画像やサムネイル一覧）と「Web アプリで開いて一括レビューする」ボタンを受け取る。
- **部門向け常駐カスタムボット**: System Prompt・参照ナレッジ（NewtonX アシスタント／RAG）・許可ツール一覧の定義を差し替えて量産できる構成にする。
- グループチャンネルでは発言者の個人ローカル素材や個人専用領域を勝手に引用しない境界を強制する。

### 2.5 外部クラウドストレージ連携（OneDrive / SharePoint / Google Drive 擬似マウント）
- ブラウザ上のファイルピッカー／フォルダブラウザから、会社の OneDrive・SharePoint・Google Drive を NewtonX 内のフォルダと同じ感覚で扱える仮想ファイルシステム（`StorageConnector`：Graph API / Drive API 経由）を備える。
- **シームレスな入出力**: 社内ドライブの Excel・PDF をアップロード操作なしでそのまま分析・スライド化・翻訳し、完成した `.pptx` / `.xlsx` / `.docx` / 議事録（および必要に応じて編集パッケージ）を指定の社内フォルダへ直接書き戻せる。
- **責務の分離**: 編集中の高速自動保存（0ms 応答）や検索索引はブラウザ OPFS ＋ NewtonX ワークスペースで受け持ち、API レート制限や遅延の影響を受けないようにする。
- **企業ポリシーへの配慮**: M365 は Entra ID の管理者同意または File Picker、Google Drive は最小権限の `drive.file` スコープを優先する。

### 2.6 エージェントハーネス（Rules / Skills / Profiles の共通管理）
近年のエージェントハーネス（Cursor / Claude Code 等）で確立された **「常時適用ルール（Rules）」と「オンデマンド専門手順（Skills）」の分離アーキテクチャ** を、プラットフォーム共通層として組み込む。

- **Rules（常時適用ルール：3 階層マージ）**:
  - **全社・プラットフォーム共通**: 日本語スタイル原則（AI 臭・英語直訳調の排除）、秘密情報出力禁止、HTML-for-PPTX 規約など。
  - **組織・部署・案件別**: 表現ルール（`house_rules`）、コンプライアンス上の禁止表現、会社ブランド規約。
  - **個人別**: 登壇者プロフィール（`speaker_profile`）、好みの文体・出力形式。
  - これらは内部 LLM API の `system` / `developer` ロールへ優先度順に自動注入する。
- **Skills（`SKILL.md` 互換のオンデマンド専門手順）**:
  - スライド構成設計（`slide-composition`）、PPTX 品質チェック（`pptx-quality`）、業種別の Excel 分析手順、議事録フォーマット、部門固有の業務マニュアルなどを **`SKILL.md` 形式のパッケージ** として管理する。
  - 毎回すべてをプロンプトへ詰め込むのではなく、タスク内容や呼び出し元アプリに応じて **必要な Skill だけを動的読み込み（Progressive Disclosure）** し、プロンプト肥大化による指示劣化とトークン浪費を防ぐ。
- **アプリ・ボット・スケジューラの宣言的構成**:
  - 新しい専門アプリや部門カスタムボット、定期実行タスクを追加するときも、「どの Rules ＋ どの Skills ＋ どの Tools（外部接続・サンドボックス等）」を組み合わせるかの宣言的定義だけで振る舞いを組み立てられる。

### 2.7 スケジューラ（定期実行・イベント駆動・プロアクティブ実行）
利用者が画面を開いて依頼するだけでなく、裏で自律的に動いて初稿を用意しておく基盤を備える。

- **定時実行（Cron / カレンダー連動）**: 例「毎週月曜朝に SharePoint の最新売上 Excel を集計し、グラフ＋解説付きスライドの初稿を作って通知する」。
- **イベント駆動**: 例「指定の OneDrive / Google Drive フォルダに会議録音や新しい PDF が置かれたら、文字起こし・翻訳・議事録化を自動開始する」。
- **実行統制と安全境界**: スケジュールは作成者本人の権限・トークン上限に紐づけて実行し、失敗や完了は統一通知で知らせる。外部システムへの書き込み・メール送信等の不可逆操作を含む場合のみ、`action_required`（承認待ち通知）を必須ゲートとして挟む。

### 2.8 全アプリのツール化（Headless Capabilities）と 2 つの利用入口
各アプリの中核機能を「UI 専用」にせず、**1 仕事単位のヘッドレスな業務ツール（Tool Calling / MCP 互換）** として `apps-orchestrator` に実装する。

- **2 つの入口のシームレスな共存**:
  1. **チャットベースの薄いラッパー入口（Portal チャット / Teams / Slack）**: ユーザーが「SharePoint の売上 Excel を分析し、今週の議事録も踏まえて報告スライドを作って」と自然文で依頼すると、AI がハーネス（Rules + Skills）に従って各アプリツール（`sheets.analyze` → `minutes.search` → `slides.create_draft` 等）を自律連鎖し、ワークスペースへ成果物を保存する。
  2. **アプリ直接入口（`/apps/slides`, `/apps/sheets` 等）**: 人間が最初から専門アプリを指定して作業することも、AI がツールで作った初稿をそのまま専門アプリで開いて一括レビュー・微調整することもできる。
- **承認境界の明示**: 読み取り・下書き生成系ツールは AI による自律連続実行を許可し、外部ストレージへの上書き保存やチャット全体投稿など外部影響のあるツールには `requires_approval: true`（`action_required` ゲート）を付与する。

### 2.9 記憶アーキテクチャ（短期記憶の再現 ＋ ナレッジコネクト長期記憶）
`NewtonXDesktop` / `NewtonXClient` で培われた記憶設計をベースに、**短期記憶（作業記憶）**・**中長期の前提記憶**・**長期記憶（ナレッジコネクト）** の 3 層を `services/harness/` に備え、チャット型ラッパーと各専門アプリ（`/apps/slides`, `/apps/sheets` 等）の間を移動しても文脈が途切れないようにする。

1. **短期記憶・作業記憶（Working Memory ＋ Compaction）の再現**:
   - **文字数上限ベースの直近文脈（`recentTranscript`）**: メッセージ件数で機械的に切らず、定型完了文やノイズを除外した直近のやり取りを文字数バジェット（例: 1,800 字）まで保持する。
   - **話題ごとの作業記憶（`TopicMemory`）と話題ルーティング**: 進行中の話題・タスクごとに要約（例: 400 字上限）を保持し、ユーザー発言が「現在の話題の継続（`continue`）」「過去の話題への復帰（`resume`）」「新規話題（`start`）」「不明（`unclear`）」のいずれかを判定する。
   - **アプリ／ジョブ横断の文脈引き継ぎ**: ポータルチャットから専門アプリや非同期ワーカーへ処理を渡す際、本文先頭に `[作業記憶]` と `[画面上の直近]` を付与し、「作業記憶や直近ログに含まれる過去の質問には答えず、今回の依頼理解のためだけに使う」ガードを必ず入れる。
   - **ノイズ除外とコンテキスト圧縮（Compaction）**: 相槌・挨拶・秘密情報・意味のない短文は作業記憶から自動除外し、長くなったスレッドは要約圧縮してトークン浪費を防ぐ。
2. **中長期の前提記憶（`profile_facts` ＋ Rules）**:
   - 一時的な条件（「今回の資料は 10 ページ」等）は作業記憶に留め、役割・技術環境・出力形式の好み・明示記憶（「〜を覚えておいて」）などの **繰り返し効く恒久的な前提** のみを厳格な選定ポリシー（`MemorySelectionPolicy` 相当：秘密情報・相槌・疑問文・一時条件の除外と NFKC 正規化による重複排除）を通して保持する。
3. **長期記憶（NewtonX ナレッジコネクト連携）**:
   - 会社・部署・案件・個人のドキュメント群、およびワークスペースに確定・蓄積された成果物や議事録などの長期知識は、独自の RAG DB を二重構築せず **NewtonX 本体の「ナレッジコネクト」を長期記憶基盤として利用**する。
   - チャット型ラッパーや各アプリ（Slides / Docs / Reader 等）は、必要に応じてナレッジコネクトを検索・参照し、短期記憶（いま作っている作業文脈）と組み合わせて回答・生成を行う。

---

## 3. 段階的ロードマップ

| Phase | 対象 | 主な成果物・検証ポイント |
|---|---|---|
| **Phase 0**<br>基盤骨格（`newton-dev`） | Azure 基盤・共通土台 | ・`newton-dev` に内部専用 Container Apps Env・ワークスペース永続 Blob・Service Bus・メタデータ DB を構築<br>・`appgw-newton-dev` に `/apps/*` と `/apps-api/*` のルーティングと WAF 調整を適用<br>・`apps-orchestrator`（認証委譲・非同期ジョブ・統一通知 SSE/Push・`LLMClient` 抽象）と `apps/portal` 最小殻を稼働 |
| **Phase 1**<br>Slides 新規作成 MVP | `/apps/slides`<br>`render-worker` | ・入力 → 裏で初稿一気通貫（クラウド素材参照＋Playwright 画像化＋見た目自動修正）→ 通知でいつでも開く → 一括レビュー修正 → PPTX/PDF 出力<br>・統一クラウド素材ライブラリ（マイ素材／会社公式）とオフライン編集キャッシュを実装 |
| **Phase 2**<br>Minutes / Artifacts 共通化＆ネイティブ接続 | `/apps/minutes`<br>Minutes / Artifacts API | ・ネイティブアプリ（iOS / Android / macOS / Windows / Minutes）向けの議事録生成・清書・型付き成果物 API を公開<br>・120 件チャットスキャン・チャンク分割回収・`__NEWTONX_ARTIFACT__` マーカー依存からの段階移行を開始 |
| **Phase 3**<br>Sheets（Excel 分析）＋ Reader ＋ Docs | `/apps/sheets`<br>`/apps/reader`<br>`/apps/docs`<br>`sandbox-runner` | ・`newton-prod` に Dynamic Sessions プール（`PythonLTS`, `EgressDisabled`）を配備<br>・Tool Calling による Excel/CSV 自律分析・グラフ作成 → Slides への 1 クリック連携<br>・`newtonx_docent` の `DocentApi` 設計を活かした `/apps/reader` と新規文書作成 `/apps/docs` を統合 |
| **Phase 4**<br>Teams / Slack 常駐ボット・外部ストレージ連携 | `services/bot-adapters/{teams,slack}`<br>`StorageConnector` | ・Azure Bot Service（Teams + Entra ID SSO）と Slack アダプタを共通オーケストレータへ接続<br>・チャットからの分析／スライド初稿生成 → Web 引き継ぎ、および部門向けカスタムボット定義に対応<br>・OneDrive / SharePoint / Google Drive の API 擬似マウントによる直接入出力・書き戻しを追加 |

---

## 4. NewtonX 本体側との調整チェックリスト（Phase 0 着手前）

1. **`appgw-newton-dev` / `appgw-newton-prod` のパス追加と WAF ルール**: `/apps/*` および `/apps-api/*` のルーティング追加可否と、HTML・Python 文字列を含む JSON ペイロードに対する WAF 除外調整。
2. **内部専用サブネット割り当て**: `newton-prod-vnet` / `newton-dev-vnet` 内で `newton-apps-env-*`（`internal: true`）に割り当てる `/24` サブネット（例: `172.16.30.0/24`）。
3. **内部 LLM 推論 API の仕様合意**: `newton-prod-core-backend`（→ `newton-apim-prod`）に、ユーザー権限・トークン上限・監査ログを通した VNet 内部限定のステートレス推論 API（`system` ロール・`tools`・`json_schema` 対応）を追加する時期と契約。
4. **本番 Dynamic Sessions プール配備**: `newton-dev` の `code-interpreter-pool-test` と同構成を `newton-prod` へ作成する承認と上限設計。
5. **認証トークン検証と委譲**: Web セッションおよび既存 Native OAuth の Bearer トークンを `apps-orchestrator` が検証し、バックグラウンドジョブ中もユーザー本人権限で内部 LLM API を呼ぶための短命委譲方式。
6. **PostgreSQL・Service Bus・ワークスペース永続 Blob のリソース枠**: `newton-pg` サブネットへの専用 PostgreSQL Flexible Server（または既存 DB 共用）と、`newtonappsstoreprod`（バージョニング＋論理削除有効）の新設。
7. **外部クラウドストレージ連携の OAuth アプリ登録**: Entra ID（Graph API: OneDrive / SharePoint、Admin Consent / File Picker 方針）および Google Workspace（`drive.file` スコープ）のクライアント設定。
8. **Apps 専用トークン枠・組織/部署/管理者権限の連携**: スタンダードプランバンドルの Apps 専用トークンウォレット（通常チャットとは別管理）、無制限モデルの倍率消費ルール、組織／部署／個人リミットの管理 API、および NewtonX 本体の組織管理者・部署マスタの引き継ぎ方法。
9. **ナレッジコネクト（長期記憶）参照 API**: ユーザー本人および所属部署の権限スコープで、Apps Platform（`apps-worker` / `services/harness`）からナレッジコネクトを検索・引用するための内部 API 契約。
