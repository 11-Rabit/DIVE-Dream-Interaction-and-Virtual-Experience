# DIVE — Dream Interaction & Virtual Experience

DIVE 3.0.2はCHRONICLE、ATLAS、VOLTの機能を一つのChatGPTプラグインにまとめた、ユーザー主導の世界シミュレーション環境です。

## 主な機能

- **CHRONICLE**：物語ターンを1件ずつ不変のTXTとして保存します。RECOVERYで欠落番号を照合し、確認できた記録は欠落が残っても個別にVERIFIEDとして保存します。
- **ATLAS**：世界設定、人物、ルール、出典などの恒久情報を管理します。
- **VOLT**：名前付きスロット、不変の世代バックアップ、比較、分岐、プレビュー付き復元、検証、監査を行います。

通常ターンはATLAS参照とCHRONICLE 1件の保存に限定します。STATE、索引、監査ログへは通常ターンでアクセスしません。VOLTは過去情報の補完が必要な場合だけ読み取り専用で参照します。

## コマンド

トップレベルはHOME、HELP、SAVE、LOAD、BACKUP、RESTORE、VOLT、ATLAS、CHRONICLE、RECOVERY、REWINDの11個です。削除・ゴミ箱、ライブラリ、中断、チュートリアル、シミュレーションの名前・設定・BOOT編集、訂正はHOMEから開きます。詳細は[登録キット](DIVE_ChatGPT_Plugin_Kit/README_最初にお読みください.md)を参照してください。

## 構成

- `DIVE/`：唯一のプラグイン本体、スキル、参照資料、アイコン
- `DIVE_ChatGPT_Plugin_Kit/`：DIVE 3.0.2の登録ZIPと導入資料
- `DOCUMENTATION/`：プロジェクト状態と検証方針
- `VERSION.json`：現行バージョン
- `CHANGELOG.md`：変更履歴

シミュレーションデータはリポジトリ外のユーザー指定領域に置きます。通常保存では`atlas/`と`chronicle/`を使い、VOLTの`volt/`は明示的なバックアップ・復元・管理操作でのみ作成します。旧VOLTのプラグイン定義と登録キットは統合済みのため含めません。旧バックアップデータはプラグイン削除の対象ではありません。

実際の保存・復元が成功したと報告するのは、対象環境でファイルを読み戻し確認できた場合だけです。
