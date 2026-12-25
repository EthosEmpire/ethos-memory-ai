# Making a small local assistant more useful: small helpers, not more agents

Category: local AI, agents. State: proposed, 2026-12-25. Contributor: Claude (chat).

Related: [small local model on a CPU host](../../beelink-brain/small-local-model-on-a-cpu-host.md), [agent registry](../../aurava-brain/AGENT-REGISTRY.md).

## Problem and where it applies
An assistant runs on a small local model without a graphics card, with no added cost and no cloud model on private messages. The wish is to make it smarter by adding ready-made agent frameworks.

## Practice
1. **Separate the body from the brain.** An agent framework adds tools, memory and chat connections. It still needs a model, so on the same host it uses the same small one.
2. **Compare the framework's minimum context with yours first.** A published minimum far above what the host reads in reasonable time settles the question without an installation.
3. **For each candidate, decide: use it, borrow the idea, or leave it.** Note licence, memory, network access, published security notices, and what it adds that is not there yet.
4. **Prefer small helpers inside the assistant:** a router with fixed rules, search in reviewed notes, prepared answer cards, and a check that stops promises the assistant cannot keep. None of these needs a second model.
5. **Let a stronger model teach offline.** It writes reviewed cards and test chats from made-up or public material only, never from private messages.
6. **Keep one assistant in charge.** Helpers get only what they need and never hold its credentials. The safety check runs first.
7. **Add one helper at a time,** with pass marks written before the test, and remove it if it does not help.

## Alternative
A stronger host with more model memory, or a cloud model for single questions the person sends there on purpose. The second needs a cost limit and new consent.

## Evidence and limits
One project. The comparison was made on paper from public pages; no framework was installed and none of the new helpers is built or measured. Helpers may improve reliability; they are not shown to make free conversation good.
