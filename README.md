# DIVE・VOLT

DIVEとVOLTを独立して管理するリポジトリです。DIVEはシミュレーション環境、VOLTはDIVEから独立した外部セーブ・ロード・タイムライン管理システムです。

## システム構成

- **DIVE — Dream Interaction & Virtual Experience**：保存先診断、シミュレーションの作成・継続・復元可能な削除、訂正、履歴からの分岐再開を担う本体です。
- **CHRONICLE — Conversational History Recording Of Narrative Interactions Continuity Log Engine**：DIVE内部のターン記録機能です。
- **ATLAS — Archive of Terms, Laws & Source-material**：DIVE内部の設定・資料管理機能です。
- **VOLT — Virtual Operational Log & Timeline**：DIVEから独立した外部セーブ・ロード・タイムライン管理システムです。

CHRONICLEとATLASはDIVE内部の機能で、独立プラグインではありません。DIVEとVOLTは別々のプラグインとして管理します。

## バージョン

| システム | 現行ChatGPTプラグインバージョン | 管理開始バージョン | 元データの由来バージョン |
|---|---:|---:|---:|
| DIVE | 2.4.7 | 1.0.0 | 2.0.0 |
| VOLT | 1.3.6 | 1.0.0 | 1.1.0 |

管理開始バージョンは、このリポジトリで新しい履歴を始めた時点の番号です。現行ChatGPTプラグインバージョンや元データの由来バージョンとは区別します。過去の履歴はルートのCHANGELOG.mdに記録します。

## 毎ターンの継続性プロトコル

初回はATLASを読み、必要な場合だけVOLTを読み取り専用で参照し、Turn 1をCHRONICLEへ1件保存・読戻し確認します。通常ターンはATLASと必要時のみVOLTを参照し、直近の出来事は現在の会話を優先します。終了時はCHRONICLEに1件だけ追加し、恒久情報が生じた場合だけATLASを更新します。通常ターンではCHRONICLE全件、STATE、索引、journal、監査ログを読み込まず、新規STATE・索引・journal・監査ログも作成しません。既存の保存形式は後方互換のため保持します。VOLTは読み取り専用で現在状態を復元・変更しません。
## フォルダ構成

- DIVE/：DIVE本体、スキル、アイコン、登録資料。通常ターン仕様は`skills/dive-simulation/SKILL.md`、保存モデルは`skills/dive-simulation/references/`に収録
- VOLT/：VOLT本体、スキル、アイコン、登録資料
- DOCUMENTATION/：プロジェクト全体の状態・由来情報・運用資料
- DIVE_VOLT_ChatGPT_Plugin_Creation_Kit/：個別登録用ZIP、Manifest、導入手順
- README.md：リポジトリ概要
- VERSION.json：DIVE・VOLTの現行バージョン一覧
- CHANGELOG.md：唯一の変更履歴

各プラグインの登録用ZIPには、そのプラグインの定義、表示設定、スキル、参照資料、アイコン、説明資料を収録します。シミュレーション保存先はリポジトリとは別のユーザー指定領域です。新規形式は`atlas/`と`chronicle/`を基本とし、`boot/runtime.json`、`state/`、index、journal、auditはライフサイクル管理や後方互換で必要な場合に限って扱います。VOLTデータは独立領域に置きます。DIVEとVOLTは別々に登録してください。

## 動作確認について

現在のファイル群は入手できた資料を基に再構成したものです。元の完全なプラグインZIPの複製ではありません。登録キットの構成確認とプラグインの実動作確認は別です。保存や復元の成功は、対象環境で実際のファイルを確認するまで断定しません。


## プラグイン間の受け渡し
DIVEとVOLTは DIVE-VOLT-HANDOFF/1.0 の共通JSON形式で監査情報を受け渡します。共通スキーマは両プラグインの参照資料に同一内容で収録します。
