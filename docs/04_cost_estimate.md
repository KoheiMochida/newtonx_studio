# 運用費用見積もり（Azure `japaneast` 増分コスト）

作成日: 2026-12-17  
単価根拠: Azure Retail Prices API（`japaneast` / Consumption / Pay-as-you-go、2026-12-17 取得）  
円換算目安: `1 USD = 150 円`（為替・EA 割引により変動）

---

## 1. 結論（月額 Azure インフラ増分の目安）

既存の `appgw-newton-prod`・`newton-prod-vnet`・`newton-apim-prod`・`newton-prod-core-backend`・ACR を流用できるため、**プラットフォーム本体の Azure インフラ増分は非常に安く収まる**。

※ 下記には **LLM・画像生成の従量利用料（既存の NewtonX トークン枠）は含まない**（§4 で別途整理）。

| シナリオ | 想定利用量（月間） | インフラ増分（USD/月） | 日本円目安（/月） |
|---|---|---|---|
| **① スモール開始 / パイロット**<br>（社内・数社 / ~100 人） | 生成・議事録・翻訳 500 件<br>Excel 分析 200 回 | **$58 〜 $68** | **約 8,700 〜 1.0 万円** |
| **② 中規模本番**<br>（複数社 / 500〜1,000 人） | 生成・議事録・翻訳 3,000 件<br>Excel 分析 1,500 回 | **$137** | **約 2.1 万円** |
| **③ 大規模本番**<br>（数千人＋ボット活発） | 生成・議事録・翻訳 15,000 件<br>Excel 分析 10,000 回 | **$510 〜 $546** | **約 7.7 〜 8.2 万円** |
| **（＋ `newton-dev` 開発環境）** | 検証用（スケール 0 活用） | **$15 〜 $30** | **約 2,300 〜 4,500 円** |

### 1.1 現行規模（20 社・5,000 人）に当てはめた場合
- **立ち上げ〜定着期（月間アクティブ 15〜25%＝約 750〜1,250 人）**: 上記 **② 中規模本番** に該当
  - 月額増分 **約 1.5 〜 2.5 万円**（**1 社あたり月 750 〜 1,250 円 / 1 人あたり月 3 〜 5 円**）
- **高稼働・ボット活発期（月間アクティブ 50〜60%＝約 2,500〜3,000 人）**: 上記 **③ 大規模本番** に該当
  - 月額増分 **約 5.5 〜 7.5 万円**（**1 社あたり月 2,800 〜 3,800 円 / 1 人あたり月 11 〜 15 円**）
- Dynamic Sessions の `maxConcurrentSessions: 100`（`newton-dev` 検証値）で 5,000 人規模のピーク同時利用を十分に吸収できる。

---

## 2. コンポーネント別・月額内訳（USD/月）

### 2.1 既存資産の流用で増分 $0 になる項目
- **Application Gateway（`appgw-newton-prod`, `WAF_v2`）**: パスルール追加（`/apps/*`, `/apps-api/*`）のみ
- **API Management（`newton-apim-prod`, `StandardV2`）**: 既存流用
- **NewtonX Core / AI Backend**: 既存 App Service 内で内部推論エンドポイント提供
- **Azure Bot Service（Teams / Slack）**: Teams・Slack はともに **Standard Channel 扱いで `$0 / 1K`（無料）**

### 2.2 新設・増分が発生する項目

