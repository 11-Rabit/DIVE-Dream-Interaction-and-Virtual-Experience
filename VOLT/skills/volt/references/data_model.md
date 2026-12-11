# VOLT Data Model

## Storage layout

Independent from DIVE: VOLT/<simulation_id>/{manifest.json,snapshots/,staging/,branches/,operations.log,recovery/}. Create only under an actual available storage location and verify every created path.

## Manifest

Manifest fields: schema_version, simulation_id, updated_at, manifest_revision, slots[], saves[], branches[], latest_save_id_by_branch, latest_save_id_by_slot, pending_transactions[].

Slot entry: slot_id, display_name, simulation_id, branch_id, ordered save_ids[], latest_save_id, latest_generation, updated_at, integrity_status, verified_summary. A slot pointer changes only after the new immutable snapshot, manifest, and operation log pass readback verification.
Legacy compatibility: when a manifest has save entries but no slots array, expose each verified existing save as a read-only legacy card. LOAD remains non-mutating until explicit approval. Do not claim the virtual card is persisted as a slot or rewrite the old manifest during LOAD. New saves use a newly chosen named slot; preserve legacy snapshots.

Save entry: slot_id, save_id, generation, immutable file_path, created_at, simulation_time, branch_id, parent_save_id, chronicle_last_contiguous_verified_turn, optional state_revision and boot_revision, atlas_revisions[], status, validation, verified_summary, known_omissions[]. Missing state/boot revisions are null or omitted; never fabricate them.

## Snapshot and summary

Snapshot fields: schema_version, simulation_id, slot_id, save_id, generation, created_at, created_by, branch_id, parent_save_id, simulation_state, optional boot_reference, atlas_references[], chronicle_references[], optional index/audit/state references, source_preflight, verified_summary, validation, warnings[], known_omissions[], and optional digest only when actually computed. DIVE 2.4.9 normally has no per-turn index, audit, or STATE reference; record their absence rather than inventing references.

Summary values must come from the immutable snapshot or its verified STATE reference: turn, world time, scene/location, known active characters/events, warnings, omissions, and integrity status. Unknown values remain UNKNOWN. Show the summary before the restore preview and approval. Do not make up missing story details.

## Transaction journal

Fields: operation_id, idempotency_key, operation, stage, simulation_id, branch_id, slot_id, save_id, generation, staging_path, final_path, manifest_revision_observed, created_at, updated_at, last_error.
Stages: PREPARED, WRITING, SNAPSHOT_VERIFIED, FINAL_VERIFIED, MANIFEST_UPDATED, COMPLETE, ERROR.

## Operation log

Append-only, exactly-once by operation_id: sequence, operation_id, operation, timestamp, simulation_id, slot_id, save_ids[], branch_id, status, validation_summary.

## Integrity rules

- Snapshot files and completed generations are immutable; slot history retains older generations.
- Manifest slot pointers update only after final snapshot readback verification.
- LOAD never mutates source snapshots or deletes later generations.
- Recovery is idempotent and preserves staging evidence.
- Differential saves require a verified full base, complete acyclic dependency chain, tombstones, and successful reconstruction test.
- Unknown remains unknown; character knowledge is separate from objective world facts.
- Only report hashes actually computed by an available tool.

## CONTINUITY READ result
Report source save_id, slot_id, generation, branch_id, last_included_turn, integrity_status, extracted past entities/settings/relationships, and UNKNOWN/WARNING items. Read-only: no LOAD, RESTORE, or data mutation.
