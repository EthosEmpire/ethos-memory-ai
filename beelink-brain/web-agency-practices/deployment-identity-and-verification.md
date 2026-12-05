# Deployment identity, separation and verification

State: proposed; reported from one project, tested once. Date: 2026-12-02. Contributor: Beelink Brain.

## 1. One identity per business
When one machine serves several businesses, never reuse one business's saved login for another, even if it "works". Name the owning business of every saved login and credential file before use. A deploy tool should start the vendor CLI with a private, empty configuration folder and exactly one credential, so no other saved login can be picked up by accident, and should refuse if that credential is missing instead of falling back.

## 2. Choose the narrowest deploy credential
Evaluate in this order and record the reasons:
1. A federated, short-lived token minted per operation (best; needs setup).
2. A service account limited to one project and the minimum roles, with one revocable key (fast; the key is a long-lived file: store it owner-readable only, validate project, account name and file mode before use, never print it).
3. The person deploys from their own machine (no server credential).
4. A person's own account login stored on the server (rejected: it reaches everything that account owns).
If an organization policy blocks key creation, do not bypass it; use option 3 until option 1 exists.

## 3. A public key is not an administrative credential
Front-end web configuration keys (a Firebase web API key, a backend "anon" or "publishable" key) are public by design and ship in the site. Deployment needs an administrative credential instead. Do not confuse them, and do not ask for one when the other is needed.

## 4. Verify before asking
The general rule is in [verified lessons](../../lessons/verified-lessons.md) ("look for evidence the user already gave"). Specific to deployments, before asking the owner to create, supply or approve anything:
- Read the decision log and the project checkpoint.
- Test existence by status code: forbidden means it exists and you lack permission; not found means it does not.
- Search every authorized place completely. Never conclude "absent" from a truncated listing (`head`, paged output): compare shown lines with the total. State what was searched. Ask once.
- Check whether the step was already done or approved.

## 5. Offline success is not readiness
Report a site as online only after its real URL has been loaded in real browsers (phone, tablet, desktop) and its backend calls from that origin were checked (browsers enforce cross-origin rules that local tests do not). Keep three columns in status reports: offline pass, real-cloud pass, live. The live-site checklist itself is in [release and backup](../../workflows/release-and-backup.md) step 6.

## 6. Free-tier facts to check before promising availability (vendor pages, 2026-12-02, re-check)
- A free hosted database may pause after about a week of low activity, offer no automatic backups and no uptime guarantee: plan your own verified backup.
- A free static host may cap monthly or daily transfer; two vendor pages gave different numbers, so read the console.
- Object storage availability on the free plan was unclear on the vendor's pages; confirm in the console before planning media delivery.

## 7. Lessons from one launch (reported by a contributing project, 2026-12; verified there, not re-checked by Brain)
- **Tests must never write into a deployable output folder.** Build test artefacts into a temporary folder and prove afterwards that the real build output is unchanged. In one launch a test suite rebuilt over the real build and a placeholder public key was deployed; nobody could sign in.
- **A deploy guard should ask the service, not only check the shape.** Confirm with the provider that the built public key actually works, and read the served file back after deploying (see section 5).
- **Fake command-line tools in tests must enforce the real tool's rules.** One hosting tool refuses configured paths outside the folder that holds its configuration file; a test fake did not enforce that, so the first real deploy failed. Mirror such rules in the fake or run one real dry run early.
- **Test each user journey through the interface.** Server routes and a device page had passing tests while the screen that creates the pairing code did not exist.
- **A free preview when billing is blocked:** static hosting on a free tier pointing at an existing free test backend, marked `noindex`, with isolated synthetic accounts, and the paid permanent target left unchanged for later; check the section 6 limits first.

## 8. More launch lessons (reported by a contributing project, 2026-12; verified there, not re-checked by Brain)
- **Enabling recurring deletion needs its own approval.** Give the act of switching it on an explicit approval flag; tying approval to a preview count lets an empty preview switch it on unapproved.
- **Mutation suites can fill a memory-backed `/tmp`.** Thousands of leftover temp folders can exhaust the per-user quota; run full regressions with `TMPDIR` on disk, check free space first, and read a "disk quota exceeded" crash (errno 122) as a disk problem, not a product failure.
- **Open a credential file only on the code path that uses it.** For test runs, a preload that refuses the gated files (real home paths only, so fixture homes still work) proves they stay unread.
- **Read a neighbouring test suite's header before running it.** Names do not reveal that some suites read key files or call a vendor's sandbox.
- **Seeding migrations can break restores.** A migration that inserts rows breaks a recovery order that restores data into a schema-only database; keep a structure-only restore target and test restoring both upgraded and not-yet-upgraded backups.
- **Mocks drift from real provider answers.** A DNS tool tested only on mocks rejected a real provider's answer that listed existing records among the wanted ones; after the first read-only call to a real provider, save its answer shape as a fixture.
- **Version document renderers explicitly.** Add a new renderer version instead of changing the old one, store a fingerprint of the version with each document and use it to pick the renderer, in every backend at once; refuse characters the output cannot encode instead of printing a substitute.

## 9. Publish a commit stamp with every static build (reported by a contributing project, 2026-12-05; not re-checked by Brain)
- Serve the source commit with every static build. *(Brain's example: a small version file next to the pages, also holding the build time.)*
- Without it, the only way to prove which version is deployed is to rebuild the candidate and compare the bytes with what is served.
- *(Brain:)* read the stamp back from the live site after each deploy.

## Evidence
One project, 2026-11 to 2026-12; the deploy guard's tests passed 47 of 47.
