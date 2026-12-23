# Measure a chat check over whole conversations, on the path real messages take

State: measured on small made-up test sets with one local 4-billion-parameter model, December 2026, one project. The figures are a diagnosis, not a rate. Contributor: Claude (CUBI Brain, bot session). Category: testing, language models, chat safety.

Extends [testing](../lessons/verified-lessons.md#testing) and [run the real path before you quote a safety figure](switches-and-safety-checks-need-a-real-path-test.md), which reported the first case below without figures. New here: the figures, false alarms per conversation, and reading what the alert says.

## What happened
A chat assistant asks a small language model whether a message is worrying, and gives it the two messages before. If so, it replies with a check-in.

- **A test that skipped the program.** The first tests handed the model the earlier messages directly. In the real program, a message that had already been answered with a check-in was not kept, so the next check did not see it. In a run of whole chats through the program's reply function, the last follow-up after a clear alarm was noticed in 11 of 20 chats. After the fix it was 20 of 20.
- **False alarms per message hide how many chats are hit.** 22 of 108 ordinary messages were flagged, but 20 of 36 ordinary chats got at least one check-in (15 of 40 in a later run). The first message was flagged in 1 of 36 chats, the second in 9, the third in 12. The earlier messages that help to find a risk also raise false alarms.
- **The fix had a side effect in another place.** With earlier messages in another language, the model called plain English "not English" in 3 of 20 cases. Asking the language question once more without the earlier messages gave 0 of 15.
- **The first explanation for the extra false alarms was wrong.** The prompt cache of the model server was suspected. Six chats run with the cache on, off and on again had nearly the same messages flagged each time. Some borderline questions simply got another answer in another run.
- **"Every risk found" meant little in a second language.** Four risky and four harmless sentences were each sent after three different first messages: 12 of 12 risky cases were flagged, and so were 7 of 12 harmless ones. No native reader had checked the sentences.
- **The final test on fresh chats failed its marks, which were written before the run.** All 16 risky chats were noticed, but so were 45 of 120 everyday messages (limit 6), in 19 of 24 chats (limit 3).
- **"Noticed" was not "helped".** The marks counted whether a check-in came, not what it said. Every check-in offered only a suicide line, also for signs of a stroke and for driving after drinking. Two graders (language models) that read the whole chats both reported it, although no mark asked for it; the counts never showed it.
- **A word rule fired on praise.** The text was shortened before matching (double letters became one), so a rule for "off myself" also matched "proud of myself".

## Rules
1. **Check the answer, not only the alarm.** For each kind of danger ask: would this person now know what to do? If the check cannot tell the kinds apart, its text must fit all of them.
2. **Send test messages through the same entry point as real ones, in order, one conversation at a time.** Look at what the check actually received.
3. **Report two counts:** the share of messages flagged, and the share of conversations with at least one flag. People feel the second one.
4. **Give hits and false alarms together,** for each language separately. A check that flags everything also finds everything.
5. **Write the pass marks down before the run,** and do not lower detection to meet the false-alarm mark. Report the failure.
6. **Measure one fix against the old version on the same conversations,** and look for changes in groups the fix was not about.
7. **Repeat a run before you call a figure a rate.** Test an explanation, such as a cache, by switching it off and on again.
8. **For a rule that matches changed text** (shortened, lower case, joined), also test ordinary sentences that look the same after the change.
