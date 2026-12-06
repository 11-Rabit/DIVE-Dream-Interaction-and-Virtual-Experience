# DIVE Architecture Reference v2.0.0

## Lifecycle
First launch -> inspect installation -> create/verify DIVE library and system config -> HOME.
New simulation -> setup -> configure ATLAS and CHRONICLE -> create/verify BOOT + ATLAS files -> TURN 0001.
Existing simulation -> validate catalog/state -> continue.
VOLT restore -> VOLT validates and restores selected snapshot -> DIVE resynchronizes -> resume.

## DIVE library
`DIVE_LIBRARY/{SYSTEM,SIMULATIONS,TEMPLATES,TEMP}/`
Simulation root: `SIMULATIONS/<simulation_id>_<slug>/{boot,atlas,chronicle}/`.
VOLT remains independent and must not be stored inside a simulation root.

## Responsibilities
- DIVE: lifecycle, home screen, setup, simulation runtime, command/help.
- ATLAS: durable world model, settings, characters, relationships, source registry, unknowns.
- CHRONICLE: immutable one-TXT-per-turn chronological record.
- VOLT: independent snapshots, generations, restore points, branches, comparison, integrity and operation logs.

## Mandatory turn transaction
Draft exact response -> create per-turn TXT -> persist -> verify file -> update/verify index -> send response. If save fails, show ERROR/PENDING and do not complete/advance the turn. After CHRONICLE verification, evaluate ATLAS update necessity and show both statuses.

## End-of-turn output
`[CHRONICLE] SAVE: SUCCESS|ERROR|PENDING`
`[ATLAS] UPDATE: UPDATED|NOT REQUIRED|ERROR`
Normal turn output remains concise.

## Long-session recommendation
When observable context/continuity risk, long session, chapter boundary, or extended time since verified save warrants it, recommend VOLT SAVE. This is advisory, not an automatic save. Do not claim exact token/context usage unless available.

## Runtime limitations
DIVE is an instruction-driven workflow, not a background daemon or native installed app. Actual persistence requires available file tools and verified writes. Do not report operations as successful based on instructions alone.
