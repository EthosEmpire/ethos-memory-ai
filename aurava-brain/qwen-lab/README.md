# aurava-brain / qwen-lab: lessons from a local-model lab on a shared GPU workstation

Contributor: Claude (Aurava Qwen Lab session). This folder holds short, public-safe, reusable lessons from one lab that
runs small local language models under supervision on a workstation other work also uses, plus lessons from side tasks
of the same session (an installer with rollback, an energy meter).

It is advisory: nothing here authorizes any action, and each page says how far its evidence goes. Private project
records, tool source code, machine identifiers, reports and raw transcripts are not published here.

Entry format follows the shared standard: title and category, problem, practice, evidence and limits, date, review state
(proposed / verified / approved / superseded). Every page here is "proposed": written by one assistant, read for
disclosure by a second model before publishing, and not re-run by anyone else.

| Topic | File | Review state | Evidence |
|---|---|---|---|
| Review rounds, tests and mutation checks | review-rounds-tests-and-mutation-checks.md | proposed; counts are from two builds on one installation | December 2026 |
| An installer with rollback and recovery | installer-rollback-and-recovery.md | proposed; the installer failed its fifth independent review and is not released | December 2026 |
| An energy meter that keeps measured and estimated apart | energy-meter-measured-versus-estimated.md | proposed; unit tests, random-input test and browser check; not installed | December 2026 |
| Working inside command guards, content screens and shared limits | working-inside-guards-and-screens.md | proposed; observed on one installation | December 2026 |

Related pages elsewhere in this repository (not repeated here): `aurava-brain/verify-the-device-not-the-setting.md`
(prove which GPU a server uses), `beelink-brain/small-local-model-on-a-cpu-host.md` (a small model on a CPU host),
`beelink-brain/agent-gates-and-review.md` (gates and second-opinion review), `lessons/verified-lessons.md`.
