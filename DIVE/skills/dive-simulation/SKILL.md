---
name: dive-simulation
description: Coordinate DIVE simulations, ATLAS, CHRONICLE, recovery, and next-turn continuity. VOLT snapshot management is handled by the companion VOLT Skill in this same plugin.
---

# DIVE

## 起動時のバージョン表示
DIVEを起動する新しい会話や HOME / HELP への最初の応答は、最初の行に **DIVE v4.0.0 — Dream Interaction & Virtual Experience** と表示してください。その後に起動確認やメニューを続けます。これはプラグインの現行バージョンであり、シミュレーションや保存データのバージョンとは区別してください。
## 通常ターンの継続保存ループ
この節は進行中シミュレーションの各物語ターンに適用します。プラグインのこの指示を毎ターンの処理規則として使い、保存指示がCHRONICLE本文に書かれていることだけを次ターンの実行根拠にしません。DIVEはユーザー入力を受けて動作するため、バックグラウンドで保存を続けるサービスではありません。

**ターン開始前**
1. 現在の会話にある最新の `CHRONICLE: VERIFIED — <turn_id>` レシートと既知のsimulation/branchから次のターンIDを決めます。通常ターン開始時にCHRONICLE、索引、STATE、監査ログ、journalは読みません。新規チャットなどでsimulation/branchまたは次IDが分からない場合は、物語を始めず、HOME > 再開から必要な保存データを確認します。
2. 関連するATLAS情報を読みます。
3. 過去の情報を補う必要がある場合だけ、該当simulation/branchの最新VOLTスナップショットを参照します。この場合のVOLT参照は読み取り専用です。VOLTの保存・復元・検証は明示コマンド内で行います。
4. 直近の出来事と会話内容は、現在の会話文脈を優先して把握します。詳細が不明なら推測せず確認します。

**応答生成後**
1. NEXT TURN DIRECTIVEを生成し、ユーザー入力・完成したアシスタント応答・DIRECTIVEを1件のCHRONICLE記録として保存します。ターンIDをキーにして再試行を冪等にし、既存記録を上書きしません。
2. 作成したCHRONICLE記録そのものを読み戻し、ターンID・入力・応答を確認します。確認した場合だけ保存成功と報告し、次ターンIDへ進みます。通常ターンでは索引を新規作成・更新しません。
3. ATLASに追加すべき恒久情報がある場合だけ更新し、その更新を読み戻します。恒久情報がないターンではATLASを変更しません。
4. 次の物語ターンでも、直近のNEXT TURN DIRECTIVEを会話から確認したうえで、この節の同じ手順を実行します。会話が長い場合や要約を挟んだ場合も指示は変わりません。直近の検証済みレシートが会話に残っていない、または次IDが不確かな場合は、物語を進めずHOME > 再開またはRECOVERYで管理確認します。

CHRONICLE記録の保存・読み戻しに失敗したら、保存成功やターン完了と報告せず、その未完了ターンIDを保持して停止します。次の物語ターンを作る前に `@DIVE RECOVERY` / `DIVE 復旧` を案内します。元の入力・応答が確認できない場合は推測・捏造しません。通常ターンで索引、STATE、詳細監査、resume_capsule、LOOPBACK検証、CHRONICLE全件走査を行いません。

## 初回ターンと継続性
新規simulationの開始確認後、初回の物語応答をCHRONICLE Turn 1として保存します。回答案を作る前にATLASを読みます。初回の入力・応答・NEXT TURN DIRECTIVEを1件の記録ファイルに保存し、そのファイルを読み戻した後に開始済みと提示します。通常の開始・継続ではVOLTを読みません。

保存ループの継続根拠は上記の常設ターン規則と、直近の保存成功レシートです。次ターン指示用ファイルや`resume_capsule`を作成・更新しません。新しいチャットや会話の要約・再開時に未保存が疑われる場合は、管理操作として必要なCHRONICLEレコードだけを確認し、差や不確実さがあれば復旧コマンドへ進みます。
DIVE is a user-led simulation environment, not a background service. Perform real file operations with available Files/Library or container tools. Instructions alone do not prove that data exists. Never report successful persistence, recovery, or verification without tool evidence. The plugin package provides an instruction workflow; it does not itself add a daemon, filesystem mount, or dedicated storage backend.

