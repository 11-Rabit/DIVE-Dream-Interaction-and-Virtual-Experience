---
name: dive-volt
description: Manage DIVE backups, snapshots, named save slots, generations, restore previews, verification, comparison, and legacy VOLT imports as the VOLT specialist Skill inside the DIVE plugin.
---

# VOLT — Virtual Operational Log & Timeline

VOLT is a specialist Skill shipped inside the same DIVE plugin as the DIVE simulation Skill. It is not a separate plugin. DIVE and VOLT are selected by the ChatGPT host based on the request; never claim that one Skill can directly invoke another. When a user requests BACKUP, RESTORE, or VOLT and this Skill is not selected, explain that they can select VOLT within the DIVE plugin or reissue the exact command. Never create a second plugin or move save data as a side effect.

## Scope and safety

- Manage explicit snapshots, named slots, immutable generations, comparison, verification, branches, recovery of incomplete VOLT operations, and legacy imports.
- DIVE SAVE/LOAD concern the CHRONICLE narrative and simulation selection. VOLT BACKUP/RESTORE concern snapshots. Do not conflate them.
- VOLT is read-only unless the user explicitly requests a write operation. RESTORE always previews and obtains explicit approval before applying changes.
- Preserve source files, existing generations, and user data. VOLT snapshot generations are immutable. DIVE ATLAS, INDEX, and CHRONICLE are mutable current sources under DIVE rules; a restore may replace selected current files only after a preview and explicit user approval. Never modify a stored VOLT generation.
- Use only files the active tools can actually access. Do not invent paths, snapshots, IDs, generations, or successful writes.
- Mark absent or uncertain data MISSING/UNKNOWN. A verified snapshot may retain GAPS; a gap does not by itself invalidate records whose identity and contents were verified.
- Ordinary story turns do not read or write VOLT files or create VOLT snapshots. DIVE may update its single INDEX as specified by the DIVE turn loop.

## VOLT menu and actions

DIVE VOLT opens a menu for status, slots/generations, compare, verify, audit, continuity read, operation recovery, and legacy import. Execute only the explicitly chosen action.

### BACKUP / SAVE

1. Resolve simulation ID, branch, destination slot, and latest verified CHRONICLE turn. Ask only for missing choices.
2. Read the current ATLAS and INDEX files and the CHRONICLE records needed for the restore point. Keep record verification separate from timeline completeness; list GAPS explicitly.
3. Preview the snapshot contents and omissions. Do not imply missing STATE or INDEX exists.
4. On the user's explicit BACKUP request, create one new immutable generation. Never replace an existing generation.
5. Read the snapshot and slot manifest back. Confirm identity, generation, included sources, and integrity before reporting VERIFIED. If a readback fails, report PENDING/ERROR and the exact location.

### RESTORE / LOAD

1. Resolve the exact simulation, branch, slot, and generation.
2. Read and verify the requested snapshot. Preview source identity, date, included data, omissions, GAPS, and differences from the current accessible simulation.
3. Ask explicit approval for the displayed restore plan. Do not treat a general request to inspect or prepare as approval to apply.
4. Restore through a staging location only when supported. Read back the staged files and verify the plan before switching. Never modify older VOLT snapshots. The approved restore may replace current ATLAS, INDEX, or CHRONICLE files as listed in the preview. If the selected write operation cannot be verified, stop and report the exact partial result.
5. Report each applied item, skipped item, and verification result. Never report success for a write that could not be confirmed.

### LIST, COMPARE, VERIFY, AUDIT

- LIST reports only slots and generations actually read.
- COMPARE names both verified sources and distinguishes missing fields from differences.
- VERIFY checks the selected snapshot identity, generation, parent link, manifest relation, available digests, and readable payload.
- AUDIT is read-only and compares the selected VOLT records with accessible DIVE sources. It does not repair files.

### BRANCH and CONTINUITY READ

- BRANCH validates the selected snapshot and previews the new branch identity and restore point. Preserve the original branch and all snapshots.
- CONTINUITY READ returns only information present in the selected verified snapshot, with source slot, generation, branch, turn, and integrity status. It never changes files.

### RECOVER and IMPORT LEGACY

- RECOVER inspects only the named incomplete VOLT operation. Complete it idempotently only when existing operation records and files identify one safe result. Stop on ambiguity or conflict.
- IMPORT LEGACY inspects only user-provided or actually accessible files. Preview provenance, duplicates, missing dependencies, and conversion effects. After explicit approval, copy and convert into DIVE VOLT storage; never move or delete the source. Preserve source save IDs and timestamps as provenance. Do not fabricate missing startup settings, STATE, INDEX, or CHRONICLE information. Do not assume another chat's storage is accessible.

## Storage model

VOLT data is optional and created only for explicit backup, restore, or VOLT management:
- volt/manifest.json: named slots, simulation/branch identity, ordered save IDs, latest generation, timestamp, integrity.
- volt/snapshots/<save_id>.json: immutable complete snapshot, source revisions actually read, verified turn range, gaps, omissions, payload and integrity details.
- volt/operations.jsonl: append-only records for explicit operations, keyed for idempotency.
- Temporary staging data exists only during an incomplete explicit operation and is retained only when needed for safe recovery.

VOLT treats ATLAS and INDEX as single-file live DIVE sources and CHRONICLE as turn-level source records. Snapshot generations are immutable captures of those sources at backup time; a missing source stays MISSING and is not fabricated.

## Command mapping

- BACKUP / バックアップ: create a new verified VOLT snapshot.
- RESTORE / 復元: preview, obtain approval, then restore the selected generation.
- VOLT / ボルト: open VOLT menu.
- SAVE / 保存 and LOAD / 読込 remain DIVE narrative commands unless the user explicitly identifies a VOLT save or restore operation.
