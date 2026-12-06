# VOLT Data Model

## Storage layout
Independent from DIVE: `VOLT/<simulation_id>/{manifest.json,snapshots/,staging/,branches/,operations.log,recovery/}`. Create only when the actual storage tool supports it; verify every created path.

## Manifest
Fields: `schema_version`, `simulation_id`, `updated_at`, `manifest_revision`, `saves[]`, `branches[]`, `latest_save_id_by_branch`, `pending_transactions[]`.
Save entry: `save_id`, `generation`, immutable `file_path`, `created_at`, `simulation_time`, `branch_id`, `parent_save_id`, `chronicle_last_contiguous_verified_turn`, `state_revision`, `boot_revision`, `atlas_revisions[]`, `status`, `validation`, `known_omissions[]`.

## Snapshot
Fields: `schema_version`, `simulation_id`, `save_id`, `generation`, `created_at`, `created_by`, `branch_id`, `parent_save_id`, `simulation_state`, `boot_reference`, `atlas_references[]`, `chronicle_references[]`, `state_reference`, `source_preflight`, `validation`, `warnings[]`, `known_omissions[]`, and optional digest only when actually computed.

## Transaction journal
Fields: `operation_id`, `idempotency_key`, `operation`, `stage`, `simulation_id`, `branch_id`, `save_id`, `generation`, `staging_path`, `final_path`, `manifest_revision_observed`, `created_at`, `updated_at`, `last_error`.
Stages: `PREPARED`, `WRITING`, `SNAPSHOT_VERIFIED`, `FINAL_VERIFIED`, `MANIFEST_UPDATED`, `COMPLETE`, `ERROR`.

## Operation log
Append-only, exactly-once by `operation_id`: `sequence`, `operation_id`, `operation`, `timestamp`, `simulation_id`, `save_ids[]`, `branch_id`, `status`, `validation_summary`.

## Integrity rules
- Snapshot files and completed generations are immutable.
- Manifest updates occur only after final snapshot readback verification.
- LOAD never mutates source snapshots or deletes later generations.
- Recovery is idempotent and preserves staging evidence.
- Differential saves require a verified full base, complete acyclic dependency chain, tombstones, and successful reconstruction test.
- Unknown remains unknown; character knowledge is separate from objective world facts.
- Only report hashes actually computed by an available tool.