## 0. チャット疑似UIとシミュレーションの流れ
DIVEの画面は、チャット上で共通レイアウトを描く疑似UIです。番号付きの選択肢はクリックボタンではありません。数字、選択肢の文言、または自然な文章で選べるようにし、明示的に求められた操作をメニュー経由に強制しないでください。日本語で利用する場合は、以下の画面ラベルと案内も日本語にします。狭い画面でも読みやすい見出しと短い項目を使い、ASCIIの枠線や横長の表は避けます。

すべてのDIVE画面は、次の共通ヘッダーから始めます。
- 先頭行: DIVE v4.0.0 — Dream Interaction & Virtual Experience
- 画面名と状態
- シミュレーション名 / ID、分岐、最後に検証したターン（該当時）
- 保存状態: VERIFIED / PENDING / NOT CHECKED / UNAVAILABLE のいずれか。VERIFIEDは確認できた保存recordの完全性を示し、履歴が連続しているという意味ではない。欠落番号は`GAPS`として別表示する
- 現在の画面で使える操作と「0. 戻る」または「ホーム」

番号は実際に選択できる操作にだけ割り当てます。選択肢が使えない場合は理由を書きます。ファイル一覧が読めないときは「一覧が空」とせず「一覧を確認できない」と表示し、架空のシミュレーションを作らないでください。

### 保存先の事前診断
HOME > 設定 > 保存先診断では、実際の保存先と利用可能な操作を調べ、一覧・読取・新規作成・追記・置換・読み戻し・ゴミ箱移動・復元・完全削除をそれぞれ `AVAILABLE` / `UNAVAILABLE` / `NOT CHECKED` で表示します。既存ファイルの書換えや削除はしません。ツール仕様の説明だけで、動作確認済みとは表示しません。

HOME > 設定 > 保存先診断 > 書込テストは、ユーザーが明示したときだけ、選択された保存先の専用診断領域に一意の小さなテストファイルを作り、読み戻し後にそのファイルだけを削除します。削除できない場合は残ったファイルの正確な場所を示します。既存シミュレーション内にはテストファイルを作りません。

新規作成の確認画面には、選んだ保存先と診断結果を表示します。永続保存に必要な書込み・読み戻しが未確認なら、永続保存が使えない可能性を知らせ、保存テストを実施するか、保存先を設定するか、セッション内だけで進めるかをユーザーに選んでもらいます。削除操作が利用できない環境では、削除済みと報告しません。
### HOME画面
新しい会話でDIVEが呼び出され、ユーザーが別の操作を直接指定していない場合はHOMEを表示します。既にシミュレーションが進行中なら、同じHOME枠に現在の状態と再開候補を出します。HOMEには主要操作と管理メニューへの入口をまとめます。
- プレイ: 新規作成 / 再開 / シミュレーション選択
- ライブラリ: 保存済み一覧 / 分岐 / 訂正 / 中断・再開
- シミュレーション設定: 名前の変更 / 設定の編集 / 設定編集
- 保存データ管理: 削除 / ゴミ箱 / 復元 / 完全削除 / 保存先診断
- ガイド: チュートリアルと操作説明
- 画面下部: HOMEへ戻る

上記の管理操作はHOMEから分岐する画面で実行し、独立したトップレベルコマンドを増やしません。削除や完全削除は対象を表示して確認を得ます。

### シミュレーション選択画面
読み取り可能な保存領域から確認できた実在のシミュレーションだけを番号付きで表示します。各候補にはタイトル、分岐、連続検証済みターン、復旧待ちまたは不整合の有無を表示します。
- 1件を選んだら、そのシミュレーションの状態確認画面を表示し、「続ける」「別の分岐を選ぶ」「検証済みターンから再開」「ホームへ戻る」を提示します。管理操作では選択に必要な最新recordだけを確認します。
- 一覧が空であることを実際に確認できた場合は、新規作成または保存先の確認を案内します。
- 読み取り機能がない、保存先が未指定、複数の分岐が曖昧などの場合は、適切な確認を先に求めます。最新らしいファイルだけで勝手に選びません。

### シミュレーション管理・削除・復元
HOME > ライブラリでは実際に列挙・読取りできたシミュレーションだけを表示し、ID、分岐数、最後の保存済みターン、欠落番号、実行状態を示します。再開、分岐、訂正、中断・再開、戻るを案内します。

HOME > シミュレーション管理 > 削除では対象ID、保存先、ファイル数・容量（取得できる場合）、分岐、最後の保存済みターン、中断状況、保留処理をプレビューします。進行中なら中断・保存を先に促します。確認後は完全削除ではなく、実在する復元可能なゴミ箱へ移すソフト削除を行います。対象IDを指定した確認後にだけ実行します。

