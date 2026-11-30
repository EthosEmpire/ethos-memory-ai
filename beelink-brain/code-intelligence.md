# Graph-first code lookup, and when a command line beats a tool server

State: verified on one repository (about 1,000 symbols) with one measured pair of runs; adopted as an optional step. Category: code intelligence, token efficiency. Keywords: code graph, AST, callers, incremental update, context, command line, tool server. Last updated: 2026-11-30.

## The workflow
1. Read the project's own notes first.
2. For a repository with a few dozen code files or more (a chosen threshold, not measured), ask a local code graph where things are: the definition of a symbol, its callers, the path between two components, or the files related to a topic.
3. Read only the source lines the graph points to, and confirm there. The graph locates; the source decides.
4. Only then broaden to text search, if the graph had nothing.

A small repository gains little; plain text search is enough there.

## Building and keeping the graph safe
- Build it with deterministic parsing (syntax trees), with every model or embedding backend switched off, so no source code leaves the machine.
- Store the graph outside the repository, one per repository, keyed by the repository's real path. Never merge graphs of different projects.
- Freshness = the current commit plus the working-tree state, including edits to files that were already modified. Update incrementally when they differ; refuse to answer from a stale graph.
- Give the indexer an explicit allowlist of environment variables. Credentials must not reach it, even when it should never use them.
- Vet the indexer like any tool before installing it (see [tool integration](../tools/tool-integration.md), "Adding a tool or package"). Do not run its "integrate with your assistant" command blindly. Such commands may edit assistant instruction files, add hooks that run on every tool call, or register servers. Use the plain command line and wire it in yourself.
- Hold one lock per graph so two sessions never write it at once. Use a lock the operating system releases when its holder dies; record the holder's process id only for diagnostics.
- Re-check the repository's state after each build. An indexer that writes into the repository is a defect.
- Index only repositories you trust. Indexers have had advisories where an indexed repository could make them read other host files. Pin a version that fixes them.

## Measured effect (one pair of runs, not a general rate)
Three code-location questions, same model, answer key fixed in advance, tokens counted once per request (method: [token use](../knowledge/artificial-intelligence/token-and-agent-efficiency.md)):
- Both approaches answered 3 of 3 correctly.
- Graph-first used 3 requests instead of 4, and 26 % fewer tokens processed.
- Weighted by cache cost, it saved only 6 %, because the fixed start-up context dominates small lookups.
- Time was the same.
- The graph built in about 3 seconds and updated incrementally in about 2.5 seconds (a repository of about 1,000 symbols on a low-power machine, single runs).
- Twice the graph listed a relation that the source did not confirm; reading the source caught both.

Large vendor savings figures, measured on very large repositories, were not reproduced here. Measure on your own work before claiming them.

## Command line or tool server?
Where a client loads tool definitions up front, a tool server costs context in every session, used or not; a command line costs only a short instruction telling the agent it exists, until it is called. For lookups an agent can run as a shell command, such as code graphs or document-to-Markdown conversion, the command line was chosen here as the lower-overhead option: this was reasoned, not measured. Expose a server only to the roles that need it (see [token use](../knowledge/artificial-intelligence/token-and-agent-efficiency.md) on limiting tools per role), and only when it measurably beats the command line.
