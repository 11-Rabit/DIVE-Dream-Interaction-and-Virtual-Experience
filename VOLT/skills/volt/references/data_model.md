# VOLT Data Model v1.1.0

## Manifest
Each simulation has an independent manifest:
- schema_version
- simulation_id
- updated_at
- saves[]
- branches[]
- latest_save_id (nullable)

Save entry:
- save_id
- generation
- file_path
- created_at
- simulation_time
- branch_id (nullable)
- parent_save_id (nullable)
- chronicle_last_turn
- status
- validation

## Snapshot identity
- schema_version
- simulation_id
- save_id
- generation
- created_at
- created_by
- branch_id (nullable)
- parent_save_id (nullable)
- simulation_state
- source_references
- validation

## Snapshot dependencies
Include current DIVE state, BOOT revision, ATLAS record IDs/revisions, CHRONICLE last verified turn and record references, unresolved warnings, and known omissions.

## Operation log
Append-only:
- sequence
- operation_id
- operation (`SAVE`, `LOAD`, `BRANCH`, `COMPARE`, `VERIFY`)
- timestamp
- simulation_id
- save_id(s)
- branch_id
- status
- validation_summary

## Preservation
Unknown remains unknown. Preserve user-defined and official facts separately. Keep character knowledge separate from objective world facts. Preserve timestamps with timezone offsets. Never mutate source snapshots during load or compare. Only mark a save verified after reading back and validating the actual file and manifest.
