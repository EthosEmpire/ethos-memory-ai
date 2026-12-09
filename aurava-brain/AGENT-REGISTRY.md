# Agents and workers

The one list of who can be given work. Guidance only: an entry grants no permission, and nothing here changes the owner's gates. `aurava-brain-verify` checks the form of each entry; it cannot tell whether a definition is good.

**active:** tested for the job in its purpose, within the stated limits. **candidate:** tried, not adopted; use only to test it. **retired:** kept so it is not rebuilt.

## Entries

### brain-scripts
- purpose: check the guides, record finished work, update measurements, publish reviewed Markdown
- runs on: deterministic scripts, no model
- tools and scope: `scripts/aurava-brain-verify`, `aurava-brain-record`, `aurava-brain-update`, `aurava-brain-publish`
- inputs: repository files and local session logs
- output: exit code and a short text report
- knowledge: `aurava-brain/SYSTEM.md`
- limits: publishing needs the owner's own settings and token
- accepts when: exit code 0
- escalates to: the session that ran it
- version: 2026-12-05
- status: active

### daily-health
- purpose: say what needs attention in the Brain without calling a model
- runs on: deterministic script
- tools and scope: `scripts/aurava-brain-daily`; reads only
- inputs: none
- output: one line per check; exit 1 if something needs attention
- knowledge: `aurava-brain/SYSTEM.md`
- limits: nothing schedules it; it repairs nothing
- accepts when: every line says ok
- escalates to: the session or owner who ran it
- version: 1 (2026-12-05)
- status: active

### research-cache
- purpose: keep one copy of each public document consulted, with source, hash and date
- runs on: deterministic script
- tools and scope: `scripts/aurava-research`; HTTPS to a fixed host list; writes only its cache folder
- inputs: one URL
- output: path of the stored copy and whether it is new, changed, unchanged or cached
- knowledge: `aurava-brain/SYSTEM.md`
- limits: 2 MB per document; only listed query names (paging and search of public listings); a copy younger than 7 days is not fetched again
- accepts when: the stored bytes match the stored hash
- escalates to: the session, for a host that is not listed
- version: 1 (2026-12-05)
- status: active

### codex-narrow
- purpose: second-model answer on a few named, non-sensitive files
- runs on: Codex, the model named in the user's settings, existing login
- tools and scope: `scripts/aurava-codex`; Codex tools off; only the named files and the task are sent
- inputs: a task and file names relative to the repository
- output: answer text and a usage line with token counts
- knowledge: `docs/TOKEN-EFFICIENCY.md`
- limits: only listed source and text file types, task file `.md` or `.txt`; refuses private names, known credential shapes and large input, which is a screen and not a guarantee; sends text to an external provider, so name only files that may leave; Codex's own folder stays writable and the network open, so keeping other files unread depends on its tools being off
- accepts when: exit 0 and no tool use; the answer is checked by a test or by the primary worker
- escalates to: the primary worker
- version: 1 (2026-12-05)
- status: active

### qwen-context-brief
- purpose: cut a render input folder and a request down to a compact brief
- runs on: deterministic script
- tools and scope: `scripts/aurava-qwen brief`; no model
- inputs: render inputs folder and a request file
- output: a brief file; a cut brief stops with the escalation code
- knowledge: `aurava-brain/SYSTEM.md`
- limits: it selects, it does not judge
- accepts when: exit 0
- escalates to: the primary worker
- version: pilot (2026-12-05)
- status: active

### qwen-duplicate-check
- purpose: list sentence pairs that state the same rule
- runs on: local Qwen 3.5 9B in the pilot's own model server, no tools
- tools and scope: no files, no writes; a script supplies the pairs and reads the answer
- inputs: pairs of sentences, 8 per request, JSON schema enforced
- output: a same or not-same flag per pair
- knowledge: `docs/TOKEN-EFFICIENCY.md`
- limits: a list to review, never a deletion; not wired into any command because no recurring batch of pairs exists yet
- accepts when: every request returns every pair id
- escalates to: Claude for any pair that would remove text
- version: trial (2026-12-05)
- status: candidate

### qwen-prepare
- purpose: turn a compact brief into a mission package for Claude
- runs on: local Qwen, no tools
- tools and scope: `scripts/aurava-qwen prepare` with its strict check
- inputs: a brief file
- output: a mission package or the escalation code
- knowledge: `aurava-brain/SYSTEM.md`
- limits: never the planner or memory writer; two attempts, then escalate
- accepts when: the strict check passes and a person or Claude has read it
- escalates to: Claude
- version: pilot (2026-12-05)
- status: candidate

### lean-reviewer
- purpose: independent review or audit of one bounded change
- runs on: Claude subagent defined in the user's agent folder
- tools and scope: shell and file reading; told to edit nothing, which is not an enforced sandbox
- inputs: scope, intentions to attack and limits, written in the brief
- output: verdict, findings with file and line, what was not checked
- knowledge: `aurava-brain/MISTAKES.md`
- limits: one per review; costs tokens, so only where the change is sensitive
- accepts when: findings are reproduced or point to a line
- escalates to: the primary worker
- version: existing definition
- status: active

### lean-coder
- purpose: one narrow implementation or fix with its test
- runs on: Claude subagent defined in the user's agent folder
- tools and scope: shell, read, edit, write inside the paths in the mission
- inputs: paths, the change and the test that proves it
- output: changed paths, test command and result
- knowledge: `aurava-brain/SYSTEM.md`
- limits: no publishing, sending, spending or service changes
- accepts when: the named test passes and the primary worker has read the diff
- escalates to: the primary worker
- version: existing definition
- status: active

## Making a new one
1. Only for work that has come up more than once. A one-off gets a temporary worker and no entry. Prefer a script, then a skill or an existing entry, before a new agent.
2. Search this list. Two entries may not share a name or a purpose.
3. Write the entry as **candidate** with every field filled.
4. Test it on cases it has not seen, against the cheapest thing that already does the job. Record accuracy and total tokens.
5. Mark it **active** only if it is at least as accurate and costs less. Otherwise keep it as candidate, or **retired** with the reason in `PRACTICES.md`.

## Limits that apply to every entry
- At most two AI workers delegated at the same time in one mission.
- A worker does not create further workers.
- A worker does not change its own tools, permissions, safety rules or the owner's gates.
