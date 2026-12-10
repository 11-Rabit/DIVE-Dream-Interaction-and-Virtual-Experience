# DIVE・VOLT ChatGPTプラグイン作成キット

## 同梱ZIP
- `プラグイン登録用ZIP/DIVE_2.4.9.zip`：DIVE
- `プラグイン登録用ZIP/VOLT_1.3.6.zip`：VOLT

DIVEとVOLTは別々に登録する独立プラグインです。CHRONICLE、ATLAS、STATEはDIVE内部の機能です。

## バージョンと通常ターン処理
DIVE 2.4.9では通常ターンの開始時にATLASを参照し、過去情報が必要な場合だけVOLTを読み取り専用で参照します。ターン終了時はCHRONICLE recordを1件だけ追加して読戻し確認し、恒久情報がある場合だけATLASを更新します。STATE、index、journal、auditは通常ターンでは作成・更新しません。保存抜けが疑われる場合は `@DIVE RECOVERY` / `DIVE 復旧` で内容を確認します。

## パッケージ構成
`DIVE/`と`VOLT/`に本体定義・スキル・参照資料・アイコンを置きます。`DIVE_VOLT_ChatGPT_Plugin_Creation_Kit/`に登録ZIP、Manifest、導入手順があります。シミュレーション保存データはリポジトリ外のユーザー指定保存領域に置かれます。新規simulationは`atlas/`と`chronicle/`を使い、`boot/runtime.json`はライフサイクル機能が必要な場合のみ作成します。`state/`、index、journal、auditは管理操作または旧データ互換のために保持します。

詳細は `説明資料/導入・登録手順.md` を参照してください。変更履歴はリポジトリルートの`CHANGELOG.md`を参照してください。
