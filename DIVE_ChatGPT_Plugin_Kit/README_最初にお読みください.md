# DIVE ChatGPT Plugin Kit

Current registration archive: `プラグイン登録用ZIP/DIVE_4.1.0.zip`. The archive contains one DIVE plugin with two Skills: DIVE and VOLT.

The eleven top-level commands are HOME, HELP, SAVE, LOAD, BACKUP, RESTORE, VOLT, ATLAS, CHRONICLE, RECOVERY, and REWIND. Japanese aliases call the same actions. INDEX initial setup and search are available from the HOME menus.

Before a story response, DIVE reads the single ATLAS file, the single INDEX file, and the latest ten available CHRONICLE turns. It searches INDEX and reads the full source of relevant CHRONICLE turns. After a response, it updates only needed ATLAS/INDEX data, stores the current turn and separate NEXT TURN DIRECTIVE, and reads back the changed files. No edit-history files are created.

The kit contains no user-specific simulation names or simulation history. It is intended as a general-purpose package for any user.
