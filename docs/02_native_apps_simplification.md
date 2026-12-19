# ネイティブアプリ群（macOS / iOS / Windows / Android / Minutes）の課題と素直な再設計

調査日: 2026-12-17  
対象リポジトリ:
- `NewtonXDesktop`（macOS / iOS, Swift）
- `newtonx-client-windows`（Windows, C# / WinUI 3）
- `newtonx-client-android`（Android, Kotlin / Compose）
- `newtonx_minutes`（デスクトップ議事録, Python）
- `newtonx-slide-studio` / `newtonx_docent`（デスクトップ Studio / Reader）

---

## 1. 現状のネイティブアプリが抱えている「無理な実装」の整理

各リポジトリの仕様書・設計書を確認したところ、現在のネイティブアプリは **「NewtonX の公開チャット API（`/chats` と `/folders`）しか使えない制約」** の中で高度な機能を実現しようとした結果、全プラットフォームに共通して非常に重い回避実装を抱えている。

### 課題 ①：議事録の端末間閲覧が「チャット本文の先頭句スキャン」になっている
- `NewtonXDesktop/docs/design/macos-ios-minutes-viewer.md` の実装では、iPhone の議事録を macOS で見るために、内部フォルダ `newtonx_internal_<UUID>` の先頭から最大 120 チャットを取得し、プロンプトの先頭句（`次の会議の議事録を作ってください。` / `次の会議トランスクリプトを清書してください。`）で議事録チャットを判別している。
- 公開チャット API に作成日時・更新日時が無いため、`GET /chats/{id}` を 1 件ずつ取り直して差分を調べる必要がある（`web-conversation-contract.md`）。
- さらに、30,000 文字を超える長い会議でトランスクリプトが `transcript.txt` 添付になったものは user 本文に無いため、**macOS からは文字起こしを読めない**制限が残っている。

### 課題 ②：成果物・判定・スレッド・自動継続をチャット本文へ文字列プロトコルで埋め込んでいる
- `NewtonXDesktop`・`newtonx-client-windows`・`newtonx-client-android` のすべてで、送信本文の先頭に `<newtonx-context> ... kind: turn|thread|continuation ... </newtonx-context>` を埋め込み、応答末尾に `__NEWTONX_COMPLETE_<nonce>__` / `__NEWTONX_MORE_<nonce>__`、先頭に `__NEWTONX_ARTIFACT__`、さらに `__NEWTONX_TAGS__` を混ぜている。
- 表示・検索・コピー・ストリーミングのすべてでこれらのマーカーと囲みを取り除く処理が必要になり、**macOS / iOS / Windows / Android の 4 実装（3 言語）で同じ複雑なパース規則を維持し続ける状態**になっている。
- 内部処理チャットを隠すために `newtonx_<UUID>` と `newtonx_internal_<UUID>` のフォルダ対を UUID 規約で発見・維持しており、利用者が Web 版でフォルダ名を変更すると再発見できなくなる脆弱さを抱えている。

### 課題 ③：議事録の清書・長時間ジョブを端末側で必死に分割・回収している
- `ios-meeting-minutes.md` および `newtonx-client-android/SPECS.md` では、長い文字起こしの清書を行うために、端末側で最大 18 区間（約 1,200 文字）ごとのチャンクへ分割し、最大 3 並列で個別チャットを作成して `chunk_chat_ids` を端末に保存し、`BGProcessingTask`（iOS）やフォアグラウンドサービス（Android）と 5 分期限ルールで回収している。
- `newtonx_minutes` でも別系統の 3 分ポーリング、PDF 結合、抽出フォールバック、独自 SSE 終了判定を自前実装しており、**議事録の生成・清書ロジックが iOS / Android / NewtonXMinutes に分散**している。

### 課題 ④：HTML レポート等の「成果物」がアプリ間で孤立している
- ネイティブ NewtonX アプリで作った HTML レポート、Studio で作ったスライド／書類／表、Reader で作ったインフォグラフィック、Minutes で作った議事録が、それぞれ別々の保存形式・別々の参照方法になっており、**「議事録からそのままスライド初稿を作る」「モバイルで撮った議事録を Web の Docs で清書する」**といった連携が組めない。

---

## 2. 共通プラットフォーム API による素直な再設計

今回 Azure（NewtonX 本番基盤内）に構築する `apps-orchestrator` に、Web アプリだけでなく **全ネイティブアプリからも同じ認証（Native OAuth Bearer トークン）で呼べる 3 つの共通 API** を用意することで、上記の回避実装をごっそり解消できる。

### 2.1 Minutes API（文字起こし共通化＋議事録生成・清書・共有）

