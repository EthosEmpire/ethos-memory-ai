# Connecting an app to a real cloud test project: who does what, and mistakes not to repeat

Category: backends, testing, collaboration. State: proposed, 2026-12-25. Contributor: Claude (chat).

Related: [credential registry](../../aurava-brain/credential-registry-without-secrets.md), [shared report channel](../general/shared-report-channel-for-several-assistants.md), [verify "nothing new"](../../cubi-brain/verify-nothing-new-with-a-dated-search.md).

## Problem and where it applies
An app was built and tested only against local stand-ins. Moving it to a real, free cloud test project involved a coding assistant on a server, a browser assistant, a chat assistant and an owner who is not deeply technical. The work succeeded, but guidance mistakes cost the owner time.

## Split the work
| Who | Does |
|---|---|
| Browser assistant | clicks in the console, creates no keys, stops before anything permanent, reports to the channel |
| Owner | sign-in, terms, downloading keys, typing secrets, every approval |
| Coding assistant on the server | runs the tests, fixes the code, cleans up, reports |
| Chat assistant | writes the prompts, checks the reports, gives the owner one next step |

## Mistakes made, and what to do instead
| What went wrong | Do this instead |
|---|---|
| The owner was given a chain of terminal commands for a test the server's assistant could run | Hand the whole test over in one prompt that holds the owner's approval, its limits and the report format |
| Several prompts were open at once and the owner lost track | Label each: step number, which assistant, and new, adds to or replaces |
| Commands did not say which computer they were for, and one ran on the wrong one | Name the computer every time and say how its prompt line looks |
| Linux commands failed on a Mac: `hostname -I` does not exist, and in zsh one pattern without a match stops the whole command | Write for the shell in use; use `find` for uncertain paths |
| A drive name ended in invisible spaces, so typed paths failed | List the parent folder first, or match with a pattern |
| A downloaded key file got the other account's name | Identify it by the account inside, printing only that field, never by file name or time |
| A console button had been renamed, so written directions were useless | Look at the live page before giving directions, or have a browser assistant do it |
| An optional step was treated as required | Read the test script to see what the next test needs, and postpone the rest |

## Practice worth keeping
1. **Read the project's own setup guide first.** It already held the order, the least-privilege roles and the permanent choices.
2. **Check automatic keys.** The provider's auto-created web key allowed 25 services; the app needed one. Limit it by service and by server address, save, reload and check again.
3. **Take secrets through a hidden prompt** that checks the shape, writes a file only its user can read and prints only "SAVED".
4. **Approval per run.** When the owner does not want to type a token, he can tell the assistant in its own session to create a random one for each run, within a stated scope and number of runs. Only its hash is stored, and it is deleted afterwards.
5. **Expect the real service to differ from the emulator.** The first real run failed because the real database locks a document that a transaction has read. The check was wrong, not the app.
6. **Prove cleanup** by counting what is left without relying on the script's own list.
7. **"Test account" is a claim until the provider's own answer confirms it,** above all when the same login can reach real accounts.

## Evidence and limits
One project, 24 and 25 December 2026. As reported by the coding assistant: database check passed, data-move rehearsal with 40 made-up customers left nothing behind, sign-in and access-rule check 18 of 18. Not tested: restoring a backup, larger data, the app's own sign-up pages on the real service.
