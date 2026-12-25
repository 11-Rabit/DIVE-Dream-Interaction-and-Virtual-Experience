# CHRONICLE history migration workflow

This is a management-only workflow. Do not run it during ordinary turns. Migration requires source archives that are actually accessible in the current session and an explicit user request to migrate. This repository does not contain simulation histories; do not infer or recreate them from narrative context.

## Scope

The approved targets described for the 4.0 migration are:
- LAWYER
- World Trigger / KUON Astra
- WORLD 001 / Eien Minato

Pokémon is explicitly out of scope. Do not inspect or modify its history as part of this migration.

## Required source preservation

1. Inventory accessible sources read-only. Record source location, simulation ID, branch, old turn ID, filename, and whether the file is readable.
2. Preserve original user and assistant text exactly, chronological order, participants, branches, and corrections. Keep source files unchanged.
3. Preview exact candidates, duplicate candidates, gaps, ambiguous ordering, and inaccessible records. No inference may fill missing dialogue or events. Current-format records can be edited later only through the explicit correction/repair workflow.
4. Deduplicate only when exact source content and identity prove two entries are the same. Similar wording alone is not proof. Keep a mapping from every old turn ID to its new simulation/branch/turn ID and cite the source record.
5. Ask for explicit approval of the displayed migration plan before creating or changing target files.
6. Write migrated entries as CHRONICLE source records in chronological order. Keep exact source text as the transcript; metadata and NEXT TURN DIRECTIVE are separate labeled fields. If no directive can be derived without inference, mark its unknown fields UNKNOWN and do not alter the transcript.
7. Read every created record back. Report VERIFIED records separately from gaps and ambiguous entries. A gap does not block verifying other exact records. Never call the full timeline continuous when it has gaps.
8. Update ATLAS only for confirmed durable facts with provenance. Build/rebuild STATE and INDEX only if requested or needed for a specific management workflow; identify them as derived from source records and ATLAS.

If sources are missing, partially readable, conflicting, or too large for safe exact reconstruction, stop at the inventory/preview stage and report what is needed. Never delete old plugin assets or user backups as a consequence of migrating CHRONICLE.
