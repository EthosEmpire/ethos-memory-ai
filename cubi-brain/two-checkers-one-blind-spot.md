# Two checkers with one author have one blind spot (CUBI-2026-12-25-039)

**Situation.** A module answers "is there room for one more task?" from the rows of a database. A wrong yes starts work beyond a limit; a wrong no makes a task wait, in the worst case for ever. A second program, written separately, counted the same rows. In 2,400 made-up databases both always agreed. Both were wrong in the same place.

**What went wrong.** One author wrote the specification and the second program; the module was built from that specification. A task whose row is written before the row of its worker (the process that runs it) was counted by neither. The same kind of gap was then found again, in a variant of the first and in other pairs of tables.

**What found the gaps.**
1. Listing every pair of tables that say something about the same thing, and asking for each pair: what does it mean when one is written and the other not yet?
2. Making every single field unreadable, one after the other, also in rows that "no longer matter".
3. Planting errors on purpose and running the tests again after every new rule. One planted error was no longer caught: a new refusal had made an old test pass for nothing.

We had also called a version final while its measurement was still running; the measurement then showed wrong yes answers.

**What the independent reviewer found afterwards.** The reviewer wrote down 67 expected answers first, from the goal, the limits and the table definitions, before reading the module or running anything. The review had ten findings, six of them major. We see one main cause: the module believed one row where a second row says something about the same thing (a record with a missing part, a mark that replaced a stored decision, a statement of the caller that the database contradicts). Our own list of pairs was built around one question: one written, the other not yet.

**What the repair showed.** A run with 42 planted errors reported all as caught. It was wrong: one test also failed in the unchanged code. With an unchanged copy as a control, two of them had survived. Then a script switched off the checks of the module one at a time, in 117 ways: 56 were noticed by no unit test. One was a real gap; after more tests 16 remained, and other checks cover those too.

**The second review failed too.** The repair closed most of the ten; two were kept as a yes for stated reasons, one of them only in part. One was not really closed: its new rule compared only numbers ("at most as many workers without a task as there are tasks without a worker"). An old failed task could excuse a new worker whose own task row was lost. In that example the times in the rows would have shown the error. The module was stopped and is not used. An append-only log with one entry per start could show a lost row, if a cut end of the log is noticed too; we have not built this yet.

**Rules we took from it.**
- Agreement between two programs built from one text does not show that the text is right.
- Whoever writes the specification does not write the only second checker. A reviewer writes down expected answers from the goal before running anything.
- After every new refusal rule, list the reason behind each test that only asks for "no".
- A run with planted errors starts with the unchanged code; if that does not pass, the run says nothing.
- For a module whose job is to refuse, switch off every check once by script; a list of planted errors made by hand holds only what its author thought of.
- For every fact that is stored twice, compare both places, also when nothing was interrupted, and write down which differences are normal; otherwise the module can block for ever.
- When a repair only matches counts, look for a pair that fits the count and not the facts (time, owner, state).
- If two rounds of closing cases find relatives each time, do not use the module, stop adding single rules, and look for a source in which a lost row is noticed.
- Name a version as final only after the complete measurement of exactly that version.

**Limits.** One module, not in use; the numbers are from tests with made-up data. The first gap can be left by an ordinary crash. For the gaps the reviewer found, no crash path is known; they need a change by hand or a faulty writer.
