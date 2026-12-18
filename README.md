# DIVE — Dream Interaction & Virtual Experience

DIVE 4.0.2は、会話型シミュレーションの進行と継続性を支援するChatGPTプラグインです。配布パッケージは一つで、シミュレーション進行を扱うDIVE Skillと、明示的なバックアップ・復元を扱うVOLT Skillを収録しています。ChatGPT側のSkill選択はリクエストに応じて行われます。

## 構成要素

- **DIVE — Dream Interaction & Virtual Experience**：シミュレーションの開始、進行、再開、中断、各管理メニューを扱う本体。
- **ATLAS — Archive of Terms, Laws & Source-material**：恒久的な世界設定、人物情報、ルール、出典を管理する正本。
- **CHRONICLE — Conversational History Recording Of Narrative Interactions Continuity Log Engine**：各ターンの原文記録と引き継ぎ情報を保存する履歴。
- **STATE — Simulation Timeline & Entity-state**：時系列、場面、人物、関係、未解決事項を示す再生成可能な状態情報。
- **INDEX — Information Navigation & Data EXplorer**：人物ごとの知識状態を示す再生成可能な索引。
- **VOLT — Virtual Operational Log & Timeline**：明示的な操作時にスナップショット、バックアップ、復元、世代管理、比較、検証を扱う独立Skill。
- **NEXT TURN DIRECTIVE**：次の物語ターンへ引き継ぐ7項目（NEXT ACTION、CURRENT CONTEXT、ENTITY STATUS、KNOWLEDGE STATE、EXECUTION RULES、RESTRICTIONS、CONTINUITY NOTES）。各CHRONICLE記録に付随し、原文を置き換えません。

## 通常ターンのファイル処理

開始時はATLASを参照し、直近の出来事は会話の文脈を優先します。過去情報の補完が必要な場合だけVOLTを読み取り専用で参照します。応答後はCHRONICLEに1件を追加して読み戻し確認し、新たな恒久情報がある場合だけATLASを更新します。通常ターンにSTATE、INDEX、監査ログ、別の継続情報ファイルは作成・更新しません。

起動・再開・中断はDIVEの指示で扱います。BOOTは廃止済みで、代替の起動ファイルはありません。

## コマンド

HOME、HELP、SAVE、LOAD、BACKUP、RESTORE、VOLT、ATLAS、CHRONICLE、RECOVERY、REWINDの11個です。日本語別名は同じ機能を実行します。追加の管理機能はHOMEまたは各メニューから選択します。

## リポジトリ構成

- `DIVE/`：プラグイン定義、2つのSkill、参照資料、アイコン、パッケージ説明。
- `DIVE_ChatGPT_Plugin_Kit/`：第三者向けの登録ZIP、登録手順、キット情報。
- `DOCUMENTATION/`：プロジェクトの設計・検証資料。
- `VERSION.json`、`CHANGELOG.md`：現在の版数と確認済みの変更履歴。

このリポジトリと登録ZIPには、個人のシミュレーション履歴やユーザー固有のシミュレーション名は含まれません。既存データの移行を行う場合は、利用者が用意した記録を対象に内容と欠落を確認し、移行内容を提示してから実施します。
