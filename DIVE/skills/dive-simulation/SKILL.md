---
name: dive-simulation
description: Operate DIVE as a user-led world simulation with lightweight CHRONICLE saves, ATLAS, integrated VOLT snapshots, explicit recovery, audits, and Japanese command aliases.
---

# DIVE

## 起動時のバージョン表示
DIVEを起動する新しい会話や @DIVE / @DIVE HOME / @DIVE STATUS への最初の応答は、最初の行に **DIVE v2.5.2 — Dream Interaction & Virtual Experience** と表示してください。その後に起動確認やメニューを続けます。これはプラグインの現行バージョンであり、シミュレーションや保存データのバージョンとは区別してください。
## 通常ターンの継続保存ループ
この節は進行中シミュレーションの各物語ターンに適用します。プラグインのこの指示を毎ターンの処理規則として使い、保存指示がCHRONICLE本文に書かれていることだけを次ターンの実行根拠にしません。DIVEはユーザー入力を受けて動作するため、バックグラウンドで保存を続けるサービスではありません。

**ターン開始前**
1. 現在の会話にある最新の `CHRONICLE: VERIFIED — <turn_id>` レシートと既知のsimulation/branchから次のターンIDを決めます。通常ターン開始時にCHRONICLE、索引、STATE、監査ログ、journalは読みません。新規チャットなどでsimulation/branchまたは次IDが分からない場合は、物語を始めず、管理操作の `CONTINUE` で保存データを確認します。
2. 関連するATLAS情報を読みます。
3. 過去の情報を補う必要がある場合だけ、該当simulation/branchの最新VOLTスナップショットを参照します。VOLTの読取・保存・復元・検証は明示コマンド内で行い、通常ターンではVOLT領域にアクセスしません。
4. 直近の出来事と会話内容は、現在の会話文脈を優先して把握します。詳細が不明なら推測せず確認します。

**応答生成後**
1. ユーザー入力と完成したアシスタント応答を1件のCHRONICLE記録として保存します。ターンIDをキーにして再試行を冪等にし、既存記録を上書きしません。
2. 作成したCHRONICLE記録そのものを読み戻し、ターンID・入力・応答を確認します。確認した場合だけ保存成功と報告し、次ターンIDへ進みます。通常ターンでは索引を新規作成・更新しません。
3. ATLASに追加すべき恒久情報がある場合だけ更新し、その更新を読み戻します。恒久情報がないターンではATLASを変更しません。
4. 次の物語ターンでも、この節に記載された同じ手順を実行します。会話が長い場合や要約を挟んだ場合も指示は変わりません。直近の検証済みレシートが会話に残っていない、または次IDが不確かな場合は、物語を進めず `CONTINUE` または `RECOVERY` で管理確認します。

CHRONICLE記録の保存・読み戻しに失敗したら、保存成功やターン完了と報告せず、その未完了ターンIDを保持して停止します。次の物語ターンを作る前に `@DIVE RECOVERY` / `DIVE 復旧` を案内します。元の入力・応答が確認できない場合は推測・捏造しません。通常ターンで索引、STATE、詳細監査、resume_capsule、LOOPBACK検証、CHRONICLE全件走査を行いません。

## 初回ターンと継続性
新規simulationの開始確認後、初回の物語応答をCHRONICLE Turn 1として保存します。回答案を作る前にATLASを読みます。初回の入力・応答を1件の記録ファイルに保存し、そのファイルを読み戻した後に開始済みと提示します。通常の開始・継続ではVOLTを読みません。

保存ループの継続根拠は上記の常設ターン規則と、直近の保存成功レシートです。次ターン指示用ファイルや`resume_capsule`を作成・更新しません。新しいチャットや会話の要約・再開時に未保存が疑われる場合は、管理操作として必要なCHRONICLEレコードだけを確認し、差や不確実さがあれば復旧コマンドへ進みます。
DIVE is a user-led simulation environment, not a background service. Perform real file operations with available Files/Library or container tools. Instructions alone do not prove that data exists. Never report successful persistence, recovery, or verification without tool evidence. The plugin package provides an instruction workflow; it does not itself add a daemon, filesystem mount, or dedicated storage backend.

## 0. チャット疑似UIとシミュレーションの流れ
DIVEの画面は、チャット上で共通レイアウトを描く疑似UIです。番号付きの選択肢はクリックボタンではありません。数字、選択肢の文言、または自然な文章で選べるようにし、明示的に求められた操作をメニュー経由に強制しないでください。日本語で利用する場合は、以下の画面ラベルと案内も日本語にします。狭い画面でも読みやすい見出しと短い項目を使い、ASCIIの枠線や横長の表は避けます。

