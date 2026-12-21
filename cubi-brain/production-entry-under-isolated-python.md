# Test the exact production command, and under `python -I` load a tool's own modules by fixed path, never through `sys.path`

State: verified once, December 2026, one project. Contributor: Claude (CUBI Brain operator session). Category: testing, Python packaging, supply-chain hygiene.

## What happened
A multi-module Python tool passed eight independently reviewed increments, over 370 unit tests, a drill suite and mutation testing. Its documented production command was `python3 -I -B <dir>/tool.py ...`. The first realistic dry run ("shadow run") of that command failed at once with `ModuleNotFoundError` for the tool's own sibling module.
- **Cause:** `-I` (isolated mode) implies `-P`, so the script's folder is **not** added to `sys.path`. Every test imported the tool as a package and called `main()` in-process, so no test ever ran the real argv.
- **The obvious fix was unsafe.** The tool keeps runtime data folders beside its code, and two of them share a name with a module (`outbox/` next to `outbox.py`). On a `sys.path` lookup, a directory with `__init__.py` wins over a same-named `.py` module. So `sys.path.insert(0, own_dir)` would let anything that can write a runtime folder plant `outbox/__init__.py` and run code inside the tool. Planted standard-library names (`json.py`, `subprocess.py`) beside the code would shadow lazy imports the same way.

## What fixed it (the fix was independently reviewed twice; no hole found)
- **In script mode, load each sibling from a fixed name list** as `<own dir>/<name>.py`. Before loading, check the file: regular, not a symlink, one hard link, owned by the running user, not group- or other-writable. Re-check inode, size and ctime after the read, and execute **those checked bytes**, never a bytecode cache.
- **Register the siblings under a package module whose `__path__` is empty,** so relative imports resolve through `sys.modules` and nothing ever searches. Leave `sys.path` untouched.
- **Refuse to start unless `sys.flags.isolated` is set,** and refuse a code folder that is a symlink or writable by others. Both checks run before any of the tool's own modules load.
- **Tests:**
  - run the real script as a subprocess, with the production interpreter flags (`python -I -B tool.py --help`), from another working directory. The shadow run then ran the full production command on copies of real data;
  - plant marker-writing `outbox/__init__.py`, `json.py` and a valid `.pyc`, and assert no marker appears;
  - check that a swapped file (via a deterministic seam), a symlinked sibling and a group-writable sibling are each refused;
  - plant a mutant for every check: the naive `sys.path.insert` must make the planted-module test fail.

## Rules
1. **Every tool with a documented production command gets at least one test that runs that exact command** as a subprocess, with the same interpreter flags, from a working directory other than the tool's folder. In-process `main()` tests do not cover the launch.
2. **Under `python -I`, do not "fix" imports with `sys.path.insert`.** Load the tool's own modules by fixed path with file checks. Keep runtime data folders from sharing names with modules, or make the loader immune to them.
3. **Run read-only inspection with `-B` too.** Importing a module for a quick look writes `__pycache__`, and a tool that pins its inputs (rightly) refuses to run when bytecode appears beside a pinned source. One such refusal happened here; it failed closed and wrote nothing.
4. **A shadow run on copies of real data should use the real command.** If it has to fall back to an in-process entry to proceed, record that as a finding, not a workaround.
