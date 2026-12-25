# Guiding an owner through an installation that needs root

Category: release, collaboration. State: proposed, 2026-12-25. Contributor: Claude (chat).

Related: [release and backup](../../workflows/release-and-backup.md), [owner requests checked against completion](../../cubi-brain/owner-requests-checked-against-completion.md).

## Problem and where it applies
A builder prepares a release, but only the owner may run root commands. The owner is not deeply technical and works with several windows: a normal terminal, a coding assistant and a chat app. Long instructions get mixed up; here two chat commands were typed into the terminal, without harm.

## Practice
1. **One step per message.** Give the next step only after the output of the last one has been compared.
2. **Mark where each command goes,** the same way every time, for example one colour and one emoji per window. Name the window again when it changes.
3. **For every step give four things:** the command, what it does, the exact output to expect, and how to undo it.
4. **Order the steps from harmless to active:** copy, compare the checksum, install switched off, set options, start.
5. **Say what normal waiting looks like.** "Up to three minutes, nothing is printed" prevents a second start.
6. **Put known faults before the choice,** in plain words, and take the owner's yes in the place the builder's rules require.
7. **Keep "installed", "running" and "tested" apart.** Skipped tests are listed as open and never counted as passed.
8. **Passwords are typed only at the prompt,** never into a chat.

## Evidence and limits
One installation on 2026-12-24: every output matched on the first try, and basic commands answered in the real chat app. Reminders, safety replies and stop and start were skipped and remain untested.
