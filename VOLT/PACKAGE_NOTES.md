# VOLT登録資料

ChatGPT上のVOLTプラグイン1.3.6と同期した登録資料です。VOLTはDIVEから独立しています。

## 含まれるもの
- plugin.json、.codex-plugin/plugin.json：プラグイン定義と表示情報
- skills/volt/：VOLT仕様、復元・監査・復旧手順、データモデル、共通ハンドオフスキーマ
- references/data_model.md：互換参照資料
- assets/volt_icon.png：VOLTアイコン
- VERSION.json、README.md：版と説明

DIVEからの受け渡しにはDIVE-VOLT-HANDOFF/1.0を使用します。VOLTは受け渡し内容を検証し、可能な場合は参照先の本体ファイルも独立して確認します。変更履歴はルートCHANGELOG.mdだけで管理します。

VOLTは名前付きスロットに不変世代を保持し、ロード時に対象セーブの概要と復元プレビューを表示します。

現行ChatGPTプラグインバージョンは1.3.6、GitHub管理開始バージョンは1.0.0、元データ由来バージョンは1.1.0です。実動作は利用環境のファイル操作機能に依存します。


1.3.6では過去の人物・設定・関係性を最新検証済みスナップショットから読む、読み取り専用CONTINUITY READを追加しました。参照元識別子と整合性状態を返し、LOAD/RESTOREやDIVEデータの変更は行いません。
