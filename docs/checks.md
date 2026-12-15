# Checks

## Profile not copied forensically

Key `profile_copied_forensically`, severity critical, weight 20. Opening a live profile alters timestamps and databases. Fix: Copy profiles with forensic methods before any parsing.

## Artifact hashes not verified

Key `hashes_verified`, severity critical, weight 18. Unverified copies cannot prove the evidence is unchanged. Fix: Hash at collection and verify before analysis.

## SQLite WAL files not included

Key `sqlite_wal_included`, severity high, weight 14. Recent history often lives only in write-ahead logs. Fix: Collect database, WAL and SHM files together.

## Timezone basis not documented

Key `timezone_basis_documented`, severity high, weight 12. Browser timestamps misread by hours break timelines. Fix: Document UTC basis, local offset and clock skew.

## Parsing tool not validated

Key `tool_validated`, severity high, weight 12. Unvalidated parsers drop or misread records silently. Fix: Validate the parser against known test profiles.

## Private-browsing gaps not noted

Key `private_browsing_gaps_noted`, severity medium, weight 10. Absence of history is not absence of activity. Fix: Record private-mode and clearing gaps in the report.

## Raw exports not preserved

Key `exports_preserved_raw`, severity medium, weight 8. Only screenshots survive means nothing can be re-examined. Fix: Preserve raw databases and full exports with the case.

## Analyst notes not signed

Key `analyst_notes_signed`, severity low, weight 6. Unsigned notes weaken the examination record. Fix: Sign and date contemporaneous analyst notes.
