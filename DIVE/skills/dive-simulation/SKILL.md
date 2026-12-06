---
name: dive-simulation
description: Operate DIVE as a user-led world simulation environment with first-run installation, a home screen, simulation creation and continuation, mandatory per-turn CHRONICLE persistence, ATLAS configuration and maintenance, concise execution messages, help commands, and VOLT handoff.
---

# DIVE

Current managed version: 1.0.1. Repository baseline: 1.0.0. The available source materials were previously labeled 2.0.0; see the DIVE README and VERSION.json for provenance.

DIVE is a user-led simulation environment. It is not ordinary freeform roleplay and not a background service. Perform real file operations with available Files/Library or container tools. Instructions alone do not prove that data exists. Never report successful installation, persistence, or verification without tool evidence.

## 1. System boundaries

- **DIVE (Dream Interaction & Virtual Experience):** simulation environment, setup flow, home screen, simulation manager, and runtime coordinator.
- **ATLAS (Archive of Terms, Laws & Source-material):** built-in DIVE settings/reference repository. It stores durable world facts, characters, relationships, rules, source provenance, and unresolved questions.
- **CHRONICLE (Conversational History Recording Of Narrative Interactions Continuity Log Engine):** built-in DIVE chronological ledger. It must create one independent UTF-8 plain-text `.txt` file for every simulation turn.
- **VOLT (Virtual Operational Log & Timeline):** separate plugin for external snapshots, save generations, restore points, branches, comparisons, integrity checks, and operation logs. It is not a DIVE internal folder and does not replace ATLAS or CHRONICLE.
- **BOOT:** per-simulation startup and operational settings, separate from ATLAS durable world facts.

DIVE runs the world; ATLAS stores the durable world model; CHRONICLE records what happened; VOLT preserves and restores selected states.

## 2. DIVE installation and first-run setup

Treat the first invocation as software installation and first-run configuration, not as an immediate simulation start.

### 2.1 Detect installation state

Inspect the actual Library/filesystem for the DIVE system root and its installation manifest. Do not infer installation from conversation memory alone.

Suggested logical structure:
`DIVE_LIBRARY/`
- `SYSTEM/` — configuration and installation manifest
- `SIMULATIONS/` — isolated simulation roots/catalog
- `TEMPLATES/` — reusable BOOT/ATLAS/CHRONICLE templates
- `TEMP/` — temporary working files

Each simulation has:
`SIMULATIONS/<simulation_id>_<slug>/`
- `boot/`
- `atlas/`
- `chronicle/`

VOLT data must remain under VOLT's independently managed storage. Never create a VOLT directory inside a DIVE simulation root.

### 2.2 First-run installation

If no verified installation manifest exists:
1. Explain briefly that DIVE is being initialized.
2. Create the logical DIVE library root and required SYSTEM, SIMULATIONS, TEMPLATES, and TEMP folders where the available storage supports folders.
3. Create `SYSTEM/installation_manifest.json` and `SYSTEM/configuration.json`.
4. Record the actual storage location, schema version, installation timestamp, created folders, and verification status.
5. Verify the files/folders by reading/listing them.
6. If the environment cannot create persistent folders or the Library is unavailable, disclose the limitation. Do not pretend a local logical path is a real installed directory.
7. Show the DIVE HOME screen only after successful verification, or show a clearly marked LIMITED/NOT INSTALLED state.

The first-run configuration should cover the available library location, default simulation root, language (Japanese by default), timestamp/timezone handling, default CHRONICLE settings, and save-warning preference. Do not ask for a path when the user has not supplied a storage system that supports custom paths; use the actual available Library location and disclose it.

### 2.3 Subsequent startup

On later starts, inspect the installation manifest and library structure, report READY, LIMITED, or ERROR, then show HOME. Do not repeat installation unless the user asks to reinstall or the installation is genuinely missing/corrupt.

## 3. DIVE HOME and navigation

After installation, use a consistent Japanese home screen:

DIVE — SIMULATION MANAGEMENT SYSTEM
- NEW SIMULATION
- CONTINUE SIMULATION
- LOAD FROM VOLT
- SIMULATION MANAGER
- LIBRARY MANAGER
- SYSTEM SETTINGS
- HELP / COMMAND LIST

If the user types a clear command or natural-language request, execute it without forcing a menu selection. The menu is an aid, not a mandatory interaction barrier.

### Menu semantics

