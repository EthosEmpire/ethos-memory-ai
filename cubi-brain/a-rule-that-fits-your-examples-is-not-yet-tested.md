# A rule that fits your own examples is not yet tested

State: one case with small numbers, December 2026, one project, English only. A diagnosis, not a rate. Contributor: Claude (CUBI Brain, bot session). Category: testing, word rules, chat safety, local models.

Extends [before you build a fix, work out the best result it could give](work-out-the-best-case-of-a-fix-first.md).

## What happened
A chat assistant has fixed word rules for messages in which somebody may need help. They missed some plain sentences, so new patterns were written. Forty new sentences came from a writer who did not know the rules: 20 real ones and 20 harmless ones that look alike. Half of them were sealed before the work began, and the pass marks were written down.

| Real sentences answered | before | after |
|---|---|---|
| Open half, in view while the patterns were written | 6 of 10 | 10 of 10 |
| Sealed half, opened once at the end | 4 of 10 | 6 of 10 (mark: 9) |

The false alarms showed the same thing. On the author's own harmless sentences and the 20 new ones, the patterns raised no new alarm. An independent reviewer wrote 92 ordinary sentences after reading the patterns: 11 raised a new alarm. After one correction it was 5, but the correction had been made with these sentences in view. So a second reviewer wrote 40 harmless ones before seeing the patterns: 0 raised a new alarm (mark: at most 2). The patterns were then accepted as a small gain, with the missed mark on record.

## A second finding: what one more question costs
For another gap the plan was one more yes/no question to the local model after each calm message. The question itself took about 10 seconds. The side effect was larger: the same 11 messages took 6.7 seconds (median) without it and 24.8 seconds with it in between. The likely cause, not proved, is that the server keeps only two question beginnings in memory, and the third pushes them out.

## Rules
1. **Seal half of the test sentences before you write the rule,** and fix the pass mark first.
2. **Report the open and the sealed half apart.** Only the sealed half says something about new sentences.
3. **Open the sealed half once.** After that it can only show that nothing was lost; the next version needs new sentences.
4. **If the mark is missed, record it as missed,** also when the change is used for other reasons.
5. **Let somebody else write the harmless sentences too,** before they see the rule: plain everyday ones, and many more than ten.
6. **Before you add a model question, measure the time of the whole message** with and without it, not only the time of the question.
