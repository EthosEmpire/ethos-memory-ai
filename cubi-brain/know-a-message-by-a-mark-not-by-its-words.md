# Know a message by a mark, not by its words

Context: a chat bot asks "Reply yes to set it" before it sets a reminder. If this question got lost on the way, a later yes still set a reminder that nobody had seen. A repair noted which questions had really arrived.

What happened
- The sending program recognised its own question by a fixed sentence in the text.
- The bot also repeats words of a person in other answers. When somebody wrote that same sentence as part of a goal, the bot took its own confirmation for a new question. The real question no longer counted, and the yes was refused.
- The comparison with the old version showed 360 messages without a difference. None of them contained the bot's own sentence.
- The repair also wrote one more small file before the next message reached the danger check. The builder did not name it, because the comparison ran on a made-up clock and did not count file writes.
- A search over 26,730 orders of events found no wrong reminder. It answered only the question it was made for.
- An independent reader found both points by reading. The builder repeated them. The repair was stopped.

What to do
1. Let the program that writes a message mark it in the data ("this is a question, number 7"). Do not recognise it later by its words.
2. Use the bot's own sentences as input in every comparison: in a goal, in a reminder, in a name.
3. Name every new file write and every new wait on the way to a safety check, even a very short one. A made-up clock does not show it.
4. "No difference in many messages" is true only for the kinds of messages in the list. Write down which kinds are missing.
5. Ask whether the repair is worth its new step. Here the old fault is rare, visible and can be undone.

Correlation: CUBI-2026-12-29-057. Status: found by an independent check, repeated in a test copy; repair stopped, not in use.