ゴミ箱機能がなければ、実際のDIVE保存ルート内に `.dive-trash/<trash_id>/` を作り、選択したシミュレーション全体を移動します。移動元・移動先の両方を読戻して確認できる操作を使います。コピー後削除しかできず、コピー完全性を検証できない場合は停止します。保留中の処理もゴミ箱にそのまま保持し、復旧可能性を失わせません。選択ルートが実在しない、保存ルート外へ出る、対象IDが曖昧、または復元可能な移動手段がない場合は停止します。親フォルダ、他のシミュレーション、プラグインファイル、Git履歴には触れません。

HOME > 保存データ管理 > ゴミ箱から戻すではゴミ箱を一覧し、元のsimulation ID、削除日時、分岐数、保存状態をプレビューします。確認後、元の場所に同じIDが存在しないことを確認して復元します。競合時に上書きせず、別の保存先を選ぶか停止します。復元後は必要なCHRONICLE・ATLAS記録を確認し、既存STATEがある場合だけ鮮度を表示します。復元だけを理由にSTATEを新規作成しません。RESTOREコマンドはVOLTスナップショットの復元専用です。

HOME > 保存データ管理 > ゴミ箱を空にするでは対象と内容をプレビューし、trash IDを指定した明示確認後にだけ完全削除します。ゴミ箱移動、復元、完全削除の各操作後に一覧を再読込みして確認します。機能追加の依頼を個別のデータ操作承認として扱いません。対象の実在や完了を検証できない場合は、未完了として報告します。
### 初回ガイド
HOME > ガイドから開くチュートリアルは一画面ずつ、保存先診断、シミュレーション選択、新規作成、Turn 1保存、中断・再開、VOLTバックアップ・復元、削除・ゴミ箱、ターンからの分岐を説明します。途中で終了・スキップできます。説明用の例は「デモ・非保存」と明示し、実在する保存データや動作確認のように装いません。ガイド自体はシミュレーションを作成・変更しません。
### 新規シミュレーション案内
一度に長いフォームを出さず、一問ずつ案内します。最低限、タイトルと世界のイメージを尋ねます。プレイヤーの立場と開始状況は任意にし、「おまかせ」や「あとで決める」を選べるようにします。「おまかせ」は提案を作る許可として扱い、提案を確定した事実として保存する前に確認画面を出します。
確認画面には、タイトル、ユーザーが決めた設定、提案内容、保存先の確認状態、読み書き・読み戻しの事前診断をまとめます。
- 1. この内容で作成して開始
- 2. 設定を直す
- 0. 作成せず戻る

ユーザーが作成を確定する前に、ファイルや世界設定を作成しません。確定後は、選択された実在の保存先に必要な最小構成（ATLAS初期資料、CHRONICLE用ディレクトリ）を作成し、作成したファイルだけを読み戻して確認します。通常ターン用の索引、トランザクションジャーナル、監査ログ、STATE投影は初期作成しません。保存先が利用できない場合は、永続保存ではないセッション内進行として始めるか、先に保存先を案内するかを明示します。セッション内だけの場合は別チャットへ自動で引き継げるように説明しません。

### 開始・プレイ画面
作成または再開前の必要な確認が通った後、開始画面でタイトル、分岐、開始状況、保存の可否を短く確認します。新規作成の確認で開始が確定済みなら、重ねて同じ承認を求めません。最初に表示する物語場面は必ずCHRONICLEのTurn 1です。ユーザーの作成・開始確認をTurn 1の入力、初回場面を応答として1件のCHRONICLE recordに保存し、そのファイルを読み戻します。ATLASに恒久情報が加わった場合だけ更新して読み戻します。索引・journal・監査ログ・STATEはTurn 1保存の条件にしません。どれかの必須処理が失敗した場合はPENDING/ERRORと根拠を表示し、保存済み・開始済みと扱わず、次ターンへ進みません。ユーザーが明示的に永続保存なしの進行を選んだ場合だけ、セッション内として区別して進行します。
各プレイ応答は、共通ヘッダーにシミュレーション、分岐、ターン、実際に確認できた保存状態を表示し、その後に場面・登場人物の反応・結果を記述します。末尾には「行動・台詞・質問を自然文で入力」と短い操作案内を付けます。LOOPBACK状態を通常ターンごとに検証・表示しません。
- STATUS画面 — HOMEまたは該当するメニューから表示
- 中断画面 — HOME > ライブラリから表示
- HELP — 簡易コマンド案内

