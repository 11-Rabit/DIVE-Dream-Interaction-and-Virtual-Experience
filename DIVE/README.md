# DIVE

- **正式名称**：Dream Interaction & Virtual Experience
- **正式名称**：Dream Interaction & Virtual Experience
- **GitHubでの管理開始バージョン**：1.0.0
- **元データのバージョン**：2.0.0

DIVEはシミュレーション本体です。初期設定、ホーム画面、シミュレーションの管理環境を提供します。

## 内部機能

- **CHRONICLE（Conversational History Recording Of Narrative Interactions Continuity Log Engine）**：シミュレーションの進行記録を管理します。各ターンについて、発言や出来事を個別の `.txt` ファイルに保存することを想定しています。ステータス表示だけでは保存の証明になりません。実際に作成されたファイルを開いて確認してください。
- **ATLAS（Archive of Terms, Laws & Source-material）**：シミュレーションの設定や参考資料を整理・管理します。シミュレーション開始時に必要なファイル群を作成し、設定や資料に変更があった場合に該当ファイルを更新します。毎ターンすべてのファイルを作り直すものではありません。

CHRONICLEとATLASはDIVE内部の機能であり、独立したプラグインとしては扱いません。

## 動作確認について

ここに記載した内容は設計上の役割です。実際の環境で動作確認を行い、保存されたファイルなどを確認するまでは、動作済み・検証済みと断定しません。
