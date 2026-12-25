# DIVE 4.1.0 package notes

This package implements the DIVE 4.1.0 information model and is intended for general use. It includes one plugin with the DIVE and VOLT Skills.

## Information model
- ATLAS is one concise file of current valid settings.
- INDEX is one table of contents mapping searchable topics to CHRONICLE turn IDs.
- CHRONICLE contains actual turn transcripts and may be corrected in place through the explicit correction workflow.
- NEXT TURN DIRECTIVE is a separate, refreshed continuity section.
- No edit-history or prior-revision files are created for settings, indexes, or narrative records.
- Ordinary turns read ATLAS, INDEX, the latest ten CHRONICLE turns, and source records returned by the INDEX search.
- INDEX initial setup is a separate full-history management action; it reports incomplete source coverage.
- VOLT snapshot generations remain immutable; restoring current files requires preview and explicit approval.

The package and README contain no user-specific simulation names or histories. The repository has no user CHRONICLE data, so no INDEX was initialized from personal simulation records in this release.
