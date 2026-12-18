# DIVE Architecture Reference

## Data ownership
- ATLAS: durable facts and rules.
- CHRONICLE: immutable event history and exact turn transcripts.
- STATE: rebuildable current-state projection derived from CHRONICLE + ATLAS.
- VOLT: specialist Skill in the same DIVE plugin for explicit snapshots and restores; host selection is request-driven.

## Lightweight normal turn
Persistent saving is the default and needs no per-turn consent. At turn start, read relevant ATLAS material and normally do not access VOLT unless supplemental historical context is required. Use current conversation context for recent events. Do not read CHRONICLE, STATE, an index, audit log, or transaction journal in a normal turn; consult VOLT only when historical supplementation is needed. Continue the next numeric ID from the latest `CHRONICLE: VERIFIED` receipt in the same active conversation; if that receipt or simulation identity is unavailable, use HOME > 再開 before narrative.

## Normal turn persistence
After drafting the response and a fresh seven-field NEXT TURN DIRECTIVE, create one immutable UTF-8 CHRONICLE TXT with the exact input, exact response, and separately labeled directive, then read back that file. This single record is the normal turn's only created/updated file. Do not create a journal, duplicate index, audit log, STATE projection, resume capsule, or extra progress file. Only after CHRONICLE readback succeeds, optionally update ATLAS when the turn established durable facts. If CHRONICLE writing or readback fails, do not claim success or advance the ID; retain the exact turn in current context and direct the user to RECOVERY. Retries reuse the same simulation/branch/turn key and never overwrite a committed record.

## Recovery
RECOVERY is explicit, not part of every turn. Compare only the relevant current-conversation exchanges with the relevant CHRONICLE filenames/records; inspect a legacy index or transaction file only when it applies to a detected gap. Preview exact candidate text and proposed IDs, then ask the user to confirm before creating records. Reuse identical saved records, never overwrite committed records or create duplicates, and never invent missing dialogue. Stop at ambiguity and report the affected turn.

## Audit
Read-only by default and invoked explicitly. Compare the requested scope, using record filenames/content for new-format saves and existing indexes/journals only for legacy data. Repair requires an explicit request and must preserve source records.

## Runtime limits
DIVE remains instruction-driven and tool-dependent. It cannot run in the background, intercept messages, or guarantee atomic writes. Report the actual verification method and limitations.
## Turn rewind and correction
A rewind forks from a fully verified turn. Preserve the old branch, inherit immutable CHRONICLE references through the fork point, and reconstruct STATE from the historical ATLAS snapshot plus branch-scoped corrections. Block the fork when any source is unverifiable.

Corrections append to a branch-scoped ledger; source CHRONICLE records are never rewritten.

## Storage and deletion
Preflight reports observed storage operations. Optional write testing uses one unique diagnostic sentinel and cleans up only that file. User-requested simulation deletion moves its verified root into a recoverable trash area; restore checks for path collisions, and permanent purge requires separate confirmation.

## Long-chat continuation
The standing turn instructions remain active after summaries. Within the same conversation, use the most recent verified save receipt to continue turn numbering without reopening files. After a new-chat resume or when no verified receipt is available, use HOME > 再開 and inspect only the latest record(s) needed to establish the next ID. If a gap is suspected, use RECOVERY with exact available text; otherwise stop and report uncertainty.

## Cross-system continuity loop
First turn: read ATLAS, then create and read back the single CHRONICLE Turn 1 record. Each later turn follows the latest visible directive, reads ATLAS, and uses recent events from the conversation; then it creates and reads back one CHRONICLE record containing the exact transcript and updated directive and updates ATLAS only for durable facts. The plugin instruction itself causes this same operation to apply to the next story turn; no resume-capsule file is needed. Preserve critical facts with source references; missing facts remain UNKNOWN. BOOT is retired without replacement; DIVE instructions handle start/resume/pause. VOLT snapshot operations are explicit management actions, handled by the host-selected VOLT Skill in the same plugin; restore requires preview and approval and never overwrites immutable CHRONICLE history.
