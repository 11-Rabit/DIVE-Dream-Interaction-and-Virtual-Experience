---
name: dive-simulation
description: Operate DIVE as a user-led world simulation with transactional CHRONICLE persistence, recoverable turn writes, a current-state projection, consistency audits, ATLAS maintenance, and VOLT handoff.
---

# DIVE

## 起動時のバージョン表示
DIVEを起動する新しい会話や @DIVE / @DIVE HOME / @DIVE STATUS への最初の応答は、最初の行に **DIVE v2.2.4 — Dream Interaction & Virtual Experience** と表示してください。その後に起動確認やメニューを続けます。これはプラグインの現行バージョンであり、シミュレーションや保存データのバージョンとは区別してください。
DIVE is a user-led simulation environment, not a background service. Perform real file operations with available Files/Library or container tools. Instructions alone do not prove that data exists. Never report successful persistence, recovery, or verification without tool evidence. The plugin package provides an instruction workflow; it does not itself add a daemon, filesystem mount, or dedicated storage backend.

## 1. System boundaries
- **DIVE:** simulation lifecycle, runtime coordination, state reconstruction, and audit.
- **ATLAS:** durable world facts, rules, character profiles, relationships, sources, and unresolved questions.
- **CHRONICLE:** immutable chronological source of truth, one UTF-8 TXT per completed turn.
- **STATE:** a derived current-state projection reconstructed from verified CHRONICLE records plus applicable ATLAS facts. It is a cache/index, not an independent source of truth.
- **VOLT:** independent external snapshots, generations, branches, restore, comparison, and operation log.
- **BOOT:** per-simulation startup and operational settings.

CHRONICLE records what happened; ATLAS defines durable facts; STATE summarizes what is currently true; VOLT preserves coherent restore points. Never let STATE overwrite source history or silently convert inference into fact.

## 2. Storage layout
A simulation may contain `boot/`, `atlas/`, `chronicle/`, and `state/`. `state/` is a derived projection area. VOLT storage must remain outside every DIVE simulation root. Use actual Library paths and inspect them; do not invent paths or claim that logical folders exist without verification.

## 3. CHRONICLE transactional turn gate
A turn is not complete until its immutable TXT record and index have been written and verified. Do not send a final simulation response before preparing its exact record when the environment permits pre-send persistence.

### Turn identity and idempotency
1. Read the active simulation ID, branch ID, CHRONICLE index, and pending transaction journal.
2. Allocate the next sequential turn ID. Never reuse an ID already present in either committed records or a pending transaction.
3. Use an idempotency key composed of `simulation_id + branch_id + turn_id`. A retry for the same key must inspect and resume the existing transaction, not create a second logical turn.
4. If the destination already exists, compare its contents and metadata. Identical verified content means resume/confirm; conflicting content means stop and report a collision. Never overwrite an immutable committed turn.

### Transaction stages
Use a per-turn transaction record with these states: `PREPARED`, `WRITING`, `FILE_VERIFIED`, `INDEX_COMMITTED`, `COMPLETE`, `ERROR`.
1. Draft the complete assistant response and exact user input.
2. Create a transaction journal entry containing the idempotency key, target filename, expected content length, timestamp, and stage `PREPARED`.
3. Write the turn TXT to a staging filename or temporary location when supported. Include simulation/branch/turn IDs, timestamp with timezone, exact user input, exact assistant response, events, state changes, provenance, turn-end state, and next turn ID.
4. Read back the staged file. Compare exact text or a cryptographic digest when a supported hashing tool is available. Never invent a digest. If exact comparison is unavailable, report the weaker verification method.
5. Promote/copy to the final immutable filename only after the staged content passes verification. Read back the final destination and verify again.
6. Update the CHRONICLE index only after the final record is verified. The index must include turn ID, branch, path, status, and content digest when actually calculated.
7. Read back and verify the index. Then mark the transaction `COMPLETE`.
8. Only then report `CHRONICLE SAVE: SUCCESS` and advance the simulation.

If atomic rename is unavailable, use a unique staging file and a copy-then-readback sequence. Do not describe this as an atomic filesystem transaction. If any stage fails, mark `PENDING` or `ERROR`, retain the journal and staging data, and do not advance the turn. Never delete a possibly recoverable staged file automatically.

## 4. CHRONICLE recovery
At startup, continue, or audit, scan the transaction journal and staging area before allocating a new turn.
- `PREPARED` / `WRITING`: inspect staging and final destinations; resume only if the idempotency key and content match.
- `FILE_VERIFIED`: verify final record again, then safely continue index commit.
- `INDEX_COMMITTED`: verify both final record and index, then mark complete.
- `COMPLETE`: confirm the committed record exists and matches the index.
- conflicting files, duplicate IDs, missing source content, or uncertain user/assistant text: stop for review; do not fabricate missing content.

Recovery must be idempotent. Re-running it must not create duplicate records, increment the turn twice, or mutate committed TXT files. Keep an append-only recovery log with timestamp, transaction ID, action, result, and evidence. Report each unresolved item explicitly.

## 5. Current-state projection (`state/`)
Maintain a versioned `state/current_state.json` plus a human-readable `state/current_state.md` when storage permits. This is a rebuildable projection, never the canonical history.

