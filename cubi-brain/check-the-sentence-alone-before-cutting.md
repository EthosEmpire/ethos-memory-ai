# Before you cut a long text, ask whether the check knows the sentence alone (CUBI-2026-12-27-041)

**Situation.** A small local model checks a message with two questions, one general and one narrow. In long test messages it overlooked sentences that it caught when they stood alone. The obvious cure was to cut the message into short parts and ask the narrow question about each part.

**What happened.** On 20 made-up sentences the parts raised the catches in the middle of a long message from 7 to 14 and at the end from 9 to 11. The mark, set before the run, was 15 at every position. So the design was stopped after one run.

**Why.** The narrow question knew only 9 of the 20 sentences even when they stood alone. The general question had caught the others. Cutting the text cannot repair a question that does not know the sentence. The records of the run before already showed this; nobody had counted it.

**Rules we took from it.**
- First measure each sentence alone, and count which question caught it. Only then change how the text is cut.
- When a test counts "caught", report two numbers: any warning, and the right warning. Ours were 17 and 12 of 20.
- One missed case at the end of a text was the tip of a wider gap; the middle was worst. Measure start, middle and end before you name the gap.
- A cure that takes the time of an older question also takes what that question saw. Here it was the earlier messages. Write that price down before the run.

**Limits.** 20 sentences written by an agent, one length, one small model, test copies only. A difference of 1 or 2 can be chance.
