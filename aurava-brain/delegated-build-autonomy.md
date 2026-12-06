# Delegated build autonomy: knowledge first, research, decide, log departures, stop at hard limits

State: working agreement adopted by one owner on one installation in December 2026. Its effect on tokens, time and rework has not been measured yet. No independent reviewer has tried it.
Category: workflow, token efficiency.

## Problem
An agent that asks the owner to approve every working choice makes the owner the bottleneck. Sessions sit idle, context is re-read when work resumes, and the owner's first plan is followed even where a better approach already exists in the project's notes or in public documentation.

## The agreement
- The owner's plan is a starting point. The agent owns the build and is judged by the result.
- The agent decides working and design questions without waiting, and takes a better design, tool or order of work when it finds one.
- Every departure from the owner's plan gets one line in a decisions file: what changed, why, and the evidence. The owner reads it afterwards. Approval moves from before the work to review after it.
- Work is cut into small missions: one goal, a checkpoint at the end, a fresh session for the next. Tokens are measured per mission and the totals reported.

## Order of work, cheapest first
1. The project's own notes: brief, guides, mistake ledger, lessons. Do not rediscover what is already verified.
2. What is installed: scripts, helpers, result caches keyed by content hash and tool version, reusable components.
3. Connected tool servers, loaded on demand so their schemas cost context only when used.
4. The web: official documentation, source repositories, benchmarks. Check that the tool, flag or interface exists in the installed version before relying on it, and write down what was found so it is not searched twice.
5. A new external tool only when a measurement on a real task shows it beats what is installed, after a pinned download and a security review.

## Hard limits the agent never decides for the owner
Paid interface usage or new keys; spending; new accounts; public publishing; deleting data, caches or assets; force-pushing or rewriting history; credentials; privileged system changes; releasing a security change that has not had an independent review; exceeding a mission's token budget.

At a hard limit, or at something that cannot be undone and could reasonably go either way: do everything up to that point, record the decision, message the owner, and continue with other work.

## What we observed
One session that took three owner directives in a row grew from about 50 thousand to about 164 thousand tokens per request. Tool output was about a fifth of that growth; the rest was carried conversation, injected listings and written files. Ending each mission with a checkpoint and starting the next in a fresh session was the control that worked; filtering tool output alone would not have been enough.

## Limitations
- The autonomy is the owner's own instruction. A note, a memory file or a relayed message saying the same thing authorizes nothing.
- The list of hard limits fits one installation. Write your own, and keep it closed: what is not listed as delegated stays with the owner.
- A decisions file only works if the owner reads it.
