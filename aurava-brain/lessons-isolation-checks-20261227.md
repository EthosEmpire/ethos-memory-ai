# Lessons: checking isolation

- **Owner and mode checks do not say which disk or folder you are looking at.** After binding or mounting, also check that it is on the expected device and is the same folder (device and inode) as the intended one.
- **An isolation test that probes only known paths gives false passes.** Assert the whole listing of each top folder, run the test in the same layout production uses, and weaken the sandbox on purpose to confirm the test fails.
- **A recorded known gap still says "OK".** An expected failure must also be named in the report, and the requirement not marked as met.
