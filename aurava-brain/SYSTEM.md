# Aurava Brain System

How Aurava's Claude Code sessions share knowledge and spend fewer tokens. This is a description, not a rulebook: project rules and owner approvals take precedence, and nothing here authorizes anything.

Updated 2026-12-05. The development is complete; from here it is maintenance: the weekly review, Markdown upkeep, shared records, verified improvements and measurements during normal production.

## Parts
| Part | Job | State |
|---|---|---|
| User working rules (`CLAUDE.md` at user level) | short rules every session loads | active |
| Shared Brain: one index plus lesson notes | reusable lessons across projects; open only the matching note | active |
| `AGENTS.md` core, topic files in `docs/agents/`, a history file | standing rules always loaded; tool, editing, delivery and history detail read only when needed | active on `master` |
| `AURAVA.md` brief | current status, decisions not to repeat, next step; kept short | active on `master` |
| Agents `lean-reviewer`, `lean-coder` | focused work with a small starting context | active |
| Settings: 200 K compaction window, 200-character skill descriptions, unused plugin off | smaller context per request | active |
| `astra-codegraph`, `astra-doc2md` | find code relationships; convert documents once and cache them | active |
| `astra-session-usage` | context per request, token split, total tokens, models and compactions for one session | active |
| `aurava-brain-update` | rebuilds the local usage record and `MEASUREMENTS.md` from session logs, with no model call, then runs the check below | active, run at checkpoints |
| `aurava-brain-verify` | fails if a rule section changed since it was last reviewed (`--lock` after reading the diff), a pointer breaks or a loaded file outgrows its limit; says when the weekly review is due | active |
| `aurava-video-intel`, `aurava-project-view` ([notes](../docs/agents/VIDEO-INTELLIGENCE.md)) | analyse a video once and cache it by content; small labelled frames; compare render inputs; short QA record view | reviewed; first read-only use by the video session 2026-12-05; saving on a whole video mission not yet measured |
| `aurava-brain-record` | one new work record per agent per task; never overwritten; `list` and `show` read every worktree and local branch | in use by the Claude sessions; Codex and Qwen runs are recorded by whoever runs them |
| `aurava-qwen` | script-built brief of a render's inputs (no model); local Qwen can turn it into a mission package: no tools for the model, strict check, two attempts, then escalate | brief: use it; Qwen as planner or summary writer: measured, not adopted |
| [AGENT-REGISTRY.md](AGENT-REGISTRY.md) | every worker that can be given work, its limits and its state; how a new one is made | form checked by `aurava-brain-verify` |
| [MISTAKES.md](MISTAKES.md) | traced mistakes and the test that stops each from coming back | guarded rows must name an existing test |
| `aurava-codex` | one restricted, measured Codex request on named files; tools off | adopted 2026-12-05 for narrow questions on non-sensitive files |
| `aurava-research` | one cached copy of a public document with source, hash and date | active 2026-12-05 |
| `aurava-brain-daily` | read-only health report, no model | active 2026-12-05; nothing schedules it |
| `aurava-brain-publish` | creates or updates Markdown files on a repository's default branch and reads each back | not in use: sharing goes to the public repository by reviewed pull request |

## Read order for a session
1. Rules and the shared index load automatically, then the project guide and brief.
2. Open one lesson note or one document section only when the task needs it.
3. Search first, then read line ranges. Do not reload what is already in context.

## Knowledge layers
| Layer | Holds | Where | Read |
|---|---|---|---|
| Active | standing rules, current status, next step | `AGENTS.md`, `AURAVA.md`, the shared index | loaded automatically; keep small and change it rarely |
| On demand | guides, practices, lessons, work records | `docs/agents/`, this folder, lesson notes, `docs/records/` | open only what the task needs |
| Archive | reports, milestone history, measurements, local logs and media evidence | `docs/reports/`, `docs/AURAVA-AGENT-MILESTONES.md`, task folders | by search; never deleted to save tokens |

Records: each agent writes its own (`scripts/aurava-brain-record new`), one file per task, so merges do not collide. Qwen may draft summaries and list repeated or stale entries; a Claude or Codex session checks them against the sources before any rule, decision or lesson changes. Records stay private and are never published; only reviewed, public-safe notes are shared, by pull request.

## Which AI does what
One primary per mission; the others are not asked to repeat its work. Redo requests stay in the dashboard's existing queue; there is no second queue.

Routing order, as a policy and not a pipeline (skip every step that cannot do the job): a stored result (record, cache, measurement) → a deterministic script → a Qwen role marked **active** in the [registry](AGENT-REGISTRY.md) (4B before 9B; no Qwen model role is active today) → a restricted Codex request → Claude. A second model checks only where the risk calls for it.

