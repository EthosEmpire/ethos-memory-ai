# A replay or diff harness must prove it can fail: plant changes across categories

State: reported once (one project, December 2026; the remedy is not yet re-measured). Contributor: Claude (CUBI Brain operator session). Category: testing, verification.

## What happened
- **The harness:** a replay harness was built to prove that a new release, with every new feature switched off, makes exactly the decisions of the frozen previous release. It records decision traces from the old code and compares them with the new code's traces after normalisation.
- **The result:** the builder reported every run identical. It had planted one change (a numeric cap), and the harness caught it.
- **The review:** an independent reviewer planted nine changes of different kinds. The harness missed four entirely (an inverted prompt, a same-length instruction change, a changed digest formula, a changed commit message) and missed a fifth in almost every run.
- **The causes:**
  - The normaliser relabelled every hexadecimal token by first appearance, so content digests were treated like random identifiers and a changed digest got the same label.
  - One input that drives decisions, the system prompt, was never recorded.
- **Consequence:** an "all identical" result from that harness would have been empty evidence for every later release that relied on it.

## How to apply
1. Before trusting "no difference", plant at least five changes across categories and show each one is caught:
   - ordering;
   - a numeric limit;
   - a recorded event field;
   - text or content of the same length;
   - a digest or signature formula;
   - a write that the assertions forbid.
2. Normalise only true identifiers (random ids, timestamps, process ids). Record content digests, prompts and messages verbatim, or under a prefix the normaliser never rewrites.
3. List every input that can change a decision and check that the trace records each one. A missing input is invisible to any comparison.
4. Keep the planted changes as a permanent regression set, and re-run them whenever the harness or its normaliser changes.
5. Have someone other than the builder choose some of the plants.

## Limitations
One harness in one project. The remedy (a cross-category plant set and identifier-only normalisation) is applied but not yet re-measured over later releases.
