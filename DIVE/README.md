# DIVE

- Product: Dream Interaction & Virtual Experience
- Current ChatGPT plugin version: 4.0.0
- GitHub management baseline: 1.0.0
- Source baseline: 2.0.0

DIVE is a user-led simulation plugin with two Skills in one package. The DIVE Skill coordinates simulations; the VOLT Skill manages explicit snapshots. ChatGPT selects a Skill based on the request; direct skill-to-skill invocation is not guaranteed.

## Commands

HOME, HELP, SAVE, LOAD, BACKUP, RESTORE, VOLT, ATLAS, CHRONICLE, RECOVERY, REWIND. Japanese aliases use the same actions. Management features branch from HOME or the relevant VOLT, ATLAS, or CHRONICLE menu.

## Continuity and file use

Each story turn appends one immutable CHRONICLE TXT with the exact input and response plus a refreshed seven-field NEXT TURN DIRECTIVE. On the next turn, follow the latest visible directive alongside new user instructions and verified history. DIVE reads ATLAS and prioritizes conversation context; VOLT is read only when history supplementation is needed. STATE and INDEX are derived management views, not normal-turn writes. ATLAS changes only for durable facts.

BOOT is retired and has no replacement file. DIVE instructions handle start, resume, and pause.

## Plugin contents

- plugin.json and .codex-plugin/plugin.json: plugin release definitions
- skills/dive-simulation/SKILL.md: simulation commands and turn loop
- skills/dive-simulation/references/: storage, migration, continuity, and architecture
- skills/volt/SKILL.md: VOLT snapshot workflows in this same plugin
- assets/: plugin icon
- VERSION.json and PACKAGE_NOTES.md: version and package notes

The repository contains no simulation data. The Chronicle migration workflow requires the source files, preserves originals and exact transcripts, and previews identity mapping and gaps before an approved migration.