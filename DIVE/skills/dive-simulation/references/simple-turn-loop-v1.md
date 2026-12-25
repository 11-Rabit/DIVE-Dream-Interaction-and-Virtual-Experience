# DIVE Story Turn Loop — 4.1.0

This request-driven loop applies to each ordinary story turn and does not run in the background.

## Before drafting
1. Read the single ATLAS file.
2. Read the single INDEX file.
3. Read the latest ten available CHRONICLE source records for the active simulation/branch.
4. Analyze the user's input and search INDEX for related topics, premises, conversations, and events.
5. Read the full CHRONICLE source for every relevant turn ID. INDEX summaries alone are not evidence.
6. Reconcile those sources with current context. CHRONICLE source text wins over a conflicting INDEX summary; mark inaccessible or unknown facts clearly.
7. If an INDEX is missing or not initialized, do not silently claim search completion. Offer the explicit INDEX initial setup workflow; it must read all existing CHRONICLE records.

## After drafting
1. Update the one ATLAS file only if current durable settings changed.
2. Update the one INDEX file only if searchable important information changed. Store concise summaries and all relevant CHRONICLE turn IDs.
3. Save the current turn's exact available input and response in CHRONICLE, with a refreshed NEXT TURN DIRECTIVE in a separate section.
4. Read back the turn record and any changed ATLAS/INDEX file. Check index links against source records.
5. Report only confirmed save/update results. If write or readback fails, report pending/error and direct the user to RECOVERY.
6. Continue this same loop on the next story turn.

## Explicit INDEX initial setup
`HOME > Library > INDEX > Initial setup` reads the full text of every accessible CHRONICLE record for the selected simulation/branch, extracts terms, premises, conversations, and events, maps each concise item to all relevant turn IDs, writes a single INDEX file, and verifies it by readback. It never changes CHRONICLE. If any record cannot be read or mapped reliably, disclose incomplete coverage. Rebuild of an existing index previews its replacement and requires approval.

## Explicit CHRONICLE correction
For a user-requested correction or confirmed serious save error, preview the target turn and exact replacement. After user confirmation, update that CHRONICLE record in place, without keeping a prior copy or edit history. Read back the corrected record and refresh any affected INDEX entry. Never invent missing source dialogue.
