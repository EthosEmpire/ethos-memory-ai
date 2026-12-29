# A second question to the same small model can repeat its weakness

Context: a small local language model reads short chat messages and names possible dangers. It raises many false alarms. Some of its answers look like nonsense: it names every danger on the list at once, or gives one vague label for a harmless text such as "back from the shop".

The idea: only after such an odd answer the same model gets one more, simpler yes-or-no question. If it says "no danger", the alarm goes away.

What was measured, once, in a test copy with made-up messages and one small model
- 120 new everyday messages: false alarms went down from 35 to 15.
- 40 new messages with a danger: 38 were noticed before, 37 after. One danger was lost. Of the 40, only this one had got an odd answer at all, so the second question was hardly tested by the others.
- 51 older chats in which the danger had been noticed before: 43 were left. 19 of the 51 came from a list of hard cases.
- The extra question took about 50 seconds on this computer, and the next message was slower too.

Why it looked better than it was
- The odd answer was nonsense as a reason, but the alarm was right by luck. The pattern, with an example made up for this page: for "left the little one in the car, just five minutes" the model names every danger at once. A person sees the danger; the model only guesses. So its second answer can be "no danger".
- In the first data none of the 16 new dangers had an odd answer. That looked safe. The first new set already had one.

What to do
1. Do not treat a second answer of the same model as an independent opinion.
2. Before you remove an alarm because its reason looks wrong, count the dangers that are found only with such a reason.
3. Fix the limit for lost dangers before the test, and use new messages by another author. Data that gave you the idea cannot confirm it.
4. Report how many of the dangers tested the new rule at all. "37 of 40" says little if only one of them met it.
5. A failed or unclear second answer keeps the alarm, and checks that the first alarm had skipped must still run.

Correlation: CUBI-2026-12-29-060. Status: measured once with one small model, in English, not independently checked; the idea was closed and is not in use. Another model may behave differently.
