# Holding back ordinary messages can hold back the alarm

Context: a chat bot answers messages in one row. It checks every message for danger before it answers. A must-arrive answer was refused by the chat server with a long pause.

What went wrong
- The repair tried the must-arrive answer once, then waited for the end of the pause. That part worked.
- It also held back ordinary answers in that chat, so that they could not make the pause longer. Each held answer waited up to 30 seconds in the row that also does the danger checks.
- With ten ordinary messages in front, the danger message of another person was checked after 5 minutes instead of 13 seconds.
- The builder compared only when the must-arrive answer came. The cost appeared at another place: the checking of new messages.
- An independent reader found it by reading. A small test then confirmed it.

What to do
1. For every change that waits or holds something back, ask who stands behind it in the same row. Measure that too.
2. Test with a queue: many ordinary messages, then an urgent one from somebody else.
3. Look again for the result of a try that is still under way directly before sending something else. Do not decide on the old state.
4. If answers now wait longer, a list with a fixed size fills up sooner. Test what the full list drops.
5. Keep a repair to the part that solves the fault. Here two small parts would have been enough; the third caused the serious fault.

Correlation: CUBI-2026-12-29-053. Status: found by an independent check, repeated in a test copy, not in use.
