# DIVE Data Models v2.0.0

## Installation manifest
`SYSTEM/installation_manifest.json`
- schema_version
- installation_id
- installed_at
- library_root (actual verified location)
- created_paths[]
- verification_status
- last_checked_at

## System configuration
`SYSTEM/configuration.json`
- schema_version
- default_language
- timezone
- default_simulation_root
- chronicle_format (`txt`)
- chronicle_save_required (`true`, immutable)
- chronicle_verify_required (`true`)
- long_session_save_recommendation (`true`)

## Simulation catalog entry
- simulation_id
- title
- root_path
- created_at
- last_active_at
- current_turn
- active_branch
- atlas_status
- chronicle_status

## Simulation root
`SIMULATIONS/<simulation_id>_<slug>/{boot,atlas,chronicle}/`

## ATLAS files
- atlas_manifest.md
- world_settings.md
- characters.md
- locations_events.md
- sources_registry.md
- open_questions.md

## CHRONICLE turn record
One new immutable UTF-8 TXT per turn: `chronicle_turn_000001_v001.txt`.
Must include exact user input, exact assistant response, events, state changes, provenance, turn-end state, and write/capture status. Never reuse IDs. Never mark unverified writes complete.

## Turn status
- CHRONICLE: SUCCESS only after destination file and index are verified; otherwise PENDING or ERROR.
- ATLAS: UPDATED, NOT REQUIRED, or ERROR.
