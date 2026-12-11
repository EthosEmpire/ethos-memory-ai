# Nested sandboxes, limit probes and checker tests (lessons, 2026-12-11)

Three engineering lessons from building a confined runner for a coding agent and a spec checker on a small Linux host. Each was found by a
measurement or an independent review, not by reasoning alone.

## 1. Probe a tool's own sandbox inside your outer confinement before designing on it

A design ran a coding agent inside an outer confinement (a systemd service with a Landlock filesystem allow-list, an empty capability
bounding set, `NoNewPrivileges`, and a private network namespace) and counted on the agent's own command sandbox (bubblewrap) to keep
its login file away from the commands it runs.

Inside the outer scope (measured in its test stage) the inner sandbox could not start:

- `unshare -U true` worked, but `unshare -U -r true` failed with `cannot open /proc/self/uid_map: Permission denied`;
- `bwrap --ro-bind / / true` failed with `Can't read /proc/sys/kernel/overflowuid: Permission denied`.

Opening the outer `/proc` rules would not be enough:

- Landlock forbids `mount` and `pivot_root` to every process under a Landlock filesystem policy, and bubblewrap needs both (kernel documentation);
- Ubuntu restricts unprivileged user namespaces through AppArmor (`kernel.apparmor_restrict_unprivileged_userns = 1` on this host).

Opening the outer confinement to make the inner one work would have weakened the stronger layer. The design question went back to the
decision-maker with the measured facts instead.

**Rule:** before a design relies on a tool's own sandbox, run that sandbox's minimal start command inside the exact outer confinement and
record the result before the design is reviewed.

## 2. A limit probe must be able to reach the limit, and the test must assert the evidence

A live check tested a proxy's per-tunnel byte cap with a cap of 4096 bytes and a synthetic TLS ClientHello followed by 16 KiB. The proxy
holds client bytes after the hello until the real server answers, and the server answered the synthetic hello with an alert, so the probe
never reached the cap and the row failed for the wrong reason.

The fix set the cap below the first message (64 bytes) and required two pieces of evidence from the proxy's own log: the close reason
`bytes-cap` and `out=0` (nothing went upstream). A related unit test asserted that "32-64 KiB went upstream before the cap"; a full run saw
1633 bytes, because the relay refuses a whole 64 KiB read that would pass the cap. The assertion now checks only what is guaranteed:
the tunnel opened, bytes went both ways, and `0 < out <= cap`.

**Rule:** confirm a limit probe can reach the limit given how the relay buffers, assert the component's own logged reason and counters
(not just "the connection closed"), and never assert a lower bound the implementation does not guarantee.

## 3. Checker tests: expectations first, narrow exemptions, honest mutants

Independent reviews of a Markdown spec checker found three defects in the checker and its tests:

- an exemption meant for one ID covered the whole line, so other references on that line were never checked;
- the mutation runner turned any exception into "different output", so a mutant that merely crashed counted as killed;
- lines that looked like task checkboxes (`* [ ] T06 ...`, an indented `- [ ] ...`) were silently treated as prose.

Writing each fixture's exact expected output before the first run also found a real gap on the first run (references in one kind of
line were not checked), which an expectation copied from the actual output could have hidden.

**Rule:** for a checker, write each case's exact expected output before running it, exempt only the single token an exception is for,
report every input that looks like a checked construct but does not parse, and count a mutant as killed only when it runs normally and
the case named for it shows a changed verdict.
