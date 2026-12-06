# DIVE

- **正式名称**：Dream Interaction & Virtual Experience
- **現行ChatGPTプラグインバージョン**：2.4.0
- **GitHub管理開始バージョン**：1.0.0
- **元データの由来バージョン**：2.0.0

DIVEは、ユーザー主導の世界シミュレーション環境です。初回設定、ホーム画面、シミュレーションの作成・継続、状態の再構成と整合性監査を担います。動作は利用可能なファイル操作機能に依存し、バックグラウンドでは実行されません。

## チャット上の疑似UI

起動、保存先診断、選択、新規作成、プレイ、中断・保存、再開、削除・復元、履歴からの分岐を同じ画面形式で案内します。番号付き操作はチャット上の選択肢で、番号または自然文で進められます。画面の「保存済み」は実ファイルの読み戻し確認後だけ表示します。毎ターン開始時に検証済みSTATEとATLASを読み、応答後にCHRONICLE・ATLAS・STATEを検証して次ターンへ戻すループバック状態を表示します。シミュレーション削除は対象IDのプレビューと明示確認を必要とし、独立したVOLTセーブは削除しません。30ターンごとにVOLTへのセーブを推奨します。
## 内部機能

- **CHRONICLE（Conversational History Recording Of Narrative Interactions Continuity Log Engine）**：シミュレーション各ターンの記録を管理します。保存はトランザクション段階、読み戻し検証、索引更新の順で確認し、中断時は重複を作らず復旧します。
- **ATLAS（Archive of Terms, Laws & Source-material）**：世界設定、人物、ルール、出典、未解決事項などの永続情報を管理します。
- **STATE**：CHRONICLEとATLASから再構成する現在状態の投影です。正本ではなく、古い場合は再構築できます。

CHRONICLEとATLASはDIVE内部の機能で、独立プラグインではありません。VOLTはDIVEから独立した外部セーブ・ロード・タイムライン管理プラグインです。

## VOLTとの受け渡し

DIVEは `DIVE-VOLT-HANDOFF/1.0` 形式のJSONを出力し、シミュレーションID、分岐、CHRONICLEの連続検証済みターン、ATLAS改訂、STATEの鮮度、BOOT情報、警告と欠落を渡します。形式は `skills/dive-simulation/references/dive-volt-handoff-v1.schema.json` で定義します。受け渡し情報はVOLT側のファイル検証に代わるものではありません。

## 保存と検証

書き込みと読み戻し検証が実際に行われるまで、保存・復旧・監査を成功とは報告しません。永続ストレージの利用可否は対象環境によります。更新履歴はリポジトリルートのCHANGELOG.mdで管理します。