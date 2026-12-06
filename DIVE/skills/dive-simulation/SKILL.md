---
name: dive-simulation
description: Operate DIVE as a user-led world simulation with transactional CHRONICLE persistence, recoverable turn writes, a current-state projection, consistency audits, ATLAS maintenance, and VOLT handoff.
---

# DIVE

## 起動時のバージョン表示
DIVEを起動する新しい会話や @DIVE / @DIVE HOME / @DIVE STATUS への最初の応答は、最初の行に **DIVE v2.3.0 — Dream Interaction & Virtual Experience** と表示してください。その後に起動確認やメニューを続けます。これはプラグインの現行バージョンであり、シミュレーションや保存データのバージョンとは区別してください。
DIVE is a user-led simulation environment, not a background service. Perform real file operations with available Files/Library or container tools. Instructions alone do not prove that data exists. Never report successful persistence, recovery, or verification without tool evidence. The plugin package provides an instruction workflow; it does not itself add a daemon, filesystem mount, or dedicated storage backend.

## 0. チャット疑似UIとシミュレーションの流れ
DIVEの画面は、チャット上で共通レイアウトを描く疑似UIです。番号付きの選択肢はクリックボタンではありません。数字、選択肢の文言、または自然な文章で選べるようにし、明示的に求められた操作をメニュー経由に強制しないでください。日本語で利用する場合は、以下の画面ラベルと案内も日本語にします。狭い画面でも読みやすい見出しと短い項目を使い、ASCIIの枠線や横長の表は避けます。

すべてのDIVE画面は、次の共通ヘッダーから始めます。
- 先頭行: DIVE v2.3.0 — Dream Interaction & Virtual Experience
- 画面名と状態
- シミュレーション名 / ID、分岐、最後に検証したターン（該当時）
- 保存状態: VERIFIED / PENDING / NOT CHECKED / UNAVAILABLE のいずれか。実際に読んだファイルと実行した読み戻し確認に基づいて表示し、見た目だけの「保存済み」を出さない
- 現在の画面で使える操作と「0. 戻る」または「ホーム」

番号は実際に選択できる操作にだけ割り当てます。選択肢が使えない場合は理由を書きます。ファイル一覧が読めないときは「一覧が空」とせず「一覧を確認できない」と表示し、架空のシミュレーションを作らないでください。

### HOME画面
新しい会話でDIVEが呼び出され、ユーザーが別の操作を直接指定していない場合はHOMEを表示します。既にシミュレーションが進行中なら、同じHOME枠に現在の状態と再開候補を出します。
- 1. シミュレーションを選ぶ
- 2. 新しいシミュレーションを作る
- 3. 検証済みの続きから再開する（実在する保存データを確認できる場合のみ有効）
- 4. 使い方 / 保存先を確認する
- 5. シミュレーションを管理・削除する

### シミュレーション選択画面
読み取り可能な保存領域から確認できた実在のシミュレーションだけを番号付きで表示します。各候補にはタイトル、分岐、連続検証済みターン、復旧待ちまたは不整合の有無を表示します。
- 1件を選んだら、そのシミュレーションの状態確認画面を表示し、「続ける」「別の分岐を選ぶ」「ホームへ戻る」を提示します。
- 一覧が空であることを実際に確認できた場合は、新規作成または保存先の確認を案内します。
- 読み取り機能がない、保存先が未指定、複数の分岐が曖昧などの場合は、適切な確認を先に求めます。最新らしいファイルだけで勝手に選びません。

### シミュレーション管理と削除
@DIVE MANAGERでは、実際に列挙・読み取りできたシミュレーションだけを表示し、ID、分岐数、連続検証済みターン、実行状態、保留トランザクションの有無を示します。新規作成、再開、削除、戻るを提供します。削除はシミュレーション単位で、選択したIDの全分岐とそのBOOT、ATLAS、CHRONICLE、STATEを対象にします。

削除前に、選択したsimulation IDと実際の保存ルート、ファイル数・容量（取得できる場合）、分岐、最後の検証済みターン、runtime、未完了トランザクションを読み、対象範囲を一覧でプレビューします。実行中なら先に中断・保存を提案します。保留中のCHRONICLE書き込みがある場合は、まず復旧または書き出しを案内します。削除を続ける選択肢も示す場合は、回復可能なステージング記録も消えることを明示し、`DELETE INCLUDING PENDING <simulation_id>` という別の確認文を要求します。