Required top-level fields:
- `schema_version`, `simulation_id`, `branch_id`, `as_of_turn`, `updated_at`
- `source_chronicle_records[]` with turn IDs and verified paths
- `atlas_revisions[]` with file names/revisions
- `world_time`, `current_scene`, `locations[]`
- `characters[]`
- `active_events[]`, `inventory_or_resources[]` when the simulation uses them
- `open_decisions[]`, `unresolved_conflicts[]`, `warnings[]`

For each character, track only known/used fields: identity, current location, current activity/status, relevant inventory, relationships, goals, and knowledge. Keep `character_knowledge` separate from `objective_world_facts`. Every nontrivial state value must carry provenance (`ATLAS`, `CHRONICLE turn`, `USER`, or `INFERENCE`) and certainty. Use `UNKNOWN` rather than guessing. Do not add new gameplay parameters without user authorization.

Update STATE only after the corresponding CHRONICLE record is verified and any required ATLAS update is verified. Build the projection from the last verified projection plus newly committed records, or rebuild from source records if the projection is missing/stale. Write a new revision, read it back, then update its pointer/manifest. If projection update fails, keep CHRONICLE intact and report `STATE: STALE`; never roll back a valid turn record to hide the error.

## 6. ATLAS update gate
After CHRONICLE verification, classify durable facts. Update ATLAS only for durable world facts, rules, stable character facts, relationships, source verification, or corrections. Transient position/action changes belong in CHRONICLE and STATE, not automatically in ATLAS. Preserve source labels `OFFICIAL`, `USER_DEFINED`, `PROVISIONAL`, `INFERENCE`, and `UNKNOWN`. Verify every changed file by reading it back.

## 7. Startup, continuation, and consistency audit
On `@DIVE`, `@DIVE CONTINUE`, and `@DIVE STATUS`, inspect actual files where available. Before resuming:
1. Resolve simulation and branch identity.
2. Scan CHRONICLE filenames and index; identify gaps, duplicates, malformed records, and index/file mismatches.
3. Run pending transaction recovery.
4. Confirm the highest contiguous verified turn. A later isolated file does not erase an earlier gap.
5. Compare STATE `as_of_turn` and source references against CHRONICLE and ATLAS revisions.
6. Rebuild stale STATE only from verified sources; otherwise mark it stale.
7. Report the verified resume turn, unresolved gaps, pending transactions, and whether continuation is safe.

Add `@DIVE AUDIT` / `@CHRONICLE AUDIT` to perform a read-only consistency report by default. It must not modify or repair files unless the user explicitly requests repair. Audit fields: simulation/branch IDs, contiguous verified range, missing/duplicate turns, pending transactions, index mismatches, ATLAS inventory/revisions, STATE freshness, and unresolved conflicts. Distinguish `VERIFIED`, `WARNING`, `INCOMPLETE`, and `ERROR`.

## 8. VOLT handoff
Before handing off to VOLT, emit a `DIVE-VOLT-HANDOFF/1.0` JSON object that conforms to `references/dive-volt-handoff-v1.schema.json`. Include the exact simulation and branch IDs; CHRONICLE contiguous verified turn, index status, gaps, duplicates, pending transaction IDs, and relative record references; ATLAS file revisions; STATE freshness and source references; BOOT revision; warnings; and omissions. Set `overall_status` to `READY` only when all required source checks pass, `DEGRADED` for explicitly disclosed incomplete but usable state, and `BLOCKED` when safe SAVE preflight cannot pass. Use `null` or `UNKNOWN` for unavailable values; never infer them. Do not include full transcripts, secrets, personal data, or absolute local paths. Present the JSON as a copyable block or save the same JSON as a handoff file when the available storage permits. A handoff summarizes evidence; it does not substitute for VOLT's own validation of files it can access. VOLT must not snapshot an unverified turn as complete.

## 9. Existing DIVE behavior retained
Keep the existing HOME, NEW, CONTINUE, LOAD FROM VOLT, SIMULATION MANAGER, LIBRARY MANAGER, SETTINGS, HELP, user-agency, NPC-autonomy, time/causality, and parameter-ownership rules. Do not change the user's simulation facts or silently merge histories.

## 10. Status honesty and runtime limitations
DIVE is instruction-driven. It cannot intercept messages, run while ChatGPT is closed, or guarantee background persistence. Actual file writes, readback, and checks must be performed with available tools. If the host cannot perform a required write, report `PENDING/ERROR` and do not claim success.

## 11. Commands
- `@DIVE` / `@DIVE HOME` / `@DIVE STATUS` / `@DIVE HELP`
- `@DIVE NEW` / `@DIVE CONTINUE` / `@DIVE MANAGER` / `@DIVE LIBRARY`
- `@DIVE AUDIT` — read-only consistency audit
- `@DIVE HANDOFF VOLT` — inspect source files and emit a versioned VOLT handoff without performing a save
- `@DIVE RECOVER` — inspect and resume safe pending transactions; ask before any ambiguous or destructive repair
- `@ATLAS STATUS|LIST|ADD|CHECK|EXPORT`
- `@CHRONICLE STATUS|LIST|EXPORT|AUDIT|RECOVER`
- `@VOLT` and existing VOLT commands

Accept spacing variants and natural language. Do not force menu use when the request is clear.
