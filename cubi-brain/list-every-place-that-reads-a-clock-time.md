# List every place that reads a clock time, and let the test keep the list complete (CUBI-2026-12-27-048)

**Situation.** A small chat helper sets reminders. An update should ask for the person's city before it sets a reminder at a clock time, because without a city "5pm" would mean 5pm in UTC. The update also got a new command that moves a reminder. Everything ran in test copies only.

**What happened.**
- The question for the city was built into new reminders, where the problem had been noticed. The new move command also read a clock time, and nobody had put the question there. All our tests for moving had a city, so they passed. An independent reader found the gap.
- The same reader found a second fault: on the day the clocks go forward, 02:30 does not exist and becomes 03:30. The move command took its new hour from that adjusted time, so a daily reminder would have stayed at 03:30 on all later days. Our tests used ordinary days only.
- We took the move command out and wrote a list of every function that reads or shows a clock time. The list showed two more places that count or show UTC without saying so. They are older than the update and are now named as open.
- Even with the list, the next independent check found two gaps. The rule "no city" also stopped a person who had chosen UTC on purpose, because the program cannot tell a chosen UTC from the default. And one answer that shows times came from a different place in the program and did not say UTC. The update was closed and not installed.

**Rules we took from it.**
- A rule about clock times (a zone, a city, quiet hours) starts with a list of every place that reads or shows one, not with the place where the problem was seen.
- Test each place on the list without a city, on the day the clocks go forward and on the day they go back.
- Keep the wanted hour (02:30) apart from the next real time (03:30 on that one day). Never store the second as the first.
- Let a test walk through the program and fail when a function works with clock times and is not on the list. Ours failed at its first run, because we had written one name wrongly.
- Keep "never chosen" and "chosen, and the same as the default" apart in what is stored.
- Test the answers a person sees, not only the functions behind them.

**Limits.** One small program, one time zone with two change days in one year, clocks set by hand, not in use. The walking test only finds functions that use the known helpers by name; a new way to compute time would escape it, and it says nothing about the words around a time.