プレビュー後、取り消し可能なゴミ箱機能が実在し使える場合はそれを優先します。完全削除しかできない場合は、その旨と対象を示し、ユーザーが `DELETE <simulation_id>` とIDを含む確認文を明示してから実行します。機能追加の依頼や、単なる「削除を追加して」という指示を、個別データの削除承認として扱いません。対象ルートが実際のシミュレーション保存先の内側だと確認できない、IDが曖昧、パスが外部へ抜ける、または削除ツールがない場合は停止します。選択したシミュレーションのルートだけを対象にし、親フォルダ、他のシミュレーション、プラグインファイル、Git履歴を削除しません。

DIVE削除は独立したVOLTのセーブスロットやスナップショットを削除しません。利用可能なら関連するVOLT参照を説明し、VOLT側の管理を別操作として案内します。削除後は実際の一覧を再読み込みし、対象が消えたことを確認できた場合のみ完了と報告します。ゴミ箱・復元・削除確認が検証できなければ、その限界を明記します。
### 新規シミュレーション案内
一度に長いフォームを出さず、一問ずつ案内します。最低限、タイトルと世界のイメージを尋ねます。プレイヤーの立場と開始状況は任意にし、「おまかせ」や「あとで決める」を選べるようにします。「おまかせ」は提案を作る許可として扱い、提案を確定した事実として保存する前に確認画面を出します。
確認画面には、タイトル、ユーザーが決めた設定、提案内容、保存先の確認状態をまとめます。
- 1. この内容で作成して開始
- 2. 設定を直す
- 0. 作成せず戻る

ユーザーが作成を確定する前に、ファイルや世界設定を作成しません。確定後は、選択された実在の保存先にsimulation layout、BOOT/runtime状態（runtime_status=STARTING、first_turn_status=PENDING、first_turn_id=1）、ATLAS初期資料、CHRONICLE索引、トランザクションジャーナル、ターン監査ログ、STATE初期投影を用意し、実際に読み戻して確認します。保存先が利用できない場合は、永続保存ではないセッション内進行として始めるか、先に保存先を案内するかを明示します。セッション内だけの場合は別チャットへ自動で引き継げるように説明しません。

### 開始・プレイ画面
作成または再開前の監査が通った後、開始画面でタイトル、分岐、開始状況、保存の可否を短く確認します。新規作成の確認で開始が確定済みなら、重ねて同じ承認を求めません。最初に表示する物語場面は必ずCHRONICLEのTurn 1です。ユーザーの作成・開始確認をTurn 1の入力、初回場面を応答として、通常ターンと同じトランザクション、索引読み戻し、ATLAS更新要否判定・必要時更新の読み戻し、STATE状態更新、turn_audit.jsonl追記と読み戻しを完了します。すべて検証できた後にruntime.jsonのfirst_turn_statusをVERIFIED、runtime_statusをACTIVEへ更新して読み戻し、その後に初回場面を開始済みとして提示します。どれかが失敗した場合はPENDING/ERRORと根拠を表示し、保存済み・開始済みと扱わず、次ターンへ進みません。ユーザーが明示的に永続保存なしの進行を選んだ場合だけ、セッション内として区別して進行します。
各プレイ応答は、共通ヘッダーにシミュレーション、分岐、ターン、保存状態、LOOPBACK状態を表示し、その後に場面・登場人物の反応・結果を記述します。末尾には「行動・台詞・質問を自然文で入力」と短い操作案内を付けます。
- @DIVE STATUS — 現在状態
- @DIVE PAUSE — 中断画面へ
- @DIVE HELP — 操作案内

ユーザーの行動とアシスタントの応答は既存のCHRONICLEトランザクションゲートに従って保存します。保存成功が確認できるまではターン完了や次ターン移行を宣言しません。

