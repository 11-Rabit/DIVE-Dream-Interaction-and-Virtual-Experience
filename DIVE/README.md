# DIVE — Dream Interaction & Virtual Experience

- Current ChatGPT plugin version: 4.1.0
- GitHub management baseline: 1.0.0
- Source baseline: 2.0.0

DIVE is a general-purpose simulation plugin package with two Skills. The DIVE Skill handles simulation flow and menus; the VOLT Skill handles explicit backup, restore, and snapshot management. Skill selection depends on the ChatGPT host and the request.

## Component names

- **DIVE — Dream Interaction & Virtual Experience**: simulation orchestration and menus.
- **ATLAS — Archive of Terms, Laws & Source-material**: one concise file of currently valid settings.
- **INDEX — Information Navigation & Data EXplorer**: one table-of-contents file mapping searchable topics to CHRONICLE turn IDs.
- **CHRONICLE — Conversational History Recording Of Narrative Interactions Continuity Log Engine**: source transcript records for actual story turns; records may be updated through the explicit correction workflow.
- **NEXT TURN DIRECTIVE**: a separate continuity section for the next turn; it does not replace the transcript.
- **STATE — Simulation Timeline & Entity-state**: a derived view used only when a management workflow needs it.
- **VOLT — Virtual Operational Log & Timeline**: explicit backup and restore operations; VOLT snapshot generations remain immutable.

## Ordinary story turns

Before drafting, read the single ATLAS file, the single INDEX file, and the latest ten available CHRONICLE turns. Search INDEX using the request, then read the full CHRONICLE source for every relevant turn ID. An INDEX summary is not evidence by itself; CHRONICLE source text wins if they disagree.

After drafting, update ATLAS only for changed durable settings, update INDEX only for new searchable information, save the current turn and separate NEXT TURN DIRECTIVE in CHRONICLE, and read back changed files. DIVE does not create edit-history files. CHRONICLE corrections update the selected source record in place after preview and confirmation.

## INDEX initial setup

Use `HOME > Library > INDEX > Initial setup` to read every accessible CHRONICLE record and create one INDEX file. It stores concise topics, summaries, and related turn IDs, not copied transcripts. The setup is complete only if all existing source records were read and mapped; inaccessible records are reported as gaps.

## Commands and package

HOME, HELP, SAVE, LOAD, BACKUP, RESTORE, VOLT, ATLAS, CHRONICLE, RECOVERY, REWIND. Japanese aliases use the same actions. Management features branch from HOME or the relevant menu.

The package contains plugin definitions, the DIVE and VOLT Skills, references, icon, version details, and notes. It contains no individual simulation history or user-specific simulation names.
