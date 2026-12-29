# A retry window and a pause must be tested against each other

Context: a chat bot repeats must-arrive messages for a fixed time and never sends while the server has asked for a pause.

What went wrong
- The repeat window counted from the creation of the message. When the server asked for a pause longer than that window, the message was never tried once. It was recorded as lost, and the tests called that correct.
- A second way of sending (answers to buttons, beside the normal row) kept text it had already prepared. After the user deleted their data and got the confirmation, more parts of the old list still arrived.
- The builder's tests were all green, with 27 deliberate faults noticed. The longest pause in the new tests was 5 seconds, and deletion was only tested with nothing on its way. An independent reader found both.

What to do
1. For every must-arrive message, test an outside delay longer than its own time limit. Ask whether "recorded as lost" is acceptable, not only whether it is recorded.
2. If the documentation does not say whether a pause covers one message or everything, test both, and compare with the version in use. A repair can be better in one case and worse in the other.
3. For every new way of sending, test delete, withdraw and stop while something is on its way.
4. Prefer the existing row of work over a second one beside it. The second one needs its own cancelling, limits and error handling.
5. Let someone else read the change before calling the marks met.

Correlation: CUBI-2026-12-29-051. Status: found by an independent check, repeated in a test copy; whether the real server blocks everything is not measured.