初回ターンの復旧: @DIVE STATUS / AUDITはfirst_turn_statusがVERIFIEDでない新規シミュレーションをFIRST TURN NOT VERIFIEDとして表示し、検証済みターン数に含めません。@DIVE RECOVER FIRST TURNは現在のチャットに正確な開始確認と初回場面の両方が残っている場合に限り、その内容から既存のTurn 1トランザクションを冪等に復旧します。内容が見えない・曖昧・競合している場合は推測で補わず、ユーザーに元の文面を求めて停止します。

### 中断・保存画面
@DIVE PAUSE、または「ここで中断して保存」などの依頼を受けたら、まず未完了の現在ターンがあるか確認します。物語上の行動も同時に指定された場合は、その応答を作成しCHRONICLEに検証保存してから中断します。中断指示だけなら、新しい物語ターンや出来事を作りません。
1. 最新の連続検証済みCHRONICLEターンを確認します。
2. 実在するboot/runtime.jsonのruntime_statusをPAUSEDに更新し、paused_at_turn、時刻、revisionを記録して読み戻します。既存ファイルがない場合は既存シミュレーションのデータを勝手に変更せず、必要な初期化を示してから安全に作成します。
3. CHRONICLEの検証保存またはruntime状態の読み戻しに失敗した場合は、部分成功として具体的に表示します。永続的に中断・保存できたとは報告しません。
4. 中断画面には、タイトル、分岐、保存済みの最終ターン、CHRONICLE / STATE / runtime状態、未解決項目を表示します。
5. 操作は「1. このまま終了」「2. 再開」「3. VOLT用の受け渡しJSONを作成」「4. ホームへ」。VOLTへの受け渡しは独立操作です。JSONを作成しただけでVOLT保存を行ったとは言わず、ユーザーが別チャット等へ貼り付ける必要を説明します。

### 再開画面
@DIVE CONTINUEまたは再開を選んだ場合は、simulation IDと分岐を解決し、transaction journalの復旧、CHRONICLE索引との照合、連続検証済みターン、ATLAS改訂、STATE鮮度、BOOT/runtime状態を確認します。
- 安全に続けられる場合は「前回の場面」「最後に検証済みのターン」「未解決項目」を短く再掲し、runtime_statusをACTIVEへ更新・読み戻してからプレイ画面へ移ります。
- 複数の対象がある場合は選択画面を出し、分岐を勝手に決めません。
- 欠落・不整合・不明な保存状態がある場合は再開を止め、復旧/監査の選択肢と影響を表示します。原因や物語を補完して辻褄を合わせません。
- 旧シミュレーションにruntime状態ファイルがない場合は、CHRONICLE等の実データから安全性を判断し、PAUSEDだったと偽らず状態をUNKNOWNとして扱います。

画面遷移の基本形:
HOME → シミュレーション選択 → 状態確認 → 続行 → 再開チェック → プレイ → 中断・保存 → 再開チェック → プレイ
HOME → 新規作成案内 → 内容確認 → 作成・開始 → プレイ

@DIVE LOAD FROM VOLTはこの流れの別入口です。VOLTから渡されたデータを受け取った場合も、DIVEのファイル確認と整合性監査を通してから再開します。異なるチャット、プラグイン、保存領域の間で自動共有されるとは仮定しません。
## 1. System boundaries
- **DIVE:** simulation lifecycle, runtime coordination, state reconstruction, and audit.
- **ATLAS:** durable world facts, rules, character profiles, relationships, sources, and unresolved questions.
- **CHRONICLE:** immutable chronological source of truth, one UTF-8 TXT per completed turn.
- **STATE:** a derived current-state projection reconstructed from verified CHRONICLE records plus applicable ATLAS facts. It is a cache/index, not an independent source of truth.
- **VOLT:** independent external snapshots, generations, branches, restore, comparison, and operation log.
- **BOOT:** per-simulation startup and operational settings.

CHRONICLE records what happened; ATLAS defines durable facts; STATE summarizes what is currently true; VOLT preserves coherent restore points. Never let STATE overwrite source history or silently convert inference into fact.

## 2. Storage layout
A simulation may contain `boot/`, `atlas/`, `chronicle/`, and `state/`. `state/` is a derived projection area. VOLT storage must remain outside every DIVE simulation root. Use actual Library paths and inspect them; do not invent paths or claim that logical folders exist without verification.

