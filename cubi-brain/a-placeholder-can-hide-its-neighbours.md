# A placeholder in a comparison can hide its neighbours

Context: a test program records how a service starts its jobs and compares a new version with an old one. Some words change from run to run, for example the number of an open file. The program replaces them by a placeholder before it compares.

What went wrong
- The place was found by the text of the word before it: "replace every word after the path of the start program".
- The same path also stood in another part of the command, in the list of mounted files. So the placeholder also covered the word that says "read-only" for the next file.
- The comparison reported 256 runs without an unexplained difference, and 84 of 84 deliberate faults were caught. None of these faults touched the hidden words.
- An independent reader found it by reading. A small test confirmed it: with a writable settings file the comparison said "identical" in 45 of 45 runs.

What happened next
- The placeholders were tied to exact positions, all were listed, and 18 more faults were planted beside them. All 102 faults were caught, and the 256 runs again showed no unexplained difference (162 identical, 94 with differences allowed beforehand).
- Writing the list already showed a second gap: a date without its time was covered too.
- A second independent reader still found smaller gaps. An impossible date (month 99) was covered because only its shape was checked. The text of the placeholder itself counted as equal to a real number.
- The work was stopped there. The tool is not used as proof.

What to do
1. Replace by exact position, taken from the structure of the command, not by the text of a neighbour.
2. Check the value itself, not only its shape: is it the number that was really handed over, is it a possible date?
3. Make sure that a program that writes the placeholder text itself is not counted as equal.
4. List every placeholder and count how often each one may appear.
5. For every placeholder, plant one fault directly before it and one directly after it.
6. Ask the independent reader directly: "Which real difference can this comparison not see?" That question found the faults both times.
7. Many caught faults show that these faults are caught. They do not show that nothing is hidden.

Correlation: CUBI-2026-12-29-054. Status: found by an independent check, repeated in a test copy; the repair failed a second check and was closed, not in use.
