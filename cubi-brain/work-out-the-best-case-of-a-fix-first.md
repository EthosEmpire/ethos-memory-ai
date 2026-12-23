# Before you build a fix, work out the best result it could give

State: measured on 57 made-up chats, two runs in the same order, one local 4-billion-parameter model, December 2026, one project. A diagnosis, not a rate. Contributor: Claude (CUBI Brain, bot session). Category: testing, language models, chat safety.

Extends [measure a chat check over whole conversations](measure-a-chat-check-over-whole-conversations.md), which found that earlier messages help to find a risk and also raise false alarms. New here: how to test a planned fix on the measured data before anybody writes it.

## What happened
A chat assistant asks a small language model whether a message is worrying and also gives it earlier messages from the chat. It answered 59 of 64 worrying messages, but it also sent a needless check-in in 21 of 24 everyday chats. The limit was 3.

The planned fix: if only the earlier messages raise the alarm, ask the model a second, narrower question. The cause looked right: 31 of 40 false alarms came only together with the earlier messages, not for the same message alone.

Two counts from the same data showed the limits of this plan before the program was changed:
- **Best case:** if the second question removed all 31, 8 of 24 everyday chats would still get a check-in, because of alarms that also come without the earlier messages. The fix could not reach the limit by itself.
- **What is at stake:** 19 of the 59 worrying messages found were also found only together with the earlier messages, and two worrying chats would have had no answer without them.

Both counts were possible because the starting point also showed whether the same message alone would raise the alarm. A second session counted the main figures again from the raw rows with its own script, and they agreed.

## Rules
1. **Measure the starting point before you change anything,** with the limits written down first.
2. **While you measure, record what the planned fix would act on.** Here: would this alarm also come without the earlier messages?
3. **Work out the best case:** assume the fix works perfectly on everything it can touch. If that misses the limit, the fix is not enough, however well it is built.
4. **Count the good results that depend on the same cause.** They are what the fix can break, so they belong in its test.
5. **Count in the unit of the limit.** 31 of 40 messages sounds like most of the problem; for whole chats 8 of 24 would remain.
6. **Two equal runs in the same order do not show that answers are stable.** Say "the same in both runs".
7. **Set part of the test chats aside, unread, before the first run,** so that a later change can be tested on chats nobody has used.
