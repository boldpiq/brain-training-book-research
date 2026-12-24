---
type: source
study_type: observational
title: "MIND Diet Associated with Reduced Incidence of Alzheimer's Disease"
authors: ["Morris, Martha Clare", "Tangney, Christy C.", "Wang, Yamin", "Sacks, Frank M.", "Bennett, David A.", "Aggarwal, Neelum T."]
year: 2015
journal: "Alzheimer's & Dementia"
doi: "10.1016/j.jalz.2014.11.009"
url: "https://pmc.ncbi.nlm.nih.gov/articles/PMC4532650/"
sample_size: 923
population: "923 participants aged 58–98, Rush Memory and Aging Project (MAP) cohort, Chicago-area retirement communities and senior public housing; 144 incident AD cases over average 4.5-year follow-up"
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
# Morris 2015 — MIND diet and Alzheimer's disease incidence

> [!info] Provenance
> Full text (author manuscript, PMC4532650) read directly 2026-12-23 via PMC. Retraction check: no retraction/correction relation on Crossref (DOI 10.1016/j.jalz.2014.11.009), and no Retraction Watch Database entry found by search. Companion paper on rate of cognitive decline (same cohort, same year) is a separate note: [[Morris 2015 — MIND diet and rate of cognitive decline]].

## Citation
Morris, M.C., Tangney, C.C., Wang, Y., Sacks, F.M., Bennett, D.A., & Aggarwal, N.T. (2015). MIND diet associated with reduced incidence of Alzheimer's disease. *Alzheimer's & Dementia*, 11(9), 1007–1014. https://doi.org/10.1016/j.jalz.2014.11.009

## Question
Does adherence to the MIND diet (Mediterranean-DASH Intervention for Neurodegenerative Delay — a hybrid of the Mediterranean and DASH diets, emphasizing leafy greens, berries, nuts, olive oil, whole grains, fish, and poultry, and limiting red meat, butter, cheese, pastries/sweets, and fried/fast food) predict incident Alzheimer's disease, compared with the Mediterranean and DASH diets scored separately?

## Method
- Prospective cohort study, Rush Memory and Aging Project (MAP): 923 participants aged 58–98, without dementia at baseline, followed an average of 4.5 years.
- Diet assessed at baseline with a validated 144-item semiquantitative food frequency questionnaire; participants scored on three diet indices — MIND, Mediterranean, and DASH — each divided into tertiles.
- Alzheimer's disease diagnosis via annual clinical evaluation against standard NINCDS-ADRDA criteria; Cox proportional hazards models estimated AD risk by diet tertile, with incremental adjustment (age-only, then "basic" model, then added depression/BMI, then APOE-ε4 and vascular-risk interaction terms).
- 144 incident AD cases; 14 non-Alzheimer dementia cases were analyzed as non-cases (excluded from AD-specific analysis).

## Key findings
- MIND diet, basic-adjusted model, highest vs. lowest tertile: **HR = 0.47 (95% CI 0.29–0.76)**; middle vs. lowest tertile: HR = 0.65 (95% CI 0.44–0.98); p for trend = 0.002.
- Age-adjusted-only model: tertile 2 HR = 0.75 (0.52–1.09); tertile 3 HR = 0.47 (0.30–0.73); p for trend = 0.0006.
- Further adjusted for depression and BMI: tertile 2 HR = 0.77 (0.51–1.17); tertile 3 HR = 0.50 (0.30–0.83); p for trend = 0.006.
- For comparison, same cohort, same basic-adjusted model, highest vs. lowest tertile: DASH HR = 0.61 (0.38–0.97, p for trend = 0.07); Mediterranean HR = 0.46 (0.27–0.79, p for trend = 0.006). The paper's own point is that MIND performed at least as well as, and showed a more robust trend than, the two diets it was built from.
- Test for interaction between MIND tertile and both APOE-ε4 status and prior myocardial infarction: p = 0.06 for both (not significant at conventional thresholds, but noted by the authors as worth watching).
- **Note on abstract vs. table discrepancy:** the published abstract gives a slightly different CI for the MIND tertile-3 hazard ratio (0.26–0.76) than the paper's own Table 3 and results text (0.29–0.76), and a similar small discrepancy appears for the Mediterranean-diet CI (abstract 0.26–0.79 vs. table 0.27–0.79). Minor, but worth citing the table figures, not the abstract, if quoting a specific CI.

## Limitations
- **Observational design: association, not causation.** No randomization — diet is self-selected, so results could reflect reverse causation (e.g., early undiagnosed cognitive impairment changing eating habits) or confounding by unmeasured factors correlated with healthier eating (education, income, overall health behavior).
- Diet measured only once at baseline via self-report food frequency questionnaire — the usual measurement-error problem of nutritional epidemiology.
- Single cohort (MAP), 95%+ white, highly educated by this point in the companion paper's demographics — limited generalizability.
- Relatively small event count (144 AD cases) for a tertile-stratified survival analysis; wide confidence intervals reflect this.
- The authors themselves do not claim causation; this paper's natural next step — a diet-intervention RCT — is exactly what Barnes et al. 2023 later ran (see [[Barnes 2023 — MIND diet RCT, NEJM]]), with a null result for cognitive outcomes. That gap between this paper's hazard ratios and the RCT's null finding is the central tension to carry into the book's text.

## Quotes
> "The MIND diet had the strongest association with Alzheimer's disease risk when compared to the standard Mediterranean and DASH diets... Hazard ratio (HR) for highest vs. lowest tertile was 0.47 (95% CI, 0.29–0.76)." (Table 3 / Results, basic-adjusted model)

> "The authors have no relevant disclosures of potential conflicts of interest." (Disclosure statement)

## Supports claims
<!-- Link claim notes here. -->

## My interpretation
A well-conducted observational study with a real, statistically meaningful association — but it is exactly the kind of finding the field has learned to be cautious about generalizing into "this diet prevents Alzheimer's," because diet in this design is self-selected, not assigned. The honest framing is: strong hypothesis-generating cohort evidence that motivated a proper RCT, and that RCT (Barnes 2023) subsequently found no significant benefit for cognitive decline over three years. Both facts need to sit together in the text — this is a `contested`/tension pairing, not a documented causal claim, even though this paper alone is methodologically solid and clears the verification bar.