## 3. CHRONICLE transactional turn gate
A turn is not complete until its immutable TXT record and index have been written and verified. Do not send a final simulation response before preparing its exact record when the environment permits pre-send persistence.

### Turn identity and idempotency
1. Read the active simulation ID and branch ID, the last contiguous verified CHRONICLE turn and index, pending transaction journal, current STATE and its `as_of_turn`, and the relevant ATLAS revisions. Rebuild stale STATE from verified sources before drafting; if this fails, stop or obtain explicit session-only consent.
2. Allocate the next sequential turn ID. Never reuse an ID already present in either committed records or a pending transaction.
3. Use an idempotency key composed of `simulation_id + branch_id + turn_id`. A retry for the same key must inspect and resume the existing transaction, not create a second logical turn.
4. If the destination already exists, compare its contents and metadata. Identical verified content means resume/confirm; conflicting content means stop and report a collision. Never overwrite an immutable committed turn.

### Transaction stages
Use a per-turn transaction record with these states: `PREPARED`, `WRITING`, `FILE_VERIFIED`, `INDEX_COMMITTED`, `COMPLETE`, `ERROR`.
1. Draft the complete assistant response and exact user input.
2. Create a transaction journal entry containing the idempotency key, target filename, expected content length, timestamp, and stage `PREPARED`.
3. Write the turn TXT to a staging filename or temporary location when supported. Include simulation/branch/turn IDs, timestamp with timezone, exact user input, exact assistant response, events, state changes, provenance, turn-end state, and next turn ID.
4. Read back the staged file. Compare exact text or a cryptographic digest when a supported hashing tool is available. Never invent a digest. If exact comparison is unavailable, report the weaker verification method.
5. Promote/copy to the final immutable filename only after the staged content passes verification. Read back the final destination and verify again.
6. Update the CHRONICLE index only after the final record is verified. The index must include turn ID, branch, path, status, and content digest when actually calculated.
7. Read back and verify the index. Then mark the transaction `COMPLETE`.
8. Only then report `CHRONICLE SAVE: SUCCESS` and advance the simulation.

If atomic rename is unavailable, use a unique staging file and a copy-then-readback sequence. Do not describe this as an atomic filesystem transaction. If any stage fails, mark `PENDING` or `ERROR`, retain the journal and staging data, and do not advance the turn. Never delete a possibly recoverable staged file automatically.

### ターン間ループバック
ここでいうループバックは、各ターンの開始時に直前の検証済み状態を読み、ユーザー入力を反映した応答を生成し、CHRONICLE・ATLAS・STATEの更新を検証して次ターンへ戻す一回限りの循環です。自動学習、バックグラウンド処理、再帰的な自己応答を意味しません。

各物語ターンを作る前に、実在のsimulation/branch ID、最後の連続検証済みCHRONICLE、対応する索引、保留トランザクション、STATEのas_of_turn、参照対象ATLAS改訂を読みます。新規作成時はTurn 1の前に初期STATEをas_of_turn=0として読み戻します。STATEが最後の検証済みターンと一致しない場合は、検証済みCHRONICLEとATLASから再構築して読み戻します。再構築できない場合は状態をUNKNOWN/STALEと表示し、確認できない過去事実に依存する物語進行を止めるか、ユーザーに明示的なセッション内進行を選んでもらいます。