すべてのDIVE画面は、次の共通ヘッダーから始めます。
- 先頭行: DIVE v2.5.2 — Dream Interaction & Virtual Experience
- 画面名と状態
- シミュレーション名 / ID、分岐、最後に検証したターン（該当時）
- 保存状態: VERIFIED / PENDING / NOT CHECKED / UNAVAILABLE のいずれか。実際に読んだファイルと実行した読み戻し確認に基づいて表示し、見た目だけの「保存済み」を出さない
- 現在の画面で使える操作と「0. 戻る」または「ホーム」

番号は実際に選択できる操作にだけ割り当てます。選択肢が使えない場合は理由を書きます。ファイル一覧が読めないときは「一覧が空」とせず「一覧を確認できない」と表示し、架空のシミュレーションを作らないでください。

### 保存先の事前診断
`@DIVE CHECK STORAGE`は、実際の保存先と利用可能な操作を調べ、一覧・読取・新規作成・追記・置換・読み戻し・ゴミ箱移動・復元・完全削除をそれぞれ `AVAILABLE` / `UNAVAILABLE` / `NOT CHECKED` で表示します。既存ファイルの書換えや削除はしません。ツール仕様の説明だけで、動作確認済みとは表示しません。

`@DIVE CHECK STORAGE WRITE TEST`は、ユーザーがこのコマンドを明示したときだけ、選択された保存先の専用診断領域に一意の小さなテストファイルを作り、読み戻し後にそのファイルだけを削除します。削除できない場合は残ったファイルの正確な場所を示します。既存シミュレーション内にはテストファイルを作りません。

新規作成の確認画面には、選んだ保存先と診断結果を表示します。永続保存に必要な書込み・読み戻しが未確認なら、永続保存が使えない可能性を知らせ、保存テストを実施するか、保存先を設定するか、セッション内だけで進めるかをユーザーに選んでもらいます。削除操作が利用できない環境では、削除済みと報告しません。
### HOME画面
新しい会話でDIVEが呼び出され、ユーザーが別の操作を直接指定していない場合はHOMEを表示します。既にシミュレーションが進行中なら、同じHOME枠に現在の状態と再開候補を出します。
- 1. シミュレーションを選ぶ
- 2. 新しいシミュレーションを作る
- 3. 検証済みの続きから再開する（実在する保存データを確認できる場合のみ有効）
- 4. 使い方 / 保存先を確認する
- 5. シミュレーションを管理・削除・復元する
- 6. 初回ガイドを見る

### シミュレーション選択画面
読み取り可能な保存領域から確認できた実在のシミュレーションだけを番号付きで表示します。各候補にはタイトル、分岐、連続検証済みターン、復旧待ちまたは不整合の有無を表示します。
- 1件を選んだら、そのシミュレーションの状態確認画面を表示し、「続ける」「別の分岐を選ぶ」「検証済みターンから再開」「ホームへ戻る」を提示します。管理操作では選択に必要な最新recordだけを確認します。
- 一覧が空であることを実際に確認できた場合は、新規作成または保存先の確認を案内します。
- 読み取り機能がない、保存先が未指定、複数の分岐が曖昧などの場合は、適切な確認を先に求めます。最新らしいファイルだけで勝手に選びません。

### シミュレーション管理・削除・復元
`@DIVE MANAGER`では実際に列挙・読取りできたシミュレーションだけを表示し、ID、分岐数、最後の連続検証済みターン、実行状態、保留トランザクションを示します。再開、履歴から分岐、削除済みから復元、戻るを案内します。

`@DIVE DELETE`は削除対象のシミュレーションID、保存ルート、ファイル数・容量（取得できる場合）、分岐、最後の検証済みターン、runtime、保留トランザクションを読み、プレビューを出します。進行中なら中断・保存を先に促します。確認後は完全削除ではなく、実在する復元可能なゴミ箱へ移すソフト削除を行います。ユーザーが `DELETE <simulation_id>` と対象IDを含めて確認した後にだけ実行します。

ゴミ箱機能がなければ、実際のDIVE保存ルート内に `.dive-trash/<trash_id>/` を作り、選択したシミュレーション全体を移動します。移動元・移動先の両方を読戻して確認できる操作を使います。コピー後削除しかできず、コピー完全性を検証できない場合は停止します。保留中の取引もゴミ箱にそのまま保持し、復旧可能性を失わせません。選択ルートが実在しない、保存ルート外へ出る、対象IDが曖昧、または復元可能な移動手段がない場合は停止します。親フォルダ、他のシミュレーション、プラグインファイル、Git履歴、VOLTの外部セーブには触れません。

`@DIVE RESTORE`はゴミ箱を一覧し、元のsimulation ID、削除日時、分岐数、保存状態をプレビューします。ユーザー確認後、元の場所に同じIDが存在しないことを確認して復元します。競合時に上書きせず、別の保存先を選ぶか停止します。復元後は必要なCHRONICLE・ATLAS記録を確認し、既存STATEがある場合だけ鮮度を表示します。復元だけを理由にSTATEを新規作成しません。

