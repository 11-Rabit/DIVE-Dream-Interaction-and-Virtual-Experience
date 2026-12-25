# DIVE Architecture Reference — 4.1.0

## Information ownership
- ATLAS: one concise file of current valid settings.
- INDEX: one concise table of contents for source turns in CHRONICLE.
- CHRONICLE: turn-by-turn source transcripts; editable only through explicit correction/repair.
- NEXT TURN DIRECTIVE: refreshed next-turn instructions attached separately to a turn record.
- STATE: optional derived view for explicit management flows.
- VOLT: separate Skill in the same plugin for explicit snapshots and restores.

An INDEX summary is never the final evidence for what happened. Find the referenced turn, read its CHRONICLE source, and base claims on that source. If they disagree, CHRONICLE wins and INDEX is corrected as needed.

## Ordinary turn: before drafting
1. Read the single ATLAS file.
2. Read the single INDEX file.
3. Read the latest ten available CHRONICLE turn records for this simulation/branch (all available if fewer than ten).
4. Analyze the user's input and search INDEX for related terms, premises, conversations, and events.
5. Open the complete CHRONICLE source for every relevant turn ID returned by INDEX. Do not substitute index summaries for these sources.
6. Reconcile current settings, the latest ten records, relevant source turns, character knowledge, prior decisions, and active conversation context. Report uncertainty; do not fill gaps by invention.

If a required file is missing or inaccessible, state what could not be read. INDEX initial setup is a dedicated management action, not an automatic full CHRONICLE scan on every turn.

## Ordinary turn: after drafting
1. Update the single ATLAS file only for a confirmed change to current durable settings.
2. Update the single INDEX file only when new searchable terms, premises, important conversations, or events merit an entry. Include all associated CHRONICLE turn IDs and concise summaries.
3. Save the exact available user input and assistant response as the current CHRONICLE turn, with a separate refreshed NEXT TURN DIRECTIVE.
4. Read back the CHRONICLE record and any changed ATLAS/INDEX file. Check that every new INDEX target exists and that summaries point to the right source turns.
5. Present the directive and continue applying this same loop on the next turn.

Do not create edit-history files, previous revisions, duplicate copies, or management change logs for ATLAS, INDEX, or CHRONICLE. A failure to write/read back is reported as pending/error, never as a successful save.

## INDEX initial setup
The explicit `HOME > Library > INDEX > Initial setup` action inventories all accessible CHRONICLE records for the selected simulation/branch, reads each full source, extracts search topics, concise summaries, and all linked turn IDs, creates one INDEX file, and reads it back. It does not alter CHRONICLE. Partial access must be reported as partial; no claim of complete setup without full coverage. Replacing an existing INDEX requires preview and confirmation, updates the same file, and leaves no edit history.

## Correction and recovery
A user-requested CHRONICLE correction previews its target and replacement, then updates that source record in place after explicit confirmation. No corrections ledger or edit history is created. Read back the result and update the one INDEX file if references or summaries changed. Never reconstruct unavailable exact conversation text.

RECOVERY checks relevant records and current conversation evidence. It may create a genuinely missing turn or update a confirmed damaged record, but shows the proposed action and obtains the user confirmation before changing existing content. Preserve turn numbering and report gaps separately.

## Rewind and VOLT
Existing rewind, branch, and backup actions remain available. A DIVE branch operation identifies its target and effects before writing; CHRONICLE is mutable under the correction/management rules above. VOLT generations remain immutable. A VOLT restore can replace current mutable source files only after preview and explicit approval; never edit snapshot generations.

## Runtime boundary
DIVE is instruction-driven and tool-dependent. It cannot run in the background or prove storage exists from instructions alone. Report actual file access and readback results.
