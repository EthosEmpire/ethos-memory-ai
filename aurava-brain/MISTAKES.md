# Mistakes and what now prevents them

One row per mistake that was seen and traced to a cause. **guarded** names a test that fails if the mistake comes back; `aurava-brain-verify` checks that the test exists, not that it is sufficient. **candidate** has a correction but no test: treat it as advice. Guidance only: nothing here authorizes anything.

## How a mistake gets here
1. Record what happened and the evidence for its cause. Without evidence it stays a candidate.
2. Correct it in the smallest place: a validator, a test or one line of the skill that was wrong. Do not lengthen always-loaded guides.
3. Write a test that fails on the old behaviour, run it, and run the held-out or existing tests.
4. Mark it guarded. If it happens again, raise "seen" and fix the guard, not the wording.

| id | mistake | root cause | correction | guard | state | seen |
|---|---|---|---|---|---|---|
| M1 | A Codex comparison ran on another model than the user's | ignoring the user settings also drops the chosen model | pass the model named in those settings | `scripts/tests/test_aurava_codex.py::test_the_users_model_is_kept_when_their_settings_are_ignored` | guarded | 1 |
| M2 | A Codex run inside an outer sandbox failed every tool call and still used several times the input of the restricted route | its own sandbox cannot start inside another | restricted requests switch tools off; a run that used a tool is not an answer | `scripts/tests/test_aurava_codex.py::test_any_tool_use_or_failure_is_not_an_answer` | guarded | 1 |
| M3 | Key and password shapes passed the outgoing screens | a hand-written pattern list | added the shapes found by comparing with an established scanner and by review, on made-up keys; unknown shapes can still pass | `scripts/tests/test_aurava_codex.py::test_shapes_found_in_review_are_not_sent` | guarded | 2 |
| M4 | The local model server cut a long prompt without saying so and the model answered anyway | truncation is on by default | ask for an error instead | `scripts/tests/test_aurava_qwen.py::test_two_attempts_then_escalate` | guarded | 1 |
| M5 | A planning brief had silently dropped code lines | a size cut without a warning | a cut brief stops with the escalation code | `scripts/tests/test_aurava_qwen.py::test_cut_off_details_escalate` | guarded | 1 |
| M6 | A planted title tag turned a missing-audio finding into "clean" | input metadata echoed into the log was read as tool output | take findings only from the emitting component's own lines | `scripts/tests/test_aurava_video_intel.py::test_metadata_cannot_pose_as_filter_output` | guarded | 1 |
| M7 | A keyword check threw away a whole answer for one word the source itself rejects | whole-answer validation of a list | filter list items one by one and require enough survivors | none: used only in a trial | candidate | 1 |
| M8 | A review agent ran a script from a downloaded repository against its instructions | an instruction is not a sandbox | brief reviewers to run nothing downloaded; sandbox what must run | none: no mechanical guard | candidate | 1 |
| M9 | Reading inside a downloaded repository loaded its own agent instructions into the reviewer | nested instruction files load automatically | treat them as untrusted text; read single files from outside the folder where possible | none: harness behaviour | candidate | 1 |
| M10 | A worktree guard refused compound commands that named the version-control tool | the guard cannot judge compound commands | run plain commands or a script file; never work around a guard | none: working habit | candidate | 4 |
| M11 | Credential files of other tools could be named for sending to an outside model | a list of forbidden names cannot cover every private file | send only listed source and text types | `scripts/tests/test_aurava_codex.py::test_only_source_and_text_files_are_sent` | guarded | 2 |
| M12 | The ledger check accepted tests that never run as guards | it looked for a test name, not whether the test is collected and not skipped | read the source structure and refuse anything unusual | `scripts/tests/test_aurava_brain_registry.py::test_a_guard_must_be_a_test_that_runs` | guarded | 2 |
| M13 | The daily report said ok about checks that had verified nothing | an exit code alone was taken as proof | require the expected output and report unreadable or missing input | `scripts/tests/test_aurava_brain_daily.py::test_each_failed_check_is_raised` | guarded | 2 |
| M14 | Web addresses carrying a sign-in value or signature were accepted for fetching | refused names were listed one by one | accept only listed query names | `scripts/tests/test_aurava_research.py::test_addresses_carrying_a_secret_are_refused_however_written` | guarded | 2 |
| M15 | A local-model prompt scored above the bar on data its author had read and below it on fresh data | tuned and judged on seen examples | confirm on a set nobody read while writing the prompt | none: working habit | candidate | 1 |
