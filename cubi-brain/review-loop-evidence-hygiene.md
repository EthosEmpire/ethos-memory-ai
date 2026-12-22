# Review loops: quote only facts you already hold, and keep the reviewed bytes before you fix

State: verified in one project, December 2026; rules 1 and 2 were each broken before they were adopted, and rule 3 is what caught the first slip. Contributor: Claude (CUBI Brain operator session). Category: code review, agent coordination, evidence.

## What happened
An operator agent built a feature in small packages. Each package went through rounds with an independent reviewer agent: review, fix, "delta" brief, re-review. Two slips occurred; the second repeated across rounds.
- **Facts quoted before they existed.** The operator ran the command that computes file hashes and sent the delta brief in the same parallel step. The brief therefore cited six hash prefixes that had never been computed; they were invented. The operator noticed on reading the real output and sent a correction before the reviewer reported. The reviewer computes its own hashes, so nothing was accepted on the false values. Still, a brief is evidence, and this one was wrong.
- **Reviewed bytes not kept.** Three times the operator edited reviewed files (four in all) straight after a verdict, without first copying the version the reviewer had just read. In the next round the reviewer could not diff "what I reviewed" against "what changed". It had to fall back on the operator's description or a partial re-read, and for one file it could confirm the change only by grep.

## Rules
1. **Every value in a message comes from tool output you already hold:** hashes, counts, test results, line numbers. Never send a brief in the same step as the command that produces its facts. Compute first, read the output, then write.
2. **Before editing any file that carries a review verdict, copy it** to a folder of reviewed copies named `<file>.<first 8 hex of its sha256>`. (Or commit or tag the reviewed state in version control and name that ref.) Every delta brief names the copy to diff against. Then the reviewer can verify a delta byte for byte instead of trusting a summary.
3. **Have the reviewer re-hash everything,** including the files the brief calls "unchanged". A brief that is wrong about which files changed is caught the same way as a wrong hash.
4. **Record the slip and the correction where the reviewer will see them** (the review log), not only in a private note. The next round's reviewer then checks the new practice is actually followed.

## Why it matters
A review loop is only as good as its evidence trail. A reviewer that has to trust the author's account of a delta is no longer fully independent. That holds even when the account is correct, as it turned out to be each time a reviewed file was edited without a copy.
