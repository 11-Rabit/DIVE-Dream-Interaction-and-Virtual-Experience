# DIVE Simple Turn Loop v2

This standing instruction loop applies to every ordinary story turn. It is request-driven and does not run in the background.

## Before drafting
1. Follow the latest visible NEXT TURN DIRECTIVE, checking it against the newest user instruction and verified history. The user instruction and verified facts win conflicts.
2. Read only relevant ATLAS facts and rules.
3. Read VOLT read-only only when historical supplementation is needed; it is a separate Skill inside the same plugin, selected by the host.
4. Use current conversation context for recent events. Do not read CHRONICLE, STATE, INDEX, audit logs, transaction journals, or recovery metadata during a normal turn. If a summary omits the directive and that omission makes the next action or turn ID uncertain, inspect only the latest relevant CHRONICLE record as a management check.
5. If simulation identity or next turn ID is uncertain, stop narrative and use HOME > Resume.

## After drafting
1. Produce an updated NEXT TURN DIRECTIVE with NEXT ACTION, CURRENT CONTEXT, ENTITY STATUS, KNOWLEDGE STATE, EXECUTION RULES, RESTRICTIONS, and CONTINUITY NOTES. Preserve important continuity; mark unknowns UNKNOWN/UNCONFIRMED; do not copy stale status as current.
2. Append exactly one immutable CHRONICLE TXT containing the exact user input, exact assistant response, and a separately labeled directive section. The directive supplements and never replaces or summarizes the transcript.
3. Read back that record and verify identity, transcript, and directive before reporting success or advancing.
4. Update ATLAS only for newly established durable information, and read back that update.
5. Do not create/update STATE, INDEX, journal, audit log, resume capsule, or duplicate save files during normal turns.
6. If write/readback fails, do not claim success; retain the unfinished turn in available context and direct the user to RECOVERY.

## Explicit management operations
Recovery, status, audits, storage diagnostics, state/index reconstruction, branching, migration, and deletion run only when the user selects the operation. BOOT is retired; DIVE handles startup, resume, and pause without a startup component or replacement file.