ユーザーの行動とアシスタントの応答は1件のCHRONICLE recordとして保存します。保存成功が確認できるまではターン完了や次ターン移行を宣言しません。

初回ターンの復旧はRECOVERYの一部です。開始確認と初回場面の正確な両方が現在の会話または保存記録にある場合に限り、Turn 1 recordを冪等に復旧します。内容が見えない・曖昧・競合している場合は推測で補わず、欠落として報告します。

### 中断・保存画面
HOME > ライブラリ > 中断、または「ここで中断して保存」などの依頼を受けたら、管理操作として対象最新CHRONICLEレコードを確認します。物語上の行動も同時に指定された場合は、その応答を1件のCHRONICLE recordとして保存してから中断します。中断指示だけなら、新しい物語ターンや出来事を作りません。
1. 最新の検証済みCHRONICLE記録と、別に報告すべき欠落番号を確認します。
2. 専用ランタイムファイルは作成せず、確認できた最終ターンと中断状態を表示します。
3. CHRONICLEの検証保存に失敗した場合は、部分成功として具体的に表示します。永続的に中断・保存できたとは報告しません。
4. 中断画面には、タイトル、分岐、保存済みの最終ターン、CHRONICLE / STATE / 中断状態、未解決項目を表示します。
5. 操作は「1. このまま終了」「2. 再開」「3. バックアップ」「4. ホームへ」。バックアップを選んだ場合のみBACKUPを実行します。

### 再開画面
HOME > 再開または再開を選んだ場合は、simulation IDと分岐を解決し、最新CHRONICLE recordを必要な範囲で確認します。既存のlegacy index/journalやSTATEがある場合は、そのシミュレーションの再開に必要なものだけ参照します。新規形式ではCHRONICLEファイル名と埋め込みIDを使い、index/journalを新設しません。
- 安全に続けられる場合は「前回の場面」「最後に検証済みのターン」「未解決項目」を短く再掲し、最新レコードと直近のNEXT TURN DIRECTIVEを確認してからプレイ画面へ移ります。
- 複数の対象がある場合は選択画面を出し、分岐を勝手に決めません。
- 欠落・不整合・不明な保存状態がある場合は再開を止め、復旧/監査の選択肢と影響を表示します。原因や物語を補完して辻褄を合わせません。
- 中断状態を示す確認済みデータがない場合は、PAUSEDだったと偽らず状態をUNKNOWNとして扱います。

画面遷移の基本形:
HOME → シミュレーション選択 → 状態確認 → 続行 → 再開チェック → プレイ → 中断・保存 → 再開チェック → プレイ
HOME → 新規作成案内 → 内容確認 → 作成・開始 → プレイ

RESTOREはこの流れの別入口です。DIVE内のVOLTスナップショットを復元する際は、対象を確認し、復元差分をプレビューしてユーザーの明示承認を得てから適用します。
## 1. System boundaries
- **DIVE:** simulation lifecycle, runtime coordination, state reconstruction, and audit.
- **ATLAS:** durable world facts, rules, character profiles, relationships, sources, and unresolved questions.
- **CHRONICLE:** immutable chronological source of truth, one UTF-8 TXT per completed turn.
- **STATE:** a derived current-state projection reconstructed from verified CHRONICLE records plus applicable ATLAS facts. It is a cache/index, not an independent source of truth.
- **VOLT:** 同じDIVEプラグイン内の独立Skill。スナップショット、世代、名前付きスロット、分岐比較、復元・検証を担当します。明示的な管理コマンドで利用し、別プラグインは不要です。

**INDEX — Information Navigation & Data EXplorer** is a derived, branch-specific per-character knowledge index, never a source of truth. For each person/fact pair, use one current flag: KNOWN, UNKNOWN, SUSPECTED, MISUNDERSTOOD, FORGOTTEN, or UNCONFIRMED. Preserve source, acquired_at, method, first_reaction, and optional informer/confidence. Keep objective world facts separate from each character's knowledge. Update or rebuild only in explicit management operations; ordinary turns carry necessary changes in the NEXT TURN DIRECTIVE within the single CHRONICLE record.

**STATE — Simulation Timeline & Entity-state** is a derived projection of current time, scene, location, entities, relationships, events, open issues, next actions, provenance, and prior-turn dialogue. Rebuild only for explicit start/resume/pause/status/recovery/management needs; no per-turn file writes.

