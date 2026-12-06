# VOLT Data Model v1.0.0

## Save manifest
Each simulation has one manifest that indexes immutable snapshots and branches.

Required manifest fields:
- `schema_version`
- `simulation_id`
- `updated_at`
- `saves[]`
- `branches[]`
- `latest_save_id` (nullable)

Each save entry:
- `save_id`
- `generation`
- `file_path`
- `created_at`
- `simulation_time`
- `branch_id` (nullable)
- `parent_save_id` (nullable)
- `chronicle_last_turn`
- `status`

## Snapshot identity
Every snapshot must carry:
- `schema_version`
- `simulation_id`
- `save_id`
- `generation`
- `created_at`
- `created_by`
- `branch_id` (nullable)
- `parent_save_id` (nullable)
- `simulation_state`
- `source_references`
- `validation`

## State preservation rules
- Keep unknown values explicit as `null` or a documented `unknown` status.
- Preserve user-defined and official/canon-derived values as distinct sources.
- Keep character knowledge separate from objective world facts.
- Preserve timestamps with timezone offsets.
- Do not mutate source snapshots during load or compare.
