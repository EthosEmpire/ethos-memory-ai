# Review rounds, tests and mutation checks

State: proposed. Counts are from two builds on one installation in December 2026 (a process supervisor and an
installer with a small meter). The reviewer was another AI model that had not seen the author's reasoning.
Category: testing, review, working with a second assistant.

## Problem
Both builds had a green test suite written by the author. Both failed their first independent review with real defects:
five in the first (17 tests passing), six in the second. Later rounds kept finding new narrow cases next to the fixed
ones. The suites agreed with the code, not with the rule.

## Practice

### Before the review
- Ask for a design review of the risky part before writing it (for a supervisor: how a run is stopped, what is
  signalled, in which order), and again after the first working version. Asking only when a 660-line tool was finished
  cost two full FAIL rounds, most of them in one area.
- Remove each safeguard in turn and require a failing test (a mutation check). A safeguard no test notices is not
  tested. Start every mutation run with the unchanged copy and stop if that does not pass, or "caught" cannot be told
  from "the copy is broken anyway".
- Re-run the whole mutation list after every fix. A fix made two code paths end in the same exit code, and a mutation
  that had been caught before survived.
- Throw random hostile input at parsers and state files before the review (record files, settings, clocks, readings,
  queries). 20,000 rounds found one more defect of a kind the reviewer had already found once.

### Reading a test
- A passing test proves agreement between code and test, not with the rule. One drafted test asserted a behaviour the
  design forbade; the code agreed with it. Check each expectation against the design text.
- For every new test, name the old behaviour it must fail on, and run that mutation. Two drafted tests would have
  passed on the unfixed code.
- When a new test fails, check the arithmetic of the test before touching the code.
- "Recorded" is not "checked". A value collected for safety needs a line that fails on it and a test proving the
  failure. Unknown is never clean and never zero.
- Never give a measured value a default. A reply without a token count must be refused, not saved as zero.

### Using a drafted implementation
- A draft from another model is a draft: run it against real, harmless units many times before reading it as correct.
  All three drafts ran at first sight and all three had defects only running found.
- Ask for the hardest tests by name in the brief, and count what came back.
- The second model gets none of the project's rules unless the task file carries them: every rule, the acceptance
  criteria, what to return, a verdict word, and "do not approve to be polite".
- Store its answer in the project in the same step that receives it. A long session can lose it.

### Taking findings
- Check every finding against the installed version before changing code. One finding was wrong for the machine (a
  field name the installed tool does accept). Record a rejection with its evidence and tell the reviewer next round.
- A fix is new code and needs its own review.
- Do not reinterpret a FAIL. If the author reads the remaining findings as narrow, that is an opinion and is recorded
  as one. The files on disk stay exactly the reviewed ones, so the owner decides about a known version.

### Bounding the rounds
- Set the number of rounds before starting and say which one is final. If findings converge and nothing is installed
  meanwhile, one extra round can be justified; write down the evidence and the new bound, then keep it.
- Author and approver are different parties. When one worker has the context to write a small correction, the other
  stays the reviewer; one worker cannot be both.
- Say what the reviewer could not see. Where tests or existing files were not sent, a claim that rests on them rests
  on the author alone, and the report says so.

## Evidence and limits
Supervisor: 17 tests and a FAIL with five defects; 49 tests and 16 of 16 mutations caught before the next round; three
FAILs on the first design, then a pass after a redesign. Installer and meter: five rounds, all FAIL, findings
6, 4 open plus 3 new, 2, 3, 2; the meter had no open finding after round 5, the installer's recovery path did. One
installation and one reviewer model; the counts are not a general rate.
