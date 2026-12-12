# DIVE・VOLT

DIVEにCHRONICLE、ATLAS、VOLTを内蔵するシミュレーション環境です。従来のstandalone VOLTプラグインと保存領域は既存データ互換のため保持しています。

## システム構成

- **DIVE — Dream Interaction & Virtual Experience**：保存先診断、シミュレーションの作成・継続・復元可能な削除、訂正、履歴からの分岐再開を担う本体です。
- **CHRONICLE — Conversational History Recording Of Narrative Interactions Continuity Log Engine**：DIVE内部のターン記録機能です。
- **ATLAS — Archive of Terms, Laws & Source-material**：DIVE内部の設定・資料管理機能です。
- **VOLT — Virtual Operational Log & Timeline**：DIVE内蔵の名前付きスロット、不変スナップショット世代、比較、分岐、復元、検証、監査機能です。

CHRONICLE、ATLAS、VOLTはDIVEの内部機能です。standalone VOLT 1.3.7は互換目的で残し、既存保存を自動移動・削除しません。

## バージョン

| システム | 現行ChatGPTプラグインバージョン | 管理開始バージョン | 元データの由来バージョン |
|---|---:|---:|---:|
| DIVE | 2.5.2 | 1.0.0 | 2.0.0 |
| VOLT | 1.3.7 | 1.0.0 | 1.1.0 |

管理開始バージョンは、このリポジトリで新しい履歴を始めた時点の番号です。現行ChatGPTプラグインバージョンや元データの由来バージョンとは区別します。過去の履歴はルートのCHANGELOG.mdに記録します。

## 毎ターンの継続性プロトコル

初回はATLASを読み、Turn 1をCHRONICLEへ1件保存・読戻し確認します。通常ターンはATLASを参照し、直近の出来事は現在の会話を優先します。終了時はCHRONICLEに1件だけ追加し、恒久情報が生じた場合だけATLASを更新します。通常ターンではCHRONICLE全件、STATE、索引、journal、監査ログ、VOLTを読み込まず、新規STATE・索引・journal・監査ログ・VOLT snapshotも作成しません。VOLT管理は明示コマンドでのみ実行します。既存のstandalone VOLT保存はプレビュー・確認後にコピー取り込みできます。
## フォルダ構成

- DIVE/：DIVE本体、スキル、アイコン、登録資料。通常ターン仕様は`skills/dive-simulation/SKILL.md`、保存モデルは`skills/dive-simulation/references/`に収録
- VOLT/：互換用standalone VOLT本体、スキル、アイコン、登録資料
- DOCUMENTATION/：プロジェクト全体の状態・由来情報・運用資料
- DIVE_VOLT_ChatGPT_Plugin_Creation_Kit/：個別登録用ZIP、Manifest、導入手順
- README.md：リポジトリ概要
- VERSION.json：DIVE・VOLTの現行バージョン一覧
- CHANGELOG.md：唯一の変更履歴

登録用ZIPにはプラグイン定義、スキル、参照資料、アイコン、説明資料を収録します。シミュレーション保存先はリポジトリとは別のユーザー指定領域です。新規形式は`atlas/`と`chronicle/`を基本とし、`volt/`は明示的なVOLT管理コマンド時のみ作成します。`boot/runtime.json`、`state/`、index、journal、auditはライフサイクル管理や後方互換で必要な場合に限って扱います。VOLT統合に伴いDIVEプラグインのみを更新します。

## 動作確認について

現在のファイル群は入手できた資料を基に再構成したものです。元の完全なプラグインZIPの複製ではありません。登録キットの構成確認とプラグインの実動作確認は別です。保存や復元の成功は、対象環境で実際のファイルを確認するまで断定しません。


## 旧VOLTとの互換
DIVE 2.5.2はVOLT機能を内蔵します。既存standalone VOLT 1.3.7との受け渡しが必要な場合に限り、`DIVE-VOLT-HANDOFF/1.0`のJSON形式を使用します。内蔵機能のスナップショット管理にはhandoffは不要です。
