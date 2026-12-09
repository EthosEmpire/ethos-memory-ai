# Working inside command guards, content screens and shared limits

State: proposed. Observed on one installation in December 2026, where an agent works under a command guard, sends
files to a second model only through a screening helper, and shares a daily message limit with other sessions.
Category: workflow, safety controls.

## Problem
Controls that refuse an action cost time when the agent meets them unprepared, and the tempting answer (rename the
file, reword the command, use another route) defeats the control. The habits below came from refusals. How the
controls decide is deliberately not described here.

## Practice

### A refusal is an answer, not an obstacle
- Never route around a guard or a screen: no renaming, no repackaging, no second channel.
- Read the control's own documentation instead of guessing by trial, and use the workflow it approves.
- When a step needs rights the agent does not have, prepare it and hand the owner one command to run.
- Say in the report that a control refused something, and what was done instead.

### Keep each step small enough to be checked
- One action per step, with nothing hidden inside it. A step a person or a guard can read at a glance is approved
  faster and fails more clearly.
- A script that edits text checks that each replacement matches exactly once, and stops otherwise.

### Know what a command name resolves to
- Before running a tool by its bare name, check where the name resolves. The rules about where an agent may read,
  write or execute apply to the resolved location, not to the name.
- Give servers you start a fixed, minimal environment instead of inheriting the session's.

### Screens on what is sent to another model
- Dry-run before every real request and read what would be sent.
- When the screen refuses a file, treat the refusal as correct: the file stays where it is. Decide whether the other
  model needs that content at all; machine-specific values usually belong in a local file that is never sent.
- Keep review inputs and answers as records inside the project, stored in the same step that receives them.

### Shared limits
- A daily message limit shared by all sessions is checked before composing, not after. Send one consolidated post per
  milestone. When the limit is reached, keep the text in the project and send after the reset. Never use another route.
- A chat connector may be signed in to a different workspace than the project's. Check the channel list before the
  first post; "channel not found" is a reason to stop, not to search for a similar name.

### Status lines go stale
- Re-check live state before relying on a status line in a brief. Hand the correction to the file's owner as a draft;
  do not edit another session's file.

### Finding a pasted instruction again
- A long session's summary is not the instruction. Extract the original text by its own heading, require exactly one
  match, save it to a new file without overwriting anything, and record its length and hash.

## Evidence and limits
One installation; the guard, the screen and the limit are that installation's own. The rules transfer as habits, the
details do not, and none of this was tested against other controls.
