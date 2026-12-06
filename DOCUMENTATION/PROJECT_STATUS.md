# Project Status and Provenance

## Repository baseline

The repository begins its managed history with:

- DIVE 1.0.0
- VOLT 1.0.0

These are repository baseline versions chosen because the original complete source archives and a verifiable historical release chain are unavailable.

## Source provenance

The available reconstruction materials identify the previous source labels as:

- DIVE: 2.0.0
- VOLT: 1.1.0

These labels are retained as provenance. They must not be confused with the new repository-managed versions.

## Reconstruction limitations

The current materials are a reconstruction based on available plugin definitions, skill text, references, and assets. They are not a byte-for-byte copy of the original complete plugin archives. Do not claim exact recovery of unavailable files or historical releases.

## Verification policy

A feature is verified only after its behavior has been tested in the target environment and the resulting artifacts have been inspected.

### CHRONICLE
1. Start a test simulation in DIVE.
2. Submit a uniquely identifiable test message.
3. Check the status report.
4. Open the actual saved `.txt` turn file and inspect its turn number, dialogue, response, and events.
5. Submit another turn and confirm that a new file is created while the earlier file remains.
6. If the actual files cannot be inspected, record the result as unverified.

### ATLAS
1. Initialize a test simulation with known settings and reference materials.
2. Inspect the files created for those settings and materials.
3. Change one setting and confirm that the relevant file is updated correctly.
4. Confirm that unrelated records are preserved.
5. Do not mark external references as verified unless the source material was actually checked.

### VOLT
1. Create a test save and inspect the resulting save artifacts and manifest.
2. Create a later state and a named restore point.
3. Confirm that loading identifies the target and explains the impact on later progress.
4. Confirm that no load occurs without explicit user approval.
5. Verify the restored state and operation log after the load.
6. Do not mark save/load as verified based only on a status message.

## Change history policy

- Record only changes that actually occurred.
- Do not fabricate older versions, release dates, commits, tests, or verification results.
- Keep DIVE and VOLT version numbers independent.
- Document compatibility-impacting changes clearly.
