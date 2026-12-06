# DIVE Data Models

## Simulation layout

`SIMULATIONS/<simulation_id>_<slug>/{boot,atlas,chronicle,state}/`
VOLT remains in independent storage, never inside a simulation root.

## Boot runtime status

boot/runtime.json is a small operational marker separate from world facts. Fields: schema_version, simulation_id, active_branch_id, runtime_status (STARTING, ACTIVE, or PAUSED), first_turn_status (PENDING, VERIFIED, or ERROR), first_turn_id (1 for a new simulation), revision, updated_at, paused_at_turn (nullable), paused_at (nullable). Update it only after verifying the relevant CHRONICLE state, then read it back. It does not replace CHRONICLE or STATE. Existing simulations without this file remain readable; display runtime status as UNKNOWN until confirmed.
## ターンごとの確認ログ

chronicle/turn_audit.jsonlは不変のターン記録とは別に保管する追記専用の運用ログです。1行にsimulation_id、branch_id、turn_id、CHRONICLE記録と索引の検証結果、ATLAS処理結果と確認済み改訂番号、STATE状態、確認時刻、VOLT推奨の有無、source_state_as_of_turn、結果state_as_of_turn、loopback_status（CLOSED / OPEN / UNKNOWN / SESSION ONLY）を記録します。読み戻しと重複防止を行い、過去のログがない場合にATLAS更新成功を推測しません。
## CHRONICLE record

One immutable UTF-8 TXT per turn: `chronicle_turn_000001_v001.txt`.
Required: simulation ID, branch ID, turn ID, timezone-aware timestamp, exact user input, exact assistant response, events, state changes, provenance, turn-end state, next turn ID, capture/write status.

## Turn transaction journal

Fields: `transaction_id`, `idempotency_key`, `simulation_id`, `branch_id`, `turn_id`, `staging_path`, `final_path`, `stage`, `expected_length`, `digest` (only if actually computed), `created_at`, `updated_at`, `last_error`.
Stages: `PREPARED`, `WRITING`, `FILE_VERIFIED`, `INDEX_COMMITTED`, `COMPLETE`, `ERROR`.
The journal is recoverable and idempotent. Committed turn TXT files are immutable.

## CHRONICLE index

Each entry: `turn_id`, `branch_id`, `path`, `status`, `verified_at`, optional computed `digest`. Index update occurs only after final TXT readback verification.

## STATE projection

`state/current_state.json` and optionally `state/current_state.md`.
Fields: `schema_version`, `simulation_id`, `branch_id`, `as_of_turn`, `updated_at`, `source_chronicle_records[]`, `atlas_revisions[]`, `world_time`, `current_scene`, `locations[]`, `characters[]`, `active_events[]`, `open_decisions[]`, `unresolved_conflicts[]`, `warnings[]`.
Character fields are sparse and evidence-based. Keep objective facts separate from character knowledge. Every material value includes provenance and certainty. UNKNOWN remains explicit.

## Status rules

- CHRONICLE SUCCESS only after final record and index readback verification.
- STATE CURRENT only when its source turn and ATLAS revisions match verified sources; otherwise STALE.
- ATLAS UPDATED / NOT REQUIRED / ERROR.
- Audit is read-only unless repair is explicitly requested.


新規シミュレーションはruntime_status=STARTING、first_turn_status=PENDINGで初期化します。Turn 1のCHRONICLE記録・索引、必要なATLAS処理、STATE、監査行の読み戻し確認が完了した後だけ、first_turn_status=VERIFIEDおよびruntime_status=ACTIVEに更新します。