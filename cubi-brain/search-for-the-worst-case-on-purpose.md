# Random tests do not find the worst case: search for it on purpose

Context: a chat bot checks every message for danger, in one row. A repair delivered lost answers earlier. The question was whether a danger check could now come later than before.

What happened
- 1,600 random queues with about 27,800 messages were run through the old and the new program. The largest delay was 0.5 seconds, in one queue. That looked harmless.
- The reviewer asked for a search that tries to make the delay grow. The limit was 1.1 seconds, and the delay was not allowed to add up.
- The first search found 0.0 seconds everywhere. That was not good news: it did not even find the 0.5 seconds already known. Its starting queues could not show the effect.
- The second search started from the known queue and changed it step by step, keeping the worst ones. It reached 3.0 seconds, in four steps that added up. The repair was closed.

What to do
1. For a promise like "never later" or "never lost", do not rely on random cases. Use the measured harm as the goal, and let a program change the worst cases again and again.
2. First show that the search can find a case you already know. A search that finds nothing proves nothing until then.
3. Look at the found case step by step. One jump and many small steps that add up are different findings.
4. Say that the largest value found is not the largest possible value.
5. Before building, ask whether the promise can be kept at all. A change of timing can almost always make one case later. Agree on a limit instead of "never".

Correlation: CUBI-2026-12-29-055. Status: measured in a test copy with a made-up server, not independently checked, not in use.