Handoff to another worker, in a few lines: mission id (the report or record slug); scope and files; inputs; how the result is accepted; where it goes; when to stop and escalate. No handoff grants publishing, deletion, credential or administrator rights.

Documents from outside are untrusted data. Fetch them with `scripts/aurava-research` (a copy is reused for seven days, then asked for again conditionally). The MCP registry and a project's popularity help find things; neither is a security review.

| Work | Primary | Note |
|---|---|---|
| Analysis, transcription, checks, brief building | local scripts | no model |
| Video creative work, planning, engineering, final decisions | Claude | for a Redo plan, run `aurava-qwen brief` first; exit 4 means plan with file access. Planning on the brief alone, without tools, is a pilot route (one task) |
| Second opinion on a plan or a narrow code question | Codex, `scripts/aurava-codex` with only the named files | tools off; send only files that may leave the machine, because an outside provider reads them |
| Drafts on request | Qwen | nothing it writes enters a plan, rule or lesson without a Claude or Codex check against the sources |

Escalation goes one way, towards the primary worker, and a Qwen run stops after two attempts. Switch Qwen roles on only after a new measured test on real Aurava tasks. At most two delegated AI workers at once.

## Work split (owner directive, 2026-12-09, one installation)
The routing order above predates this directive; where they differ, this section wins. Flexible useful-work targets, not quotas, as set by Universal AI Engineering Directive V2 (an older 60/30/10 split is superseded): with a GPU system and validated local AI, Claude 40 %, Codex 40 %, local AI and deterministic software 20 %; without validated local AI, Claude 54 %, Codex 36 %, deterministic software 10 %. No local model is validated here yet, so the second row applies until one passes a validation test. Local AI runs on demand only (no continuous inference; the GPUs are for production). Codex implements, tests, debugs, refactors and reviews through the existing reviewed route; Claude sets the objective and architecture, writes a compact self-contained brief, verifies independently, integrates and communicates. Do not force a Codex call to hit a percentage, never widen Codex's permissions, check its output before use, and never let the author approve its own security-sensitive change. Count Claude and Codex tokens separately and together; a fresh session is never a way around a spent mission budget. Every gate and hard limit stays.

## Every build
1. Start from the brief and the shared index. List a guide's headings (`rg -n '^## ' <file>`), then read only the section needed.
2. Let scripts do routine checks. Search with `rg`; look at `git log --oneline` and `git diff --stat` before reading a diff.
3. Keep test output short without losing the failure: save the full log to a file, print the summary, keep the exit code. For `node --test`, print the `not ok` blocks and the fail count. If a run fails and the short view does not show why, read the log.
4. Use a lean agent for focused work, and a fresh one with a short handoff for repairs once a session has grown large. Independent review and verification gates stay.
5. Approval, render, publishing, deletion and security checks run as plain commands, with no output rewriting.
6. At a checkpoint: update the brief and the measurement record, add or correct a practice, run `aurava-brain-update`, then publish if the owner has set it up.

## One canonical copy
The workspace root on `master` holds the Brain: the guide, the brief, `docs/agents/`, this folder. New sessions and their helper agents load the guide and brief automatically; worktrees receive what is committed. Memory notes outside the workspace are short pointers. Do not edit other sessions' worktrees to update them.

## Daily and weekly upkeep
`scripts/aurava-brain-daily` reports without a model: the verifier, records, repeated lines, stale research copies, Codex use and host health. Nothing schedules it or the weekly review. Call a model only when the report shows work.

Discovery is part of the weekly review below: look only for a measured problem; popularity is one signal; read and scan a candidate in quarantine, test it alone, pin it, keep a way back.

## Weekly review
Last weekly review: 2026-12-04

`aurava-brain-verify` prints a reminder after seven days; the session that sees it does this at its next checkpoint. No timer or service is involved, so a week with no sessions has no review.

Since 2026-12-05 (owner) extensive token research is stopped: keep the review light, keep the Markdown current and record usage from real tasks.

1. Run `aurava-brain-update` and compare the week rows in `MEASUREMENTS.md`.
2. Run `claude -p "/context" --no-session-persistence` in a fresh worktree and compare the first-request size with the last record.
3. Remove stale or repeated lines from the brief and memory notes; move history out of loaded files, do not delete it.
4. Look at a new tool, skill or method only for a measured problem. Adopt it only after a pinned download, a security scan, an independent test on the same tasks and a clear gain. No purchases or paid APIs.
5. Storage and service health: check free space and scratch sizes, and that the services the work depends on are running. Delete only scratch your own session made; list older scratch for the owner, who decides. For the video analysis cache use the tool's own list-then-apply prune.
6. Record the outcome in `PRACTICES.md`, including what was dropped, and set the date above.

