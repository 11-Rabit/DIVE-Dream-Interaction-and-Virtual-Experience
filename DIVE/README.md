# DIVE

- **正式名称**：Dream Interaction & Virtual Experience
- **現行ChatGPTプラグインバージョン**：3.0.2
- **GitHub管理開始バージョン**：1.0.0
- **元データの由来バージョン**：2.0.0

DIVEは、ユーザー主導の世界シミュレーション環境です。初回設定、ホーム画面、シミュレーションの作成・継続、状態の再構成と整合性監査を担います。動作は利用可能なファイル操作機能に依存し、バックグラウンドでは実行されません。

## コマンド

トップレベルコマンドはHOME、HELP、SAVE、LOAD、BACKUP、RESTORE、VOLT、ATLAS、CHRONICLE、RECOVERY、REWINDの11個です。シミュレーション管理、ライブラリ、中断、削除・ゴミ箱、設定・BOOT編集、チュートリアル、訂正、保存先診断はHOMEのメニューから開きます。BACKUPはVOLT SAVE、RESTOREはVOLT LOADです。VOLT、ATLAS、CHRONICLEはそれぞれ状態確認・操作用のメニューを開きます。

## チャット上の疑似UI

HOMEから新規作成、再開、ライブラリ、中断、削除・ゴミ箱、名前・設定・BOOT編集、チュートリアルなどへ進めます。通常ターンはATLASを参照し、直近の出来事は現在の会話を優先します。終了時はCHRONICLEを1件だけ追加・読戻し確認し、恒久情報がある場合のみATLASを更新します。VOLTのバックアップ・復元は明示操作時のみ実行します。通常ターンでSTATE同期、索引、journal、監査ログを行わず、VOLTは過去情報の補完が必要な場合に限り読み取り専用で参照します。保存抜けはRECOVERYで点検・復旧し、欠落ターンを正確に復元できない場合も他の記録はVERIFIEDで保存し、GAPSを明記します。
## 毎ターンの継続性プロトコル

新規起動ではATLASを読み、初回場面を1件のCHRONICLE recordに保存・読戻し確認します。次のターンでも同じ手順を適用します。VOLTはバックアップや復元などの明示操作時のみ使います。
## 内部機能

- **CHRONICLE（Conversational History Recording Of Narrative Interactions Continuity Log Engine）**：シミュレーションの各ターンを不変のUTF-8 TXT 1件に記録します。通常保存で重複索引やtransaction journalを作成せず、復旧時は会話に残る正確な文面を確認します。旧データ内の索引・journalは互換のため保持します。
- **ATLAS（Archive of Terms, Laws & Source-material）**：世界設定、人物、ルール、出典、未解決事項などの永続情報を管理します。
- **STATE**：必要な管理操作でCHRONICLEとATLASから再構成する任意の現在状態投影です。通常ターンでは生成・更新しません。
- **VOLT**：名前付きslot、immutable snapshot世代、比較、分岐、承認付き復元、検証、監査を行う内蔵機能です。通常ターンではアクセスしません。

CHRONICLE、ATLAS、VOLTはすべてDIVEプラグイン内の機能です。以前のVOLTプラグインを削除しても、そこに作られたユーザーのバックアップデータは削除しません。旧データの取り込みは、ファイルが提供またはアクセス可能な場合に限ります。

## フォルダ構成

- `plugin.json` / `.codex-plugin/plugin.json`：登録版、表示情報、機能指示
- `skills/dive-simulation/SKILL.md`：会話とコマンドの動作仕様
- `skills/dive-simulation/references/`：保存モデル、アーキテクチャ、スナップショット仕様
- `assets/`：プラグインアイコン
- `VERSION.json` / `PACKAGE_NOTES.md`：版情報と登録資料メモ

実際のsimulation storageは別のユーザー指定保存領域です。通常は`atlas/`と`chronicle/`を使い、`boot/runtime.json`と`volt/`は各管理操作で必要な場合のみ作成します。`state/`やlegacyのindex・journal・auditは管理操作または既存データでのみ使用します。リポジトリ内に実シミュレーションデータはありません。

## CHRONICLEの状態表示

RECOVERYでは保存済みの最新ターンと欠落番号を確認します。確認できた各記録は欠落があっても`VERIFIED`として保存できます。履歴が連続しているとは表示せず、欠落番号を`GAPS`として併記します。次ターンの保存ループはこのスキルの常設指示に従って継続します。

## 保存と検証

書き込みと読み戻し検証が実際に行われるまで、保存・復旧・監査を成功とは報告しません。永続ストレージの利用可否は対象環境によります。更新履歴はリポジトリルートのCHANGELOG.mdで管理します。