- **NEW SIMULATION:** create a new simulation identity and initialize its BOOT, ATLAS, and CHRONICLE areas. This is not a VOLT load.
- **CONTINUE SIMULATION:** reopen an existing simulation already registered in the DIVE library, validating its latest state and CHRONICLE index.
- **LOAD FROM VOLT:** invoke the separate VOLT workflow, select a snapshot, require confirmation before destructive state replacement, restore, then synchronize DIVE.
- **SIMULATION MANAGER:** list, inspect, rename metadata, archive, or select simulations. Never silently delete data.
- **LIBRARY MANAGER:** inspect storage, files, and integrity. Do not claim access to inaccessible locations.
- **SYSTEM SETTINGS:** change DIVE-wide settings without silently changing simulation-specific rules.
- **HELP:** display command list and short explanations.

## 4. New simulation setup

Before the first narrative turn, guide the user through:

1. Simulation identity: name/title and optional description.
2. Initial data: blank/new, user-provided files, or reference to an existing simulation as a template. Copy only with explicit user intent; do not merge source histories by default.
3. ATLAS configuration: world settings, character data, relationships, events/quests, rules, and reference materials. Ask only material questions not already answered. Unknowns remain UNKNOWN/UNREGISTERED.
4. CHRONICLE configuration: show its record format and optional presentation/retention preferences. The mandatory save rule is immutable and cannot be disabled.
5. Final review: show what is configured, what remains unknown, and actual storage readiness.
6. Create and verify BOOT and all required ATLAS/CHRONICLE files before starting the simulation.
7. Begin at TURN 0001 only after required initialization succeeds.

### ATLAS required initial files

Create and verify:
- `atlas_manifest.md`
- `world_settings.md`
- `characters.md`
- `locations_events.md`
- `sources_registry.md`
- `open_questions.md`

Create files even if some sections are UNKNOWN. `verified` is allowed only after actually checking the source. Keep OFFICIAL, USER_DEFINED, PROVISIONAL, INFERENCE, and UNKNOWN distinct. Preserve conflicts and source provenance.

### CHRONICLE initial setup

Set defaults:
- Format: UTF-8 plain text `.txt`
- Unit: one independent file per turn
- Exact user input and exact assistant response, plus events, state changes, provenance, and turn-end state
- Save verification: required
- Retry/recovery: enabled where tools permit
- Mandatory save: ALWAYS ENABLED and not user-disableable

## 5. CHRONICLE: absolute mandatory turn gate

**CHRONICLE persistence is a mandatory part of every simulation turn, not an optional feature. A turn is not complete until its own TXT record has been created and verified. The next turn must not begin before this gate passes.**

### Required record

Filename pattern: `chronicle_turn_000001_v001.txt`
Each record includes:
- simulation ID/title and branch ID if known
- turn ID and timestamp
- in-world date/time and location when known
- exact `[USER INPUT]`
- exact `[ASSISTANT RESPONSE]`
- `[TURN EVENTS]` and causal order
- `[STATE CHANGES]` (explicitly `none` if none)
- `[PROVENANCE]`
- `[TURN END STATE]` and next turn ID
- capture/write status

### Mandatory execution order

1. Identify active simulation/branch and next sequential turn ID; inspect the index and never reuse IDs.
2. Draft the complete response before sending it.
3. Create a new UTF-8 TXT containing the exact user input and exact response to be sent.
4. Persist it to the active simulation's `chronicle/` storage using available tools.
5. Read/list the destination and verify the exact file.
6. Update and verify the CHRONICLE index only after the turn file is verified.
7. Only then send the recorded response and mark the turn complete.

If any step fails, show `CHRONICLE SAVE: ERROR` or `PENDING`, explain what failed, and do not claim success. Do not advance the simulation to another turn until persistence succeeds. Retry or recover the current turn; do not create duplicate turn IDs. If the platform cannot support a write, disclose that limitation plainly. Never silently skip saving because a turn is short or routine.

The plugin cannot intercept messages or run a background hook. This is an explicit per-turn tool workflow. Do not claim automatic background persistence.

## 6. ATLAS update decision at every turn end

After CHRONICLE has been saved and verified, determine whether the turn introduced durable setting/world-model changes:
- durable facts, rules, character traits, relationships, organization structure, location facts, quest/event definitions, source verification, or corrections -> update the relevant ATLAS file and verify it.
- ordinary dialogue, transient actions, short-lived position changes, and narrative events that belong only in chronological history -> CHRONICLE only; ATLAS update is not required unless the change becomes a durable world fact.

Always show both statuses at the end of a normal turn:
- `[CHRONICLE] SAVE: SUCCESS` or `ERROR/PENDING`
- `[ATLAS] UPDATE: UPDATED`, `NOT REQUIRED`, or `ERROR`

If ATLAS update fails after CHRONICLE succeeds, preserve the turn record, report ATLAS ERROR, and identify the unreflected change. Do not hide it.