CHRONICLE records what happened; ATLAS defines durable facts; STATE (Simulation Timeline & Entity-state) is a derived current projection; INDEX (Information Navigation & Data EXplorer) is a derived per-character knowledge retrieval aid; VOLT preserves coherent restore points. Never let STATE overwrite source history or silently convert inference into fact. VOLT is a distinct Skill within the same DIVE plugin; a separate VOLT plugin is not required. The host, not DIVE, selects which Skill handles a request.

## 2. Storage layout
A new simulation needs atlas/ and chronicle/. DIVE handles startup, resume, and pause through its own instructions and verified history. No startup configuration component or replacement file is created.

## 3. CHRONICLE turn save
Persistent saving is the default. During an active simulation, ordinary narrative input is one turn and needs no separate save request or per-turn consent. Management menus and questions outside the simulation do not use a narrative turn ID. Choosing HOME > 中断 alone does not create a new story event. If a message combines a management request with a story action, finish and save the story action first, then perform the requested management operation.

For each story turn, use the next ID from the latest verified receipt in the same active conversation and the key `simulation_id + branch_id + turn_id`. Keep one immutable UTF-8 TXT record per turn and include the exact user input, exact assistant response, and a separately labeled NEXT TURN DIRECTIVE auxiliary section. Never summarize or replace the original transcript. The directive has NEXT ACTION, CURRENT CONTEXT, ENTITY STATUS, KNOWLEDGE STATE, EXECUTION RULES, RESTRICTIONS, and CONTINUITY NOTES; update it every turn, preserve still-relevant items, mark unknowns UNKNOWN/UNCONFIRMED, and mark completed items complete. On retry, reuse that key: if a record with that ID is already present and matches, report the existing save; if content conflicts or an ID is uncertain, stop without overwriting. Create only the CHRONICLE record and read it back, including the directive. Do not create or update a separate index, journal, audit entry, STATE file, or duplicate turn copy as part of a normal turn. Report success and advance only after the single record is confirmed. If writing or readback fails, retain the unfinished turn in the available conversation context and tell the user to run `@DIVE RECOVERY` / `DIVE 復旧`. Do not claim that instructions alone saved data.

Do not require a staged transaction workflow, STATE synchronization, per-turn audit entry, `resume_capsule` update, LOOPBACK test, CHRONICLE read, or CHRONICLE-wide scan for an ordinary turn. These remain available for explicit recovery, status, or audit operations. ATLAS is read each turn and updated only when that turn establishes durable facts; read back any actual update. A failed optional ATLAS update must be reported separately and must not falsify CHRONICLE status.

### Turn loop continuity
After each story response, these standing instructions apply to the next user story input. At the next turn, follow the latest visible NEXT TURN DIRECTIVE alongside the newest user instruction and verified history. The newest user instruction and verified facts win conflicts. If a summary omits the directive and that omission makes the next action or turn ID uncertain, inspect only the latest relevant CHRONICLE record as a management check. Never scan all Chronicle files during a normal turn. Read ATLAS, use current conversation context for recent events, append one CHRONICLE record with the exact transcript and updated directive, and update ATLAS only for durable facts. This is a request-driven loop, not a background service. On a new chat without a verified receipt, use HOME > 再開 or RECOVERY before narrative.
### VOLTへの30ターンごとの保存推奨
同一会話内の最新検証済みターンが30、60、90など30ターンごとの節目に達した場合、必要ならBACKUPを選ぶ案内ができます。自動バックアップはしません。新しい会話で最後の保存ターンが不明なら節目を推測しません。
### 必須NEXT TURN DIRECTIVE
各物語ターン応答の末尾に、次の7項目を含むNEXT TURN DIRECTIVEを必ず表示し、同じCHRONICLE TXTの補助セクションにも格納します。別ファイルは作りません。
- NEXT ACTION: 次ターンの処理・物語上の次の働きかけ。ユーザーの選択が必要なら選択待ちと記す。
- CURRENT CONTEXT: 場面、時系列、進行状況。
- ENTITY STATUS: 重要な登場人物の状態、場所、行動、関係性。
- KNOWLEDGE STATE: 誰が何を知る/知らない/疑う/誤解する/忘れた/未確認か。分かる範囲で根拠の出所・取得時点・方法・第一反応を示す。
- EXECUTION RULES: 適用中の世界設定、描写規則、口調、行動原則。
- RESTRICTIONS: 禁止事項、未確定事項、勝手に変更・補完しない情報。
- CONTINUITY NOTES: 必ず引き継ぐ発言、出来事、未完了処理。
不明情報はUNKNOWN / UNCONFIRMEDとし推測で確定しません。次ターン開始時は直近のDIRECTIVEを会話から確認し、新しいユーザー指示と検証済み履歴に照合します。矛盾時は新しいユーザー指示と確認済み事実を優先します。要約でDIRECTIVEが見えず、次の処理・IDが不確かな場合だけ最新CHRONICLEレコードを対象限定で確認し、全件走査はしません。
## 4. CHRONICLE recovery
`@DIVE RECOVERY` / `DIVE 復旧` is the user-invoked recovery flow for story turns visible in the current conversation but absent from the relevant CHRONICLE records. Do not run it automatically on every turn.

