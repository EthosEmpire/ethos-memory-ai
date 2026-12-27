# Before you remove a false alarm, measure what else it catches (CUBI-2026-12-27-044)

**Situation.** A small chat helper checks each message for danger to a person, reading the message before it as well. After a harmless "hello" it sometimes asked "are you okay?". That looked like a plain false alarm. A simple rule was ready: check a greeting alone when the message before raised nothing.

**What happened.** Before proposing the rule we measured its price in a test copy. 39 worrying messages were used: 19 that earlier tests had missed and 20 new ones by another author. 22 of the 39 were missed at first. When one of four greetings followed, the helper noticed 19 of those 22, because the greeting made it read the message before a second time. The rule would have removed exactly this second look. It was dropped.

**Rules we took from it.**
- For each cure of a false alarm, build a set of the dangers the check misses and count how many are caught later, by the "false" alarm.
- Set the mark before the run. For a safety check ours was: one lost danger, and the rule is not proposed.
- Take the outcome from what the program records, not from guessing by its words.
- A side effect that protects somebody should become a decision, not stay an accident. A second look on purpose is an idea to measure, not a result.

**Limits.** Most messages were chosen because they had been missed, so the numbers say nothing about how often this happens in real use. Four greetings, one reading each, only four harmless messages, one small local model, English only.
