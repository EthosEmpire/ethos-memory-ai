# Aurava editing knowledge (public-safe)

Entry point for how Aurava videos are cut, graded, animated and mixed. Guidance only: it grants no render, upload or publishing, and the media rules in [MEDIA-SOURCES.md](MEDIA-SOURCES.md) always apply. Details of every recipe: [EDITING-LIBRARY.md](EDITING-LIBRARY.md) (generated, do not edit by hand).

## Where things live
| What | Where |
|---|---|
| Tested recipes (FFmpeg filtergraphs) | `projects/aurava-editing-library/recipes.json` |
| Original LUT looks (7, no third-party look) | `projects/aurava-editing-library/luts/` |
| Tool: list, show, verify, lut-gen, measure, catalogue | `projects/aurava-editing-library/editlib.py` |
| Recipe catalogue for people | [EDITING-LIBRARY.md](EDITING-LIBRARY.md) |
| Why decisions were made | `projects/aurava-editing-library/DECISIONS.md` |

## Pipeline (in this order)
1. **Cut** on the word onset or the action; hide a jump cut with an alternating punch-in; hold the last frame when a graphic needs to land; let the sentence run over the next picture (L-cut). Never repeat a shot; change picture about every 1.6 s in fast sections and every 3 to 5 s when explaining.
2. **Grade** one look per video (one LUT or one manual grade, never both). Fix exposure first; a LUT is a look, not a correction. Night and sleep: cool; friendly tips: warm; text on clips: matte.
3. **Animate** with slow push-ins and pull-backs, alternated; cards slide in, and some simply stay. A small blur and a little colour behind a full-video background works; never heavy blur.
4. **Motion graphics**: one highlight per sentence, callout boxes on a region, lower thirds under 3 s. Full-screen graphic motion can stand alone; some go with a clip or image.
5. **Transitions**: the recommended smooth set, 0.35 to 0.6 s. The gimmicky set only as a deliberate joke. Not every transition needs a sound.
6. **Mix**: narration first. Clean the voice, low-pass the bed, duck the bed under the voice with a release of at least 400 ms, place effects on the landing (a whoosh a few frames early), fade silent parts, last normalise to about -14 LUFS with a -1.5 dBTP ceiling, then measure.

## Sound rules that came from review
No drum; a camera click instead. Fewer whooshes. Sound belongs on graphic animation, not on every transition. Quiet pencil. No repeated cue. Leave some parts silent. GIFs can stand alone.

## Quality gates before any new technique is trusted
1. The recipe runs and gives the expected length: `editlib.py verify` passes (every recipe and every transition, on synthetic sources, nothing rendered).
2. An effect is measured, not assumed (ducking depth, loudness ceiling, LUT change on real frames, an animation actually changing frame by frame). An independent review once found recipes that ran but did nothing, so "it runs" is never enough.
3. A person reviews a private render. A passing check is never creative approval.
4. Media used is rights-cleared; unknown or restricted media never enters a publishing pool.

## Techniques that worked (owner-reviewed in private, add new rows, do not delete)
| Technique | Evidence | Date |
|---|---|---|
| Full-screen graphic motion standing alone, plus graphics paired with clips | passed in review of a long test video | 2026-12-08 |
| Small background blur and a little colour behind a full-video background | passed in the same review | 2026-12-08 |
| Camera click instead of a drum; bell, click and animation-bound whooshes | passed after the second review | 2026-12-08 |
| GIFs that stand alone, and GIFs that explain an example | passed in the same review | 2026-12-08 |
| Cinematic quiet start (no music, mystery opening) preferred over a busy one | owner preferred the second version of two | 2026-12-09 |

## Not done on purpose
No third-party LUT pack (mixed licences need the compliance check first). No render was made to build this library. The library is not an approved house style.
