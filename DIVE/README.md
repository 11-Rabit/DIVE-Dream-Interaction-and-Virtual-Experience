# DIVE

- **正式名称**：Dream Interaction & Virtual Experience
- **現行ChatGPTプラグインバージョン**：2.4.9
- **GitHub管理開始バージョン**：1.0.0
- **元データの由来バージョン**：2.0.0

DIVEは、ユーザー主導の世界シミュレーション環境です。初回設定、ホーム画面、シミュレーションの作成・継続、状態の再構成と整合性監査を担います。動作は利用可能なファイル操作機能に依存し、バックグラウンドでは実行されません。

## チャット上の疑似UI

起動、保存先診断、選択、新規作成、プレイ、中断・保存、再開、削除・復元、履歴からの分岐を同じ画面形式で案内します。番号付き操作はチャット上の選択肢で、番号または自然文で進められます。通常ターン開始時はATLASを参照し、過去情報の補完が必要な場合だけVOLTを読み取り専用で参照します。直近の出来事は現在の会話を優先し、ターン終了時はCHRONICLEの1件だけを追加して読み戻し確認します。恒久情報がある場合のみATLASを更新します。STATE同期、索引、journal、監査ログは通常ターンで作成・更新しません。書込みに失敗した場合は保存済みと扱わず、`@DIVE RECOVERY` / `DIVE 復旧`で会話に残る正確な内容を確認・復旧します。シミュレーション削除は対象IDのプレビューと明示確認を必要とし、独立したVOLTセーブは削除しません。
## 毎ターンの継続性プロトコル

新規起動ではATLASを読み、過去情報の補完が必要な場合だけVOLTを参照してから、初回場面を1件のCHRONICLE recordに保存・読戻し確認します。次のターンでも同じ常設指示を適用します。長い会話・要約後も直近の検証済みレシートを使い、レシートや次IDが不明な場合だけCONTINUE/RECOVERYを実行します。VOLTは読み取り専用の過去情報参照で、現在状態の復元や巻戻しには使いません。
## 内部機能

- **CHRONICLE（Conversational History Recording Of Narrative Interactions Continuity Log Engine）**：シミュレーションの各ターンを不変のUTF-8 TXT 1件に記録します。通常保存で重複索引やtransaction journalを作成せず、復旧時は会話に残る正確な文面を確認します。旧データ内の索引・journalは互換のため保持します。
- **ATLAS（Archive of Terms, Laws & Source-material）**：世界設定、人物、ルール、出典、未解決事項などの永続情報を管理します。
- **STATE**：必要な管理操作でCHRONICLEとATLASから再構成する任意の現在状態投影です。通常ターンでは生成・更新しません。

CHRONICLEとATLASはDIVE内部の機能で、独立プラグインではありません。VOLTはDIVEから独立した外部セーブ・ロード・タイムライン管理プラグインです。

## フォルダ構成

- `plugin.json` / `.codex-plugin/plugin.json`：登録版、表示情報、機能指示
- `skills/dive-simulation/SKILL.md`：会話とコマンドの動作仕様
- `skills/dive-simulation/references/`：保存モデル、アーキテクチャ、VOLT handoffスキーマ
- `assets/`：プラグインアイコン
- `VERSION.json` / `PACKAGE_NOTES.md`：版情報と登録資料メモ

実際のsimulation storageは別のユーザー指定保存領域です。新規形式では通常保存に`atlas/`と`chronicle/`を使い、`boot/runtime.json`はライフサイクル操作で必要な場合のみ作成します。`state/`やlegacyのindex・journal・auditは管理操作または既存データでのみ使用します。VOLTの保存領域は独立しており、リポジトリ内に実シミュレーションデータやboot directoryはありません。

## VOLTとの受け渡し

DIVEは `DIVE-VOLT-HANDOFF/1.0` 形式のJSONを出力し、シミュレーションID、分岐、CHRONICLEの連続検証済みターン、ATLAS改訂、STATEの鮮度、BOOT情報、警告と欠落を渡します。形式は `skills/dive-simulation/references/dive-volt-handoff-v1.schema.json` で定義します。受け渡し情報はVOLT側のファイル検証に代わるものではありません。

## 保存と検証

書き込みと読み戻し検証が実際に行われるまで、保存・復旧・監査を成功とは報告しません。永続ストレージの利用可否は対象環境によります。更新履歴はリポジトリルートのCHANGELOG.mdで管理します。