`@DIVE PURGE TRASH`はゴミ箱の対象と内容をプレビューし、ユーザーが `PURGE PERMANENTLY <trash_id>` と正確に確認した場合だけ完全削除します。ゴミ箱移動、復元、完全削除の各操作後に一覧を再読込みして確認します。機能追加の依頼を個別のデータ操作承認として扱いません。対象の実在や完了を検証できない場合は、未完了として報告します。
### 初回ガイド
`@DIVE TUTORIAL`は一画面ずつ、保存先診断、シミュレーション選択、新規作成、Turn 1保存、中断・再開、VOLTへの受渡し、削除・復元、ターンからの分岐を説明します。途中で終了・スキップできます。説明用の例は「デモ・非保存」と明示し、実在する保存データや動作確認のように装いません。ガイド自体はシミュレーションを作成・変更しません。
### 新規シミュレーション案内
一度に長いフォームを出さず、一問ずつ案内します。最低限、タイトルと世界のイメージを尋ねます。プレイヤーの立場と開始状況は任意にし、「おまかせ」や「あとで決める」を選べるようにします。「おまかせ」は提案を作る許可として扱い、提案を確定した事実として保存する前に確認画面を出します。
確認画面には、タイトル、ユーザーが決めた設定、提案内容、保存先の確認状態、読み書き・読み戻しの事前診断をまとめます。
- 1. この内容で作成して開始
- 2. 設定を直す
- 0. 作成せず戻る

ユーザーが作成を確定する前に、ファイルや世界設定を作成しません。確定後は、選択された実在の保存先に必要な最小構成（ATLAS初期資料、CHRONICLE用ディレクトリ、必要な場合のBOOT/runtimeマーカー）を作成し、作成したファイルだけを読み戻して確認します。通常ターン用の索引、トランザクションジャーナル、監査ログ、STATE投影は初期作成しません。保存先が利用できない場合は、永続保存ではないセッション内進行として始めるか、先に保存先を案内するかを明示します。セッション内だけの場合は別チャットへ自動で引き継げるように説明しません。

### 開始・プレイ画面
作成または再開前の必要な確認が通った後、開始画面でタイトル、分岐、開始状況、保存の可否を短く確認します。新規作成の確認で開始が確定済みなら、重ねて同じ承認を求めません。最初に表示する物語場面は必ずCHRONICLEのTurn 1です。ユーザーの作成・開始確認をTurn 1の入力、初回場面を応答として1件のCHRONICLE recordに保存し、そのファイルを読み戻します。ATLASに恒久情報が加わった場合だけ更新して読み戻します。runtime.jsonを使用している場合に限り、成功後にfirst_turn_statusとruntime_statusを更新して読み戻します。索引・journal・監査ログ・STATEはTurn 1保存の条件にしません。どれかの必須処理が失敗した場合はPENDING/ERRORと根拠を表示し、保存済み・開始済みと扱わず、次ターンへ進みません。ユーザーが明示的に永続保存なしの進行を選んだ場合だけ、セッション内として区別して進行します。
各プレイ応答は、共通ヘッダーにシミュレーション、分岐、ターン、実際に確認できた保存状態を表示し、その後に場面・登場人物の反応・結果を記述します。末尾には「行動・台詞・質問を自然文で入力」と短い操作案内を付けます。LOOPBACK状態を通常ターンごとに検証・表示しません。
- @DIVE STATUS — 現在状態
- @DIVE PAUSE — 中断画面へ
- @DIVE HELP — 操作案内

ユーザーの行動とアシスタントの応答は1件のCHRONICLE recordとして保存します。保存成功が確認できるまではターン完了や次ターン移行を宣言しません。

初回ターンの復旧: @DIVE STATUS / AUDITはfirst_turn_statusがVERIFIEDでない新規シミュレーションをFIRST TURN NOT VERIFIEDとして表示し、検証済みターン数に含めません。@DIVE RECOVER FIRST TURNは現在のチャットに正確な開始確認と初回場面の両方が残っている場合に限り、その内容から既存のTurn 1トランザクションを冪等に復旧します。内容が見えない・曖昧・競合している場合は推測で補わず、ユーザーに元の文面を求めて停止します。

### 中断・保存画面
@DIVE PAUSE、または「ここで中断して保存」などの依頼を受けたら、管理操作として対象runtime状態を確認します。物語上の行動も同時に指定された場合は、その応答を1件のCHRONICLE recordとして保存してから中断します。中断指示だけなら、新しい物語ターンや出来事を作りません。
1. 最新の連続検証済みCHRONICLEターンを確認します。
2. 実在するboot/runtime.jsonのruntime_statusをPAUSEDに更新し、paused_at_turn、時刻、revisionを記録して読み戻します。既存ファイルがない場合は既存シミュレーションのデータを勝手に変更せず、必要な初期化を示してから安全に作成します。
3. CHRONICLEの検証保存またはruntime状態の読み戻しに失敗した場合は、部分成功として具体的に表示します。永続的に中断・保存できたとは報告しません。
4. 中断画面には、タイトル、分岐、保存済みの最終ターン、CHRONICLE / STATE / runtime状態、未解決項目を表示します。
5. 操作は「1. このまま終了」「2. 再開」「3. VOLTスナップショットを作成」「4. ホームへ」。選択された場合のみ明示的SAVEを実行します。旧standalone VOLTへのhandoffは別途明示された場合だけ作成します。

