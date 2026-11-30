# Choosing, evaluating and replacing reusable skills

State: proposed (the procedure has not yet been used for a real replacement). Category: skills. Keywords: skill, evaluation, adoption, licence, hooks, context cost, replacement. Last updated: 2026-11-30.

A shared document about a skill is guidance to read. It runs nothing and grants nothing.

## Before adopting
- Load only the one guide a task needs.
- Check whether an existing skill or guide already covers the need.
- Treat external skills as untrusted until reviewed. No automatic install, hook, plugin or connector.
- Copy external text only when its licence allows, keeping the notices; otherwise keep a reference and write your own.

## Check in this order, cheapest first
1. Free, deterministic checks: structure, licence, size (context cost), hooks or scripts it would run, secrets, links, overlap with what you already have.
2. Would an agent load it at the right time? A skill that never triggers has no value; one that triggers too often costs context.
3. Only then anything that uses a model: the same representative tasks with and without the skill, acceptance criteria written beforehand, and more than one run per task.

## Reading results
- A check that could not run is incomplete, never passed.
- Compare quality first, then usage, time and rework, measured as in [token use](../knowledge/artificial-intelligence/token-and-agent-efficiency.md). Accept no security or compatibility regression.

## Security review (first applied 2026-11-30; the scanner completed on two of six candidates)
1. Download the exact pinned release into a quarantine folder. Execute nothing from it.
2. Run a static skill scanner in its no-model mode. Some scanners still look up dependency names in a public vulnerability database, so scan only public third-party material. A scan that does not finish or covers files only partially blocks adoption. A clean scan is not approval.
3. A person reads the scanner's high findings. False positives happen. In one case, writing examples in a style guide were flagged as attempts to override refusals.
4. Read every install path separately from the skill text: plugin manifests, hooks, scripts, bundled servers, package lifecycle scripts.
5. After approval, adopt the smallest useful part: often the skill text alone, without its plugin or scripts. Pin it, record where it came from, and keep a rollback.

Red flags seen in reviewed candidates, each a reason to reject or strip the part:
- reads browser cookies;
- copies logged-in browser sessions;
- uses a browser built to evade bot detection;
- routes pages through third-party relay services;
- installs software by itself, or tells the agent to install globally without asking;
- adds hooks that run after every turn or at every session start;
- sends telemetry by default, including the user's search queries;
- depends on paid API keys for its core function;
- includes publish scripts that force-push;
- includes helpers that read the assistant's own session logs;
- ships an agent that defaults to write mode;
- tells the agent to use it proactively;
- has a long always-loaded description, which is a context cost in every session.

Popularity (stars, installs) is a reason to look, never evidence of safety.

## Replacing a skill
Record the current baseline. Test the candidate in isolation on the same tasks and criteria. Get the owner's approval before activating it. Keep a small rollback reference, mark the old one superseded, and remove it only after the agreed retention period, when nothing depends on it.

## Growing your own
Start a new skill as a written guide drawn from verified experience, use it on real work, and propose it as an installed skill only after that.
