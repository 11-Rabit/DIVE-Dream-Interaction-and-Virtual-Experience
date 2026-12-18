# DIVE 4.0.0 package notes

# DIVE登録資料

ChatGPT上のDIVEプラグイン4.0.0と同期する登録資料です。

## 4.0.0の変更
- BOOTを完全に廃止。起動・再開・中断はDIVEの手順で扱い、代替コンポーネントやファイルは追加しない。
- VOLTを同一プラグイン内の独立Skillとして追加。単一プラグインにDIVE/VOLTの2 Skillを収録。
- 各物語ターンのNEXT TURN DIRECTIVEをCHRONICLE原文記録に付随させ、同一TXTへ保存。
- STATE/INDEXを派生情報として定義し、通常ターンの追加ファイル読み書きを禁止。
- DIVEとVOLTのSkill選択はホスト依存。Skill間の直接呼び出しは保証しない。
- 実際のシミュレーション履歴の移行はユーザーデータが利用可能な環境で個別確認し、原文保持・重複排除・旧新ID対応をプレビューしてから行う。

## 3.0.2の変更（履歴）
- DIVEのトップレベルコマンドをHOME、HELP、SAVE、LOAD、BACKUP、RESTORE、VOLT、ATLAS、CHRONICLE、RECOVERY、REWINDの11個に整理。
- ライブラリ、中断、削除・ゴミ箱、シミュレーション名・設定編集、チュートリアル、訂正をHOME配下に集約。
- VOLTのslot、世代snapshot、比較、分岐、復元、検証、監査、復旧をDIVE内蔵メニューへ統合。
- CHRONICLE RECOVERYを保存ループ復旧へ整理。記録ごとのVERIFIEDと、欠落GAPSを別に表示。
- ChatGPT、登録ZIP、GitHubのDIVE定義を3.0.2へ同期。

## 維持する以前の機能
- 通常ターン開始時の参照をATLASに限定。
- 直近の出来事は現在の会話を優先し、終了時はCHRONICLEの不変TXTを1件だけ追加・読戻し確認。
- 恒久情報が生じた場合だけATLASを更新。
- 通常ターンではSTATE、INDEX、journal、監査ログ、別ファイルの継続情報を作成・更新しない。NEXT TURN DIRECTIVEは同じCHRONICLE TXTに含める。
- `@DIVE RECOVERY` / `DIVE 復旧`と、日本語コマンド別名を追加。
- 旧セーブのindex、journal、audit、STATEは後方互換のため保持し、管理コマンドで必要なときだけ参照。

## パッケージ内容
- `plugin.json`と`.codex-plugin/plugin.json`：プラグイン定義
- `skills/dive-simulation/`：DIVE動作仕様と参照資料
- `assets/dive_icon.png`：アイコン
- `VERSION.json`、`README.md`：バージョンと説明

CHRONICLE、ATLAS、STATE、VOLTはDIVE内部機能です。旧VOLTプラグインを削除しても、ユーザーの保存データは対象外として保持します。ユーザー提供またはアクセス可能な旧snapshotだけをプレビュー・確認後に取り込みます。履歴はリポジトリルートのCHANGELOG.mdで管理します。
