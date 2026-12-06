# DIVE登録資料

ChatGPT上のDIVEプラグイン2.3.0と同期した登録資料です。

## 含まれるもの
- plugin.json、.codex-plugin/plugin.json：プラグイン定義と表示情報
- skills/dive-simulation/：DIVE仕様、監査・復旧手順、参照資料
- assets/dive_icon.png：DIVEアイコン
- VERSION.json、README.md：版と説明

DIVEはCHRONICLE、ATLAS、STATEを内部機能として備えます。各ターンのCHRONICLE保存とATLAS更新状況を確認し、30ターンごとにVOLT保存を推奨します。VOLTは独立した外部プラグインです。両者間の受け渡しはDIVE-VOLT-HANDOFF/1.0形式を使います。変更履歴はルートCHANGELOG.mdだけで管理します。

現行ChatGPTプラグインバージョンは2.3.0、GitHub管理開始バージョンは1.0.0、元データ由来バージョンは2.0.0です。実動作は利用環境のファイル操作機能に依存します。

2.3.0ではシミュレーション管理に明示確認付き削除を追加し、ターン間ループバック（検証済み状態の読込→ターン保存→状態更新→次ターンへの反映）を定義しました。