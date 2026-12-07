# DIVE Data Models

## Simulation layout

`SIMULATIONS/<simulation_id>_<slug>/{boot,atlas,chronicle,state}/`; branch manifests live under `branches/`, and recoverable soft-deleted simulations under a sibling `.dive-trash/` directory inside the same DIVE storage root.
VOLT remains in independent storage, never inside a simulation root.

## Boot runtime status

boot/runtime.json is a small operational marker separate from world facts. Fields: schema_version, simulation_id, active_branch_id, save_mode (AUTO_PERSISTENT by default or SESSION_ONLY by explicit user choice), runtime_status (STARTING, ACTIVE, or PAUSED), first_turn_status (PENDING, VERIFIED, or ERROR), first_turn_id (1 for a new simulation), revision, updated_at, paused_at_turn (nullable), paused_at (nullable). Update it only after verifying the relevant CHRONICLE state, then read it back. It does not replace CHRONICLE or STATE. Existing simulations without this file remain readable; display runtime status as UNKNOWN until confirmed.
## ターンごとの確認ログ

chronicle/turn_audit.jsonlは不変のターン記録とは別に保管する追記専用の運用ログです。1行にsimulation_id、branch_id、turn_id、CHRONICLE記録と索引の検証結果、ATLAS処理結果と確認済み改訂番号、STATE状態、確認時刻、VOLT推奨の有無、source_state_as_of_turn、結果state_as_of_turn、loopback_status、auto_save_status（VERIFIED / FAILED / SESSION ONLY / NOT A STORY TURN）、correction_ids[]（CLOSED / OPEN / UNKNOWN / SESSION ONLY）を記録します。読み戻しと重複防止を行い、過去のログがない場合にATLAS更新成功を推測しません。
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
Fields: `schema_version`, `simulation_id`, `branch_id`, `as_of_turn`, `updated_at`, `source_chronicle_records[]`, `atlas_revisions[]`, `world_time`, `current_scene`, `locations[]`, `characters[]`, `active_events[]`, `open_decisions[]`, `unresolved_conflicts[]`, `warnings[]`, `resume_capsule` (compact verified scene, unresolved threads, expected next turn, `next_turn_directive`, and authoritative source references for recovery).
Character fields are sparse and evidence-based. Keep objective facts separate from character knowledge. Every material value includes provenance and certainty. UNKNOWN remains explicit.

## Status rules

- CHRONICLE SUCCESS only after final record and index readback verification.
- STATE CURRENT only when its source turn and ATLAS revisions match verified sources; otherwise STALE.
- ATLAS UPDATED / NOT REQUIRED / ERROR.
- Audit is read-only unless repair is explicitly requested.


新規シミュレーションはruntime_status=STARTING、first_turn_status=PENDINGで初期化します。Turn 1のCHRONICLE記録・索引、必要なATLAS処理、STATE、監査行の読み戻し確認が完了した後だけ、first_turn_status=VERIFIEDおよびruntime_status=ACTIVEに更新します。
## Branch manifest

`branches/<branch_id>.json` records schema_version, simulation_id, branch_id, parent_branch_id (nullable), fork_turn_id (nullable), inherited_chronicle_index_reference, base_atlas_snapshot_reference/revision, correction_ledger_reference, state_snapshot_reference, created_at, branch_status (CREATING / READY / PENDING), and status. Stage and verify the manifest and STATE before switching active_branch_id. A fork is valid only when inherited source references and the historical ATLAS/correction snapshot are verifiable. Parent CHRONICLE records remain immutable; child records start at fork_turn_id + 1.

## Correction ledger

`chronicle/corrections.jsonl` is append-only. Entries carry correction_id, simulation_id, branch_id, target_turn_id, effective_from_turn, original_record_reference, user_correction, scope, confirmed_at, and status. Never edit or replace the original CHRONICLE TXT.

## Recoverable deletion

`.dive-trash/<trash_id>/` holds the moved simulation root plus `trash_manifest.json` with simulation_id, original_relative_path, deleted_at, and move verification. Restore reuses the original path only when unoccupied. Permanent purge requires a preview and exact confirmation; no automatic retention purge.

## Read-only VOLT continuity reference
A continuity result is historical context, not persisted DIVE state. Preserve save_id, slot_id, generation, branch_id, last_included_turn, and integrity_status with extracted facts. Mark missing/conflicting facts UNKNOWN/WARNING. Never use this result to restore or rewrite DIVE STATE, CHRONICLE, or ATLAS.
