# DIVEプロジェクトの状態

## 現行構成

- ChatGPTプラグイン：DIVE 3.0.2（CHRONICLE、ATLAS、VOLTを内蔵）
- 旧standalone VOLTプラグイン、専用登録キット、handoff形式：統合に伴い削除
- プラグイン登録用キット：DIVE一つ

## 主な設計

トップレベルコマンドはHOME、HELP、SAVE、LOAD、BACKUP、RESTORE、VOLT、ATLAS、CHRONICLE、RECOVERY、REWINDです。ライブラリ、中断、削除・ゴミ箱、チュートリアル、シミュレーション名・設定・BOOT編集、訂正はHOMEから開きます。

通常ターンはATLAS参照、CHRONICLEへの単一TXT保存に限定します。VOLTの名前付きslot、世代バックアップ、比較、分岐、復元、検証、監査はDIVE内のVOLTメニューから管理します。

CHRONICLEのrecordは内容と識別情報を読み戻せた場合に個別にVERIFIEDとします。欠落ターンはGAPSに分けて表示し、履歴全体が連続しているとは扱いません。正確な本文が会話に残る欠落のみ確認後に復旧し、復旧不能でも次の一意なターン番号で保存ループを継続します。

## 保存データ保護

リポジトリ内の旧VOLTプラグインソースと登録キットは整理対象ですが、ユーザーのシミュレーション、CHRONICLE、ATLAS、VOLTバックアップデータは削除対象ではありません。プラグイン削除とユーザー保存データ削除を混同しません。

## 検証方針

- DIVEの両プラグイン定義、VERSION.json、登録Manifest、ZIP版数が一致すること。
- 11個のコマンドとHOME配下の管理メニューが登録済みスキルに記載されていること。
- 通常ターン指示にSTATE・VOLT・監査等の追加処理が混入していないこと。
- CHRONICLE recordの個別VERIFIEDとGAPSの併記、RECOVERY後の次ターン継続を確認すること。
- VOLTスナップショットの読戻し、世代保持、復元プレビューと確認を確認すること。
- 実際の保存領域で試していない操作は未検証と報告すること。

元の完全なプラグインZIPを再現したものとは扱わず、確認できた実装とテスト結果だけを記録します。