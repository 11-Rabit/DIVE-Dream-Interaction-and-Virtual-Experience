# DIVE登録資料

ChatGPT上のDIVEプラグイン2.4.9と同期した登録資料です。

## 2.4.9の変更
- 通常ターン開始時の参照をATLASと、必要時のみのVOLT（読み取り専用）に限定。
- 直近の出来事は現在の会話を優先し、終了時はCHRONICLEの不変TXTを1件だけ追加・読戻し確認。
- 恒久情報が生じた場合だけATLASを更新。
- 通常ターンではSTATE、索引、journal、監査ログ、resume_capsuleを作成・更新しない。
- `@DIVE RECOVERY` / `DIVE 復旧`と、日本語コマンド別名を追加。
- 旧セーブのindex、journal、audit、STATEは後方互換のため保持し、管理コマンドで必要なときだけ参照。

## パッケージ内容
- `plugin.json`と`.codex-plugin/plugin.json`：プラグイン定義
- `skills/dive-simulation/`：DIVE動作仕様と参照資料
- `assets/dive_icon.png`：アイコン
- `VERSION.json`、`README.md`：バージョンと説明

CHRONICLE、ATLAS、STATEはDIVE内部機能です。VOLTは別の独立プラグインで、保存領域も共有されるとは限りません。VOLT参照は読み取り専用です。履歴はリポジトリルートのCHANGELOG.mdで管理します。
