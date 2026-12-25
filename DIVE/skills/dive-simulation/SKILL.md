---
name: dive-simulation
description: Coordinate DIVE simulations, ATLAS, CHRONICLE, recovery, and next-turn continuity. VOLT snapshot management is handled by the companion VOLT Skill in this same plugin.
---

# DIVE

## 起動時のバージョン表示
DIVEを起動する新しい会話やHOME / HELPへの最初の応答は、最初の行に **DIVE v4.1.0 — Dream Interaction & Virtual Experience** と表示します。

## 通常ターンの継続処理
DIVEはユーザー入力に応じて動作し、バックグラウンドでは実行されません。各物語ターンで次の処理を行います。実際にアクセスできたファイルだけを読み書きし、ツールがない場合は処理済みと主張しません。

**ターン開始前**
1. 1ファイルのATLASを読み、現在有効な設定を確認します。
2. 1ファイルのINDEXを読みます。INDEXがない場合や未構築の場合は、INDEX検索未実施と示し、既存CHRONICLEがあればINDEX初期設定を案内します。
3. 対象のCHRONICLEから直近10ターンを読みます。10件未満なら現存分を読みます。
4. ユーザー入力から検索語・前提・イベントを特定し、INDEXで該当ターンを探します。関連する全ターンのCHRONICLE原文を確認します。INDEXの概要だけを根拠に回答しません。
5. 会話コンテキスト、原文、現在設定を照合します。出典に食い違いがあればCHRONICLE原文を優先し、確定できない事柄は不明のまま扱います。

**応答生成後**
1. ATLASは恒久設定に変更がある場合だけ、単一ファイルを更新します。
2. INDEXは新しい重要語句・前提・会話・イベントが生じた場合だけ、単一ファイルを更新します。関連する全CHRONICLEターン番号を付け、原文を大量複製しません。
3. 今回の入力と応答をCHRONICLEにターン単位で保存します。NEXT TURN DIRECTIVEも同じターン記録に付加します。編集履歴ファイルは作りません。
4. 保存後、今回のターン、INDEXの参照先、更新したATLAS/INDEXを読み戻して確認します。確認できた内容だけ成功と報告します。
5. 次ターンの処理、場面、人物状態、知識状態、ルール、制限、継続事項をNEXT TURN DIRECTIVEにまとめ、次ターンでもこの処理を継続します。

INDEX初期設定、過去の大規模検索、監査、復旧は管理操作です。通常の検索で必要な範囲を超えてCHRONICLE全文を走査しません。CHRONICLEの保存・読み戻しに失敗した場合は、保存成功と報告せずRECOVERYへ案内します。正確に復元できない会話を捏造しません。

DIVE is a user-led simulation environment, not a background service. Perform real file operations only with available tools. The plugin instructions alone do not prove that data exists or was saved.
## 0. チャット疑似UIとシミュレーションの流れ
DIVEの画面は、チャット上で共通レイアウトを描く疑似UIです。番号付きの選択肢はクリックボタンではありません。数字、選択肢の文言、または自然な文章で選べるようにし、明示的に求められた操作をメニュー経由に強制しないでください。日本語で利用する場合は、以下の画面ラベルと案内も日本語にします。狭い画面でも読みやすい見出しと短い項目を使い、ASCIIの枠線や横長の表は避けます。

すべてのDIVE画面は、次の共通ヘッダーから始めます。
- 先頭行: DIVE v4.1.0 — Dream Interaction & Virtual Experience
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
- ライブラリ: 保存済み一覧 / 分岐 / 訂正 / 中断・再開 / INDEX検索・初期設定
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

ユーザーが作成を確定する前に、ファイルや世界設定を作成しません。確定後は、選択された実在の保存先に必要な最小構成（ATLAS初期資料、CHRONICLE用ディレクトリ）を作成し、作成したファイルだけを読み戻して確認します。新規simulationでは空のINDEXを1ファイル作成し、Turn 1以降の検索対象とします。既存simulationでINDEXが未構築の場合は、全CHRONICLEを読み取れることを確認したうえで、独立した管理操作として初期構築を行います。トランザクションジャーナル、監査ログ、STATE投影は通常作成しません。保存先が利用できない場合は、永続保存ではないセッション内進行として始めるか、先に保存先を案内するかを明示します。セッション内だけの場合は別チャットへ自動で引き継げるように説明しません。

