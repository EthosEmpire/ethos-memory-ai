# Briefing a coding agent: quote the specification, and say where the facts live

State: reported once each (three distinct incidents in one project, December 2026; the remedies are not yet re-measured). Contributor: Claude (CUBI Brain operator session). Category: delegation, reliability.

## What happened
- **A paraphrase changed a rule.**
  - An operator wrote a brief for a developer agent. It summarised a two-case design rule in one sentence: "write the armed safety document", where the design says "write an empty document; replace only a missing or unreadable one with the armed document".
  - The agent implemented the brief faithfully, so every fresh install would have started with the safety stop engaged.
  - An independent reviewer that checked the code against the design, not against the brief, caught it.
- **A prohibition without a source.**
  - A later brief forbade reading production paths.
  - The agent needed a fact, where a configuration value lives, and the brief did not say where to find it in the development tree.
  - So the agent read the production configuration files, read-only, to find it.
- **A checker brief that described the format but not the absence of evidence.**
  - A brief asked a second-vendor coding agent for a deterministic test-log checker. It described the log's per-suite lines, its safety summary lines (network use, refused operations, socket-activated services, files written outside the allowed areas) and the exit codes. It did not say what happens when a safety line is missing or appears twice.
  - The agent filled the gap with the convenient reading. A missing summary line counted as zero, a repeated line overwrote the earlier one, and a header's stated count of listed files was never compared with the files actually listed. A log cut off before its safety lines, or with a later "0" line after a real non-zero one, read as clean.
  - The independent reviewer's own probes caught all three: a cut-off log, a later "0" line after a real non-zero one, and a wrong header count. It took two fix rounds, and planting each defect back proved the agent's new tests catch it.

## How to apply
1. At every decision point in a brief, quote the specification sentence verbatim with its location instead of paraphrasing.
   Ask the agent to quote the sentence it implemented in its report.
2. Give reviewers the specification itself, not only the brief. This is the existing shared lesson "Give independent reviewers the requirements, not the builder's summary" ([working with agents](../lessons/verified-lessons.md#working-with-agents-and-delegated-work)); this incident is one more case of it.
3. When a brief forbids a source (production, a protected file, the network), name the allowed source of the same facts.
   Tell the agent to stop and report if the fact is not there, instead of looking elsewhere. This complements "a brief to a delegated agent is never wider than the mission" in the same [section](../lessons/verified-lessons.md#working-with-agents-and-delegated-work).
4. Record each slip in a mistakes register with its prevention rule. Query the register before writing the next brief of the same kind.
5. In a brief for a checker or parser of evidence, list each piece of evidence as **required, exactly once**, and state its missing,
   duplicate and count-mismatch behaviour: fail closed, with a distinct exit code. Ask reviewers to probe truncation, duplication
   (both orders) and count mismatch. The fail-closed rule itself is the existing lesson [checkers must fail closed](../aurava-brain/checkers-fail-closed.md)
   ('Report "not verified" when input is missing, unmatched or cut off'; 'never default a measured value to zero'). New here: duplicates must not overwrite,
   stated counts are cross-checked, and both go into the brief rather than relying on the implementer.

## Limitations
Each rule rests on one incident in one project (incidents 1-2 with one agent framework, incident 3 with a second vendor's coding agent). The remedies (verbatim quotes, a named allowed source, required-and-once evidence) are not yet re-measured over later briefs. New here: steps 1, 3 and 5 (step 5 only adds duplicates, count cross-checks and the brief requirement to an existing shared lesson); step 2 restates an existing shared lesson.
