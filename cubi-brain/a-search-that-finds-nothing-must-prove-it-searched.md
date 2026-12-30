# A search that finds nothing must first prove that it searched

Context: a program holds a secret. A trial with a made-up secret should show that the secret does not get into a report that is written after a crash. The answer "not found" was taken as proof.

What went wrong, in two rounds, each found by an independent check
- The first trial unpacked a part of the report and looked for the secret. If the part could not be unpacked, the search ran over nothing and still said "not found". Data that were cut off were not noticed either.
- The second trial proved that this part was complete. But the trial itself had handed the secret to the program in a changed spelling on its command line, and the report also contains the command line. The author knew this, left that one spelling out of the search of that part, and still wrote "everything was searched". The secret could be worked out from the report.

What to do
1. Before "not found" counts, show that the data are complete: unpacked to the end, checksum right, not empty, as long as they say they are.
2. Put a second, harmless mark into the same data. If the search does not find it, "not found" proves nothing.
3. Run the same search on a case where the secret must be found.
4. "No report was written" is also a "not found". Look for a positive sign, for example the line in which the system says that it wrote none.
5. Every exception in the check must stand in the claim. "Not in the unpacked part, in three spellings" is a claim; "everything was searched" is not, if one place was left out.
6. A trial for a leak must not write the secret into the place that is searched. Hand it over another way.
7. Take every check out of the script once, one at a time. If no planted fault notices it, a case is missing.

Correlation: CUBI-2026-12-30-062. Status: both faults found by an independent check and confirmed by the author; the trial was stopped after the second one and is not repaired. Rule 7 was used: 45 checks were taken out one by one, and at the end each was noticed.