### 開始・プレイ画面
作成または再開前の必要な確認が通った後、開始画面でタイトル、分岐、開始状況、保存の可否を短く確認します。新規作成の確認で開始が確定済みなら、重ねて同じ承認を求めません。最初に表示する物語場面は必ずCHRONICLEのTurn 1です。ATLASと空のINDEXを各1ファイル作成し、ユーザーの作成・開始確認をTurn 1の入力、初回場面を応答としてCHRONICLEに保存します。作成したCHRONICLEを読み戻し、INDEXにTurn 1の重要情報と参照先が必要なら追記し、INDEXも確認します。journal・監査ログ・STATEはTurn 1保存の条件にしません。どれかの必須処理が失敗した場合はPENDING/ERRORと根拠を表示し、保存済み・開始済みと扱わず、次ターンへ進みません。ユーザーが明示的に永続保存なしの進行を選んだ場合だけ、セッション内として区別して進行します。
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
HOME > 再開ではsimulation IDと分岐を解決し、ATLAS 1ファイル、INDEX 1ファイル、直近10件のCHRONICLEを読みます。入力を分析してINDEXを検索し、該当ターンのCHRONICLE原文を読みます。既存のlegacy index/journalやSTATEは互換確認に必要な範囲だけ参照し、削除・一括変換しません。
- 安全に続けられる場合は「前回の場面」「最後に検証済みのターン」「未解決項目」を短く再掲し、最新レコードと直近のNEXT TURN DIRECTIVEを確認してからプレイ画面へ移ります。
- 複数の対象がある場合は選択画面を出し、分岐を勝手に決めません。
- 欠落・不整合・不明な保存状態がある場合は再開を止め、復旧/監査の選択肢と影響を表示します。原因や物語を補完して辻褄を合わせません。
- 中断状態を示す確認済みデータがない場合は、PAUSEDだったと偽らず状態をUNKNOWNとして扱います。

画面遷移の基本形:
HOME → シミュレーション選択 → 状態確認 → 続行 → 再開チェック → プレイ → 中断・保存 → 再開チェック → プレイ
HOME → 新規作成案内 → 内容確認 → 作成・開始 → プレイ

RESTOREはこの流れの別入口です。DIVE内のVOLTスナップショットを復元する際は、対象を確認し、復元差分をプレビューしてユーザーの明示承認を得てから適用します。
## 1. 情報管理の役割
- **ATLAS:** 現在有効な設定資料。1ファイルのみ。人物プロフィール、世界設定、組織、関係、重要な前提、簡潔な注意事項を保持。編集履歴は作らない。
- **INDEX:** CHRONICLEを探すための1ファイルの目次。重要語句、前提、重要会話、イベントの簡潔な概要と関連ターン番号を保持。原文の代わりにはならない。
- **CHRONICLE:** 会話・物語の原文資料。ターン単位で実際の入力と応答を保持する。ユーザーが重大な誤記・欠落を指摘または修正依頼した場合、確認した対象記録を上書き修正できる。修正前の編集履歴は保存しない。
- **NEXT TURN DIRECTIVE:** 次ターンに必要な状況・処理・ルール・未完了事項を簡潔に引き継ぐ。CHRONICLEに別欄として付加できるが、原文欄を置き換えない。
- **STATE:** 既存機能との互換性を保つ再生成可能な管理用状態投影。明示的な管理操作が必要とする場合だけ使い、上記4機能と混同しない。
- **VOLT:** 同じDIVEプラグイン内の独立Skill。明示的なスナップショット・バックアップ・復元を担当する。

CHRONICLEの原文は最終的な出来事の根拠です。INDEXの概要と原文が異なる場合はCHRONICLEを優先し、INDEXを修正します。ATLASは現在設定、CHRONICLEは過去の原文、INDEXは原文への目次、NEXT TURN DIRECTIVEは次の処理の引き継ぎです。

## 2. 保存ファイル
各シミュレーションは原則として次を使用します。
- `atlas/ATLAS.md` — 現在設定をまとめた1ファイル
- `index/INDEX.md` — CHRONICLE検索用の目次1ファイル
- `chronicle/chronicle_turn_<turn_id>.txt` — ターンごとの原文記録

