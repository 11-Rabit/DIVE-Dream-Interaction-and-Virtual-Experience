# DIVE VOLT Continuity Reference

VOLT is an internal DIVE snapshot-management feature. This reference applies only to explicit continuity-read commands or legacy standalone VOLT handoffs, never ordinary story turns.

Before drafting an ordinary story turn, read ATLAS and do not access VOLT. If the user explicitly requests `DIVE VOLT CONTINUITY READ`, read only the selected verified snapshot and disclose its source save_id, slot_id, generation, branch_id, last_included_turn, and integrity status. This is a management action and does not restore or mutate DIVE files. Prefer newer established facts in ATLAS and the active conversation over older VOLT facts. Preserve UNKNOWN and conflicts; do not invent missing details.

Use the active conversation for recent events. Do not read CHRONICLE, STATE, turn audit, pending transactions, resume capsules, or the full CHRONICLE index during ordinary turns.

If the user explicitly requests a VOLT handoff, emit the supported DIVE-VOLT-HANDOFF schema and disclose missing evidence. A handoff does not substitute for VOLT's own validation.
