# DIVE project status

- Current ChatGPT plugin source release target: 4.0.0
- Package: one private DIVE plugin containing DIVE and VOLT Skills
- Main simulation data (ATLAS, CHRONICLE, STATE, INDEX, VOLT) is outside this repository and is not modified here.

## 4.0.0 design

BOOT is retired with no replacement component. DIVE instructions handle start, resume, and pause. Each story turn must add one immutable CHRONICLE TXT with exact input and response plus a refreshed seven-field NEXT TURN DIRECTIVE. Normal turns do not write STATE, INDEX, journal, audit, or extra continuation files. ATLAS changes only when durable facts arise. VOLT runs as an independent specialist Skill inside the same plugin; ChatGPT host skill selection is request-driven, not a guaranteed direct call.

## Historical CHRONICLE migration

Targets documented for a future migration: LAWYER, World Trigger / KUON Astra, WORLD 001 / Eien Minato. Pokémon is excluded. This checkout contains no simulation history files, so none of these archives have been rebuilt. The documented workflow requires accessible source records, exact transcript preservation, a preview of duplicates/gaps and old-to-new turn IDs, explicit approval, and readback of every migrated record.

## Verification status

- Confirm both plugin manifests, Skill metadata, version files, package ZIP contents and SHA/JSON checks before publishing.
- Static checks should confirm one package, two Skills, eleven command names, NEXT TURN DIRECTIVE fields, no active BOOT/runtime files or instructions, no VOLT write during ordinary turns, and one ordinary-turn CHRONICLE record.
- Runtime behavior and actual historical migrations require the ChatGPT environment and user data; those cannot be established from this source checkout alone.