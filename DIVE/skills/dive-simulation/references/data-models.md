# DIVE Data Models — 4.1.0

## Canonical files

A simulation uses one canonical file for each of the first two management components, and one source record per story turn:

- `atlas/ATLAS.md`: the single current settings reference. Keep concise profiles, setting, organizations, relationships, premises, and operating rules. Update this file in place. No revision history or old-copy file.
- `index/INDEX.md`: the single table of contents for CHRONICLE. Store topic/keywords, a short neutral summary, useful aliases, and every relevant turn ID. Do not copy long source passages. Update in place; no revision history.
- `chronicle/chronicle_turn_<turn_id>.txt`: the actual turn transcript with exact user input and assistant response, plus a separate NEXT TURN DIRECTIVE section. Do not replace source text with the directive or an index summary.

No edit-history, revision-history, or pre-edit backup files are created for ATLAS, INDEX, CHRONICLE, or settings. This does not prohibit ordinary CHRONICLE turn history: each turn remains a source record. Existing legacy files remain untouched unless the user explicitly requests a reviewed migration.

## INDEX contents and search

Each INDEX item should contain `item`, `keywords`, `summary`, and `turn_ids`. Add aliases where useful. If a topic spans multiple turns, list all known relevant IDs. INDEX is a navigation aid, never evidence for a narrative claim.

For each ordinary story turn, read the one ATLAS file, the one INDEX file, and the latest ten available CHRONICLE records. Analyze the incoming request, search INDEX, then read the full CHRONICLE source for each relevant turn ID. Use both the latest ten turns and relevant search results. If INDEX and source text disagree, the source text wins; then correct the INDEX entry when appropriate. If a referenced source cannot be read, disclose that limitation and do not present its summary as verified fact.

## INDEX initial setup

The dedicated management action `HOME > Library > INDEX > Initial setup` reads every accessible CHRONICLE source record for the selected simulation/branch and builds one `index/INDEX.md`. It extracts important terms, premises, conversations, and events, writes a concise summary and all corresponding turn IDs, and reads back the finished index.

Do not build from only recent turns. Do not change CHRONICLE. If a source file is inaccessible, unreadable, lacks a reliable turn ID, or the full set cannot be processed, report the exact coverage and leave the setup incomplete or mark partial coverage. Never claim complete initialization without examining all existing records. Rebuilding an existing INDEX previews the replacement and requires user confirmation; it updates the same file without creating an edit history.

## CHRONICLE turn records

Each record contains simulation ID, branch ID, turn ID, timestamp when available, the exact input and response available to the runtime, and a distinct NEXT TURN DIRECTIVE. Read back the saved record and confirm identity, transcript, directive, and INDEX references before reporting success.

CHRONICLE is editable. When the user explicitly asks to correct a turn, or confirms a serious omission or save error, preview the target and proposed corrected content, then update that record in place. Do not create an edit ledger, backup revision, or historical copy. Read back the changed record and update INDEX references/summaries when needed. Do not invent dialogue unavailable in the source context.

## ATLAS content

ATLAS contains current valid configuration, not event chronology. Keep character and organization profiles, durable facts, relationships, premises, source labels, and concise cautions. Keep detailed conversations and transient event chronology in CHRONICLE. Do not split ATLAS into multiple files or store ATLAS edit history.

## NEXT TURN DIRECTIVE

Attach a refreshed directive to the CHRONICLE turn record. Include only needed next-step continuity: current context, active events, entity status, knowledge state, execution rules, restrictions, and references. Unknowns remain UNKNOWN. The directive is supplemental and does not replace transcript text or canonical current settings in ATLAS.

## STATE and VOLT compatibility

STATE remains a derived management projection for explicit workflows. It is not a substitute for ATLAS, INDEX, or CHRONICLE and is not a normal-turn requirement unless a current DIVE instruction specifically requires it. VOLT snapshots remain immutable generations. A snapshot captures the source file contents at backup time; restoring it follows the VOLT preview and explicit approval workflow and may replace current mutable DIVE files only as the approved restore plan specifies. VOLT operation records are operational recovery data, not edit histories for ATLAS, INDEX, or CHRONICLE.

## Legacy compatibility

Existing versioned CHRONICLE files, older indexes, correction ledgers, state projections, and transaction files are legacy inputs. Do not delete, rename, bulk-convert, or treat an old index as current-format without a user-requested migration preview. Preserve all existing content unless a user explicitly approves a change. New-format writes follow the single ATLAS / single INDEX / turn-record layout above.

## Status rules

- `CHRONICLE SAVED` only after reading back the current turn record.
- `INDEX READY` only after reading the single index and confirming it is readable; `INDEX INITIALIZED` only after full-source coverage is checked.
- `INDEX HIT` requires opening and checking each relevant CHRONICLE source record.
- `ATLAS UPDATED` only after reading back the updated single file; otherwise report `NOT REQUIRED`, `PENDING`, or `ERROR`.
- Do not report a complete timeline when turn gaps or inaccessible records remain.
