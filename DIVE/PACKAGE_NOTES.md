# DIVE登録資料

ChatGPT上のDIVEプラグイン2.4.5と同期した登録資料です。

## 含まれるもの
- plugin.json、.codex-plugin/plugin.json：プラグイン定義と表示情報
- skills/dive-simulation/：DIVE仕様、監査・復旧手順、参照資料
- assets/dive_icon.png：DIVEアイコン
- VERSION.json、README.md：版と説明

DIVEはCHRONICLE、ATLAS、STATEを内部機能として備えます。各ターンのCHRONICLE保存とATLAS更新状況を確認し、30ターンごとにVOLT保存を推奨します。VOLTは独立した外部プラグインです。両者間の受け渡しはDIVE-VOLT-HANDOFF/1.0形式を使います。変更履歴はルートCHANGELOG.mdだけで管理します。

現行ChatGPTプラグインバージョンは2.4.5、GitHub管理開始バージョンは1.0.0、元データ由来バージョンは2.0.0です。実動作は利用環境のファイル操作機能に依存します。

2.4.4では保存先診断、初回ガイド、ターン間ループバック、追記訂正ログ、復元可能な削除と復元、検証済みターンからの新規分岐再開を追加しました。

2.4.4ではAUTO_PERSISTENTを既定にし、物語入力ごとに明示的な保存指示なしでCHRONICLEへ自動保存します。保存・読み戻しに失敗したターンは完了扱いにしません。

2.4.4では進行中の各ユーザー入力を回答前の必須ターンロックに通し、会話の長さや要約を理由に省略しません。物語応答はCHRONICLE・索引・監査行・resume_capsuleの読み戻し確認後だけ返し、毎回ターン番号と相対パスを表示します。未保存の入力があれば復旧まで進行しません。

2.4.4では#・!・@の起動印を追加し、DIVEを毎ターン呼び戻せるようにしました。各応答の末尾2行にCHRONICLEとATLASの実際の結果を表示します。


2.4.5では初回Turn 1の必須CHRONICLE保存、毎ターン冒頭のVOLT・CHRONICLE・ATLAS読込、ターン後のCHRONICLE保存・ATLAS更新判定・STATE同期をループ化しました。次ターン用命令をresume_capsuleへ保存・検証し、重大情報は出典付きで維持します。