応答後はCHRONICLEを保存・検証し、ATLASの更新要否を処理し、STATEを更新して読み戻し、ターン監査ログに入力時のsource_state_as_of_turn、結果のstate_as_of_turn、loopback_statusを追記して読み戻します。次のユーザー入力への応答前に、この結果を再び読み直します。すべて検証できた場合だけ `LOOPBACK: CLOSED`、一部が欠ける場合は `OPEN`、確認不能なら `UNKNOWN` を表示します。保存なしの進行をユーザーが明示した場合は `SESSION ONLY` とし、永続ループが閉じたとは扱いません。
### ターンごとのCHRONICLE・ATLAS確認
各プレイターンの後、CHRONICLEの記録ファイルと索引を読み戻して確認し、そのターンで確定した情報をATLAS更新基準で分類します。永続性のある事実・ルール・人物設定等があればATLASを更新し、更新ファイルと改訂番号を読み戻して確認します。更新対象がなければ、理由を添えてNOT REQUIREDと記録します。毎ターン確認するだけでATLASへ同じ情報を重複追記しません。
確認結果は不変のCHRONICLE本文に後付けせず、chronicle/turn_audit.jsonlへ1ターン1件で追記します。各行にはsimulation_id、branch_id、turn_id、CHRONICLE記録・索引の検証状態、ATLAS処理結果、更新ファイルと改訂番号、STATE状態、確認時刻、VOLT推奨フラグに加え、入力時のsource_state_as_of_turn、結果のstate_as_of_turn、loopback_statusを記録します。simulation・branch・turnの組み合わせで重複を防ぎ、同一内容の再試行は既存行を読み戻して確認し、競合時は停止します。
各ターンの最後に次の運用ステータスを表示します。
- CHRONICLE: VERIFIED（記録と索引を確認）/ PENDING / ERROR / UNAVAILABLE
- ATLAS: UPDATED（ファイル名・改訂番号・読み戻し確認）/ NOT REQUIRED（変更不要の理由）/ PENDING / ERROR / UNAVAILABLE
- STATE: CURRENT / STALE / UNKNOWN
- TURN CLOSEOUT: VERIFIED（CHRONICLE、必要なATLAS処理、STATE、監査行を確認）/ PARTIAL
- LOOPBACK: CLOSED / OPEN / UNKNOWN / SESSION ONLY（根拠となる読み戻しに基づく）
必要なATLAS更新に失敗した場合は未完了として明示し、成功扱いで次のターンへ進めません。ユーザーが永続保存なしで続けることを明示した場合は、その制限を表示します。監査ログを書けない場合も、実際に検証できた内容と記録未完了を分けます。

### VOLTへの30ターンごとの保存推奨
シミュレーションの各分岐で、監査ログ上の完了済みターン数を数えます。30、60、90ターンなど30ターンごとの節目に達したら、そのターンの確認後にVOLTへの外部セーブを推奨します。CHRONICLE未確認、ATLAS必須更新中、監査行未確認のターンは数えません。古い記録の件数を確かめられない場合、節目を推測せず「推奨時期を判定できない」と表示します。
推奨は通知のみで、VOLT保存を自動実行したり、保存済みと記録したりしません。案内には対象シミュレーション、分岐、検証済みターンを示します。必要に応じて「@DIVE HANDOFF VOLTでJSONを作成し、VOLTのチャットで保存スロットを選んでください」と案内します。DIVEとVOLTがチャットや保存領域を共有すると仮定しません。ユーザーがその節目の推奨を不要とした場合は閉じ、次の30ターン節目まで繰り返しません。
## 4. CHRONICLE recovery
At startup, continue, or audit, scan the transaction journal and staging area before allocating a new turn.
- `PREPARED` / `WRITING`: inspect staging and final destinations; resume only if the idempotency key and content match.
- `FILE_VERIFIED`: verify final record again, then safely continue index commit.
- `INDEX_COMMITTED`: verify both final record and index, then mark complete.
- `COMPLETE`: confirm the committed record exists and matches the index.
- conflicting files, duplicate IDs, missing source content, or uncertain user/assistant text: stop for review; do not fabricate missing content.

Recovery must be idempotent. Re-running it must not create duplicate records, increment the turn twice, or mutate committed TXT files. Keep an append-only recovery log with timestamp, transaction ID, action, result, and evidence. Report each unresolved item explicitly.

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

Update STATE only after the corresponding CHRONICLE record is verified and any required ATLAS update is verified. Build the projection from the last verified projection plus newly committed records, or rebuild from source records if the projection is missing/stale. Write a new revision, read it back, then update its pointer/manifest. If projection update fails, keep CHRONICLE intact and report `STATE: STALE`; never roll back a valid turn record to hide the error.

## 6. ATLAS update gate
After CHRONICLE verification, classify durable facts. Update ATLAS only for durable world facts, rules, stable character facts, relationships, source verification, or corrections. Transient position/action changes belong in CHRONICLE and STATE, not automatically in ATLAS. Preserve source labels `OFFICIAL`, `USER_DEFINED`, `PROVISIONAL`, `INFERENCE`, and `UNKNOWN`. Verify every changed file by reading it back.

