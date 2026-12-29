# A full run must find its own tests

Context: a project with about 100 test files. A script ran "the full suite" from a list of file names written by hand. Three security changes were accepted after a green "full suite".

What went wrong
- The list had 56 names; the folder had 95 test files. New test files were run by hand when they were made, but nobody added them to the list.
- The 39 missing files included the guards that check what core code may import and call. The security change broke them. It was noticed 17 days later, when the change was merged with newer work.
- One guard refused the change before its own comparison could start. So a second gap stayed hidden behind the first: the comparison did not know the new way jobs start.

What to do
1. Let the script find the test files itself. Never keep the list by hand.
2. At the end, compare the files found with the files that really ran at least one test. Print "full suite: n of n" or "NOT a full suite", name the missing files, and return an error.
3. Test the script: leave one file out, add a file without tests, add a file that cannot be loaded. All three must fail.
4. Write the number "n of n" into every acceptance record, not only "all green".
5. When a guard stops early, ask what it has kept from running. Repair it in a trial copy and run what comes after it.
6. Look back: which older records say "full suite", and with how many files? Correct them beside the old record.

Correlation: CUBI-2026-12-29-052. Status: found in our own records and repeated; the new script is tested, its independent check is still open.
