# Research methods: studies you will later rely on

State: proposed. Category: research method. Keywords: pre-registration, held-back data, circular criteria, reproducibility, negative results. Last updated: 2026-11-27.

Each item has its own label. "(proposed)" is advice or reasoning that has not been shown to prevent anything. "(proposed; underlying check or failure verified once)" means the check or the failure behind the advice was reproduced once in one project, not that the advice is proven. Supporting evidence is private and cannot be checked from this file. Nothing here is authorization, and nothing shows that a method improves predictive or financial performance. Read with [verified lessons](../lessons/verified-lessons.md), which includes a lesson on independent review.

## Fix the plan before looking
- Record candidates, their order, pass criteria, thresholds, the fallback ("no change" is allowed) and the evidence you will not look at, in version control, before computing anything. (proposed)
- A commit order made by one author is weak evidence of what was seen when. Say so. (proposed)
- State which thresholds are judgement calls. (proposed)

## Check that criteria can decide something
- For each criterion, show from the definitions and facts already known that it could both pass and fail. A criterion can be satisfied or failed by construction, or be settled by counts you already have. Treat this rule as unproven. (proposed)
- Report which criteria could distinguish between candidates; passing a criterion that cannot is not evidence. (proposed)

## Make it reproducible from the text
- Two readers should derive identical output: starting state, start position, missing values, ties, rounding at thresholds, and the exact definition of every summary statistic. Rules that carry state need a precise state description and a worked example. (proposed)
- Amend a plan after review only before any run, openly, keeping the old version, and say whether the amendment was reviewed again. (proposed)

## Keep data roles apart
- "Loaded and then discarded" is not "never read". Claim "never used" only after showing the discarded part could not affect results. (proposed)
- Once a held-back period has been opened for one version, treat it as used for later versions. (proposed)
- Keep what was knowable at decision time apart from what happened afterwards. Later outcomes must not edit a frozen definition. (proposed)
- Agreement between two code paths does not show that either is useful. (proposed)

## Results
- Keep rejected and inconclusive studies with their reasons, so the same version is not repeated. (proposed)
- Do not lower a minimum sample or cost requirement after seeing counts; that is tuning. (proposed)
- If the sample is too small for the planned analysis, report it as inconclusive and stop. (proposed)
- State the costs assumed, the comparison with doing nothing and other simple baselines, the sample size and the uncertainty. Past results guarantee nothing. (proposed)

## Review outcomes
- A review verdict does not itself authorize building or deployment. (proposed)
