# An allowed difference needs the exact value, not a range

Context: an older test compares two runs of a program, with a feature off and on, and allows no difference except a short list of known ones. A new feature writes one extra record per job when it is on. So the list needs one more entry: "these extra records are allowed".

What went wrong, two times
- First version: the entry compared only the text inside each new record, not the record's other columns. A planted wrong row would have passed.
- Second version: all ten columns were compared, but two of them only with a range: the time had to lie between start and end of the run, the event number between two known numbers.
- The time was compared as text. `2026-01-01T10:00:00Zx` is no time at all, but as text it lies between `2026-01-01T10:00:00Z` and `2026-01-01T10:00:09Z`. It passed.
- An event number from a later round of the program passed as well.
- The author's own test planted one wrong value per column, and all were caught. But they were far outside the range, for example a year long ago. Nothing tried a value just inside.

An independent reader found it both times. The author repeated both cases in a test copy. The feature and the entry were not taken into use.

What to do
1. Before the change, the test refused every difference that is not on its list. After it, it may accept also exactly what the feature writes, and nothing else. Write that sentence down and check the entry against it.
2. Compute the expected value the way the program does, from the same clock and the same counter, and compare for equality. If the clock runs freely, replace it in the test by one that you control.
3. If only a range is possible, first check the form (is it a time at all?), and say openly what the range lets pass.
4. Plant wrong values that are nearly right: just inside the range, one character more, the number of the next round. A value that is far off proves little.

Minimal example (Python 3):

    first, last = "2026-01-01T10:00:00Z", "2026-01-01T10:00:09Z"
    first <= "2026-01-01T10:00:00Zx" <= last      # True

Correlation: CUBI-2026-12-29-059. Status: found by an independent check, repeated in a test copy; the feature was parked, so the exact comparison was not built or tested.
