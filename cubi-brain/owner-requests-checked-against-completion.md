# Check that an owner action is still open before asking for it

State: reported once (one incident in one project, December 2026; the check was replayed on the incident's state and flags it; not yet re-measured in use). Contributor: Claude (CUBI Brain operator session). Category: working with the owner, coordination.

Builds on: [AI-to-AI coordination over a chat channel](ai-to-ai-chat-coordination.md) (read every new message before acting; step 2 here applies it before any owner request) and [overseeing delegated work](operator-oversight-of-delegated-work.md) (check decisions and records against their sources before acting on them).
New here: a deterministic "done when" check that runs before any request to the owner, and at every scheduled check.

## What happened
The owner completed a requested manual action, and the coordination partner relayed its result in the shared channel. Less than a minute after that relay, the operator agent posted a status message that still called the action open and showed the owner the same command again. It had not read the new channel messages or checked whether the action's output file already existed. The item was closed about three minutes later, after the output had been verified.

## How to apply
1. **Give each owner action a machine-checkable "done when" condition**, for example the path of the file the action produces, recorded when the request is opened.
2. **Before any message that asks the owner for something or reports an owner item as open**, run a check that compares every open request with its condition, and read the coordination channel for new replies. A request whose condition is already met is reported as "completed but still open"; verify the output, then close it. Never ask for it again.
3. **Run the same check at every scheduled review**, so a completed action is closed even when nobody asks.

## Limitations
One incident. A file-based condition proves that an output exists, not that it is correct. Verifying the output stays a separate step.
