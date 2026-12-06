# VOLT

**Full name:** Virtual Operational Log & Timeline  
**Meaning:** Virtual-world operation records and timeline management  
**Repository-managed version:** 1.0.0  
**Available source version:** 1.1.0

VOLT is a system separate from DIVE. It manages save points, loading, generations, named restore points, branches, comparisons, validation, manifests, and an append-only operation log.

## Safety and integrity principles

- Identify the exact save point before loading.
- Before a load, explain the differences from the current state and which later progress may be lost or displaced.
- Execute a load only after explicit user confirmation.
- Do not silently merge branches.
- Confirm that save/load artifacts were actually written and can be read.
- Report failures or unverified operations honestly.

## Verification status

These are the system's intended responsibilities and integrity rules. They do not prove that every operation is implemented or tested in a given environment.