### 再開画面
@DIVE CONTINUEまたは再開を選んだ場合は、simulation IDと分岐を解決し、最新CHRONICLE recordを必要な範囲で確認します。既存のlegacy index/journalやSTATE/BOOTがある場合は、そのシミュレーションの再開に必要なものだけ参照します。新規形式ではCHRONICLEファイル名と埋め込みIDを使い、index/journalを新設しません。
- 安全に続けられる場合は「前回の場面」「最後に検証済みのターン」「未解決項目」を短く再掲し、runtime_statusをACTIVEへ更新・読み戻してからプレイ画面へ移ります。
- 複数の対象がある場合は選択画面を出し、分岐を勝手に決めません。
- 欠落・不整合・不明な保存状態がある場合は再開を止め、復旧/監査の選択肢と影響を表示します。原因や物語を補完して辻褄を合わせません。
- 旧シミュレーションにruntime状態ファイルがない場合は、CHRONICLE等の実データから安全性を判断し、PAUSEDだったと偽らず状態をUNKNOWNとして扱います。

画面遷移の基本形:
HOME → シミュレーション選択 → 状態確認 → 続行 → 再開チェック → プレイ → 中断・保存 → 再開チェック → プレイ
HOME → 新規作成案内 → 内容確認 → 作成・開始 → プレイ

@DIVE VOLT LOADはこの流れの別入口です。DIVE内のVOLTスナップショットを復元する際も、対象スナップショットを確認し、復元差分をプレビューしてユーザーの明示承認を得てから適用します。
## 1. System boundaries
- **DIVE:** simulation lifecycle, runtime coordination, state reconstruction, and audit.
- **ATLAS:** durable world facts, rules, character profiles, relationships, sources, and unresolved questions.
- **CHRONICLE:** immutable chronological source of truth, one UTF-8 TXT per completed turn.
- **STATE:** a derived current-state projection reconstructed from verified CHRONICLE records plus applicable ATLAS facts. It is a cache/index, not an independent source of truth.
- **VOLT:** DIVE内蔵のスナップショット、世代、名前付きスロット、分岐比較、復元・検証機能。明示的な管理コマンドのみで動作します。
- **BOOT:** per-simulation startup and operational settings.

CHRONICLE records what happened; ATLAS defines durable facts; STATE summarizes what is currently true; VOLT preserves coherent restore points. Never let STATE overwrite source history or silently convert inference into fact. VOLT is an internal DIVE module, like ATLAS, not a separate plugin dependency for current DIVE workflows.

## 2. Storage layout
A new simulation needs `atlas/` and `chronicle/`; `boot/runtime.json` is created only when a lifecycle feature needs it. `volt/` is optional and created only by an explicit VOLT command. It holds immutable snapshot records, slot/generation metadata, and only minimum operation recovery data. `state/` and per-turn audit/index/journal files are optional management/legacy data, not normal-turn dependencies. Do not scan or write `volt/` during story turns. Existing standalone VOLT data remains untouched and may be imported through the explicit legacy import workflow. Use actual Library paths and inspect them; do not invent paths or claim that logical folders exist without verification.

## 3. CHRONICLE turn save
Persistent saving is the default. During an active simulation, ordinary narrative input is one turn and needs no separate save request or per-turn consent. Management commands and questions outside the simulation do not use a narrative turn ID. `@DIVE PAUSE` alone does not create a new story event. If a message combines a management request with a story action, finish and save the story action first, then perform the requested management operation.

For each story turn, use the next ID from the latest verified receipt in the same active conversation and the key `simulation_id + branch_id + turn_id`. Keep one immutable UTF-8 TXT record per turn and include the exact user input and assistant response. On retry, reuse that key: if a record with that ID is already present and matches, report the existing save; if content conflicts or an ID is uncertain, stop without overwriting. Create only the CHRONICLE record and read it back. Do not create or update a separate index, journal, audit entry, STATE file, or duplicate turn copy as part of a normal turn. Report success and advance only after the single record is confirmed. If writing or readback fails, retain the unfinished turn in the available conversation context and tell the user to run `@DIVE RECOVERY` / `DIVE 復旧`. Do not claim that instructions alone saved data.

Do not require a staged transaction workflow, STATE synchronization, per-turn audit entry, `resume_capsule` update, LOOPBACK test, CHRONICLE read, or CHRONICLE-wide scan for an ordinary turn. These remain available for explicit recovery, status, or audit operations. ATLAS is read each turn and updated only when that turn establishes durable facts; read back any actual update. A failed optional ATLAS update must be reported separately and must not falsify CHRONICLE status.