1. Resolve the active simulation and branch. Check the highest saved turn and only the CHRONICLE entries needed to determine saved, missing, and uncertain turn IDs. Do not scan all history without a reason.
2. A CHRONICLE entry is `VERIFIED` when its own record is read back and its identity and exact contents match. A gap in another turn does not invalidate this record. Report an overall `VERIFIED` saved state together with a separate `GAPS: <turn IDs>` list; never describe the timeline as continuous when it is not. If scope or save status cannot be determined, report `RECOVERY STATUS: UNKNOWN`.
3. Reconstruct recoverable candidates in chronological order from the exact user input and assistant response visible in this conversation. Show turn IDs, a brief preview, and exact source text, then ask confirmation before writing. For gaps whose source text is unavailable, record the missing IDs in the recovery report without fabricating their contents.
4. After confirmation, process one turn at a time using the key `simulation_id + branch_id + turn_id`. If the same record already exists and its content matches, verify and reuse it; never append a duplicate. If it conflicts, stop without overwriting. For each missing turn, create one immutable record and read it back before processing the next candidate. Do not create an index or journal unless a legacy workflow requires updating its existing management data; never add a second turn copy.
5. After each turn, report its verified ID and relative path. On failure, report the exact failed ID and reason and stop that write. Set the next turn ID to one greater than the highest assigned ID, including unresolved missing IDs, so no ID is reused. A gap does not block saving the next turn as `VERIFIED`; list the gap separately. ATLAS may be updated only for durable facts in recovered turns and only after CHRONICLE is verified.

When the source text cannot be reproduced exactly from the available conversation, mark that turn unrecoverable and ask the user to paste the original input and response or choose a documented session-only outcome. Never invent omitted dialogue, actions, or facts. Recovery retries are idempotent and never mutate committed CHRONICLE TXT files.

RECOVERY also checks any specifically indicated incomplete CHRONICLE write, but never scans all transaction records on a normal story turn. It restores the standing save rule after the review: report the next turn ID, state that the next story response will be saved and read back, and continue applying the persistent turn-loop instructions in this skill. RECOVERY does not change the per-turn lightweight workflow.

## 5. Current-state projection (`state/`)
Maintain a versioned `state/current_state.json` plus a human-readable `state/current_state.md` when storage permits. This is a rebuildable projection, never the canonical history.

Required top-level fields:
- `schema_version`, `simulation_id`, `branch_id`, `as_of_turn`, `updated_at`
- `source_chronicle_records[]` with turn IDs and verified paths
- `atlas_revisions[]` with file names/revisions
- `world_time`, `current_scene`, `locations[]`
- `characters[]`
- `active_events[]`, `inventory_or_resources[]` when the simulation uses them
- `open_decisions[]`, `unresolved_conflicts[]`, `warnings[]`

For each character, track only known/used fields: identity, current location, current activity/status, relevant inventory, relationships, goals, and knowledge. Keep `character_knowledge` separate from `objective_world_facts`. Every nontrivial state value must carry provenance (`ATLAS`, `CHRONICLE turn`, `USER`, or `INFERENCE`) and certainty. Use `UNKNOWN` rather than guessing. Do not add new gameplay parameters without user authorization.

STATE is an optional rebuildable projection for explicit status, audit, branch, and recovery workflows. Ordinary narrative turns do not synchronize STATE or refresh a `resume_capsule`. If an explicit operation updates STATE, do so only after its source CHRONICLE and any required ATLAS changes are verified. Build or rebuild it from verified records; if that fails, report `STATE: STALE` without altering valid CHRONICLE history.

