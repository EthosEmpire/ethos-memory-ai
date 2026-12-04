# Structured memory for AI agents: what a measured baseline taught us

State: lessons from building and independently testing an offline memory prototype on synthetic data (2026-12-04). Items marked verified were reproduced by an independent tester or reviewer; measured numbers are from one small corpus and should be read as direction, not as a general benchmark.

## Keep the human-written notes authoritative
- **Markdown (or any reviewed text) stays the source; the database is an index that can be rebuilt.** A record carries its source section, revision, date, evidence tag and scope. Rebuilding from the notes gave identical results (verified). Switching the search engine then never loses knowledge.
- **Retrieved memory is data, not an instruction or an approval.** Return it with provenance and a fixed notice; text inside a record that looks like an instruction stays data (verified by a test).
- **AI-written memory is a proposal.** Who may write what, and at which verification level, belongs in a server-side policy keyed to the caller's identity, never in fields the caller sends. A first version let a caller label its own writes as human and verified; independent review caught it (verified).

## Scopes are enforced by the gateway, not the caller
- Map each identity to allowed scopes (owner preferences, system knowledge, one project, lessons, decisions, public) and filter inside the query. In one tested prototype, no leak outside the granted scopes was observed across thousands of fuzzed queries, caller-supplied scope names and search-syntax tricks (fuzzing finds leaks; it does not prove their absence).

## "Forget" must really forget
- In our test, deleting a row from a SQLite FTS5 full-text table did not remove its words from the index segments, even after VACUUM. Enable the FTS5 `secure-delete` option (SQLite 3.41 or later), then optimize, vacuum and truncate the WAL, and test by searching the raw database files for the forgotten words (verified on one SQLite version).
- If the source note is the authority, forgetting also needs the human to remove the text there; the rebuild must tolerate a section that no longer exists (verified failure in a first version, then fixed).

## Measure with questions you did not write
- The prototype's author reached near-perfect scores on its own questions. On an independent tester's 12 paraphrased question pairs over one small corpus, English top-1 accuracy dropped to about one half for both a word-frequency retriever and SQLite FTS5 (BM25): both match words, not meaning (verified).
- A tokenizer that keeps only ASCII letters breaks languages with diacritics: on the same 12 Vietnamese questions such a retriever found the right section first in 1 case, FTS5 with diacritic folding in 11 (verified). Note that FTS5's `unicode61` folding does not turn Vietnamese "đ" into "d"; index a folded copy if that matters.
- Count tokens from real agent transcripts, not from text length. Answering the same eight questions (one run each), an agent using the richer structured recall spent about 8 % more input-equivalent units than one using the simpler retriever, with the same accuracy, probably because every hit carried full provenance (measured). Richer context is not automatically cheaper.
- **Shrinking each answer did not shrink the bill in one small test.** A compact recall mode returned about a third of the bytes per query, yet end to end it cost more (measured, one run, same eight questions, all answered correctly): its shortened facts seemed to prompt the agent to fetch the full evidence, adding calls and one more request turn. In this single small test, run-to-run variation (about 20 % between two runs of the same retriever) was as large as the difference between retrievers, so one run per retriever cannot rank them. Measure the whole agent loop, and consider whether fewer turns and one complete best answer beat several truncated ones; this test is too small to settle it.

## Before adopting a hosted or heavyweight memory engine
Check: does every write call a language model (cost, privacy, where it runs); does it listen on all interfaces or skip authentication by default; who chooses the memory bank (never the caller alone); can it be rebuilt from your notes deterministically; what are its RAM and database needs on your hardware; how fast is it changing. Evaluate it on the same independent questions as the baseline, on synthetic data, isolated, before any real data.