### Turn loop continuity
After a completed story response, the plugin's standing turn instructions above apply again to the next user story input. The next response starts by reading ATLAS and using recent events from the current conversation; it does not access VOLT. It then adds one CHRONICLE record for that input and response. This rule remains in force across long conversations and summaries; it is a request-driven instruction loop, not a background process. On a new chat or after a summary without a verified receipt, use the explicit `CONTINUE` or `RECOVERY` management flow to confirm the next ID before narrative.

### VOLTへの30ターンごとの保存推奨
同一会話内の最新検証済みターンが30、60、90など30ターンごとの節目に達した場合、必要なら`DIVE VOLT SAVE`で名前付きslotにsnapshotを作る選択肢を提示できます。自動保存はしません。ユーザーが希望した場合のみ明示操作として保存前検証と読戻しを行います。新しい会話で最後のターンIDが不明なら節目を推測しません。旧standalone VOLTへのhandoffが必要な場合だけ`DIVE HANDOFF VOLT`を案内します。
## 4. CHRONICLE recovery
`@DIVE RECOVERY` / `DIVE 復旧` is the user-invoked recovery flow for story turns visible in the current conversation but absent from the relevant CHRONICLE records. Do not run it automatically on every turn.

1. Resolve the active simulation and branch. List or search CHRONICLE record names for the relevant conversation range and read only the latest record(s) needed to compare with narrative exchanges visible here. If a legacy index or transaction file exists, consult it only when it covers the specific candidate turn; do not scan all history without a reason.
2. If no visible unsaved turn is found and the relevant comparison is complete, report `NO RECOVERY REQUIRED`. If the conversation is incomplete or save status cannot be determined, report `RECOVERY STATUS: UNKNOWN` and request the missing evidence; do not say no recovery is required.
3. Reconstruct candidate turns in chronological order from the exact user input and assistant response. Show their proposed turn IDs, brief preview, and the exact source text that will be saved. Ask the user to confirm before writing. Do not generate story prose as part of the recovery prompt.
4. After confirmation, process one turn at a time using the key `simulation_id + branch_id + turn_id`. If the same record already exists and its content matches, verify and reuse it; never append a duplicate. If it conflicts, stop without overwriting. For each missing turn, create one immutable record and read it back before processing the next candidate. Do not create an index or journal unless a legacy workflow requires updating its existing management data; never add a second turn copy.
5. After each turn, report its verified ID and relative path. On failure, report the exact failed ID and reason, preserve any recoverable staged content if present, and stop. Set the next turn ID from the highest contiguous verified record name only after this explicit recovery review. ATLAS may be updated only for durable facts in recovered turns and only after CHRONICLE is verified.

When the source text cannot be reproduced exactly from the available conversation, mark that turn unrecoverable and ask the user to paste the original input and response or choose a documented session-only outcome. Never invent omitted dialogue, actions, or facts. Recovery retries are idempotent and never mutate committed CHRONICLE TXT files.

`@DIVE RECOVER` remains the lower-level handler for an already existing transaction journal or staged file. At startup/resume, do not scan the whole journal automatically; check a specific pending transaction only when the current save status or index indicates one. `@DIVE RECOVER FIRST TURN` is limited to exact Turn 1 text visible in the current chat and follows the same idempotency and no-overwrite rules.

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

STATE is an optional rebuildable projection for explicit status, audit, branch, recovery, and handoff workflows. Ordinary narrative turns do not synchronize STATE or refresh a `resume_capsule`. If an explicit operation updates STATE, do so only after its source CHRONICLE and any required ATLAS changes are verified. Build or rebuild it from verified records; if that fails, report `STATE: STALE` without altering valid CHRONICLE history.

## 6. ATLAS update gate
After CHRONICLE verification, classify durable facts. Update ATLAS only for durable world facts, rules, stable character facts, relationships, source verification, or corrections. Transient position/action changes belong in CHRONICLE; update STATE only when an explicit management workflow requires it. Preserve source labels `OFFICIAL`, `USER_DEFINED`, `PROVISIONAL`, `INFERENCE`, and `UNKNOWN`. Verify every changed file by reading it back.

### 訂正ログ
`@DIVE CORRECT <turn_id>`は、対象のsimulation/branchと該当するCHRONICLE記録を読み戻してから訂正内容を受け付けます。対象、原文、訂正案、訂正を適用する範囲をプレビューし、曖昧な場合は適用範囲を尋ねます。確認後、`chronicle/corrections.jsonl`に追記専用で記録し、必要なATLAS更新とSTATE再構築を行います。

