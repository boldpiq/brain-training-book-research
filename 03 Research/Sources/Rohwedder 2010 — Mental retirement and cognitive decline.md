---
type: source
study_type: observational
title: Mental Retirement
authors:
  - Susann Rohwedder
  - Robert J. Willis
year: 2010
journal: Journal of Economic Perspectives
doi: 10.1257/jep.24.1.119
url: https://pmc.ncbi.nlm.nih.gov/articles/PMC2958696
sample_size: "Regression sample N = 8,828, ages 60–64, drawn from the US Health and Retirement Study (~20,000 total respondents), the English Longitudinal Study of Ageing (~9,000+), and the Survey of Health, Ageing and Retirement in Europe covering 11 countries (1,000–3,000 per country), all from the 2004 wave."
population: Adults aged roughly 55–65 (core analytic sample 60–64) in the United States, England, and 11 continental European countries (Sweden, Denmark, Netherlands, Germany, Switzerland, Austria, France, Belgium, Spain, Italy, Greece).
peer_reviewed: true
funding: "Per the article's acknowledgments (as summarized from the full text): NIA grants P01AG026571, P01AG008291, and P01AG022481; NIA support for the underlying HRS, ELSA, and SHARE surveys; the US Social Security Administration (HRS); the British government (ELSA); and the European Union (SHARE)."
conflicts: Not located — no conflict-of-interest statement found in the accessed text.
retraction_checked: true
verified: true
tier: contested
created: 2026-12-23
tags:
  - book/brain-training
---
# Mental Retirement

## Citation
Rohwedder, S., & Willis, R. J. (2010). Mental Retirement. *Journal of Economic Perspectives, 24*(1), 119–138. https://doi.org/10.1257/jep.24.1.119

## Question
Does retirement itself — as a natural-experiment change in a person's daily environment and level of mental engagement — cause measurable cognitive decline, independent of aging itself?

## Method
Not a lab experiment or clinical trial: an econometric natural-experiment analysis using cross-national survey data (HRS for the US, ELSA for England, SHARE for 11 European countries, 2004 wave) that measured word-recall-based cognitive scores alongside labor-force status. To address the obvious confound that people who retire may differ systematically from those who don't (reverse causation: declining cognition could cause earlier retirement, not the other way around), the authors used each country's national pension-eligibility ages (early and full public-pension eligibility) as instrumental variables for actual retirement status, on the logic that these policy-driven eligibility thresholds shift retirement timing for reasons unrelated to an individual's own cognitive trajectory.

## Key findings
- Quote (verbatim): "We find that early retirement has a significant negative impact on the cognitive ability of people in their early 60s" — and the authors frame this as both "quantitatively important" and causal, using the instrumented retirement-status estimates.
- The headline estimate is a roughly 4.7-point decline (reported as −4.660 in the paper's table) on a 0–20-point word-recall memory scale, which the authors note is just under 1.5 standard deviations (SD ≈ 3.3) of that scale — a large effect if the causal interpretation holds.
- Robustness checks using slightly different specifications reportedly produced similar-magnitude estimates (approximately −4.3 to −5.7 on the same scale).
- The authors propose two candidate mechanisms: retirement produces a less cognitively stimulating daily environment, and the mere prospect of retirement reduces a worker's incentive to engage in mentally demanding tasks on the job even before leaving it.

## Limitations
- **This is economics/econometric evidence about a word-recall test score, not neuroimaging or direct brain-structure evidence** — it belongs in this note because the brief covers "natural experiments... and cognition," but it is a different and weaker kind of evidence than the structural-MRI study in [[Lövdén 2012 — Spatial navigation training protects the hippocampus]], and the book should not blur the two.
- **This specific causal claim is genuinely contested within economics, not just caveated.** Follow-up work using panel data and alternative identification strategies has produced inconsistent estimates of the retirement-cognition effect; notably, Fonseca, Kapteyn, and Zamarro (2016) report that once unobserved country-level differences are controlled for, the estimated effect of retirement on cognition shrinks substantially from the original Rohwedder & Willis estimate. Other re-examinations (e.g., work building on Bonsang, Adam, and Perelman, 2012) describe the overall replication picture as ambiguous, attributing inconsistency partly to the difficulty of credibly instrumenting for an inherently endogenous variable like retirement timing.
- Instrumental-variable designs of this kind rest on an assumption (the "exclusion restriction") that pension-eligibility ages affect cognition *only* through their effect on retirement status, not through any other channel — a strong assumption that cannot be directly tested and that critics of this literature have questioned in principle, independent of this specific paper.
- The outcome measure (word recall) is a narrow slice of cognition; the paper does not claim or show changes in brain structure, and should not be cited in the book as if it did.
- No individual-level conflict-of-interest statement was located in the accessed text; this note's funding field reflects only the grant/data-source acknowledgments found.

## Quotes
- "We find that early retirement has a significant negative impact on the cognitive ability of people in their early 60s" (Abstract).
- "Identification is achieved using national pension policies as instruments for endogenous retirement." (Abstract).

## Supports claims
Unlinked — no claim note yet exists. If used, the claim should be scoped precisely: "in this cross-national dataset, using pension-eligibility-age instruments, early retirement was associated with lower word-recall scores in people in their early 60s" — not a general claim that "a less stimulating environment causes cognitive decline," which overstates both the design and the contested replication record.

## My interpretation
This is the clearest example in this research pass of a plausible, well-known "environment change → cognition" natural experiment that is more contested on methodology than the book's framing of it should let on. The underlying intuition (retirement removes a source of daily cognitive engagement) is intuitively appealing and lines up with the broader enrichment/complexity hypothesis, but the causal estimate itself depends heavily on an instrumental-variable strategy that later researchers (Fonseca et al. 2016 in particular) found shrank the effect considerably under different controls. The honest way to use this in the book is as a worked example of a contested natural-experiment finding — citing both the original claim and the later methodological pushback — rather than as settled proof that retirement itself damages the brain.