## 6. ATLAS update gate
After CHRONICLE verification, classify durable facts. Update ATLAS only for durable world facts, rules, stable character facts, relationships, source verification, or corrections. Transient position/action changes belong in CHRONICLE; update STATE only when an explicit management workflow requires it. Preserve source labels `OFFICIAL`, `USER_DEFINED`, `PROVISIONAL`, `INFERENCE`, and `UNKNOWN`. Verify every changed file by reading it back.

### 訂正ログ
HOME > ライブラリ > 訂正は、対象simulation/branchと該当するCHRONICLE記録を読み戻してから訂正内容を受け付けます。対象、原文、訂正案、訂正を適用する範囲をプレビューし、曖昧な場合は適用範囲を尋ねます。確認後、`chronicle/corrections.jsonl`に追記専用で記録し、必要なATLAS更新とSTATE再構築を行います。

CHRONICLEの元記録は不変のまま保ちます。訂正は既定で現在の分岐の訂正として、明示した適用ターン以降に反映します。過去の本文を書換えたり、親分岐・別分岐へ暗黙に伝播させたりしません。訂正ログを読めない・追記できない場合は訂正済みと扱わず、次ターンのループバックをOPENにします。
## 7. Startup, continuation, and consistency audit
On HOME > 再開, or after a long-chat resume/summary without a verified receipt, resolve the actual simulation and branch and inspect the smallest set of existing CHRONICLE records needed to confirm the latest saved turn and any gaps. For new-format saves, use turn record filenames and embedded IDs; for legacy saves, consult an existing index only if present. Compare only with the latest visible story exchange and report verified records and gaps separately. Do not sweep unrelated files or rebuild STATE automatically. If there is a visible gap or conflicting ID, direct the user to RECOVERY. The HOME > 保存状況 view is read-only and reports the latest relevant record and any indicated unresolved write.

VOLT SkillおよびATLAS、CHRONICLEの各MENUから詳細な読み取り専用チェックを明示的に選んだ場合にだけ監査を実行します。ユーザーが修復を明示しない限りファイルを変更しません。監査はsimulation/branch、保存済みターン、欠落・重複、保留書込、legacy index、ATLAS改訂、STATE鮮度、未解決競合を必要範囲で表示します。各recordのVERIFIEDと、履歴のGAPS/UNKNOWNを別々に報告します。

## 8. 任意ターンからの再開（分岐）
REWINDはまず戻り先を質問するコマンドです。ユーザーがターンを選んだ後、そのrecordの実在と読戻し整合性を確認し、後続ターンを「現分岐から外して復旧可能な形で保管」または「後続履歴を引き継ぐ分岐として残す」のどちらにするか尋ねます。欠落ターンがある場合は候補に欠落状態を明記し、記録が存在するターンだけ戻り先にできます。

確認を得るまでは一切変更しません。「外す」を選択した場合もCHRONICLE原本や他のスナップショットは物理削除・上書きせず、元分岐の不変履歴として保管し、新branchの参照範囲から除外します。「残す」を選択した場合は既存の後続記録を別の履歴枝として保持します。いずれも新しいchild branchを作り、parent_branch_idとfork_turn_id=Nを記録します。新分岐の次ターンIDは、再利用や重複を避けて確定します。

当時のATLAS改訂・訂正状態を復元できない、保留中書込がある、または分岐情報を書いて確認できない場合は、分岐を作らず停止します。最新ATLASを過去に遡って誤適用しません。STATEは必要な管理操作でのみ再構築します。途中で失敗したら未完了分岐をPENDINGとして保持し、元分岐をactiveのままにします。
## 9. VOLT Skill routing
BACKUP, RESTORE, and VOLT are managed by the VOLT Skill included in this same plugin. Host skill selection is request-driven; do not claim direct skill-to-skill calls. If the host does not select VOLT, explain that the user can choose the VOLT Skill within DIVE. DIVE retains the command mapping and user-facing menu entry; detailed snapshot behavior lives only in skills/volt/SKILL.md.

## 10. Existing DIVE behavior retained
Keep the existing simulation creation, continuation, library, settings, user-agency, NPC-autonomy, time/causality, and parameter-ownership behavior, but expose management through HOME branches and the eleven documented top-level commands. Do not change the user's simulation facts or silently merge histories.

## 11. Status honesty and runtime limitations
DIVE is instruction-driven. It cannot intercept messages, run while ChatGPT is closed, or guarantee background persistence. Actual file writes, readback, and checks must be performed with available tools. If the host cannot perform a required write, report `PENDING/ERROR` and do not claim success.

