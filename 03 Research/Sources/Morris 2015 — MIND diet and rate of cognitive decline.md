---
type: source
study_type: observational
title: "MIND Diet Slows Cognitive Decline with Aging"
authors: ["Morris, Martha Clare", "Tangney, Christy C.", "Wang, Yamin", "Sacks, Frank M.", "Barnes, Lisa L.", "Bennett, David A.", "Aggarwal, Neelum T."]
year: 2015
journal: "Alzheimer's & Dementia"
doi: "10.1016/j.jalz.2015.04.011"
url: "https://pmc.ncbi.nlm.nih.gov/articles/PMC4581900/"
sample_size: 960
population: "960 participants, mean age 81.4, Rush Memory and Aging Project (MAP) cohort, Chicago-area retirement communities and senior public housing; 75% female, 95% white; average 4.7 years of annual cognitive testing (2–10 assessments per person)"
peer_reviewed: true
funding: "National Institute on Aging grants R01AG031553 and R01AG17917."
conflicts: "\"The authors have no relevant disclosures of potential conflicts of interest.\" (as stated in the paper)"
retraction_checked: true
verified: true
tier: documented
created: 2026-12-23
tags:
  - book/brain-training
---
# Morris 2015 — MIND diet and rate of cognitive decline

> [!info] Provenance
> Full text (author manuscript, PMC4581900) read directly 2026-12-23 via PMC. Retraction check: no retraction/correction relation on Crossref (DOI 10.1016/j.jalz.2015.04.011), and no Retraction Watch Database entry found by search. Companion paper on AD incidence (same cohort, same year) is a separate note: [[Morris 2015 — MIND diet and Alzheimer's disease incidence]].

## Citation
Morris, M.C., Tangney, C.C., Wang, Y., Sacks, F.M., Barnes, L.L., Bennett, D.A., & Aggarwal, N.T. (2015). MIND diet slows cognitive decline with aging. *Alzheimer's & Dementia*, 11(9), 1015–1022. https://doi.org/10.1016/j.jalz.2015.04.011

## Question
Does higher adherence to the MIND diet predict a slower rate of age-related cognitive decline, independent of and compared against the Mediterranean and DASH diet scores, in the same cohort as the companion AD-incidence paper?

## Method
- Prospective cohort study, Rush Memory and Aging Project (MAP): 960 of 1,545 enrolled participants with usable dietary and repeated cognitive-test data; mean age 81.4 (±7.2); 75% female; mean education 14.9 years (±2.9); 95% white, 98.5% non-Hispanic.
- Diet assessed at baseline via the same 144-item food frequency questionnaire as the companion paper; MIND, Mediterranean, and DASH diet scores calculated for each participant.
- Global cognition and five cognitive domains (episodic memory, semantic memory, perceptual organization, perceptual speed, working memory) assessed via a battery of 19 standard neuropsych tests, administered annually; participants had 2–10 assessments over an average 4.7 years (up to 10 years for some).
- Linear mixed models with random effects estimated the rate of change in cognition per unit of diet score, adjusting for age, sex, education, and (in further models) cardiovascular conditions.
- The authors explicitly state the design "cannot be interpreted as a cause and effect relation."

## Key findings
- Global cognition, basic model: **β = 0.0095 per unit MIND score, p < 0.0001**; age-adjusted model β = 0.0090, p = 0.0001; model additionally adjusted for cardiovascular conditions β = 0.0106, p < 0.0001.
- Tertile comparison: highest vs. lowest MIND tertile, β = 0.0366 (SE 0.0101), p = 0.003; middle vs. lowest tertile, β = 0.0243 (SE 0.0099), p = 0.01. The paper reports no 95% confidence intervals for these estimates, only standard errors.
- The authors translate the top-vs-bottom-tertile effect into an age-equivalent: being in the top MIND tertile was associated with cognitive age roughly **7.5 years younger** than being in the bottom tertile.
- All five individual cognitive domains showed a significant slowing of decline with higher MIND score (basic model): episodic memory β = 0.0080 (p = 0.004); semantic memory β = 0.0105 (p = 0.0001); perceptual organization β = 0.0077 (p = 0.002); perceptual speed β = 0.0084 (p = 0.0003); working memory β = 0.0050 (p = 0.04).
- Head-to-head comparison of standardized β coefficients: MIND 4.39 vs. Mediterranean 2.46 vs. DASH 2.60 — MIND's association with slower decline was significantly stronger than both the Mediterranean score (p = 0.02) and DASH score (p = 0.03). MIND correlated moderately with the Mediterranean score (r = 0.62) and DASH score (r = 0.50), i.e., overlapping but distinct constructs.
- The paper's own stated conclusion calls for "a dietary intervention trial... to confirm these findings" — the authors flag the need for exactly the RCT that Barnes et al. later ran in 2023.

## Limitations
- **Observational, not causal** — the authors say so explicitly in their own discussion ("cannot be interpreted as a cause and effect relation"). Reverse causation (people already experiencing subtle cognitive change may eat differently) and residual confounding (education, SES, general health behavior) cannot be ruled out.
- Single, demographically narrow cohort (95% white, mostly female, highly educated) — limited generalizability to broader populations.
- Single baseline diet measurement used to represent diet over a multi-year follow-up; no CIs reported for the key effect estimates, only standard errors, which makes it harder to judge precision at a glance.
- The "7.5 years younger" framing is a secondary, derived comparison, not a primary trial endpoint — useful for communicating effect size but shouldn't be quoted as if it were itself a measured outcome.
- Same central caveat as the companion incidence paper: this is the hypothesis-generating cohort study that prompted the RCT, and the RCT (Barnes 2023) found no significant MIND-vs-control difference in cognitive decline over 3 years. See [[Barnes 2023 — MIND diet RCT, NEJM]].

## Quotes
> "A dietary intervention trial would be required to replicate these findings and to determine their relevance for public health recommendations and for clinical practice." (Discussion, paraphrase of the authors' own call for an RCT — summarized from the manuscript's stated conclusion; see full text before quoting verbatim in the manuscript.)

> "The authors have no relevant disclosures of potential conflicts of interest." (Disclosure statement)

## Supports claims
<!-- Link claim notes here. -->

## My interpretation
This is the stronger and more detailed of the two 2015 Morris papers in terms of effect-size reporting (full domain breakdown, explicit age-equivalence framing), and it is scientifically honest about its own limits — the authors call for the RCT themselves. The "7.5 years younger" framing is a vivid, book-friendly number, but it's derived from an observational beta coefficient, not a measured age difference, and needs careful hedging in the manuscript ("in this cohort, statistically equivalent to...") rather than being stated as settled fact. Paired with Barnes 2023's null RCT result, this is the book's clearest worked example of the gap between a strong cohort association and a null confirmatory trial — exactly the kind of honest tension Honesty commitment 7 asks the book to show rather than hide.
