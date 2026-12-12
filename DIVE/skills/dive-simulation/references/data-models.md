# DIVE Data Models

## Simulation layout

New simulation data uses `SIMULATIONS/<simulation_id>_<slug>/atlas/` and `chronicle/` as its normal-turn storage. A small `boot/runtime.json` may be created for lifecycle commands; `state/` is optional management/legacy data and is not written during normal turns. Branch manifests are created only when an explicit branch operation needs them. Recoverable soft-deleted simulations use a sibling `.dive-trash/` directory inside the same DIVE storage root.
VOLT is a DIVE-managed optional module at `volt/`, created only by explicit backup/restore menu operations. Existing user snapshots are not deleted by removing the old standalone plugin. An exported legacy snapshot can be imported into this directory only after preview and explicit confirmation.

## Integrated VOLT snapshots

`volt/manifest.json` indexes named slots and immutable generations for the simulation. Each slot records slot_id, display_name, simulation_id, branch_id, ordered save_ids, latest_save_id, latest_generation, updated_at, and integrity_status. Snapshot files use `volt/snapshots/<save_id>.json` and include save_id, slot_id, generation, simulation_id, branch_id, parent_save_id, created_at, last contiguous verified CHRONICLE turn, ATLAS revisions, only source revisions actually checked, a complete restorable source payload (or a verified full-base/delta dependency set), validation summary, omissions, and a concise verified summary. Never fabricate missing STATE/BOOT revisions. Snapshot payloads are intentionally stored only for explicit VOLT saves, never per ordinary turn.

`volt/operations.jsonl` is append-only management data and is written only for explicit VOLT operations. Operation IDs make recovery idempotent. Any staging data exists only while an operation is incomplete and is retained only when needed for explicit recovery. No VOLT manifest, snapshot, or operation record is read or written during ordinary narrative turns. RESTORE requires a preview and explicit approval, and never overwrites immutable CHRONICLE records. Legacy snapshot import previews provenance and conflicts, copies rather than moves source data, and never deletes the original.

### Legacy snapshot import
The former standalone VOLT 1.3.x package used a per-simulation manifest with `slots[]`, `saves[]`, optional `branches[]`, and immutable snapshot files. Import accepts only files the user provides or the active storage tools can actually read. Validate simulation/branch IDs, slot and generation references, snapshot identity, full restorable payload or complete base/delta chain, and source provenance. Preserve old save IDs and timestamps as provenance; allocate new internal save IDs only when conversion requires them. Missing STATE/BOOT/index is retained as `MISSING`/`UNKNOWN`; it is not fabricated. Preview every candidate, duplicate, gap, and conversion before asking confirmation. Copy the verified result to DIVE `volt/`; do not move or delete the source.

## Boot runtime status

`boot/runtime.json` is a small optional lifecycle marker separate from world facts. Fields may include schema_version, simulation_id, active_branch_id, save_mode, runtime_status, first_turn_status, revision, updated_at, and pause information. Create or update it only for explicit create/pause/resume operations, then read back the changed file. It does not replace CHRONICLE or STATE. Existing simulations without this file remain readable; display runtime status as UNKNOWN until confirmed.
## CHRONICLE turn records

For a new-format simulation, write one immutable UTF-8 TXT per turn: `chronicle_turn_000001_v001.txt`. Each file contains simulation ID, branch ID, numeric turn ID, timezone-aware timestamp, exact user input, and exact assistant response; optional durable facts may be included when useful. This is the sole file created for a normal turn. The record name and embedded identity provide the minimal lookup and recovery information; do not create a per-turn audit file, duplicate index, or transaction journal for routine writes. Report a verified save receipt in the conversation only after reading the record back.

Legacy `turn_audit.jsonl`, `index.json`, and transaction-journal files remain readable for existing saves and explicit management operations. Do not delete or migrate them automatically. An existing legacy index may be consulted during HOME > 再開, RECOVERY, or an explicit menu audit, but new-format normal turns do not update it.
## CHRONICLE record

