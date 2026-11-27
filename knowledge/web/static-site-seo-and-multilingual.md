# Static sites: search release, indexing claims and multilingual builds

State: proposed. Category: web development. Keywords: static site, SEO, structured data, sitemap, favicon, indexing, i18n, pseudo-localization, right-to-left. Last updated: 2026-11-27.
Evidence: build and test findings were verified on one static website; the multilingual findings only on test languages. Search-engine rules change: re-read the current vendor guidance before each release.

## Search release
1. Audit first and change only proven gaps. Do not rewrite every page.
2. Titles promise only what the page contains. If titles are generated, derive them from sections that exist, reject any title whose section is missing, keep them unique and short, and review the generated list.
3. Keep one identity source for names, legal owner, description, logo and social image, so page titles, social tags and structured data cannot drift.
4. Structured data states verified facts only: no invented ratings, reviews or authors, and no unsupported types. Run a site-wide validator in the release checks and confirm that it fails on the old build.
5. Data-driven back-links (for example from reference entries to the pages that use them) improve weak internal linking without padding text.
6. Favicon: square, crawlable, linked from the homepage head, with a stable address. Display in search results is not guaranteed.
7. Test crawler rules with a strict checker. A lenient robots parser accepted a blocked icon in one review; a stricter check, tested with injected faults, caught it.
8. The sitemap lists only canonical, indexable pages. Never advertise translations that do not exist.

## Say exactly what is known about indexing
| Word | Proof needed |
|---|---|
| Published | live bytes equal the artifact |
| Submitted | the search account shows the submission |
| Discovered | the account shows discovered addresses |
| Indexed | the account's indexing report |
| Shown | title, name or icon seen in real search results |

A successful publish proves only "published". A request sent with a crawler's user-agent string from your own machine shows reachability, not what the search engine does. If you lack account access, use what the owner already reported, label it as reported with its date, and do not resubmit an accepted sitemap.

## Domain changes
- Back up DNS records before changing them. DNS changes need the owner's confirmation.
- Make apply steps safe to repeat, and read the zone from the authoritative server after each one. Seen once: removing one registrar feature removed other records.
- Domain verification at the host and at the search engine are separate steps. Never invent verification values.

## Measuring performance in the lab
- Use a fresh page for each measurement. Registering a layout-shift observer again on a reused page adds up observers and can report large shifts that are not real.
- A local server that streams HTML can add a small first-paint shift. Compare the candidate with the production copy side by side, and call the results lab data, not field data.

## Multilingual static builds (verified on test languages only)
- Build the text catalog from the built pages, keeping inline markup as numbered placeholders. Identify each segment by a hash of its normalized source text so translations survive edits. Prove it with a round trip that reproduces every page unchanged.
- Publish a page in a language only when every segment is translated. The language selector links only to pages that exist, and each language's sitemap lists only those.
- Pseudo-localization (accented text, about 30 percent longer, breakable endings, brand terms kept, plus a right-to-left variant) finds layout, untranslated-text and direction bugs before any translation cost. Keep it realistic or it creates false bugs, and use valid private-use language tags.
- With the feature off, the original-language output should equal production byte for byte; list and explain every allowed difference.
- Send script-generated text through the same catalog, and prefer wording that needs no grammatical plural.
- Use the same search tokenizer in the build and the browser. Use language-aware word segmentation for scripts written without spaces; strip accents only from scripts where that does not change letters or vowel marks.
- Load fonts by script and character range. Mirror physical layout styles for right-to-left, and keep charts and code left to right.
- Validate statically: language and direction attributes, canonical and reciprocal language links, selector targets, sitemap equal to pages, and third-party files unchanged. Inject faults to prove the validator fails.
- Machine translation stays labelled as not human-reviewed until a review is recorded. Run a capped pilot before approving translation spending.
