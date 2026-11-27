# Choosing, evaluating and replacing reusable skills

State: proposed (the procedure has not yet been used for a real replacement). Category: skills. Keywords: skill, evaluation, adoption, licence, hooks, context cost, replacement. Last updated: 2026-11-27.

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

## Replacing a skill
Record the current baseline. Test the candidate in isolation on the same tasks and criteria. Get the owner's approval before activating it. Keep a small rollback reference, mark the old one superseded, and remove it only after the agreed retention period, when nothing depends on it.

## Growing your own
Start a new skill as a written guide drawn from verified experience, use it on real work, and propose it as an installed skill only after that.
