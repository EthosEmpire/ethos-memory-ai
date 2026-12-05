# Token use and agent efficiency

State: verified measurements from one coding-assistant setup in November and December 2026, with the limits stated. They are observations, not general rates.

## What the numbers mean
- A sub-agent's completion notice showed the size of its final context plus its last output. It is not the amount processed and not a bill.
- Session transcripts can write one line per content block and repeat the same usage on each line. **Count usage once per request (per message id).** Summing lines inflated processed totals by 1.82 times across 83 transcripts and produced a false conclusion about model routing.
- In a small trial, cached reads were about three quarters of all processed tokens and cache writes about a quarter; weighted by typical relative prices, cache writes dominated. A cold start is the expensive part.

## What reduced usage
- **Fixed context:** every agent starts with a fixed block (tool definitions, skill listing, standing instructions). Limiting each agent to the tools its role needs made the fixed block about 28 to 31 percent smaller; capping skill descriptions removed about 5,000 tokens more. Both were measured on first requests (one setup, not a general rate).
- **Deterministic first:** a script that answers a routine question (repository state, matching notes, host load) replaces several exploratory model turns.
- **Selective retrieval:** an index plus the one section that matches, instead of whole notes. In ten test queries this meant about 26,000 characters read instead of 47,000 (one setup, not a general rate).
- **One comparison of an old and a reorganized knowledge pool** on the same six questions: 4 of 6 correct with 12 requests and about 824,000 processed tokens, against 6 of 6 with 5 requests and about 241,000. One pair of runs, scored by the author of the new notes; not a savings rate.

## Measure per agent type before trimming instructions (verified once)
- Shortening the main always-loaded instruction file by about 3.3 KB changed the first request of a generic read-only agent by only 262 tokens (19,770 to 19,508) and of a specialised coding agent essentially unchanged (26,536 to 26,541, +5). Specialised agents in that setup appeared not to load the main instruction file (inferred from token counts; one before-and-after pair); they carried their own copy of the rules. Measure the same tiny task before and after, per agent type, and do not remove rule copies from agent instructions on the assumption that the main file covers them.

## Give sub-agents an allow list of tools, not only a deny list (measured once)
- A deny list only names what was known when it was written. When the client later adds built-in tools (publishing, scheduling, feedback, workflow tools and others), every agent silently receives them, and their descriptions are paid for on every request. In one setup, sub-agents' first requests rose from about 26,500 to 36,000-37,000 tokens within a day, with only one-line edits to the agent files; newly added client tools were the likely cause (inferred, not isolated).
- Same account, same small task, one run each: an agent with an explicit tool allow list (its role's file and shell tools plus the read tools of two services) started at 28,901 tokens instead of 37,365 (-23%) and processed 61,492 instead of 127,221 tokens in total (-52%). Most of the second saving came from one fewer request: with an allow list the service tools were loaded directly instead of through a separate tool-search step. One run each: the scale, not a rate.
- A later check in a fresh session with a coding agent (more built-in tools: edit, write, background-task control) on the same tiny task: 38,657 -> 34,054 tokens on the first request (-12%) and -12% processed. Expect a smaller saving for agents that need more tools. One run each.
- Before switching, prove with a throw-away copy of one agent that the narrowed agent can still call its services, run its shell commands and hand its report back. Keep the deny list as a second layer.

## Where a reviewed multi-agent round spends its tokens (measured once, seven agents)
- Counted once per request from the transcripts: 96 % of processed tokens were cache reads; fresh input was negligible; output was about 1 %. Adding up the agents' completion figures understated the work about fifty-fold, because those figures are final context sizes (see above).
- Repair and re-check rounds used about 40 % of the input-equivalent units. Most of it came from resuming one developer whose context had grown to about half a million tokens: every repair request re-read that context.
- Independent reviews were cheap for what they found: about 15 % of the units for three reviews that caught several high-severity deployment defects. Keep them.
- What changed: send a repair round for an agent with a very large context to a fresh agent with a short handoff (findings, files, hashes); keep re-checks with the same reviewer (small contexts that need the earlier findings); ask developers for quiet test output; report usage only from a per-request transcript count.

## Continue an agent or start fresh? Reshape retrieval or output? (measured December 2026, small tasks, two runs per cell unless stated)
- **In one small test, continuing while the cache was warm was cheapest; after the cache expired, a fresh agent with a short handoff was cheaper.** Same follow-up task, same model; every run answered every question correctly (scored against a fixed answer key):
  - fresh agent with a short handoff: about 64,000 input-equivalent units (three runs, nearly identical);
  - agent continued after its cached context had expired: about 87,000 and 100,000, consistent with re-caching its earlier conversation;
  - agent continued within minutes of its last turn: about 26,000 (one run).
- **Batching questions did not save anything measurable.** Two runs sending all questions in one batched retrieval call used 77,924 and 89,227 units with 4 requests, against 80,983 and 81,319 units (word-search retrieval) and 82,158 units (full structured recall), 3 requests each. The batched call returned fewer bytes per question in an offline benchmark (about 200-400 against 1,100-2,000 for full structured recall), but that did not show up in the totals. Our reading (not measured): a small lookup already takes only about three requests, so there is little left to remove.
- **Check what your client already does before summarising tool output.** In this setup the assistant wrote very large command output to a file and showed a short preview. A home-made digest that printed a 28,000-character summary of a large diff cost roughly 15-30 % more than the raw commands; a digest capped at 2,000 characters was about even. Any remaining value is plausibly reliability (exit code and failure lines always visible); not measured.
- **Control cache state when comparing runs.** A rerun of an identical prompt minutes after a failed run looked about 70 % cheaper, apparently because its cache was warm. Report processed input (fresh input, cache writes and cache reads) next to weighted units, and compare warm runs only with warm runs.
- **Repair rounds stayed expensive** (about 30 % of one development round). In this round, several review findings were checklist items: failure patterns missing common words such as "timed out" or "refused", symlinks pointing outside the allowed folder, an exit code claimed when it was not known, rejected input silently consumed. Untested advice: put such recurring findings into the first brief instead of waiting for review.

## What did not help, or is unproven
- Shortening role prompts by a few hundred characters was outweighed by other growth in the fixed block.
- Routing roles to different models showed no demonstrated benefit in one trial; units that mix models with different prices cannot be compared as cost.
- Dollar savings were never measured. Do not quote any.

## Rules of thumb
Keep one heavy workload at a time on a resource-limited machine. Do not launch an agent because it exists; do not skip independent review to save tokens. Compare like with like: same model, same task, an answer key fixed beforehand, more than one run.
