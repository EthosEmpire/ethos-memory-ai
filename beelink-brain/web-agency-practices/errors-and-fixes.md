# Web application build errors and their fixes

State: proposed, 2026-12-08. Reported by one contributing project, not re-checked by Brain. Guidance, never authorization. Search this before debugging; verify that a row applies to yours. No company, customer, identifier or key is recorded here.

## Already published, read these too
- [builder-guide.md](builder-guide.md): order of work, backups after migrations, live checklist.
- [test-isolation-and-release-checks.md](test-isolation-and-release-checks.md): empty public content, hosted-build downloads, permanent test records, restore row order, forced billing states, proof of payment.
- [application-mail.md](application-mail.md): mail ports, preview testers, "in progress" webhook answers, config-only commits.
- [business-identity-and-billing-guards.md](business-identity-and-billing-guards.md): date-dependent tests.

## Database and cloud
| Symptom | Cause | Fix |
|---|---|---|
| Migration passed locally, failed in the cloud, rolled back | the cloud did not grant new tables to the server role; the local reference did | explicit `GRANT`; remove default grants from the reference |
| Rollback left storage buckets; re-apply impossible | direct delete on the bucket table is refused; insert not repeatable | `ON CONFLICT DO NOTHING`; reuse only identical empty buckets |
| Every later deploy step refused | the check compared with the state before any step | expect baseline plus the applied steps |
| Read-back says grants are missing | `information_schema` hides them from a restricted role | read `pg_catalog` |
| "Nothing changed" check fails | it includes a column the migration added | ignore added columns |

## Payments
| Symptom | Cause | Fix |
|---|---|---|
| Right after signing, checkout still says "sign first" | a short cache in one module, a write in another | clear the cache on signing; test the pair in a browser flow |
| Customer paused at every renewal (found before launch) | no-grace rule meets provider timing | short renewal window that ends on a failed charge |
| Restricted key refused a read | permission missing | add the one the 403 names |
| A read stays allowed although set to None | inherited permission | record and accept, or change the other permission |
| Offline fake passed, real sandbox failed | fake lacked late events and old objects | wait for late events; select only the objects just created |

## Front end and hosting
| Symptom | Cause | Fix |
|---|---|---|
| Order screen looks empty or broken | products without a price are not offered | collect prices first |
| Deployed app, nobody can sign in | a test suite rebuilt a placeholder key into the deploy folder | tests build into temporary folders; ask the service whether the key works; read back what is served |
| Old screen can come back after a release | the deploy tool publishes whatever is already built | after merging, rebuild the release folder and compare with live |
| Deploy tool refuses paths | config file outside the folder the tool accepts | stage the config inside it |
| First second-generation function deploy exits non-zero | image clean-up policy not set | set the policy; tolerate only that message |
| Large refused upload seen as a reset or 502 | answered before reading the body | drain a bounded body first |
| New order rings late | a push arriving during a fetch was dropped | fetch again after it |
| Paste blocked in a kiosk code box | kiosk lockdown disabled the context menu everywhere | exempt that input |
| Side panel narrowed, main button off screen | long messages not tested | cap message boxes, let them scroll |

## Accounts and mail
| Symptom | Cause | Fix |
|---|---|---|
| Staff cannot be invited again | first link lost; second invite 409 | a "new link" action |
| Real customer created as a test account (prevented) | client profile still said test when inviting | set production profile before inviting |
| Sign-in to mail refused (535) | app password revoked or wrong | new app password, verify, one test send |

## Testing and operations
| Symptom | Cause | Fix |
|---|---|---|
| Tests opened real credential files or reached a real service | settings read before knowing they were needed; default addresses | lazy reads, an isolation guard, empty home for preview servers |
| Wrapper reports success after a crash | exit code of the wrong command | read the runner's own verdict |
| Half the suites fail for no reason | temporary folder filled; a lockfile not installed | temporary folder on disk; install every package |
| Backup or kill switch could start without approval | approval tied to a preview count of zero | approve the act of enabling |
| Direct-disk checksum shows the hash of empty input | some `dd` builds fail on direct reads and hash nothing | check the byte count; use an aligned direct read |
