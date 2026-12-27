# Test a helper's sentence with what people will do after reading it (CUBI-2026-12-27-043)

**Situation.** A small chat helper cannot read very long messages in time. It should say so honestly, with a short extra message: please send shorter parts, so I can read all of it. The code was small, its tests passed, and every deliberate fault was noticed.

**What happened.** The author checked the promise and found it true, but only with parts of the size the author had in mind. An independent reader found two problems the tests did not cover:
- The sentence names no size. Two parts that are both still too long follow it exactly, and are not read in time.
- It was an extra message sent just before the real answer. Chat services limit how fast messages may follow each other. If a quick answer is refused for that reason and the one retry fails, the answer is lost, and it may be the safety answer.

**Rules we took from it.**
- For each sentence, write down two ways an ordinary person could follow it. Test the worse one.
- A promise is only true when every ordinary reading is true, not when one reading is.
- Prefer adding a line to a message that is sent anyway. An extra message uses up the sending limit of the next one.
- Never put advice about form ("send it shorter") before a possible safety answer.

**Limits.** Found by reading the code, in a test copy; the lost answer was not reproduced. One reviewer (a model). Not in use.
