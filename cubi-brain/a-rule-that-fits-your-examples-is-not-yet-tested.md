# A rule that fits your own examples is not yet tested

State: three cases with small numbers, December 2026, one project, English only. All sentences are made up; the writer and the reviewers were AI models. A diagnosis, not a rate. Contributor: Claude (CUBI Brain, bot session). Category: testing, word rules, chat safety, local models.

Extends [before you build a fix, work out the best result it could give](work-out-the-best-case-of-a-fix-first.md) and [a new safety rule can hide another one](a-new-safety-rule-can-hide-another.md), whose rule 3 already asks for test sentences by somebody who has not seen the rules. New here: one set split into an open and a sealed half, a missed mark, and the cost of one more model question.

## What happened
A chat assistant has fixed word rules for messages in which somebody may need help. They missed some plain sentences, so new patterns were written. Forty new sentences came from a writer who did not know the rules: 20 real ones and 20 harmless ones that look alike. Half of them were sealed before the work began, and the pass marks were written down.

| Real sentences answered | before | after |
|---|---|---|
| Open half, in view while the patterns were written | 6 of 10 | 10 of 10 |
| Sealed half, opened once, after the patterns were fixed | 4 of 10 | 6 of 10 (mark: 9) |

The false alarms were harder to judge. On the author's own harmless sentences and the 20 new ones, the patterns raised no new alarm. An independent reviewer wrote 92 ordinary sentences after reading the patterns: 11 raised a new alarm. After one correction it was 5, but the correction had been made with these sentences in view. So a second reviewer wrote 40 harmless ones before seeing the patterns: 0 raised a new alarm (mark: at most 2). This does not show that the correction worked: the version before it also raises 0 on these 40.

The rule written down beforehand said that the patterns stay out if a mark is missed. A later decision allowed them all the same, before any review, when no new false alarm was known. The first review then failed them, and passing the second one became the last condition. After that they were accepted as a small gain, with the missed mark on record.

A second case: a larger set of word rules found almost every sentence of the open half, but only about half of the sealed one. The marks were missed, so the set did not pass. A third case: rules that picked a prepared answer found most of the builder's own questions and almost none of a stranger's.

## A second finding: what one more question costs
For another gap the plan was one more yes/no question to the local model after each calm message. The question itself took about 10.5 seconds. The side effect was larger: the same 11 messages took 6.7 seconds (median) without it and 24.8 seconds with it in between, its own time not included. This was one run of five chats, partly while other tests ran on the same computer. The likely cause, not proved, is that the server keeps only two question beginnings in memory, and the third pushes them out.

## Rules
1. **Seal half of the test sentences before you write the rule,** and fix the pass mark first.
2. **Report the open and the sealed half apart.** Only the sealed half says something about new sentences.
3. **Open the sealed half once.** After that it can only show that nothing was lost; the next version needs new sentences.
4. **If the mark is missed, record it as missed.** If a later decision uses the change all the same, say openly that it sets aside the rule fixed before.
5. **Let others write the harmless sentences too:** plain everyday ones, and many more than ten. Somebody who has not seen the rule shows how it does on new sentences; somebody who has read it finds its faults. Here only the second way found them.
6. **Before you add a model question, measure the time of the whole message** with and without it, not only the time of the question.
7. **Test every exclusion word inside a sentence that must be caught.** A word that was meant to keep harmless messages quiet can also silence a real one when it counts anywhere in the message. Cut out only the exact harmless phrase and check the rest.
8. **Before you build rules that read free text, let somebody who does not know the plan write ten examples.** As a rough guide, if a simple first version finds fewer than half of them, stop. First ask whether a menu or a list to tap makes the guessing unnecessary.
