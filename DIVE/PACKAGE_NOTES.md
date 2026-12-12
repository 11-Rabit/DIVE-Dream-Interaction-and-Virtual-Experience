# DIVE登録資料

ChatGPT上のDIVEプラグイン2.5.2と同期した登録資料です。

## 2.5.2の変更
- VOLTの名前付きslot、不変snapshot世代、比較、分岐、確認付き復元、検証、監査、復旧をDIVE内部機能へ統合。
- 通常ターンはATLAS参照とCHRONICLE 1件保存のみ。通常ターンでVOLT領域を参照・変更しない。
- standalone VOLTの保存領域を削除・移動せず、ユーザー確認後のコピー取込に対応。
- `DIVE VOLT ...`英語コマンドと日本語別名を追加。

## 維持する2.4.9の変更
- 通常ターン開始時の参照をATLASに限定。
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

CHRONICLE、ATLAS、STATE、VOLTはDIVE内部機能です。互換用standalone VOLT 1.3.7とその保存領域は残り、DIVEの内蔵保存場所へ自動的には移動しません。取り込みはプレビューと明示確認が必要です。履歴はリポジトリルートのCHANGELOG.mdで管理します。
