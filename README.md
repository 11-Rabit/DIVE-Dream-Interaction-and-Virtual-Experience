# DIVE
**Dream Interaction & Virtual Experience**

DIVE is a simulation environment for managing interactive virtual experiences. This repository is the development and version-control home for DIVE and its companion system, VOLT.

## Components

- **DIVE**: The simulation system, including initialization, the home environment, and simulation management.
- **CHRONICLE**: An internal DIVE function for recording simulation turns. The intended record is a separate `.txt` file for each turn.
- **ATLAS**: An internal DIVE function for organizing simulation settings, reference materials, world information, and related files.
- **VOLT**: A separate save, load, and timeline-management system for DIVE simulation states.

CHRONICLE and ATLAS are DIVE functions. They are not separate plugins in this repository's conceptual architecture. VOLT is maintained and versioned independently from DIVE.

## Initial repository baseline

| Component | Repository baseline | Previous source version |
|---|---:|---:|
| DIVE | 1.0.0 | 2.0.0 |
| VOLT | 1.0.0 | 1.1.0 |

The repository baseline is a new, honest starting point for version control. It does **not** claim that the previous source versions were 1.0.0, nor does it reconstruct unavailable historical releases. The previous version numbers are retained only as provenance.

## Repository contents

- `DIVE/`: DIVE plugin files and component-specific documentation.
- `VOLT/`: VOLT plugin files and component-specific documentation.
- `DOCUMENTATION/`: Project-level design notes, status, and operating documentation.
- `RELEASES/`: Release notes and packaged release artifacts, when created.

Only create or populate folders when there are actual files to place in them.

## Versioning

DIVE and VOLT have independent version numbers. Versions follow the general `MAJOR.MINOR.PATCH` format:

- `PATCH`: fixes and small corrections that do not add a feature.
- `MINOR`: backward-compatible functionality additions.
- `MAJOR`: significant changes that may break compatibility or alter core behavior.

Every release must describe what actually changed. Do not add retrospective entries for releases that cannot be verified.

## Current status

This repository baseline is a reconstructed working starting point based on the available plugin materials. It is not a byte-for-byte recovery of an unavailable original archive. Features must be tested in the target environment before being described as verified or fully operational.

See `DOCUMENTATION/PROJECT_STATUS.md` for provenance and verification notes.
