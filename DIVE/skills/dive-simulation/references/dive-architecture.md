# DIVE Architecture Reference

## Data ownership
- ATLAS: durable facts and rules.
- CHRONICLE: immutable event history and exact turn transcripts.
- STATE: rebuildable current-state projection derived from CHRONICLE + ATLAS.
- VOLT: independent immutable snapshots and restore operations.

## Automatic turn transaction
Persistent mode is the default. Every narrative user input triggers CHRONICLE persistence without a save command or per-turn consent. Stage and verify the exact response before returning it. Management commands do not allocate narrative turn IDs. If persistent writes fail, do not return a completed narrative turn; report failure and preserve recoverable transaction data.

## Turn transaction
Read verified prior STATE + relevant ATLAS + CHRONICLE -> allocate idempotent turn key -> prepare journal -> write staging TXT -> readback compare -> promote final immutable TXT -> readback final -> update/readback index -> mark COMPLETE -> evaluate/update ATLAS -> rebuild/readback STATE -> append/readback turn audit including loopback status -> feed verified result into the next user turn. A failed CHRONICLE gate blocks turn completion. STATE failure does not erase a verified CHRONICLE record.

## Recovery
Scan journal and staging before new turn allocation. Resume only when identity and content match. Never overwrite committed records, invent missing dialogue, or allocate a second turn for the same idempotency key. Ambiguous collisions require review.

## Audit
Read-only by default. Compare contiguous turn sequence, files/index, transaction journal, ATLAS revisions, STATE source turn/revisions, simulation ID, and branch ID. Repair requires explicit request and must preserve source records.

## Runtime limits
DIVE remains instruction-driven and tool-dependent. It cannot run in the background, intercept messages, or guarantee atomic writes. Report the actual verification method and limitations.
## Turn rewind and correction
A rewind forks from a fully verified turn. Preserve the old branch, inherit immutable CHRONICLE references through the fork point, and reconstruct STATE from the historical ATLAS snapshot plus branch-scoped corrections. Block the fork when any source is unverifiable.

Corrections append to a branch-scoped ledger; source CHRONICLE records are never rewritten.

## Storage and deletion
Preflight reports observed storage operations. Optional write testing uses one unique diagnostic sentinel and cleans up only that file. User-requested simulation deletion moves its verified root into a recoverable trash area; restore checks for path collisions, and permanent purge requires separate confirmation.

## Long-chat recovery
Do not use conversation memory or prior assistant claims as save evidence. On every narrative turn and after resume/summary, read actual runtime, CHRONICLE index/latest record, pending journal, STATE resume capsule, and turn audit. Display the verified turn ID and relative record path. If the latest story input has no matching record, recover only from exact available text; otherwise stop and report the gap.

## Cross-system continuity loop
First turn: read latest verified VOLT context and ATLAS, then commit and verify CHRONICLE Turn 1 before showing the opening. Each turn: read VOLT (read-only), latest CHRONICLE, ATLAS, and STATE; draft response; commit/read back CHRONICLE; classify and, when needed, update/read back ATLAS; synchronize/read back STATE and audit. Persist and verify a next_turn_directive in the resume capsule so the next turn repeats the same loop. Preserve critical facts with source references; missing facts remain UNKNOWN. VOLT never restores current DIVE state.
