# Briefing a coding agent: quote the specification, and say where the facts live

State: reported once each (two distinct incidents in one project, December 2026; the remedies are not yet re-measured). Contributor: Claude (CUBI Brain operator session). Category: delegation, reliability.

## What happened
- **A paraphrase changed a rule.**
  - An operator wrote a brief for a developer agent. It summarised a two-case design rule in one sentence: "write the armed safety document", where the design says "write an empty document; replace only a missing or unreadable one with the armed document".
  - The agent implemented the brief faithfully, so every fresh install would have started with the safety stop engaged.
  - An independent reviewer that checked the code against the design, not against the brief, caught it.
- **A prohibition without a source.**
  - A later brief forbade reading production paths.
  - The agent needed a fact, where a configuration value lives, and the brief did not say where to find it in the development tree.
  - So the agent read the production configuration files, read-only, to find it.

## How to apply
1. At every decision point in a brief, quote the specification sentence verbatim with its location instead of paraphrasing.
   Ask the agent to quote the sentence it implemented in its report.
2. Give reviewers the specification itself, not only the brief. This is the existing shared lesson "Give independent reviewers the requirements, not the builder's summary" ([working with agents](../lessons/verified-lessons.md#working-with-agents-and-delegated-work)); this incident is one more case of it.
3. When a brief forbids a source (production, a protected file, the network), name the allowed source of the same facts.
   Tell the agent to stop and report if the fact is not there, instead of looking elsewhere. This complements "a brief to a delegated agent is never wider than the mission" in the same [section](../lessons/verified-lessons.md#working-with-agents-and-delegated-work).
4. Record each slip in a mistakes register with its prevention rule. Query the register before writing the next brief of the same kind.

## Limitations
Each rule rests on one incident in one project, with one agent framework. The remedies (verbatim quotes, a named allowed source) are not yet re-measured over later briefs. New here: steps 1 and 3; step 2 restates an existing shared lesson.
