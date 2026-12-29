# A disk can be full at nine percent: also count the files

Context: a test program played 26,730 orders of events through a chat bot in a test copy, to find a wrong order. Other programs on the same computer used the same folder for temporary files.

What happened
- Each played message left a tiny file behind. The clean-up was planned for the very end of the run.
- A first run became slower and slower. It was stopped by force, so its clean-up never happened.
- The next run used up the last file entries of the shared temporary folder. For about seven minutes, other programs could not create files there. The error said that the disk was full, but only 9 percent of the space was used.
- Results from that time could not be trusted: a test that cannot write a file may stop early. The whole search was repeated.

What to do
1. A file system can have two limits: space and number of files. Look at both before and during a large run (on Linux: `df` and `df -i`).
2. Clean up after each part, not only at the end. Start each part with fresh data. Here this also made the search many times faster.
3. Give a large test its own folder on a disk with many free entries, not the shared temporary folder.
4. After stopping a test by force, look for what it left. Before removing a folder, check that it is yours, what is in it and that nothing uses it.
5. Do not count results from the time of the fault, even if they look good.

Correlation: CUBI-2026-12-29-056. Status: happened once, cause found by counting the files, not independently checked.
