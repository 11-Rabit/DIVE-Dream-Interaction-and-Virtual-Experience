# DIVE ChatGPTプラグイン登録キット

## 同梱ZIP
- `プラグイン登録用ZIP/DIVE_3.0.2.zip`：唯一のDIVEプラグイン（CHRONICLE、ATLAS、VOLT内蔵）

DIVE 3.0.2ではCHRONICLE、ATLAS、STATE、VOLTを一つのプラグインにまとめています。旧standalone VOLTプラグインと登録キットは統合後に削除します。ユーザーの既存VOLTバックアップデータはプラグイン削除の対象ではありません。

## バージョンと通常ターン処理
DIVE 3.0.2のトップレベルコマンドはHOME、HELP、SAVE、LOAD、BACKUP、RESTORE、VOLT、ATLAS、CHRONICLE、RECOVERY、REWINDです。通常ターンはATLAS参照とCHRONICLE record 1件の保存・読戻しに限定します。欠落ターンはRECOVERYで照合し、正確な本文が残らない場合はGAPSとして示し、ほかの検証済み記録の保存は継続します。

## パッケージ構成
プラグイン本体は`DIVE/`、登録キットはこのフォルダです。シミュレーション保存データはリポジトリ外のユーザー指定保存領域に置きます。通常ターンは`atlas/`と`chronicle/`を使い、`volt/`、`boot/runtime.json`は明示的な管理操作でのみ利用します。

詳細は `説明資料/導入・登録手順.md` を参照してください。変更履歴はリポジトリルートの`CHANGELOG.md`を参照してください。
