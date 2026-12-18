# DIVE — Dream Interaction & Virtual Experience

DIVE 4.0.0は、シミュレーション進行を担当するDIVE Skillと、バックアップ・復元を担当するVOLT Skillを一つにまとめた、ユーザー主導の世界シミュレーション環境です。

ChatGPT Plugin Creator上の現行登録版は4.0.2です。リポジトリ内のプラグイン定義、Skill内バージョン表示、登録ZIPは4.0.0のままで、現在の登録版と一致していません。4.0.2で確認した登録内容はCHANGELOG.mdに記録しています。VOLTは同じプラグイン内の独立Skillです。

## 構成要素

- **CHRONICLE**：物語の各ターンを、原文を含む不変のUTF-8 TXTとして保存します。各記録には次ターンへの引き継ぎ情報も付加します。
- **ATLAS**：恒久的な世界設定、人物情報、ルール、出典を管理します。
- **STATE**（Simulation Timeline & Entity-state）：時系列、場面、人物、関係、未解決事項などをまとめる派生情報です。
- **INDEX**（Information Navigation & Data EXplorer）：人物ごとの知識状態を整理する派生情報です。
- **VOLT**：同一プラグイン内の独立Skillとして、スナップショット、バックアップ、復元、世代管理、比較、検証を担当します。

物語ターンの末尾には、NEXT ACTION、CURRENT CONTEXT、ENTITY STATUS、KNOWLEDGE STATE、EXECUTION RULES、RESTRICTIONS、CONTINUITY NOTESを含む「NEXT TURN DIRECTIVE」を作成します。これは毎ターン更新し、原文を置き換えず、同じCHRONICLE記録に付加します。

## 通常ターンのファイル処理

通常ターンではATLASを参照し、直近の出来事は現在の会話を優先します。必要な場合に限りVOLTを読み取り専用で参照します。応答後はCHRONICLEに1件だけ保存して読み戻し確認し、新しい恒久情報がある場合のみATLASを更新します。通常ターンにSTATE、INDEX、監査ログ、journal、別の継続情報ファイルは作成・更新しません。

起動・再開・中断はDIVEの指示で扱います。BOOTや代替の起動設定ファイルは使用しません。

## コマンド

HOME、HELP、SAVE、LOAD、BACKUP、RESTORE、VOLT、ATLAS、CHRONICLE、RECOVERY、REWINDの11個です。日本語別名も同じ機能を実行します。ライブラリ、中断・再開、名前や設定の変更、削除・ゴミ箱、チュートリアル、訂正、分岐管理はHOMEから選択します。

## リポジトリ構成

- DIVE/：DIVEとVOLTの2 Skill、参照資料、プラグイン定義、アイコン
- DIVE_ChatGPT_Plugin_Kit/：登録用ZIPと導入資料
- DOCUMENTATION/：プロジェクト状況と検証情報
- VERSION.json、CHANGELOG.md：バージョン情報と変更履歴

シミュレーションの保存データは、このリポジトリ外のユーザー指定領域に置きます。このリポジトリには既存シミュレーションの履歴データは含まれていません。

過去履歴の移行手順はLAWYER、World Trigger／KUON Astra、WORLD 001／Eien Minatoを対象として記載しています。Pokémonは対象外です。移行元データが実際に利用できる場合に限り、原文・分岐・ターン番号・欠落を確認し、移行案への承認後に実施します。

保存や復元は、対象ファイルを実際に読み戻して確認できた場合にのみ成功と報告します。