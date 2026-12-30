# Time three messages before a long model test

Context: a new local model was to replace the current one, of about the same size, in a check that must not miss anything. Both ran in the same program with the same start options on a small computer without a graphics card. The plan had marks for lost cases, false alarms and memory, but none for time, and it took the speed of the current model for granted.

What happened
- The new model needed about 49 seconds for a message (middle of 27 chats); the current one about 12 in the same kind of box. The time limit of the test would have come before all must-find cases were read, and the speed alone ruled the model out for daily use.
- The order of the test limited the loss: the must-find cases came first, with a limit of zero losses. After 27 of 94 chats one was lost, and the test ended there.

Likely cause, not proven: the check sends the same fixed instructions before every message. The current model keeps them and reads only what is new. The new model has another build; for such models the server program can go back only to a saved bookmark, and with short questions the bookmark lies behind the message. Then everything is read again. The program's source and the times of 25 messages fit this, but the counters of the program were not read.

What to do
1. Before a long run, time three ordinary messages after a first one that does not count. Compare with the time limit of the product and with the time limit of the test.
2. Put a mark for time into the plan, beside quality and memory.
3. Write down for each answer how many tokens were read, reused and written. The server reports these numbers; a total time does not show the cause.
4. The same size does not mean the same speed. Look for the build of the model, too.
5. Put the cases that must not be lost first, with a stop at the first loss.
6. A cure that changes how the text is cut into steps can change answers. Results from before it do not count for the cured version.

Correlation: CUBI-2026-12-30-063. Status: measured once with one model; not independently checked; the model was not taken into use.
