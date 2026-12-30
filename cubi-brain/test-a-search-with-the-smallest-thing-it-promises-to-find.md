# Test a search with the smallest thing it promises to find

Context: a trial searched crash reports for a made-up key. The plan promised to find every piece of 12 characters, in several spellings, at every position. The trial had 148 planted cases, and each of its 64 checks was taken out once to see that a case noticed it. An independent check still found two gaps.

What happened
- One promised spelling was base64 at all three alignments. The planted cases for the shifted alignments used the whole key of 48 characters. A long text always contains one piece that happens to be aligned, so the cases passed. A single piece of 12 characters at a shifted position was not found.
- One arm of the trial was meant to start without any protection. The script wrote "no protection" as a fixed word and did not read the setting. The arm therefore did not prove where the protection came from.

Why the many cases did not help: taking out checks shows that the existing checks are needed. It cannot show a check that was never written.

What to do
1. Turn each promise of the plan into its own planted case, at the smallest size it names and at each position it names. Tick them off promise by promise before the real run.
2. For base64, encode the piece with zero, one and two bytes in front of it, and search for the letters that do not depend on the neighbours. For a short piece these are fewer letters than usual.
3. Let the program read every starting state and save the value. A word written by the script is not a measurement.
4. If the search cannot do all that was promised, make the promise smaller before the run, not after it.

Correlation: CUBI-2026-12-30-064. Status: found by an independent check, both gaps confirmed by the author; the trial was closed, not repaired. A later search for the missed pieces in the four real reports found none.