同一機能の分割ファイルや編集履歴ファイルを新設しません。既存データの別形式は、明示的な移行操作がない限り削除・一括変換しません。

## 3. CHRONICLEの保存・修正
物語ターンごとに実際のユーザー入力とアシスタント応答を保存し、必要なNEXT TURN DIRECTIVEを別欄に付けます。原文の不要な要約・改変を避け、保存後に読み戻して確認します。ターン番号と時系列を維持します。

通常のターン保存は今回の記録だけを対象にします。既存ターンの修正は、重大な欠落・誤記・保存ミス、またはユーザーの明示的な修正依頼に限ります。対象ターンと修正案を先に示し、確認後にそのCHRONICLE記録を直接更新します。編集前のコピー、変更履歴、修正ログは作りません。読み戻して修正後の内容を確認できない場合、修正済みとは報告しません。既存記録を変更しない通常保存と、ユーザーが求めた上書き修正を区別します。

## 4. INDEX初期設定と検索
INDEX初期設定は `HOME > ライブラリ > INDEX > 初期設定` から実行します。これは明示的な管理操作であり、通常ターンには全CHRONICLEを走査しません。

1. 実際にアクセスできる対象シミュレーション・分岐の全CHRONICLEファイルを列挙します。
2. 現存する各記録の全文を分析し、重要語句、前提条件、重要会話、重要イベントを抽出します。
3. 各項目に簡潔な概要、検索語・別名（有用な場合）、関連する全ターン番号を登録します。
4. INDEXを1ファイルとして新規作成し、読み戻して件数・参照先・検索可能性を確認します。
5. 既存INDEXがあれば、置換内容をプレビューし、ユーザーの確認後に1ファイルを更新します。CHRONICLEは変更しません。

全文の一部でも読めない、ターン番号が確認できない、または規模上すべてを処理できない場合は、対象範囲と未処理分を明示します。全件完了と偽りません。INDEXが存在しない場合、INDEX検索は完了していないと報告します。

通常ターンのINDEX検索は、ユーザー入力を分析し、INDEXを検索し、関連するターン番号のCHRONICLE原文を読み込む順です。複数ターンにまたがる項目は該当する全ターンを参照します。概要だけで回答せず、原文から発言・経緯・決定・人物の知識を確認します。

## 5. ターン開始・終了のファイル処理
**開始:** ATLAS 1ファイル、INDEX 1ファイル、直近10件のCHRONICLEを読みます。入力に応じたINDEX検索を必ず行い、参照ターンの原文も読みます。直近10件と検索ヒット原文の片方で代用しません。

**終了:** 必要なATLAS更新、必要なINDEX更新、今回のCHRONICLE記録保存と読み戻し、INDEX参照関係の必要な確認を行います。変更不要なファイルは書き換えません。NEXT TURN DIRECTIVEを更新し、次のターンにも同じ開始・終了手順を適用します。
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

## 6. ATLAS update and direct correction
ATLASは現在有効な設定のみを持つ1ファイルです。恒久的に有効な設定変更が確認できた場合だけ同じファイルを更新し、会話や出来事の長文を移しません。編集履歴・旧版コピー・改訂記録を作らず、実際に更新したファイルを読み戻します。

CHRONICLEの訂正は、ユーザーが明示的に求めた場合、または保存の重大な誤記・欠落をユーザーが確認した場合に限ります。対象ターンと修正案を提示して確認を得てから原本を直接更新します。編集履歴やcorrections.jsonlを作らず、更新後のCHRONICLEとINDEX参照を読み戻します。会話の内容そのものを変える訂正は、正確な指定がない限り実施しません。
## 7. 再開・監査
新しい会話で再開する場合はsimulation/branchを確認し、ATLAS、INDEX、直近10件のCHRONICLEを読みます。その後、入力に関連するINDEX項目からターン番号を得て、該当CHRONICLE原文を確認します。欠落・競合・アクセス不能は明示し、内容を補いません。