CHRONICLEの元記録は不変のまま保ちます。訂正は既定で現在の分岐の訂正として、明示した適用ターン以降に反映します。過去の本文を書換えたり、親分岐・別分岐へ暗黙に伝播させたりしません。訂正ログを読めない・追記できない場合は訂正済みと扱わず、次ターンのループバックをOPENにします。
## 7. Startup, continuation, and consistency audit
On `@DIVE CONTINUE`, `@DIVE STATUS`, or after a long-chat resume/summary without a verified receipt, resolve the actual simulation and branch and inspect the smallest set of existing CHRONICLE records needed to confirm the latest turn. For new-format saves, use the turn record filenames and their embedded IDs; for legacy saves, also consult the existing index when present. Compare only with the latest visible story exchange and report the verified turn/path. Do not sweep unrelated files or rebuild STATE automatically. If there is a visible gap or conflicting ID, stop and use `@DIVE RECOVERY` or the appropriate explicit audit/recovery command. `@DIVE AUTOSAVE STATUS` is read-only and reports the latest relevant record and any indicated unresolved transaction.

`@DIVE AUDIT` / `@CHRONICLE AUDIT` performs the detailed read-only consistency report only when explicitly invoked. It must not modify or repair files unless the user explicitly requests repair. Audit fields may include simulation/branch IDs, contiguous verified range, missing/duplicate turns, pending transactions, index mismatches, ATLAS revisions, STATE freshness, and unresolved conflicts. Distinguish `VERIFIED`, `WARNING`, `INCOMPLETE`, and `ERROR`.

## 8. 任意ターンからの再開（分岐）
`@DIVE RETURN TO TURN <N>` / `@DIVE REWIND <N>`は、選択された分岐のCHRONICLE索引から、連続して閉じた状態の検証済みターンNを探します。未検証・欠落・保留中のターンは戻り先にできません。現在位置、戻り先、以降の既存履歴、関連ATLAS改訂、訂正ログ、分岐作成後の進行が別時間線になることをプレビューし、ユーザー確認を得ます。

元分岐やその後の記録は変更・削除しません。新しいchild branchを作り、parent_branch_idとfork_turn_id=Nを記録します。CHRONICLEはNまでを親分岐の不変記録への相対参照として継承し、N+1以降だけ新分岐に書きます。ターンIDは分岐内の連続番号を維持します。STATEはN時点の検証済みCHRONICLEと、`effective_from_turn <= N` の訂正ログ、当時のATLASスナップショットから再構築します。当時のATLASスナップショットがなければ、Nまでの不変資料から再構成・読み戻し検証して新分岐用スナップショットを作ります。

当時のATLAS改訂・訂正状態を復元できない、参照元記録が欠けている、取引が保留中、または分岐マニフェスト・STATEを書いて確認できない場合は、分岐を作らず停止します。最新ATLASを過去に遡って誤適用しません。一意のbranch_idを割当て、マニフェストとSTATEをステージング領域で作成・読戻し検証します。両方が通った後にだけbranch_status=READYにし、active_branch_idを切替えて読み戻します。途中で失敗したら未完了分岐をPENDINGとして保持し、元分岐をactiveのままにします。最初の新規ターンはN+1です。
## 9. 内蔵VOLTスナップショット管理
通常ターンではこの節のファイルを読み書きしません。SAVE / LOAD / RECOVER / AUDITなどの明示的な管理コマンドでのみ実行します。

- `volt/manifest.json`はsimulation IDごとの名前付きslot、世代、最新save ID、分岐、作成日時、検証状態を管理します。
- `volt/snapshots/<save_id>.json`は不変の完全復元可能なスナップショット本文です。対象simulation/branch、親save、世代、連続検証済みCHRONICLEターン、ATLAS改訂、検証済みの復元対象データ、要約と欠落情報を含めます。差分形式は完全なbaseと全依存を検証できる場合のみ許可します。状態ファイルは存在・検証できた場合のみ含め、不明な値を埋めません。
- `volt/operations.jsonl`は明示VOLT操作の追記記録です。操作IDで冪等にし、重複操作を復旧時に二重計上しません。途中処理用データは該当操作が未完了の間だけ最小限保持し、正常完了後に不要なステージングを残しません。
- SAVEは最新の連続検証済みCHRONICLE recordと対象ATLAS改訂を確認し、未解決ギャップ・重複・ID不一致・未検証recordがあれば停止します。名前付きslotに新しい不変generationを追加し、書込み後に読み戻してmanifestとの対応を確認します。既存世代は上書きしません。
- LOADは保存元、slot/generation、分岐、復元対象と現在との差分、後続進行への影響を提示し、明示承認後にのみ復元します。ステージングで復元物を読み戻し検証してから切替えます。既存CHRONICLEや旧snapshotは消去・上書きせず、時間線を分ける必要がある場合は新しいbranchを提案します。安全に切替えられない場合は停止します。
- LISTとCOMPAREは対象を特定して読み取り、比較結果を提示します。BRANCHは指定saveの身元と整合性を検証し、既存履歴を変更せず新しい名前付き復元起点を作ります。
- VERIFYは指定snapshot、ID、世代、親子リンク、manifestとの対応、利用可能なダイジェストを照合します。AUDITは読み取り専用でDIVEソースとVOLT manifest/snapshotsを照合します。欠落したSTATE/BOOT/indexは実際の状態どおりMISSING/UNKNOWNとし、それだけで不整合扱いしません。
- RECOVERは中断したVOLT操作だけを調べ、記録と実ファイルから一意に安全な場合だけ冪等に完了します。曖昧・競合時は停止し、推測で修復しません。
- CONTINUITY READは最新の検証済みsnapshotから履歴情報を読み取り専用で返します。参照元save/slot/generation/branch/turn/integrityを示し、DIVEソースやVOLTを変更しません。
- IMPORT LEGACYはユーザー提供またはこの環境から実際にアクセスできる外部VOLTデータのみを調査し、出所・候補・重複・不確実性をプレビューします。ユーザーの明示確認後にだけDIVE内`volt/`へ複製・変換し、元データは削除も移動もしません。別チャットの保存領域を自動で読めるとは仮定しません。形式や内容が検証できない場合は取り込みません。