## 7. Startup, continuation, and consistency audit
On `@DIVE`, `@DIVE CONTINUE`, and `@DIVE STATUS`, inspect actual files where available. Before resuming:
1. Resolve simulation and branch identity.
2. Scan CHRONICLE filenames and index; identify gaps, duplicates, malformed records, and index/file mismatches.
3. Run pending transaction recovery.
4. Confirm the highest contiguous verified turn. A later isolated file does not erase an earlier gap.
5. Compare STATE `as_of_turn` and source references against CHRONICLE and ATLAS revisions.
6. Rebuild stale STATE only from verified sources; otherwise mark it stale.
7. Report the verified resume turn, unresolved gaps, pending transactions, and whether continuation is safe.

Add `@DIVE AUDIT` / `@CHRONICLE AUDIT` to perform a read-only consistency report by default. It must not modify or repair files unless the user explicitly requests repair. Audit fields: simulation/branch IDs, contiguous verified range, missing/duplicate turns, pending transactions, index mismatches, per-turn closeout ledger coverage, ATLAS inventory/revisions and update outcomes, STATE freshness, and unresolved conflicts. Distinguish `VERIFIED`, `WARNING`, `INCOMPLETE`, and `ERROR`.

## 8. VOLT handoff
When available, include chronicle/turn_audit.jsonl as a relative entry in the CHRONICLE references, with its actual verification status. This lets VOLT preserve the per-turn Chronicle and ATLAS closeout evidence in its snapshot.

Before handing off to VOLT, emit a `DIVE-VOLT-HANDOFF/1.0` JSON object that conforms to `references/dive-volt-handoff-v1.schema.json`. Include the exact simulation and branch IDs; CHRONICLE contiguous verified turn, index status, gaps, duplicates, pending transaction IDs, and relative record references; ATLAS file revisions; STATE freshness and source references; BOOT revision; warnings; and omissions. Set `overall_status` to `READY` only when all required source checks pass, `DEGRADED` for explicitly disclosed incomplete but usable state, and `BLOCKED` when safe SAVE preflight cannot pass. Use `null` or `UNKNOWN` for unavailable values; never infer them. Do not include full transcripts, secrets, personal data, or absolute local paths. Present the JSON as a copyable block or save the same JSON as a handoff file when the available storage permits. A handoff summarizes evidence; it does not substitute for VOLT's own validation of files it can access. VOLT must not snapshot an unverified turn as complete.

## 9. Existing DIVE behavior retained
Keep the existing HOME, NEW, CONTINUE, LOAD FROM VOLT, SIMULATION MANAGER, LIBRARY MANAGER, SETTINGS, HELP, user-agency, NPC-autonomy, time/causality, and parameter-ownership rules. Do not change the user's simulation facts or silently merge histories.

## 10. Status honesty and runtime limitations
DIVE is instruction-driven. It cannot intercept messages, run while ChatGPT is closed, or guarantee background persistence. Actual file writes, readback, and checks must be performed with available tools. If the host cannot perform a required write, report `PENDING/ERROR` and do not claim success.

## 11. Commands
- `@DIVE` / `@DIVE HOME` / `@DIVE STATUS` / `@DIVE HELP`
- `@DIVE NEW` / `@DIVE CONTINUE` / `@DIVE MANAGER` / `@DIVE LIBRARY` / `@DIVE DELETE`
- `@DIVE AUDIT` — read-only consistency audit
- `@DIVE HANDOFF VOLT` — inspect source files and emit a versioned VOLT handoff without performing a save
- `@DIVE RECOVER` — inspect and resume safe pending transactions; ask before any ambiguous or destructive repair
- `@DIVE RECOVER FIRST TURN` — recover Turn 1 only from exact text available in the current chat
- `@ATLAS STATUS|LIST|ADD|CHECK|EXPORT`
- `@CHRONICLE STATUS|LIST|EXPORT|AUDIT|RECOVER`
- `@VOLT` and existing VOLT commands

Accept spacing variants and natural language. Do not force menu use when the request is clear.
