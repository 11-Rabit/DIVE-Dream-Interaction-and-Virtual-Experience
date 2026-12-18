# DIVE 4.0.2 package notes

This package is synchronized with the current ChatGPT plugin release. It contains one plugin with the DIVE and VOLT Skills, plus their reference materials and registration metadata.

## Current package
- Plugin version: 4.0.2
- BOOT is retired; DIVE instructions handle startup, resume, and pause.
- VOLT is a separate Skill within the same plugin for explicit snapshot and backup operations.
- Each story turn stores the exact transcript and seven-field NEXT TURN DIRECTIVE in one CHRONICLE TXT.
- STATE and INDEX are derived management views, not routine per-turn file writes.
- Host Skill selection is request-driven; plugin metadata cannot guarantee routing or direct calls between Skills.

## Package contents
- `plugin.json` and `.codex-plugin/plugin.json`: plugin definitions
- `skills/dive-simulation/`: DIVE instructions and references
- `skills/volt/`: VOLT snapshot workflow
- `assets/`: plugin icon
- `VERSION.json`, `README.md`, and `CHANGELOG.md`: release details

The package contains no individual simulation histories or user-specific simulation names. Refer to the repository CHANGELOG for verified historical changes.
