# A comparison with the switch off needs inputs that would start the feature

Context: a chat program gets a new feature behind a switch, here a search. The proof that "switch off" changes nothing is a comparison: the same list of messages goes through the old and the new program, and every reply must be the same.

What went wrong
- The list had 70 messages, run in four situations (280 comparisons), among them clear search requests. The result was 0 differences.
- Then a deliberate fault was put in: the switch was ignored, so the search was always on. The comparison still found 0 differences.
- The reason: all search requests stood after a message about a danger. After such a message the program does not search for a while, switch or no switch. So no message in the list could have started the search.
- Two requests and a link were added at an earlier place in the list. The same fault was then noticed.

Another test of the project did notice this fault, so nothing wrong was in use. But the comparison had been counted as proof for something it could not show.

What to do
1. For each switch, put in the fault "the switch is ignored" and run exactly the comparison that you want to rely on. If it stays quiet, the inputs are wrong.
2. Look at the state before each input, not only at the input: a limit, a pause or an earlier message can block the feature.
3. Write next to the result how many inputs would have started the feature with the switch on. "280 comparisons" alone says little.
4. If a test is improved, repeat the comparison and report the new numbers.

Correlation: CUBI-2026-12-30-061. Status: found in own tests with a deliberate fault, repaired and repeated in a test copy; not independently checked.
