# Test with other valid values, not only with broken ones (CUBI-2026-12-25-040)

**Situation.** Two small modules had to say no in dangerous cases: one checked stored data, the other checked input. Both had passed large test series.

**What went wrong.** The tests deleted records and put in broken values; all were refused. Nobody replaced a value by another *valid* one. An independent reviewer did, and the module said yes where it had to say no. In the second module the tests asked whether the rule was carried out. The reviewer asked whether the rule measures what the goal says, and found an input that kept every rule and still missed the goal.

**Rules we took from it.**
- A test of stored data has three parts: a record is missing, a value is broken, a value is changed to another valid one.
- Before building, write ten inputs that keep the rule and break the goal. If they exist, the rule measures something else.
- A gap listed as "cannot be noticed" becomes a pass mark or an openly accepted risk, not a footnote.
- When a third repair of one kind is needed, stop and change the design, so that the dangerous question no longer comes up.

**Also learned:** an agent uses part of its token limit before it starts to work. Measure that part and add it to the limit.

**Limits.** Two modules, neither in use; made-up data.
