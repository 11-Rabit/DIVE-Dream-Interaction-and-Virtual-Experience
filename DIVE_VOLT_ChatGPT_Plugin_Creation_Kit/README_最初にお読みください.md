# DIVE・VOLT ChatGPTプラグイン作成キット

## 同梱ZIP
- `プラグイン登録用ZIP/DIVE_2.5.2.zip`：現行DIVE（VOLT機能を内蔵）
- `プラグイン登録用ZIP/VOLT_1.3.7.zip`：既存VOLTセーブ互換用のstandalone版

DIVE 2.5.2ではCHRONICLE、ATLAS、STATE、VOLTをDIVE内の機能として扱います。standalone VOLTは旧保存領域との互換用に残しています。既存VOLT保存は自動移動・削除されず、実ファイルがアクセス可能またはユーザー提供済みの場合、DIVEのIMPORT LEGACYで確認後にコピーできます。

## バージョンと通常ターン処理
DIVE 2.5.2の通常ターン開始時はATLASを参照し、直近の出来事は現在の会話を使います。終了時はCHRONICLE recordを1件だけ追加して読戻し確認し、恒久情報がある場合だけATLASを更新します。通常ターンではSTATE、index、journal、audit、VOLTを参照・更新しません。VOLTスナップショットは`DIVE VOLT ...`管理コマンド時のみ扱います。保存抜けが疑われる場合は `@DIVE RECOVERY` / `DIVE 復旧` を使用します。

## パッケージ構成
`DIVE/`と`VOLT/`に本体定義・スキル・参照資料・アイコンを置きます。`DIVE_VOLT_ChatGPT_Plugin_Creation_Kit/`に登録ZIP、Manifest、導入手順があります。シミュレーション保存データはリポジトリ外のユーザー指定保存領域に置かれます。新規simulationは`atlas/`と`chronicle/`を使い、`boot/runtime.json`はライフサイクル機能が必要な場合のみ作成します。`state/`、index、journal、auditは管理操作または旧データ互換のために保持します。

詳細は `説明資料/導入・登録手順.md` を参照してください。変更履歴はリポジトリルートの`CHANGELOG.md`を参照してください。