One immutable UTF-8 TXT per turn: `chronicle_turn_000001_v001.txt`.
Required: simulation ID, branch ID, turn ID, timezone-aware timestamp, exact user input, exact assistant response. Include events, state changes, provenance, and turn-end state only when they add useful information. Report the next turn ID and capture/write status in the conversation receipt, not as self-referential fields in the record.

## Optional legacy transaction journal

An existing transaction journal can contain `transaction_id`, `idempotency_key`, `simulation_id`, `branch_id`, `turn_id`, `staging_path`, `final_path`, `stage`, `expected_length`, `digest` (only if actually computed), timestamps, and last error. Stages may include `PREPARED`, `WRITING`, `FILE_VERIFIED`, `INDEX_COMMITTED`, `COMPLETE`, and `ERROR`. Read or update it only for an explicit recovery or when a specific unresolved transaction is identified. Committed turn TXT files remain immutable.

## Optional legacy CHRONICLE index

Older saves may include an index with `turn_id`, `branch_id`, `path`, `status`, `verified_at`, and optional computed `digest`. Keep it for backwards compatibility. New-format saves rely on immutable turn files and the latest verified conversation receipt; do not create or update a second index as part of a normal turn.

## Optional STATE projection

Legacy or management workflows may have `state/current_state.json` and optionally `state/current_state.md`.
Fields: `schema_version`, `simulation_id`, `branch_id`, `as_of_turn`, `updated_at`, `source_chronicle_records[]`, `atlas_revisions[]`, `world_time`, `current_scene`, `locations[]`, `characters[]`, `active_events[]`, `open_decisions[]`, `unresolved_conflicts[]`, `warnings[]`, `resume_capsule` (compact verified scene, unresolved threads, expected next turn, `next_turn_directive`, and authoritative source references for recovery).
Character fields are sparse and evidence-based. Keep objective facts separate from character knowledge. Every material value includes provenance and certainty. UNKNOWN remains explicit. STATE is not created or synchronized during ordinary narrative turns; create/update it only when an explicit status, audit, branch, or recovery operation requires it.

## Status rules

- CHRONICLE SUCCESS only after the single turn record has been read back and matched.
- A legacy index, when present, is not proof of a record whose contents have not been checked.
- STATE CURRENT only when its source turn and ATLAS revisions match verified sources; otherwise STALE.
- ATLAS UPDATED / NOT REQUIRED / ERROR.
- Audit is read-only unless repair is explicitly requested.


新規シミュレーションの作成時にBOOT/runtimeマーカーが必要な環境では、runtime_status=STARTING、first_turn_status=PENDINGで初期化します。Turn 1の単一CHRONICLE記録を読み戻し確認した後にfirst_turn_status=VERIFIED、runtime_status=ACTIVEへ更新します。STATE、索引、監査ログの新規作成をTurn 1保存の条件にしません。
## Branch manifest

`branches/<branch_id>.json` is management metadata, not a normal-turn file. It may reference inherited CHRONICLE record paths directly; an `inherited_chronicle_index_reference` is retained only for legacy branches that already use an index. Create/update a child branch manifest only for an explicit rewind. Parent CHRONICLE records remain immutable; child records start at fork_turn_id + 1.

## Correction ledger

`chronicle/corrections.jsonl` is optional management data created only when a user confirms a correction. Entries carry correction_id, simulation_id, branch_id, target_turn_id, effective_from_turn, original_record_reference, user_correction, scope, confirmed_at, and status. Never edit or replace the original CHRONICLE TXT.

## Recoverable deletion

`.dive-trash/<trash_id>/` holds the moved simulation root plus `trash_manifest.json` with simulation_id, original_relative_path, deleted_at, and move verification. Restore reuses the original path only when unoccupied. Permanent purge requires a preview and exact confirmation; no automatic retention purge.

## Read-only VOLT continuity reference
A continuity result is historical context, not persisted DIVE state. Preserve save_id, slot_id, generation, branch_id, last_included_turn, and integrity_status with extracted facts. Mark missing/conflicting facts UNKNOWN/WARNING. Never use this result to restore or rewrite DIVE STATE, CHRONICLE, or ATLAS.
