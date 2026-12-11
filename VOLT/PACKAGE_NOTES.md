# VOLT登録資料

ChatGPT上のVOLTプラグイン1.3.7と同期した登録資料です。VOLTはDIVEから独立しています。

## DIVE 2.4.9との連携
DIVEは通常ターンごとにCHRONICLE TXTを1件だけ追加し、index、journal、audit、STATE、resume_capsuleは通常ターンに作成・更新しません。VOLTはhandoffでこれらが`MISSING`または`UNKNOWN`でも、それだけを理由にSAVEを拒否しません。実在するCHRONICLE参照、ギャップ・重複・保留状態、ATLAS改訂を検証し、未確認項目はMISSING/UNKNOWNまたはomissionとして保持します。BOOT/runtimeも任意です。VOLTはDIVEから独立した保存先と不変世代を維持します。

## 既存機能
名前付きスロット、不変世代、復元プレビューと明示承認、復旧、分岐、比較、整合性監査、読み取り専用CONTINUITY READを維持します。DIVEとの受け渡しには共通の`DIVE-VOLT-HANDOFF/1.0`スキーマを使います。

1.3.7は連携互換性の更新です。VOLTの管理開始版は1.0.0、元データ由来版は1.1.0です。
