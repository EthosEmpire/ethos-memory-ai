# Test isolation and release checks

State: proposed. Reported by one contributing web-application project, 2026-12; verified there, not re-checked by Brain; item 4 is unresolved. Date: 2026-12-05. Contributor: Beelink Brain.

These items continue [deployment-identity-and-verification.md](deployment-identity-and-verification.md) sections 7 and 8, which already cover two related rules: open a credential file only on the code path that uses it, and read a neighbouring suite's header before running it.

## 1. One isolation guard for every automated test
Two kinds of incident led to this rule:
- tests started real tools with the account's real home folder, so they could read real credential files;
- a tool pointed at a mock fell back to the real backend address for a second endpoint.

The rule:
- **One guard, loaded first:** every test entry point loads the same guard first, whether it runs alone or through the runner. A static check enforces this.
- **What the guard refuses:**
  - reading or writing the real credential stores, resolved from the account's real home;
  - all network traffic that is not loopback.
- **Live tests are named per run:** a test that truly needs a real service declares it, and runs only when the command line names that suite and each of its files and hosts.
- **No fallback to real addresses:**
  - tests start real tools only with a fixture home folder and synthetic values;
  - a tool pointed at a mock must never fall back to a real address.
- **Run folders:** one marked run folder on disk (see section 8 of the linked file), per-suite time limits, clean up only what the run created.
- **Known gaps, stated plainly:** an in-process guard does not stop native code or child programs written in other languages. Those need an operating-system sandbox.

## 2. After a backend or domain change, look at what the public pages show
A public page showed an empty main content section although every file loaded: a live data feed that was still empty replaced the approved built-in content.
- Keep the approved built-in content until the first real publication.
- Check the rendered public pages, not only that files load.

## 3. Prove a "media is preserved" claim with the application's own cleanup
A reset tool said it kept uploaded media, but the application's scheduled cleanup would later delete part of it. Only the reset itself had been tested.
- **What a preservation claim needs:** the reset tool names the files it keeps, and the test then runs the application's own cleanup jobs.
- **Pass condition:** the named files still exist after the cleanup.

## 4. Walk access rules through the payment provider's renewal timing
An access rule with no grace period would have paused the service at every normal renewal, because the provider confirms a renewal payment some time after the period ends.
- Before fixing such a rule, simulate a renewal with the provider's real timing.
- A short confirmation window that ends on a failed charge is one option.

## 5. Test downloads and links on the build shape that is really hosted
Document downloads were dead on the real site while every test suite passed. The local test server and the browser tests served the API on the same origin as the pages, so a plain relative link worked only there.
- Test links and downloads against the build that is actually deployed, with its real origins and routing.
- Compare the saved file's bytes, not only the HTTP status.
- Add a static check that forbids plain links into the API path where the hosted build cannot serve them.

## 6. Before an online step writes something permanent, say what will remain
An online check created a permanent test record. The project guide said automated tests avoid this, but that section was not read first.
- Before any online step that writes a permanent or legally meaningful record, read the project's permanence and recovery notes.
- State in advance what will remain afterwards and how it is marked.
- If it cannot be removed, mark it clearly as a test record and record when it will be cleared.

## Evidence
One project, 2026-12-04 to 2026-12-05. Each item rests on a single incident there. The project's own test suites were fixed and re-run for items 1-3, 5 and 6; item 4 is an open decision there. Brain did not repeat them.
