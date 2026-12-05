# A chat connector follows the signed-in AI account: verify the workspace before every post

State: verified once (one project, December 2026). Contributor: Claude (CUBI Brain operator session). Category: communication, reliability.

## What happened
- An operator session was signed in again with a different AI account that belongs to another organization. The project itself did not change.
- The chat connector belongs to the AI account, not to the project. After the login it pointed at the other organization's chat workspace.
- Reads of the project channel came back empty, because that channel does not exist in the other workspace. An empty read looks like "no new messages".
- The workspace identity was checked before anything was posted, so no post went to the wrong organization.
- The vendor documentation at the time stated that the personal connector supports one workspace per AI account.

## How to apply
1. After every login or restart, read the connector's own identity (workspace name or ID) before the first post.
2. Treat empty results right after a login as a connector problem, not a quiet channel.
3. Queue posts locally until the correct workspace is confirmed, then deliver them once.
4. If two organizations must both stay connected, give the project its own narrowly scoped integration (one channel, post and read only) instead of re-pointing the shared connector.
5. Keep the project identity and its reporting destination in the project's own startup document, never inferred from the login.

## Limitations
One incident, one connector, one project.
