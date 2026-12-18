# DIVE and VOLT continuity boundary

VOLT is a separate specialist Skill inside the same DIVE plugin. The ChatGPT host selects Skills based on the request; direct skill-to-skill invocation is not guaranteed. This reference applies when the user explicitly requests a continuity read or historical supplementation and the VOLT Skill is available.

Read only the selected verified snapshot. Report its save_id, slot_id, generation, branch_id, last_included_turn, and integrity status with extracted facts. This operation does not mutate CHRONICLE, ATLAS, STATE, or the snapshot. Prefer newer established facts in ATLAS and the active conversation over older snapshot facts. Preserve UNKNOWN and conflicts; do not invent missing details.

On ordinary turns, use the current conversation for recent events. Do not read CHRONICLE, STATE, INDEX, turn audit, pending operations, or all snapshots. No snapshot or VOLT file writes are part of a normal story turn.