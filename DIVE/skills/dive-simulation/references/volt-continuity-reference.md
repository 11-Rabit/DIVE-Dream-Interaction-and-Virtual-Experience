# DIVE and VOLT continuity boundary

VOLT is a separate specialist Skill inside the same DIVE plugin. The ChatGPT host selects Skills based on the request; direct skill-to-skill invocation is not guaranteed. This reference applies when the user explicitly requests a continuity read or historical supplementation and the VOLT Skill is available.

Read only the selected verified snapshot. Report its save_id, slot_id, generation, branch_id, last_included_turn, and integrity status with extracted facts. A snapshot is a historical capture and does not replace the active one-file ATLAS or INDEX by itself. Mark missing/conflicting facts UNKNOWN/WARNING. Prefer current ATLAS and relevant CHRONICLE source text for present facts.

On ordinary turns, DIVE reads ATLAS, INDEX, the latest ten CHRONICLE records, and relevant CHRONICLE source records found through INDEX. VOLT snapshot files are not read or written unless historical supplementation is needed or the user requests a VOLT operation. No VOLT snapshot is created per ordinary turn.
