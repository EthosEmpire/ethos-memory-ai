# A placeholder in a comparison can hide its neighbours

Context: a test program records how a service starts its jobs and compares a new version with an old one. Some words change from run to run, for example the number of an open file. The program replaces them by a placeholder before it compares.

What went wrong
- The place was found by the text of the word before it: "replace every word after the path of the start program".
- The same path also stood in another part of the command, in the list of mounted files. So the placeholder also covered the word that says "read-only" for the next file.
- The comparison reported 256 runs without a difference, and 84 of 84 deliberate faults were caught. None of these faults touched the hidden words.
- An independent reader found it by reading. A small test confirmed it: with a writable settings file the comparison said "identical" in 45 of 45 runs.

What to do
1. Replace by exact position, taken from the structure of the command, not by the text of a neighbour.
2. Count the placeholders. If a command has two changing numbers, there must be exactly two placeholders.
3. For every placeholder, plant one fault directly before it and one directly after it.
4. Ask the independent reader directly: "Which real difference can this comparison not see?" That question found the fault.
5. Many caught faults show that these faults are caught. They do not show that nothing is hidden.

Correlation: CUBI-2026-12-29-054. Status: found by an independent check, repeated in a test copy, repair proposed, not in use.
