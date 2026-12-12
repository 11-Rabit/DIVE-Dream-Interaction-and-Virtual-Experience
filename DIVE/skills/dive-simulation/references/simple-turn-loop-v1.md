# DIVE Simple Turn Loop v1

This is the persistent instruction loop for ordinary story turns. It applies again to the next user story turn. It does not run in the background.

## Before drafting
1. Read ATLAS for stable world facts, characters, relationships, rules, and durable unresolved details.
2. Use VOLT read-only only when historical supplementation is needed. Use the current conversation for recent events; snapshot creation, restore, verification, and audit remain explicit VOLTMENU operations.
3. Use the active conversation for recent events. Do not read CHRONICLE, STATE, index, audit logs, transaction journals, or recovery metadata during a normal turn.
4. If the simulation identity or next turn ID is unavailable from the current conversation's latest verified receipt, use HOME > 再開 before narrative.

## After drafting
1. Append exactly one immutable CHRONICLE TXT record containing the exact user input and assistant response.
2. Read back that record and verify its identity and text before reporting success or advancing the turn.
3. Update ATLAS only if the turn established durable information, and read back that update.
4. Do not create/update STATE, index, journal, audit log, resume capsule, or duplicate save files during normal turns.
5. If the write/readback fails, do not claim success; retain the unfinished turn in available conversation context and direct the user to RECOVERY.

## Explicit management operations
Recovery, status, audits, storage diagnostics, state reconstruction, branching, and deletion may perform their required checks only when the user selects that operation from its DIVE menu.
