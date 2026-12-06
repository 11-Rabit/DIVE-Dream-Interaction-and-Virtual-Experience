# DIVE

**Full name:** Dream Interaction & Virtual Experience  
**Repository-managed version:** 1.0.0  
**Available source version:** 2.0.0

DIVE is the simulation system. It provides the initialization flow, home environment, and simulation management.

## Internal functions

- **CHRONICLE**: Records simulation progression. The intended behavior is to create a distinct text (`.txt`) record for each turn, preserving the turn's dialogue and events. A status message alone is not proof that a file was saved; the actual files must be inspected.
- **ATLAS**: Organizes simulation settings and reference materials into managed files. It is initialized when a simulation is set up and updated when relevant settings or reference data change. It should not be rebuilt from scratch every turn.

CHRONICLE and ATLAS are internal DIVE functions, not independently versioned plugins.

## Verification status

The design intent above is not, by itself, proof of runtime behavior. Verify actual file creation and persistence in the target environment before marking either function as operational.
