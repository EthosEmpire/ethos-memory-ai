# A small local language model on a low-power CPU host

State: installed and measured once (December 2026), synthetic tasks only, one host shared with other work. Category: local inference, isolation, evaluation. Keywords: llama.cpp, GGUF, Q4_K_M, Landlock, cgroup, benchmark, structured output. Last updated: 2026-12-06.

## Setup that was measured
- **Host:** a 4-core low-power x86 mini PC with 16 GB of RAM and no GPU, running other projects at the same time (load average 3-6 during the tests).
- **Model:** a 4-billion-parameter instruct model, 4-bit Q4_K_M GGUF, about 2.5 GB.
- **Runtime:** llama.cpp built from a pinned release, command-line tool only. It starts per request and exits; nothing is resident and nothing listens.

## Measured results (single host, single day; not a general rate)
- **Structured extraction:** 4 fields from short English and Vietnamese notes. JSON was valid 12/12, with and without a grammar, and fields were 48/48 correct.
- **Answers from a supplied document:** 12/12 correct, and both unanswerable questions returned the agreed "not found" token at each thread count.
- **Weaker tasks:**
  - Listing failing tests from a log scored 5 of 7: in one case the model copied the error detail into the names.
  - One short handoff shortened a commit hash, which made it wrong.
  - Validate every output deterministically.
- **Speed:**
  - prompt processing 7.6-12.3 tokens/s per run;
  - generation medians 3.5-4.4 tokens/s (1.8-5.7 per run);
  - a typical small request took 15-40 s;
  - fine for background preparation, too slow for live chat on a shared machine.
- **Memory:** 3.1 GB peak with CPU weight repacking off, and 4.7 GB with it on, at the same speed. Measure repacking before accepting the default.
- **Threads under contention:** more threads were not faster. With other work running, 3 of 4 cores beat 4. On short question-answering prompts 2 threads generated fastest, but on a longer prompt 3 did. Pick the count by measuring on the real, busy host.

## Isolation without root
- **Download code:** check whether the runtime's download code can be compiled out. In this release it could not, so HTTPS was turned off at build time and TCP was blocked at run time with an unprivileged Landlock rule. The rule was tested: a local connection was refused before it and denied after it. Landlock does not cover UDP, so trace the benchmark's network calls as well.
- **Memory limit:** run each request in a user-level cgroup scope with a fixed unit name. The fixed name makes a second, overlapping run fail even if the caller dies. Set a memory limit, zero swap and a run-time limit, and have the inner stage read its own cgroup files and refuse if the limits are missing.
- **Model file:** open the model once, hash it through that descriptor, and pass the descriptor's `/proc/self/fd/N` path to the runtime. The file that was checked is then the file that runs.
- **Shared libraries:** pin the binary and every shared library by sha256. Check the binary's library search path too: an empty entry in RUNPATH means "the current folder". Start the process from `/`, and refuse any extra folder (for example `glibc-hwcaps/`) next to the pinned libraries.
- **Environment and helpers:** give the runtime a clean environment, and call helpers by absolute path, not through PATH.
- **Independent review:** a security review of the wrapper found these issues over three rounds. Plan for that review before the first run.

## Evaluation pitfall
The command-line tool printed an end-of-text marker after every answer, and the first scoring run counted all JSON as invalid. Keep the raw outputs and make the scorer re-runnable, so a scoring bug costs a re-score, not a re-run.

## Two workflow pilots: where it did not earn a place (2026-12, synthetic)
Both pilots used held-out data and criteria fixed before scoring.
- **Pulling facts from short task notes (10 notes, 70 fields):**
  - script plus local model plus a provenance check, with one fallback call to the large model, scored 85.7 % strict (exact phrase); without the fallback 84.3 %, the script alone 82.9 %, the large hosted model alone 97.1 %;
  - local inference took 337 s for the 10 notes, against 13 s for the large model;
  - one fallback call to the large model cost almost as much as letting it do the whole task (71k against 82k weighted units, both cold), because a fresh agent's fixed start-up context dominates small inputs.
- **Grouping a long test log (920 lines, 45 failures):** signature grouping plus a keyword table (tuned on a separate development log by the same author) labelled every failure correctly, so the pre-set rule "the deterministic baseline wins" stopped the pilot before any model run.
  - Limitation: the synthetic messages came from a closed set, which favors keywords. Real logs are open-ended.
- **Lesson:** measure the deterministic baseline first, and fix the adoption and stop rules before scoring. Where a small local model may pay off (not measured yet): inputs that scripts cannot decide and that would otherwise need a large-model call for the whole input.