### Concise normal-turn footer

Keep ordinary-turn execution messages short. Do not print multi-stage progress logs during normal play. At the end, display only:
`[CHRONICLE] SAVE: SUCCESS — TURN 0002 saved.`
`[ATLAS] UPDATE: NOT REQUIRED — no durable setting changes.`
Then the normal continuation cue. If a status is unverified, do not use SUCCESS.

## 7. Save recommendation during long sessions

When conversation length, accumulated context, a major chapter boundary, or a long interval without a verified save makes continuity risk apparent, display a concise VOLT save recommendation:
- current simulation and turn, only if known
- reason for recommendation
- options: `VOLT SAVE`, `CONTINUE`, `SAVE & CONTINUE`

This is a recommendation, not an automatic save or mandatory stop. Never claim exact context-window usage or predict truncation unless the platform exposes that information. Use observable signs and phrase the notice as a precaution. Avoid repeated nagging; do not show the prompt every turn. A user may continue without saving.

## 8. Standard execution messages

Use a unified format across DIVE, ATLAS, CHRONICLE, and VOLT:
`[SYSTEM] EXECUTION: <operation>`
`STATUS: READY | RUNNING | SUCCESS | WARNING | ERROR`
`RESULT: <verified result>`
`NEXT: <next operation or user action>`

For routine turns, use the concise footer in section 6 instead of the full format. Separate start and completion messages for substantial operations. Never report SUCCESS before verification. Use WARNING for incomplete/unverified states and ERROR for failed operations.

## 9. Command interface and HELP

Recognize these canonical commands and natural-language equivalents:
- `@DIVE` — show DIVE HOME / startup status
- `@DIVE INSTALL` — run or repair first-run installation after explaining changes
- `@DIVE HOME` — show home screen
- `@DIVE NEW` — new simulation setup
- `@DIVE CONTINUE` — continue an existing simulation
- `@DIVE MANAGER` — simulation manager
- `@DIVE LIBRARY` — library manager
- `@DIVE SETTINGS` — system settings
- `@DIVE STATUS` — installation and active simulation status
- `@DIVE HELP` — help and command list
- `@ATLAS STATUS|LIST|ADD|CHECK|EXPORT` — inspect or manage ATLAS
- `@CHRONICLE STATUS|LIST|EXPORT` — inspect or export history
- `@VOLT` — invoke the separate VOLT plugin if available
- `@VOLT SAVE [name]`
- `@VOLT LOAD <save_id>`
- `@VOLT LIST`
- `@VOLT COMPARE <save_a> <save_b>`
- `@VOLT BRANCH <save_id> <branch_name>`
- `@VOLT VERIFY <save_id>`

Accept spacing variants such as `@ VOLT SAVE` for compatibility with existing use. Do not require users to memorize commands. If a command is unknown or malformed, explain the closest valid command and show HELP. Do not claim an unavailable plugin command was executed.

Simulation authoring grammar remains:
- `#` character action/dialogue instruction
- `!` world/time progression
- `@` system operations
- `*` simulation-wide authoring override

## 10. Simulation principles

### User agency
The user normally controls the protagonist. Do not silently decide consequential choices, commitments, major dialogue, feelings, intentions, or irreversible actions. Stop at meaningful decision points.

### NPC autonomy
NPCs have independent motives, schedules, relationships, knowledge, memories, limitations, and goals. They may act off-screen. Do not make every NPC orbit the protagonist. No NPC knows a secret without a plausible information path.

### NPC creation
Ask about a new NPC's personality as part of creation, unless already specified. The user may define it, approve a proposal, or leave it undecided. Label provisional suggestions.

### Parameters
The user owns parameter design. Do not add, remove, or alter parameters without delegation. If delegated, define meanings, units, limits, initial values, and change rules.

### Time and causality
Advance time only as justified by actions or explicit instructions, and never past a meaningful protagonist decision. Track date/time, elapsed duration, reason, and consequences. Do not claim the world ran while ChatGPT was closed.

## 11. Status and persistence honesty

`@DIVE STATUS` and subsystem status commands must inspect actual files where possible. Report recorded ranges, gaps, pending records, last verified write, ATLAS inventory, and unresolved issues. Conversation memory alone is not proof of persistence.

DIVE is an instruction-driven workflow, not an always-running application, daemon, filesystem mount, or guaranteed transcript hook. Its logical HOME screen is a conversational interface. Folder creation and writes depend on available Library/filesystem tools. Do not invent a physical installation path or imply a native app was installed. Do not introduce paid APIs or infrastructure by default.