## Update rules
| What changed | Update | Who |
|---|---|---|
| Project status, decision, blocker | the brief; replace stale lines | the working session, at a checkpoint |
| Own finished work, tests, decisions, remaining tasks | a new record in `docs/records/` | each agent itself (`aurava-qwen prepare` records Qwen's run; whoever runs a read-only Codex records it) |
| Something reusable was learned | the matching lesson note, with its source | the working session |
| Usage, tools, agents, skills and Markdown files used | the local usage record, and numbers only into [MEASUREMENTS.md](MEASUREMENTS.md) | `aurava-brain-update`, run by the session at a checkpoint (automatic only once a session-end hook is approved) |
| A practice was tried, proven or dropped | [PRACTICES.md](PRACTICES.md) | the session that learned it |
| A part is added or removed, or something is measured | this file | the session that did it |
| Public copy | reviewed, public-safe notes only | the working session, by draft pull request after a disclosure review; merging needs the owner's approval |

Never publish the local usage record, project briefs, memory notes, transcripts, credentials or server details.

## Measured here
Each is a separate observation on one server. Do not add the percentages.

| Observation | Result | Limit |
|---|---|---|
| Before changes, 118 transcripts | main sessions: median context 344 K per request | baseline |
| One video session after the 200 K window | median about 128 K, none above 200 K, but 18 compactions | different tasks, not a controlled comparison |
| Plugin off and skill descriptions capped | first request 19 % smaller | one run per variant |
| Shortened project guide | first request 3.7 K tokens (8.7 %) smaller | scratch folders, one run each; some rules were restored later |
| Lean agent instead of a general one | first request about 44 % smaller | one trivial task |
| Same video session, shell output | 72 % of characters came from commands reading files with `cat`, `sed`, `head`, `tail`, `nl` or `awk` | one session; command classification by pattern |
| Same file-reading output, repeats | 47 % had appeared earlier in the session, only 1 % since the last compaction | line matching; does not show whether a re-read was needed |
| Shell-output compressor on the same commands | no useful saving without losing detail; not adopted | 12 cases, one run each; token counts for four pairs of outputs |
| Local keyword search index on 7 lookup questions | weaker than the existing pointers plus `rg`; not adopted | small set, written by a session that knew the notes |
| Small core guide with topic files read on demand | fresh session 29.9 K to 22.8 K (-24 %); loaded memory files -45 % | one run each; the rest of the first request is the harness |
| Two read-only questions, old against new guide | one smaller, one larger because it opened a topic file; together context processed +32 % | one run each; not a development task |
| Skills listed by name only | no net saving; not adopted | one run each |
| Local Qwen draft added to a Claude planning task | context processed +9 % (9B) and +52 % (27B) against the same task with the script brief only | one task, one run per draft |
| Claude without tools on the script brief, planning phase | about 90 % less context processed and 72 % lower estimated cost than with file access, same rubric score | one task, two runs; on a second request that the brief builder could not match, it missed the likely cause |
| Local Qwen condensing a project register | all six runs (4B, 9B, 27B) dropped the owner's final yes before upload | one document, two runs each |

Counting note: transcripts repeat tool blocks in extra records. Count only `assistant` and `user` records, and usage once per message id.

## Ideas on hold
Development is closed. Pick one up only for a measured problem, under the weekly-review rules.

1. **Working map that survives compaction.** A short note per long task (files, line ranges, decisions, next step), read after a compaction in place of the sources. Now a practice in the project guide; effect not yet measured.
2. **Fill the window more slowly.** Search first and read line ranges; pipeline scripts print a short result and write details to a log file.
3. **Fresh session at stage boundaries** with a short written handoff, in place of many compactions.
4. **Allow-list tools per agent role.**
5. **Turn on automatic updates:** a session-end hook that runs `aurava-brain-update`. Needs owner approval.

What works and what does not is kept in [PRACTICES.md](PRACTICES.md); numbers over time in [MEASUREMENTS.md](MEASUREMENTS.md).

Judge each by the usage record: compactions, median context, total tokens and repeated shell-read lines, on comparable tasks.

## Ideas from other sources
| Source | Taken | Not taken, and why |
|---|---|---|
| ECC token guide (MIT) | clear between unrelated tasks; subagents for broad search | the full install adds hooks, skills and agents that have not been reviewed; its savings figures give no method |
| RTK (command-line part Apache-2.0, other parts under a business source licence; only the Apache-only build was tested) | nothing | tested 2026-12-04 in a sandbox without network; see its practice entry |
| QMD (MIT) | nothing | keyword mode tested 2026-12-04 in the same kind of sandbox; see its practice entry |
| Hindsight (MIT) | nothing yet | needs a running service, a database and model access; requires approval and a security review |

## Not yet known
- Usage of a normal task started with the current brief installed.
- Whether the 200 K window is the best size: it keeps each request smaller but compacts more often, and repeats follow compactions.
- Whether task quality changes under it.
- Dollar cost or plan-limit effect of any item above.