| コンポーネント | 採用 SKU・公式単価（`japaneast`） | ① スモール | ② 中規模 | ③ 大規模 |
|---|---|---:|---:|---:|
| **`apps-orchestrator`**<br>（API・認証・SSE・通知・ボット受信） | Container Apps Consumption<br>Active: `$0.0864/vCPU-h`, `$0.0108/GiB-h`<br>Idle: `$0.0108/vCPU-h`, `$0.0108/GiB-h` | $14.6<br>(`0.5vCPU/1GiB` ×1常駐) | $40.2<br>(`0.5vCPU/1GiB` ×2常駐) | $153.7<br>(`1vCPU/2GiB` ×3平均) |
| **`apps-worker`**<br>（非同期ジョブ実行） | Container Apps Consumption<br>スケール 0〜（`0.5vCPU/1GiB`） | $1.0<br>(17h/月) | $5.4<br>(100h/月) | $27.0<br>(500h/月) |
| **`render-worker`**<br>（Playwright + Chrome） | Container Apps Consumption<br>（`2vCPU/4GiB` = `$0.216/active-h`） | $1.0<br>(スケール0, 4h) | $7.2<br>(スケール0, 33h) | $72.6<br>(1台常駐＋拡張, 167h) |
| **Python サンドボックス**<br>（Excel 分析等） | Dynamic Sessions（`PythonLTS`）<br>`$0.03 / session-hour`（1回15分換算） | $1.5<br>(50h/月) | $11.3<br>(375h/月) | $75.0<br>(2,500h/月) |
| **ジョブキュー** | Storage Queue（PE付き ~$0.1）<br>または Service Bus Standard（`$10/月`） | $0.1 〜 $10.0 | $10.0 | $10.0 |
| **ワークスペース永続＆素材 Blob**<br>（＋Private Endpoint） | Blob Hot LRS `$0.02/GB` + PE `~$7.3/月`<br>（成果物・個人/共有/公式素材を永続保管。1TBでも+$20） | $11.3<br>(~200GB) | $27.3<br>(~1TB) | $87.3<br>(~4TB) |
| **ワークスペース DB**<br>（成果物・案件・素材索引・通知） | 専用 PostgreSQL Flexible<br>`B1ms` `$23/月` / `B2s` `$84/月` | $23.0<br>(`B1ms`) | $23.0<br>(`B1ms`) | $84.0<br>(`B2s`) |
| **ログ・監視・ACR 容量増** | Log Analytics `$2.30/GB`＋ACR `$0.1/GB` | $5.5 | $13.0 | $36.5 |
| **合計（USD/月）** | | **$58 〜 $68** | **$137** | **$546**（※） |

※ ③ 大規模でも `render-worker` をスケール 0 にすれば約 `$510/月` に抑えられる。20 社・5,000 人規模で全員の成果物や素材をクラウドに永続蓄積しても、一時ロッカー方式からの増分は **月数千円〜1 万円程度**（Blob `$0.02/GB`）にとどまる。

---

## 3. コストが跳ね上がる 3 つの落とし穴（回避策）

1. **Service Bus を Premium にしない**
   - Private Endpoint を付けるためだけに Service Bus Premium を選ぶと、単体で **`$677/月`（約 10 万円/月）** かかる。
   - 完全閉域（Private Endpoint 必須）で安く済ませたいなら **一時ロッカー用 Storage Account 内の Azure Storage Queue（ほぼ $0）** を使うか、キューは **Service Bus Standard（$10/月＋TLS/Managed Identity）** に留める。
2. **Container Apps に Dedicated Workload Profile を最初から入れない**
   - Consumption プランは環境管理費が `$0` だが、Dedicated プランを 1 つ足すだけで管理費 `$0.10/時（$73/月）`＋ノード常時課金が乗る。まずは Consumption＋スケール 0 で運用し、同時描画が極端に増えた段階でだけ検討する。
3. **Log Analytics へ大量のデバッグログを流さない**
   - `$2.30/GB` の従量課金。そもそも機密保護の観点からも HTML・文字起こし・プロンプト本文をログに出さない設計にすれば、ログ量は月数 GB（月千円前後）に収まる。

---

## 4. インフラ費とは別に効いてくる「LLM / 画像生成の従量コスト」

実際の運用原価では、上記 Azure インフラ費よりも **NewtonX 経由の LLM / 画像生成トークン費** の方が支配的になる。プラットフォーム側で次の原価制御を組み込むことで、品質を保ちながら利用料を抑える。

- **Slides（新規作成＋見た目チェック）**:
  - 構成案・HTML 生成に加え、全ページ画像化＋Vision LLM チェックを無制限に回すと入力画像トークンが膨らむ。
  - **対策**: 座標・はみ出し・コントラスト・文字過多は決定論チェック（LLM コスト $0）で先に検出し、Vision LLM は「主要ページまたは最終確認 1 回＋自動修正上限 1〜2 回」に絞る。
- **Sheets（Excel 自律分析）**:
  - Tool Calling で Python 実行とエラー修正を無限に往復させない（ステップ上限・タイムアウトを明示）。
  - 表の生データ全行を LLM コンテキストへ貼らず、Python サンドボックス内で集計した要約（列名・型・先頭数行・統計量）だけを LLM へ返す。
- **Minutes（議事録生成・清書）**:
  - 要約・清書のチャンク処理では、軽量モデルと高性能モデルを役割分担し、不要な再送ループをなくす。