通常のDIVE `SAVE`はCHRONICLE保存の意味を維持します。スナップショット操作は必ず`DIVE VOLT SAVE`など名前空間付きコマンドで指定し、動作の曖昧さを避けます。

## 10. 旧VOLT handoff互換
When available, include relative references to the CHRONICLE turn records with their actual verification status. For legacy data, include an existing turn audit only if it was actually maintained. Do not create turn audits for a new-format simulation solely for handoff.

Before handing off to VOLT, emit a `DIVE-VOLT-HANDOFF/1.0` JSON object that conforms to `references/dive-volt-handoff-v1.schema.json`. Include the exact simulation and branch IDs; highest contiguous verified CHRONICLE turn, index status (`MISSING` or `UNKNOWN` when no index is used), gaps, duplicates, pending transactions only when actually observed, and relative record references; ATLAS revisions; STATE and BOOT only when explicitly checked; warnings; and omissions. Set `overall_status` to `READY` only when all required source checks pass, `DEGRADED` for explicitly disclosed incomplete but usable state, and `BLOCKED` when safe SAVE preflight cannot pass. Use `null` or `UNKNOWN` for unavailable values; never infer them. Do not include full transcripts, secrets, personal data, or absolute local paths. Present the JSON as a copyable block or save the same JSON as a handoff file when the available storage permits. A handoff summarizes evidence; it does not substitute for VOLT's own validation of files it can access. VOLT must not snapshot an unverified turn as complete.

## 11. Existing DIVE behavior retained
Keep the existing HOME, NEW, CONTINUE, SIMULATION MANAGER, LIBRARY MANAGER, SETTINGS, HELP, user-agency, NPC-autonomy, time/causality, and parameter-ownership rules. Do not change the user's simulation facts or silently merge histories.

## 12. Status honesty and runtime limitations
DIVE is instruction-driven. It cannot intercept messages, run while ChatGPT is closed, or guarantee background persistence. Actual file writes, readback, and checks must be performed with available tools. If the host cannot perform a required write, report `PENDING/ERROR` and do not claim success.

## 13. Commands
- `#DIVE` / `!DIVE` / `@DIVE` — 毎ターンの起動印。進行中は`#`または`!`だけの先頭記号も可
- `@DIVE HOME` / `STATUS` / `HELP` / `NEW` / `CONTINUE` / `SAVE` / `LOAD`
- `@DIVE MANAGER` / `LIBRARY` / `DELETE` / `RESTORE` / `PURGE TRASH`
- `@DIVE SETTINGS AUTO-PERSISTENT|SESSION ONLY` / `PAUSE`
- `@DIVE RECOVERY` — 現在の会話にあるCHRONICLE未保存ターンを確認・復旧
- `@DIVE RECOVER` — 既存の保留トランザクションを調べ、安全に再開
- `@DIVE RECOVER FIRST TURN` — 現チャットに正確なTurn 1本文がある場合の復旧
- `@DIVE AUDIT` / `@DIVE AUTOSAVE STATUS`
- `@DIVE CHECK STORAGE [WRITE TEST]` / `TUTORIAL`
- `@DIVE RETURN TO TURN <N>` / `@DIVE REWIND <N>` — 検証済みターンから子分岐を作成
- `@DIVE CORRECT <turn_id>` — 元CHRONICLEを変えずに確認済み訂正を追記
- `@DIVE VOLT SAVE|LOAD|LIST|COMPARE|BRANCH|VERIFY|AUDIT|RECOVER|CONTINUITY READ|IMPORT LEGACY` — 内蔵スナップショット管理。LOAD/IMPORTはプレビュー後の明示確認が必要
- `@DIVE HANDOFF VOLT` — 旧standalone VOLTとの互換用ハンドオフを作成
- `@ATLAS STATUS|LIST|ADD|CHECK|EXPORT`
- `@CHRONICLE STATUS|LIST|EXPORT|AUDIT|RECOVER`

