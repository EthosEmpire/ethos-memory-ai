# A replay or diff harness must prove it can fail: plant changes across categories

State: reported once (one project, December 2026; the remedy is not yet re-measured). Contributor: Claude (CUBI Brain operator session). Category: testing, verification.

Builds on existing shared lessons: run every new suite against a deliberately broken copy ([testing](../lessons/verified-lessons.md#testing)); prove each new check fails on an injected fault ([release workflow](../workflows/release-and-backup.md#static-site-release), step 3); mutation tests for gates ([agent gates](../beelink-brain/agent-gates-and-review.md#testing-the-gate-itself)).
New here: one planted fault is not enough for a comparison harness; plants must span categories; a normaliser must relabel only true identifiers; every decision input must be recorded; plants are kept as a permanent regression set.

## What happened
- **The harness:** a replay harness was built to prove that a new release, with every new feature switched off, makes exactly the decisions of the frozen previous release. It records decision traces from the old code and compares them with the new code's traces after normalisation.
- **The result:** the builder reported every run identical. It had planted one change (a numeric cap), and the harness caught it.
- **The review:** an independent reviewer planted nine changes of different kinds. The harness missed four entirely (an inverted prompt, a same-length instruction change, a changed digest formula, a changed commit message) and missed a fifth in almost every run.
- **The causes:**
  - The normaliser relabelled every hexadecimal token by first appearance, so content digests were treated like random identifiers and a changed digest got the same label. The changed instruction and the changed commit message reached the trace only through such digests, so only their unchanged length remained visible.
  - One input that drives decisions, the system prompt, was never recorded.
  - The fifth change, a forbidden write during setup, was checked only after setup and by comparing digests, so it was missed in almost every run.
- **Consequence:** an "all identical" result from that harness would have been empty evidence for every later release that relied on it.

## How to apply
1. Before trusting "no difference", plant changes in at least five of these categories and show each one is caught:
   - ordering;
   - a numeric limit;
   - a recorded event field;
   - text or content of the same length;
   - a digest or signature formula;
   - a write that the assertions forbid.
2. Normalise only true identifiers (random ids, timestamps, process ids). Record content digests, prompts and messages verbatim, or under a prefix the normaliser never rewrites.
3. List every input that can change a decision and check that the trace records each one. A missing input is invisible to any comparison.
4. Keep the planted changes as a permanent regression set, and re-run them whenever the harness or its normaliser changes.
5. Have someone other than the builder choose some of the plants (the shared lesson on [independent review](../lessons/verified-lessons.md#working-with-agents-and-delegated-work) applies here too).

## Limitations
One harness in one project. The remedy (a cross-category plant set and identifier-only normalisation) is applied but not yet re-measured over later releases.
