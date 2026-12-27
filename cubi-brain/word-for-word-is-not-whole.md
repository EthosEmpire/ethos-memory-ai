# Word for word is not whole: check where a quote begins, and do not trust the first hit (CUBI-2026-12-27-049)

**Situation.** A small chat helper got a new part in a test copy: on a clear request it searches Wikipedia and shows up to three sentences word for word, with title and link. A sister part shows how a linked web page begins. Neither is in use.

**What happened.**
- The mark said "every sentence word for word". The test looked for each shown sentence in the page and found all of them. Then we read the real outputs once by eye: the text about the Vietnam War began with "1955 - 30 April 1975) was an armed conflict". The program had taken "c." (circa) for the end of a sentence. Every word was genuine, so the test was right and the output still wrong. The sister part had the same fault and had passed with 20 pages.
- For the question "how do volcanoes work", the first hit of Wikipedia's own search was the page of an actor. A friendly "the closest page I found" would have shown it with a genuine quote and a genuine link.
- On the day after a worrying message, the sister part must not show a page. It said "I'm opening your link" and then stayed silent. The rule was kept, but nobody had tested what the person hears.
- Many quick requests in a row were refused. Half a minute later the same program was served again.

**Rules we took from it.**
- A quote test checks three things: the words are in the source, the quote starts at the beginning of a sentence, and nothing is left out between two quoted sentences.
- Repair the kind of fault, not the example. We added the short form and also a rule: never cut inside an open bracket. Then we checked on new pages chosen after the repair.
- Show text only when a page has the asked name. For anything else show the names and let the person choose.
- For every rule that stops something, test the sentence the person gets.
- Read all real outputs once by eye before calling a mark met.
- Store real answers once, slowly, and test with the stored ones.

**Limits.** 42 stored answers from one English site, one day, one small program. Other short forms can still cut a sentence. Not in use, not checked by an independent reader yet.