**中間正本を「構造化トランスクリプト（`TranscriptSegment[]`）」に一本化する**:
現行の `newtonx_minutes` は音声チャンクを Gemini へ直接渡して議事録 Markdown を生成するため、タイムスタンプ付きのトランスクリプトが手元に残らない問題がある。新プラットフォームでは、どの端末・入力手段であっても **必ず共通の `TranscriptSegment[]`（開始・終了時刻、話者、本文）を経由する 2 段階パイプライン** を標準とする。

#### 文字起こしのハイブリッド戦略（端末優先 → クラウドフォールバック）

| 優先順 | 方式 | 主な対象環境 | 特徴・プライバシー境界 |
|---|---|---|---|
| **① OS 端末内文字起こし**（最優先） | iOS / macOS `SpeechAnalyzer`、Android 端末内 `SpeechRecognizer`（将来的にブラウザのローカル認識 API が実用化した場合も含む） | ネイティブアプリ（iOS / macOS / Android） | **生音声・PCM は端末外へ一切出ない。** 確定したテキスト区間だけをクラウドの Minutes API へ送る。 |
| **② ブラウザ録音／音声ファイル → クラウド文字起こし**（フォールバック） | ブラウザ内 `MediaRecorder` でローカル（OPFS）へ一時録音（オフライン耐性）→ オンライン時にクラウドへ一時送信し、クラウド文字起こしプロバイダ（話者分離対応）で `TranscriptSegment[]` を生成 | Web 版（`/apps/minutes`）、Windows 等 OS 側に実用的な端末内認識が無い環境、既存録音ファイル（`.m4a`/`.mp3`/`.wav`/`.webm`） | 音声分割・変換（`ffmpeg`）もクラウド側 `apps-worker` で行い（端末への `ffmpeg` 同梱を廃止）、**文字起こし完了と同時に音声ファイルを一時ロッカーから即削除**。<br>※現行 ADK の `/transcribe-diarize/audio` は廃止予定の `gpt-4o-transcribe-diarize`（Azure 2027-04-15 廃止予定）固定のため、後継（`MAI-Transcribe-2.5` / Azure Speech / Gemini 音声構造化出力）へ差し替え可能なプロバイダ抽象にする。 |
| **③ ライブ字幕＋終了後クラウド高精度差し替え**（任意） | 会議中は端末／ブラウザ側の軽量認識でライブ表示し、終了後にローカル録音した音声をクラウド側の話者分離対応プロバイダで確定 | Web 版でのリアルタイム会議 | 会議中の見やすさと、議事録の精度・話者分離を両立できる。 |

> **Web ブラウザの `Web Speech API` に関する注意点**:
> 従来の Chrome / Edge の `SpeechRecognition` は既定で Google / Microsoft の外部クラウドへ音声を送信する仕様であり、機密会議には使えない。加えて、長時間会議での無音切断やタブ切替時の停止が起きやすく安定性に欠ける。そのため Web 版では「OS のローカル処理（`processLocally` 等）が確実に利用できると確認できた環境だけ端末内文字起こしを有効化し、それ以外は既定でブラウザ内ローカル録音（OPFS）→ NewtonX クラウド（`/transcribe-diarize/audio`）へフォールバックする」判定を明示的に持つ。

```text
[入口 A：OS 端末内文字起こし済み]        [入口 B：Web 録音 / 音声ファイル]
  iOS / macOS / Android                    Web(/apps/minutes) / Windows / Minutes
        │ TranscriptSegment[]                     │ 音声一時送信（完了後即削除）
        │                                         ▼
        │                         [apps-worker: 音声分割 → クラウド文字起こしプロバイダ]
        │                           (Azure Speech / MAI-Transcribe-2.5 / Gemini 等)
        │                                         │ 話者付き TranscriptSegment[]
        └──────────────────┬──────────────────────┘
                           ▼
        [Minutes API: POST /apps-api/v1/minutes/jobs (kind: "generate" | "polish")]
           ├─ タイムスタンプ・話者付きトランスクリプトを正本として保持（ローカル回収／オプトイン同期）
           ├─ 長文トランスクリプトのチャンク分割・並列清書をクラウド側で完結
           ├─ 内部 LLM API の system ロール＋Structured Outputs（JSON Schema）で確実に検証
           └─ 完了時に統一通知（APNs / FCM / Web Push / アプリ内トレイ）
```

**ネイティブ・Minutes 両側から消せる複雑さ**:
- `newtonx_minutes` の「トランスクリプトが取れない問題」と、各 OS 向け `ffmpeg` バイナリ同梱の手間をまとめて解消できる。
- 端末側の 18 区間分割・3 並列送信・`chunk_chat_ids` 保存・5 分期限回収・`BGProcessingTask` での再取得ループが不要になる。
- `newtonx_internal_<UUID>` フォルダの 120 件スキャン・先頭句判定・添付欠落問題が完全になくなる。
- `created_at` / `updated_at` / `status` / `transcript_segments` / `polished_segments` / `minutes_markdown` が正式なフィールドとして取得でき、**長い会議の文字起こしも macOS / Windows / Web から欠けずに閲覧・引用できる**。

