# DIVE — Dream Interaction & Virtual Experience

DIVE 4.1.0は、会話型シミュレーションの進行と継続性を支援するChatGPTプラグインです。配布パッケージは一つで、シミュレーション進行を扱うDIVE Skillと、明示的なバックアップ・復元を扱うVOLT Skillを収録しています。ChatGPT側のSkill選択はリクエストに応じて行われます。

## 構成要素

- **DIVE — Dream Interaction & Virtual Experience**：シミュレーションの開始、進行、再開、中断、各管理メニューを扱う本体。
- **ATLAS — Archive of Terms, Laws & Source-material**：現在有効な人物・世界・組織の設定を簡潔にまとめる1ファイル。
- **INDEX — Information Navigation & Data EXplorer**：重要語句・前提・会話・イベントの概要とCHRONICLEターン番号を載せる1ファイルの目次。
- **CHRONICLE — Conversational History Recording Of Narrative Interactions Continuity Log Engine**：実際の会話・物語をターンごとに記録する原文資料。明示的な訂正では対象記録を更新できます。
- **NEXT TURN DIRECTIVE**：次の物語ターンへ引き継ぐ状況、次の処理、ルール、制限、未完了事項。CHRONICLEの原文欄とは分けて記録します。
- **STATE — Simulation Timeline & Entity-state**：必要な管理操作で使う再生成可能な状態情報。
- **VOLT — Virtual Operational Log & Timeline**：明示的な操作時にバックアップ、復元、世代管理、比較、検証を扱う独立Skill。VOLTスナップショットの世代は不変です。

## 物語ターンの情報確認

ターン開始時はATLASとINDEXを各1ファイル読み、CHRONICLEの直近10ターンも確認します。入力に関連する情報をINDEXで検索し、該当ターンのCHRONICLE原文を開いてから回答します。INDEXの概要だけを根拠にしません。

ターン終了時は、必要な設定がある場合だけATLASを更新し、新しい重要情報がある場合だけINDEXを更新します。今回の会話をCHRONICLEに保存し、読み戻して確認します。編集履歴用のファイルは作りません。CHRONICLEの原文の修正は、ユーザーが依頼または確認した場合に対象を示して行います。

既存CHRONICLEからINDEXを初期構築する機能は、HOMEのINDEXメニューから実行します。全記録を実際に読めた範囲だけを完了として報告します。

## コマンド

HOME、HELP、SAVE、LOAD、BACKUP、RESTORE、VOLT、ATLAS、CHRONICLE、RECOVERY、REWINDの11個です。日本語別名は同じ機能を実行します。INDEXの検索・初期設定など追加の管理機能はHOMEから選択します。

## リポジトリ構成

- `DIVE/`：プラグイン定義、2つのSkill、参照資料、アイコン、パッケージ説明。
- `DIVE_ChatGPT_Plugin_Kit/`：第三者向けの登録ZIP、登録手順、キット情報。
- `DOCUMENTATION/`：プロジェクトの設計・検証資料。
- `VERSION.json`、`CHANGELOG.md`：現在の版数と確認済みの変更履歴。

このリポジトリと登録ZIPには、個人のシミュレーション履歴やユーザー固有のシミュレーション名は含まれません。既存データを新しい構成へ移す場合は、利用者が用意した記録を確認し、移行対象と不足を提示してから実施します。
