# DIVE

- **正式名称**：Dream Interaction & Virtual Experience
- **現行ChatGPTプラグインバージョン**：2.5.2
- **GitHub管理開始バージョン**：1.0.0
- **元データの由来バージョン**：2.0.0

DIVEは、ユーザー主導の世界シミュレーション環境です。初回設定、ホーム画面、シミュレーションの作成・継続、状態の再構成と整合性監査を担います。動作は利用可能なファイル操作機能に依存し、バックグラウンドでは実行されません。

## チャット上の疑似UI

起動、保存先診断、選択、新規作成、プレイ、中断・保存、再開、削除・復元、履歴からの分岐を同じ画面形式で案内します。通常ターンはATLASを参照し、直近の出来事は現在の会話を優先します。終了時はCHRONICLEを1件だけ追加・読戻し確認し、恒久情報がある場合のみATLASを更新します。VOLTのスナップショット管理は明示コマンド時だけ実行し、通常ターンのSTATE同期、索引、journal、監査ログ、VOLTアクセスを行いません。書込み失敗時は`@DIVE RECOVERY` / `DIVE 復旧`で確認・復旧します。既存standalone VOLT保存領域は削除せず、確認付きで取り込めます。
## 毎ターンの継続性プロトコル

新規起動ではATLASを読み、初回場面を1件のCHRONICLE recordに保存・読戻し確認します。次のターンでも同じ手順を適用します。VOLTは`DIVE VOLT ...`の明示操作時のみ使い、保存・比較・検証・承認付き復元を行います。
## 内部機能

- **CHRONICLE（Conversational History Recording Of Narrative Interactions Continuity Log Engine）**：シミュレーションの各ターンを不変のUTF-8 TXT 1件に記録します。通常保存で重複索引やtransaction journalを作成せず、復旧時は会話に残る正確な文面を確認します。旧データ内の索引・journalは互換のため保持します。
- **ATLAS（Archive of Terms, Laws & Source-material）**：世界設定、人物、ルール、出典、未解決事項などの永続情報を管理します。
- **STATE**：必要な管理操作でCHRONICLEとATLASから再構成する任意の現在状態投影です。通常ターンでは生成・更新しません。
- **VOLT**：名前付きslot、immutable snapshot世代、比較、分岐、承認付き復元、検証、監査を行う内蔵機能です。通常ターンではアクセスしません。

CHRONICLE、ATLAS、VOLTはDIVE内部の機能です。従来のstandalone VOLTプラグインと外部保存領域は互換用に残し、自動移動・削除しません。

## フォルダ構成

- `plugin.json` / `.codex-plugin/plugin.json`：登録版、表示情報、機能指示
- `skills/dive-simulation/SKILL.md`：会話とコマンドの動作仕様
- `skills/dive-simulation/references/`：保存モデル、アーキテクチャ、VOLT handoffスキーマ
- `assets/`：プラグインアイコン
- `VERSION.json` / `PACKAGE_NOTES.md`：版情報と登録資料メモ

実際のsimulation storageは別のユーザー指定保存領域です。通常は`atlas/`と`chronicle/`を使い、`boot/runtime.json`と`volt/`は各管理操作で必要な場合のみ作成します。`state/`やlegacyのindex・journal・auditは管理操作または既存データでのみ使用します。リポジトリ内に実シミュレーションデータはありません。

## VOLTとの受け渡し

旧standalone VOLTと連携する場合は `DIVE-VOLT-HANDOFF/1.0` 形式のJSONを出力します。スキーマは `skills/dive-simulation/references/dive-volt-handoff-v1.schema.json` で定義します。DIVE 2.5.2の内蔵VOLT操作にはhandoffは不要です。

## 保存と検証

書き込みと読み戻し検証が実際に行われるまで、保存・復旧・監査を成功とは報告しません。永続ストレージの利用可否は対象環境によります。更新履歴はリポジトリルートのCHANGELOG.mdで管理します。