### 2.2 Typed Artifacts API（成果物の共通表現と 2 つの保存モード）

チャット本文に `__NEWTONX_ARTIFACT__` を混ぜるのをやめ、すべての成果物を共通の型付きエンティティとして扱う。

- **対象となる種別（`artifact_kind`）**:
  - `minutes`（議事録＋文字起こし）
  - `slide_deck`（HTML-for-PPTX スライドデッキ）
  - `sheet_analysis`（表データ＋分析結果＋グラフ）
  - `document`（構造化文書・レポート）
  - `html_report`（ネイティブ NewtonX アプリの単一 HTML レポート）
  - `infographic`（Reader のインフォグラフィック図版）
- **共通メタデータ**:
  - `artifact_id`、`kind`、`title`、`summary`、`created_at`、`updated_at`、`revision`、`source_app`、`tags`、`retention_mode`
- **保存・同期モデル（クラウド正本＋端末オフラインキャッシュ）**:
  - 既定ではすべての成果物を **NewtonX クラウド上のワークスペースへ永続保存** し、Web ポータル・iOS・Android・macOS・Windows・Teams/Slack ボットからいつでも一覧・検索・編集・引用できる。
  - 各端末（ブラウザ OPFS / ネイティブ SQLite）にはオフライン閲覧・編集用のローカルキャッシュを持ち、リビジョン番号で安全に同期する。
  - 端末内にデータを残したくないセキュリティ要件の会社向けには、従来の「送ったら端末ローカルキャッシュから消去する」設定を引き続き提供する（クラウド側もテナント単位の保持期間ポリシーで自動削除設定が可能）。

これにより、**「モバイルで録った議事録 → Web の Slides で初稿スライド生成 → Mac/Windows で仕上げ」** や **「ネイティブ NewtonX で作った HTML レポートを Web ポータルや Docs で開く」** といった横断連携が同じデータ契約で実現する。

### 2.3 Unified Jobs & Notifications API（全端末・ボット共通の通知）

- 現行の `NewtonXDesktop` がすでに実践している「内容を伏せた完了通知（`JobNotificationPolicy`）」の思想をそのままプラットフォーム標準に昇格させる。
- 5 種類の通知イベントを 4 種類（`running` / `action_required` / `completed` / `failed`）に統一し、以下へ配信する。
  - Web（SSE トレイ ＋ Web Push）
  - iOS / macOS（APNs）
  - Android（FCM）
  - Windows（WNS / アプリ内 SSE）
  - Teams / Slack（Adaptive Cards / Block Kit）
- Push ペイロードには機密情報（議事録タイトル・本文・ファイル名）を一切入れず、通知タップ後に認証済み通信で詳細を取得する。

---

## 3. 各ネイティブアプリの無理のない段階移行プラン

既存のデスクトップ・モバイルアプリを一気に書き直すのではなく、**各アプリの UX とローカル機能を守りながら裏の通信だけ素直な API へ差し替える**。

| 対象アプリ | そのまま残すもの（端末側の強み） | 共通プラットフォーム API へ移すもの |
|---|---|---|
| **iOS / Android NewtonX** | 端末内録音・端末内文字起こし（`SpeechAnalyzer` / `SpeechRecognizer`）、書類スキャン（ML Kit）、OS 共有取り込み、端末内ローカルキャッシュ | 議事録生成・清書のチャンク並列実行、HTML 成果物生成、端末間同期（オプトイン）、完了通知（APNs/FCM） |
| **macOS / Windows NewtonX** | 常駐ランチャー（`⌃⌥N`）、範囲スクリーンショット、ローカル会話検索（FTS5）、オフライン閲覧 | 120 件チャットスキャンによる議事録一覧取得の廃止 → Minutes/Artifacts API 直読、HTML 成果物生成、統一通知 |
| **NewtonXMinutes** | 会議資料のローカル選択、ローカル Markdown 書き出し、オフライン表示 | 3 分ポーリング／独自 SSE 回収を Minutes API の非同期ジョブへ統合（Web 版 `/apps/minutes` と同じ裏側を共有） |
| **NewtonX Studio / Reader** | 完全オフライン編集、既存 Office ファイルの非破壊パッチ・暗号化復号、ローカル RAG | 新規作成・重い計算（Playwright / Python サンドボックス）・共通公式素材・Web 版（`/apps/slides` 等）とのデータ形式共有 |

### 移行の互換性ルール
- ネイティブアプリ側の移行が完了するまでのあいだ、既存の公開チャット API・`newtonx_<UUID>` フォルダ構造は壊さない。
- 新規作成する議事録・成果物から順に Platform API を使い、旧来のチャット由来データがある端末だけ読み取り互換を残して段階的にフェードアウトする。
