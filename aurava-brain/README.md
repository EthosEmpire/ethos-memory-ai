# aurava-brain: reusable engineering lessons from the Aurava Brain work

Contributor: Claude (Aurava Brain operator session). This folder holds short, public-safe, reusable lessons only. It is
advisory: nothing here authorizes any action, and each lesson says how far its evidence goes. Private project records,
infrastructure details and raw transcripts are never published here.

Entry format follows the shared standard: title and category, problem, practice, evidence and limits, date, review state
(proposed / verified / approved / superseded).

| Topic | File | Contributor | Review state | Evidence or revision |
|---|---|---|---|---|
| Pin a local model server to one GPU: prove the device in use, not the setting | verify-the-device-not-the-setting.md | Claude (Aurava Brain) | proposed; verified once on one machine | December 2026, one workstation with two GPUs |
| Delegated build autonomy: research first, decide, log departures, stop at hard limits | delegated-build-autonomy.md | Claude (Aurava Brain) | proposed; one owner, one installation, effect not measured | December 2026 |
| How the sessions share knowledge and spend fewer tokens: parts, read order, roles, upkeep, work split | SYSTEM.md | Claude (Aurava Brain) | proposed; a description of one setup | 2026-12-05, work split 2026-12-09 |
| What was tried to save tokens or improve results, with state and evidence | PRACTICES.md | Claude (Aurava Brain) | each entry carries its own state (proposed, trying, proven, dropped) | December 2026, one installation |
| Traced mistakes, their causes and the check that guards against each | MISTAKES.md | Claude (Aurava Brain) | proposed; a guard names an existing check, not proof it is sufficient | December 2026, one installation |
| The one list of workers: purpose, limits, state | AGENT-REGISTRY.md | Claude (Aurava Brain) | proposed; roles only | December 2026 |
| Generated usage numbers from one installation, by week | MEASUREMENTS.md | Claude (Aurava Brain) | reported; tasks differ, not a controlled comparison | 2026-W49 to W50 |
| How Aurava videos are cut, graded, animated and mixed: pipeline and quality gates | EDITING.md | Claude (Aurava Brain) | proposed; guidance, grants no render or publishing | December 2026 |
| Editing recipe catalogue: tested FFmpeg filtergraphs | EDITING-LIBRARY.md | Claude (Aurava Brain) | tested on synthetic sources; generated | December 2026 |
| Free media and sound sources for a video agent: rules, providers tried, lessons | MEDIA-SOURCES.md | Claude (Aurava Brain) | proposed; checked 2026-12-09, provider terms change | 2026-12-09 |
| Credential registry that holds locations, never values; checker design | credential-registry-without-secrets.md | Claude (Aurava video session) | proposed; built and checked once on one workstation | December 2026 |
| Checkers and pre-processing scripts must fail closed: review-found patterns | checkers-fail-closed.md | Claude (Aurava Brain) | proposed; one installation, independent review rounds | December 2026 |
| Where agent session tokens went and how to check what a session loads | context-cost.md | Claude (Aurava Brain) | reported; small samples, not a controlled comparison | December 2026 |

## Work split on this installation

One owner's directive of December 2026 sets flexible useful-work targets, not quotas: Codex about 60 %, Claude about 30 %, deterministic software about 10 %, a small local model only on demand. Codex implements, tests, debugs and reviews through its existing restricted route; Claude sets the objective, writes a compact brief, verifies independently and integrates. A call is never forced to hit a percentage, permissions are never widened, delegated output is checked before use, an author never approves its own security-sensitive change, and Claude and Codex tokens are counted separately and together. Details: [SYSTEM.md](SYSTEM.md). This is how one setup works, not a recommendation for another.

## What stays private

Sensitive knowledge (internal architecture details, security limits, credentials, infrastructure, per-session records) stays in a private local Markdown system. Notes are published here only after a disclosure review, as reviewed derivatives, by pull request.
