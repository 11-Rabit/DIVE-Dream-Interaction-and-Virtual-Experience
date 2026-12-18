# DIVE ChatGPT Plugin Kit

The current archive is プラグイン登録用ZIP/DIVE_4.0.0.zip. It contains a single DIVE plugin with two Skills: DIVE and VOLT.

The eleven top-level commands are HOME, HELP, SAVE, LOAD, BACKUP, RESTORE, VOLT, ATLAS, CHRONICLE, RECOVERY, and REWIND. Japanese aliases call the same actions.

Each story turn writes one CHRONICLE TXT containing the exact transcript and an updated NEXT TURN DIRECTIVE. Normal turns do not generate extra STATE, INDEX, audit, journal, or continuation files. DIVE handles startup, resume, and pause; BOOT is retired without a replacement.

User simulation data is stored outside this kit. Nothing here contains the history that would be needed to migrate existing simulations.