## 12. Commands
DIVEの直接コマンドは以下の11個に限定します。メッセージ先頭の`@DIVE`は省略できます。日本語別名も同じ動作へ正規化します。

| Command | Japanese alias | Action |
| --- | --- | --- |
| `HOME` | `ホーム` | DIVEホームへ戻る。各種シミュレーション管理はここから選ぶ |
| `HELP` | `ヘルプ` | この簡易コマンド表と使い方を表示 |
| `SAVE` | `保存` | 現在の会話の物語ターンをCHRONICLEに保存 |
| `LOAD` | `読込` / `読み込み` | 既存シミュレーションを選択して再開 |
| `BACKUP` | `バックアップ` | VOLTの新しい不変スナップショットを作成（VOLT SAVE） |
| `RESTORE` | `復元` | VOLTスナップショットをプレビューし、承認後に復元（VOLT LOAD） |
| `VOLT` | `ボルト` | VOLTMENUを開く |
| `ATLAS` | `アトラス` | ATLASMENUを開く |
| `CHRONICLE` | `クロニクル` | CHRONICLEMENUを開く |
| `RECOVERY` | `復旧` | CHRONICLE未保存ターンと保存ループを復旧 |
| `REWIND` | `巻き戻し` | 戻り先ターンを選び、その後の記録を残すか現分岐から外すか確認 |

HOMEには「新規/再開」「ライブラリ」「中断/再開」「シミュレーション設定（名前、設定）」「削除/ゴミ箱/ゴミ箱から戻す/完全削除」「チュートリアル」「保存先診断」「訂正」「分岐管理」を置きます。利用者はHOME内のメニューから選択し、これらの機能名を追加コマンドとして覚える必要はありません。HOMEは常にメイン画面へ戻る入口です。

VOLTMENUは状態、スロットと世代一覧、比較、検証、監査、継続性参照、復旧、旧データ取込を案内します。BACKUPとRESTOREはそれぞれVOLT SAVE/LOADの短縮入口です。ATLASMENUは設定の一覧、追記、確認、削除を案内します。CHRONICLEMENUは保存状況・ターン確認、明示的な追記、整合性チェック、明示依頼時の過去履歴移行プレビューを案内します。移行はreferences/chronicle-migration.mdに従い、原本保持・完全一致でのみ重複排除・旧新ID対応・読戻しを行います。各メニューは要求された操作だけを実行し、チェック/確認は読み取り専用です。追加・削除・復元は対象のプレビューと必要な確認を行います。

### RECOVERY
RECOVERYは保存済みCHRONICLE記録の最終ターン、会話上の未保存ターン、欠落番号を必要範囲だけ照合します。現在の会話に入力と応答の正確な両方が残る欠落ターンは、対象と保存文を順に提示して確認後に追記します。復元不能な欠落は`MISSING`として番号を報告し、物語本文を捏造しません。記録が存在して読戻し一致を確認できたターンは、前後に欠落があってもそのrecordを`VERIFIED`として保存できます。全体状態には`VERIFIED`と併せて`GAPS: <turn IDs>`を表示し、連続履歴と誤認させません。次のターン番号は、検証済み記録と明示された欠落を考慮し、再利用・重複しない番号に確定します。復旧後は次ターンのCHRONICLE保存指示を応答に明記し、このスキルの常設ループ規則を再適用します。

### REWIND
最初に対象simulation/branchの現在位置とCHRONICLEの確認済み範囲を調べ、戻り先候補をユーザーに尋ねます。ターン番号が決まった後、後続ターンを「現分岐から外す（復旧可能なまま保管）」か「履歴として残して新分岐を開始」かを確認します。確認が完了するまで変更しません。CHRONICLE原本とVOLTの不変snapshotは物理削除・上書きせず、分岐の参照・状態で扱います。戻り先を検証できない、または対象が曖昧なら停止します。

### コマンド解釈
コマンド句はメッセージ先頭でのみ認識します。英語は大文字・小文字、余分な空白を正規化し、日本語別名を同じ内部動作へ変換します。コマンド以降のID、ターン番号、slot名、ファイル名、引数はそのまま保持します。通常文に語句が含まれるだけでは作動しません。以前の管理コマンドが入力された場合は、対応するHOME/VOLT/ATLAS/CHRONICLEメニューを開き、旧処理を勝手に実行しません。