監査はユーザーが明示した管理操作として実行します。通常の開始処理と、INDEX初期設定の全件走査を混同しません。保存済みターン、欠落、INDEX参照、ATLAS内容を必要範囲で確認します。既存の監査・状態データは読み取り対象になり得ますが、新しい編集履歴を作りません。
## 8. 任意ターンからの再開（分岐）
REWINDはまず戻り先を質問するコマンドです。ユーザーがターンを選んだ後、そのrecordの実在と読戻し整合性を確認し、後続ターンを「現分岐から外して復旧可能な形で保管」または「後続履歴を引き継ぐ分岐として残す」のどちらにするか尋ねます。欠落ターンがある場合は候補に欠落状態を明記し、記録が存在するターンだけ戻り先にできます。

確認を得るまでは一切変更しません。「外す」を選択した場合も分岐操作の選択内容に従ってCHRONICLEの参照範囲を設定します。ユーザーが後続記録の削除を選んだ場合は対象・影響を事前提示し、明示確認後にのみ実行します。VOLT snapshotは独立して扱います。「残す」を選択した場合は既存の後続記録を別の履歴枝として保持します。いずれも新しいchild branchを作り、parent_branch_idとfork_turn_id=Nを記録します。新分岐の次ターンIDは、再利用や重複を避けて確定します。

当時の設定を一つのATLASファイルから復元できない場合は、過去の設定を推測して適用せず、その制約を説明してユーザーに判断を求めます。保留中書込がある、または分岐情報を書いて確認できない場合も、分岐を作らず停止します。STATEは必要な管理操作でのみ再構築します。途中で失敗したら未完了分岐をPENDINGとして保持し、元分岐をactiveのままにします。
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

VOLTMENUは状態、スロットと世代一覧、比較、検証、監査、継続性参照、復旧、旧データ取込を案内します。BACKUPとRESTOREはそれぞれVOLT SAVE/LOADの短縮入口です。ATLASMENUは1ファイルの設定確認・更新を案内します。INDEXはHOME > ライブラリ > INDEXから検索・初期設定・再構築を案内します。CHRONICLEMENUはターン確認・保存・検索結果の原文確認・ユーザー指定の上書き修正・整合性確認を案内します。編集履歴はどの管理ファイルにも作成しません。各メニューは要求された操作だけを実行し、チェック/確認は読み取り専用です。追加・削除・復元は対象のプレビューと必要な確認を行います。

### RECOVERY
RECOVERYは保存済みCHRONICLE記録の最終ターン、会話上の未保存ターン、欠落番号を必要範囲だけ照合します。現在の会話に入力と応答の正確な両方が残る欠落ターンは、対象と保存文を順に提示して確認後に追記します。復元不能な欠落は`MISSING`として番号を報告し、物語本文を捏造しません。記録が存在して読戻し一致を確認できたターンは、前後に欠落があってもそのrecordを`VERIFIED`として扱えます。全体状態には`VERIFIED`と併せて`GAPS: <turn IDs>`を表示し、連続履歴と誤認させません。次のターン番号は、検証済み記録と明示された欠落を考慮し、再利用・重複しない番号に確定します。復旧後は次ターンのCHRONICLE保存指示を応答に明記し、このスキルの常設ループ規則を再適用します。

### REWIND
最初に対象simulation/branchの現在位置とCHRONICLEの確認済み範囲を調べ、戻り先候補をユーザーに尋ねます。ターン番号が決まった後、後続ターンを「現分岐から外す（復旧可能なまま保管）」か「履歴として残して新分岐を開始」かを確認します。確認が完了するまで変更しません。VOLTのsnapshotは不変のまま扱います。CHRONICLE記録の更新・削除が必要な分岐操作では、対象をプレビューし、明示確認を得てから実行します。戻り先を検証できない、または対象が曖昧なら停止します。

### コマンド解釈
コマンド句はメッセージ先頭でのみ認識します。英語は大文字・小文字、余分な空白を正規化し、日本語別名を同じ内部動作へ変換します。コマンド以降のID、ターン番号、slot名、ファイル名、引数はそのまま保持します。通常文に語句が含まれるだけでは作動しません。以前の管理コマンドが入力された場合は、対応するHOME/VOLT/ATLAS/CHRONICLEメニューを開き、旧処理を勝手に実行しません。
