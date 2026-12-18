# DIVE — Dream Interaction & Virtual Experience

- Current ChatGPT plugin version: 4.0.2
- GitHub management baseline: 1.0.0
- Source baseline: 2.0.0

DIVE is a general-purpose simulation plugin package with two focused Skills. The DIVE Skill handles simulation flow and menus; the VOLT Skill handles explicit snapshot, backup, restore, and verification operations. Skill selection depends on the ChatGPT host and the request.

## Component names

- **DIVE — Dream Interaction & Virtual Experience**: simulation orchestration and menus.
- **ATLAS — Archive of Terms, Laws & Source-material**: durable setting and reference facts.
- **CHRONICLE — Conversational History Recording Of Narrative Interactions Continuity Log Engine**: immutable turn transcripts with continuity directives.
- **STATE — Simulation Timeline & Entity-state**: a derived view of timeline and entity status.
- **INDEX — Information Navigation & Data EXplorer**: a derived, branch-specific view of character knowledge.
- **VOLT — Virtual Operational Log & Timeline**: explicit snapshots, backup, restore, and generation management.
- **NEXT TURN DIRECTIVE**: seven-field continuity note attached to each CHRONICLE record without replacing its transcript.

## Commands

HOME, HELP, SAVE, LOAD, BACKUP, RESTORE, VOLT, ATLAS, CHRONICLE, RECOVERY, REWIND. Japanese aliases use the same actions. Management features branch from HOME or the relevant menu.

## Continuity and file use

Each story turn appends one immutable CHRONICLE TXT with the exact input and response plus a refreshed seven-field NEXT TURN DIRECTIVE. Follow the latest visible directive on the next turn together with new user instructions and verified history. DIVE reads ATLAS and prioritizes conversation context; VOLT is read only when historical supplementation is needed. STATE and INDEX are derived management views, not normal-turn writes. ATLAS changes only for durable facts.

BOOT is retired and has no replacement file. DIVE instructions handle start, resume, and pause.

## Package contents

- `plugin.json` and `.codex-plugin/plugin.json`: plugin release definitions
- `skills/dive-simulation/SKILL.md`: simulation commands and turn loop
- `skills/dive-simulation/references/`: storage, migration, continuity, and architecture
- `skills/volt/SKILL.md`: VOLT snapshot workflows in this same plugin
- `assets/`: plugin icon
- `VERSION.json` and `PACKAGE_NOTES.md`: version and package notes

This package contains no individual simulation history or user-specific simulation names. Existing histories are outside the package; migration requires user-provided source files and a reviewed preview.
