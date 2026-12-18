# DIVE — Dream Interaction & Virtual Experience

DIVE 4.0.0 is one user-led world simulation plugin containing two focused Skills: DIVE for simulation orchestration and VOLT for explicit snapshot management. BOOT is retired without a replacement component. DIVE instructions manage start, resume, and pause.

## Components

- CHRONICLE stores one immutable UTF-8 TXT per story turn: exact user/assistant transcript plus a separate NEXT TURN DIRECTIVE.
- ATLAS holds durable world settings, character information, rules, and sources.
- STATE (Simulation Timeline & Entity-state) and INDEX (Information Navigation & Data EXplorer) are derived management views; neither is a normal-turn write.
- VOLT is a separate Skill inside the same plugin for backup, restore, generations, comparison, verification, and related management.

Every narrative turn ends with NEXT ACTION, CURRENT CONTEXT, ENTITY STATUS, KNOWLEDGE STATE, EXECUTION RULES, RESTRICTIONS, and CONTINUITY NOTES. This directive is updated each turn and stored in the same CHRONICLE TXT without replacing the original transcript.

Normal turns read ATLAS, use current conversation context, read VOLT only when historical supplementation is needed, save/read back one CHRONICLE record, and update ATLAS only for new durable facts. They do not write STATE, INDEX, audits, journals, or separate continuation files.

## Commands

HOME, HELP, SAVE, LOAD, BACKUP, RESTORE, VOLT, ATLAS, CHRONICLE, RECOVERY, REWIND. Japanese aliases map to the same behavior. Library, pause/resume, rename/settings, deletion/trash, tutorial, corrections, and branches are reached through HOME.

## Repository layout

- DIVE/: single plugin with DIVE and VOLT Skills, references, manifests, and icon
- DIVE_ChatGPT_Plugin_Kit/: current registration ZIP and setup guidance
- DOCUMENTATION/: project status
- VERSION.json and CHANGELOG.md: version metadata and history

Simulation data lives outside this repository in user-selected storage. This repository contains no simulation histories. A migration workflow is documented for LAWYER, World Trigger / KUON Astra, and WORLD 001 / Eien Minato. Pokémon is excluded. Migration cannot occur until the source data is actually accessible and a plan is approved.

Report saves and restores as successful only after the actual files are read back and verified.