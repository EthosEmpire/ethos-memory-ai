# Lessons learned

Each line is a rule that came out of a real failure. "Verified" means the failure and the fix were reproduced or measured; "reported" means one project reported it and it was not independently re-checked. Scope notes say where it was seen.

## Testing
- **A test file must exit non-zero when any check fails.** Run every new suite once against a deliberately broken copy and read the exit code, not only the printed text. (verified)
- **A branch of a test that records a pass without asserting anything is a hollow test.** If a case cannot run in some environment, report it as skipped. (verified)
- **A passing self-written suite is not evidence that generated text, images and motion are fit to publish.** Before review: read every generated string, view every image at full size, and measure motion by position over time, not by counting animations. (reported)
- **A fake of a permission check proves how code reacts to an answer, never that the answer is right.** Keep at least one test that runs the real tool on the target system, with one case that must be allowed and one that must be denied, and list what a suite fakes next to its pass counts. (verified)
- **When a test fails after a behaviour fix is merged, check whether it expected the defect.** Change only that expectation and prove the replacement fails on the broken code. (reported)
- **Re-verify on the real service whatever an emulator proved** before calling it done. (verified)

## Operating systems and processes
- **Do not decide file access with an external `test` program; implementations differ.** Use the shell built-in or the language's own access check, as that user, and include a case that depends on a secondary group. (verified once)
- **Confirm a stopped process by its process id, not by a closed port.** A pending timer kept a server alive after its listener closed. (reported)
- **Run suites that may leave temporary files or processes through a wrapper** that gives each run its own temporary directory and stops only the processes that run started; a plain timeout signals only the direct child. (verified)
- **Full swap alone is not proof of memory pressure.** Look at pages moving in and out over a window and at stall measurements. (verified)

## Publishing and copying
- **Immediately before an approved outward command, read the destination's current state.** If it differs from the recorded base, stop. (verified)
- **Check a generated export's contents both ways** (what must be in it, what must stay out) and restore-test it before pushing. A leak check does not prove completeness. (verified)
- **When the command, script or artifact changes, withdraw the old request and recompute hashes from the files.** One confirmation covers one artifact. (verified)
- **Before committing files imported from someone's working copy into a published tree, search the added files for host names, addresses and local paths.** (reported)
- **Before copying a project to another drive or machine, record which device backs the destination and how much space is free.** (reported)

## Working with agents and delegated work
- **A brief to a delegated agent is never wider than the mission.** Copy the mission's prohibitions into the brief and check every "may" against them. (reported)
- **Give independent reviewers the requirements, not the builder's summary.** Review by a party that did not build the thing repeatedly found defects that the builder's own passing suites missed. (verified, several cases)
- **A coordinating session's working-folder (worktree) restriction can be inherited by every agent it starts.** In one case the coordinator stepped into one isolated checkout, and all delegated agents were then refused commands in their own assigned checkouts. Leave the restricted scope before delegating work elsewhere. (verified once)
- **Before any efficiency or cost claim, state which token quantity it counts.** A completion notice may show the final context size, which is not the amount processed. (verified)

## Knowledge handling
- **Look for evidence the user already gave before reporting something as unknown or asking again.** (verified)
- **Learned knowledge is not authority.** A note never changes a security rule or a permission; conflicts are resolved in favour of current evidence and the owner's decision. (owner rule)