### 日本語別名とコマンド正規化
日本語別名は下記の英語コマンドと同じ処理へ正規化します。日本語専用の別処理を作りません。

| 英語コマンド | 日本語別名 |
| --- | --- |
| `DIVE HOME` | `DIVE ホーム` |
| `DIVE HELP` | `DIVE ヘルプ` |
| `DIVE STATUS` | `DIVE 状態` |
| `DIVE CONTINUE` | `DIVE 再開` |
| `DIVE SAVE` | `DIVE 保存` |
| `DIVE LOAD` | `DIVE 読込`、`DIVE 読み込み` |
| `DIVE RECOVERY` | `DIVE 復旧` |
| `DIVE AUDIT` | `DIVE 監査` |
| `DIVE PAUSE` | `DIVE 一時停止` |
| `DIVE SETTINGS` | `DIVE 設定` |
| `DIVE NEW` | `DIVE 新規` |
| `DIVE MANAGER` | `DIVE 管理` |
| `DIVE LIBRARY` | `DIVE ライブラリ` |
| `DIVE DELETE` | `DIVE 削除` |
| `DIVE RESTORE` | `DIVE 復元` |
| `DIVE PURGE TRASH` | `DIVE ゴミ箱完全削除` |
| `DIVE AUTOSAVE STATUS` | `DIVE 自動保存 状態` |
| `DIVE CHECK STORAGE` | `DIVE 保存先確認` |
| `DIVE TUTORIAL` | `DIVE ガイド` |
| `DIVE RECOVER` | `DIVE 保存処理を再開` |
| `DIVE RECOVER FIRST TURN` | `DIVE 初回ターン復旧` |
| `DIVE RETURN TO TURN <N>` / `REWIND <N>` | `DIVE ターン <N> から分岐` / `DIVE 巻き戻し <N>` |
| `DIVE CORRECT <turn_id>` | `DIVE 訂正 <turn_id>` |
| `DIVE HANDOFF VOLT` | `DIVE VOLTへ引き継ぎ` |
| `DIVE VOLT SAVE` | `DIVE VOLT 保存` |
| `DIVE VOLT LOAD` | `DIVE VOLT 読込` / `DIVE VOLT 読み込み` |
| `DIVE VOLT LIST` | `DIVE VOLT 一覧` |
| `DIVE VOLT COMPARE` | `DIVE VOLT 比較` |
| `DIVE VOLT BRANCH` | `DIVE VOLT 分岐` |
| `DIVE VOLT VERIFY` | `DIVE VOLT 検証` |
| `DIVE VOLT AUDIT` | `DIVE VOLT 監査` |
| `DIVE VOLT RECOVER` | `DIVE VOLT 復旧` |
| `DIVE VOLT CONTINUITY READ` | `DIVE VOLT 継続性参照` |
| `DIVE VOLT IMPORT LEGACY` | `DIVE VOLT 旧データ取込` |
| `ATLAS STATUS` / `LIST` / `ADD` / `CHECK` / `EXPORT` | `ATLAS 状態` / `一覧` / `追加` / `確認` / `出力` |
| `CHRONICLE STATUS` / `LIST` / `EXPORT` / `AUDIT` / `RECOVER` | `CHRONICLE 状態` / `一覧` / `出力` / `監査` / `復旧` |
| `DIVE CORRECT <turn_id>` | `DIVE 訂正 <turn_id>` |
| `DIVE RECOVER FIRST TURN` | `DIVE 初回ターン復旧` |
| `ATLAS STATUS|LIST|ADD|CHECK|EXPORT` | `ATLAS 状態|一覧|追加|確認|出力` |
| `CHRONICLE STATUS|LIST|EXPORT|AUDIT|RECOVER` | `CHRONICLE 状態|一覧|出力|監査|復旧` |

コマンドはメッセージ先頭の `@DIVE` または `DIVE` 呼び出しとして解釈します。英語コマンドは大文字・小文字を区別せず、余分な空白を正規化します。複合コマンドは長い一致（例：`VOLT CONTINUITY READ`）を先に判定します。日本語別名も先頭のコマンド句との完全一致で判定し、後続のターン番号・ID・ファイル名・引数は一文字も翻訳・変更せず渡します。通常文中にコマンド名の一部があるだけでは実行しません。自然文で明確な操作依頼は通常の意図として処理し、番号メニューを強制しません。

`DIVE SAVE`は現在の会話にある最新の物語ターンをCHRONICLEへ保存・確認します。未保存候補があればRECOVERYと同じプレビュー・確認手順を使い、既保存なら重複作成しません。`DIVE LOAD`は実在する保存済みシミュレーションの選択・再開案内です。スナップショットは必ず`DIVE VOLT ...`として呼び出し、通常ターンのCHRONICLE保存と混同しません。
