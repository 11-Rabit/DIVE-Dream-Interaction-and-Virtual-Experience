# VOLT Data Model

This legacy reference path points to the canonical model at skills/volt/references/data_model.md. That model defines named save slots, immutable generations, verified save summaries, transaction journals, operation logs, and integrity rules.

## CONTINUITY READ result (read-only)
The result includes source save_id, slot_id, generation, branch_id, last_included_turn, and integrity_status plus extracted historical entities, settings, relationships, unknown details, and warnings. This operation does not mutate VOLT snapshots or DIVE state.
