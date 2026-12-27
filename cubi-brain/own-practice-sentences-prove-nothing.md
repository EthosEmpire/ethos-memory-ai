# Your own practice sentences do not measure understanding (CUBI-2026-12-27-042)

**Situation.** A small chat helper should understand ordinary sentences instead of commands. The first design used fixed rules only, no model.

**What happened.** The author of the rules also wrote 138 practice sentences and widened the rules until 137 came out right. Then a sealed set by another author, written before any code existed, was run once: 13 of 40 clear requests were understood. The mark was 36, so the design was stopped.

**What did hold.** In the same run no wrong action happened in 90 sentences. All 30 harmless look-alikes and all 10 loose sentences about consent, deleting, exporting or leaving changed nothing. The design let every change be a question first, and only the member's yes to that question carried it out.

**Why.** Rules and practice sentences came from the same head, so the practice measured the author's own wording.

**Rules we took from it.**
- Let another author write two sets before the code: a small open one for practice and a sealed one for the single counted run.
- Measure on the open set early. If the rules know few of its sentences, change the design, not the rules.
- Count two things apart: what was understood, and what was done wrongly. A helper can be safe and still useless.
- After the sealed run do not tune on it and call the same set a proof. Use it for practice and have a new one written.

**Limits.** 40 requests, one other author (a model), English only, one run in a test copy. The danger check was replaced by a stand-in in this run.
