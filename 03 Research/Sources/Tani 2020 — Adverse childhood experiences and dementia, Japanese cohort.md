---
type: source
study_type: observational
title: "Association Between Adverse Childhood Experiences and Dementia in Older Japanese Adults"
authors: ["Tani, Yukako", "Fujiwara, Takeo", "Kondo, Katsunori"]
year: 2020
journal: "JAMA Network Open"
doi: "10.1001/jamanetworkopen.2019.20740"
url: "https://doi.org/10.1001/jamanetworkopen.2019.20740"
sample_size: 17412
population: "Community-dwelling Japanese adults aged 65+, not receiving long-term-care benefits at baseline (late 2013); 8,131 men, 9,281 women; Japan Gerontological Evaluation Study (JAGES) cohort"
peer_reviewed: true
funding: "JSPS KAKENHI, Japanese Ministry of Health, Labour and Welfare research grants, AMED (Japan Agency for Medical Research and Development), National Center for Geriatrics and Gerontology, Japan Foundation for Aging and Health. Funders had no role in design, analysis, writing, or the decision to submit, per disclosure."
conflicts: "Kondo reports grants/nonfinancial support from NEC and grants from Ryobi Systems Co. and Risol Seimi-no-Mori Corp., outside the submitted work. No other disclosures."
retraction_checked: true
verified: true
tier: documented
created: 2026-12-23
tags:
  - book/brain-training
---
# Tani 2020 — Adverse childhood experiences and dementia, Japanese cohort

> [!info] Provenance
> Verified 2026-12-23 against full text directly on jamanetwork.com, not secondary coverage. This is the largest, strongest single prospective cohort testing adverse childhood experiences (ACEs) against incident dementia specifically, and the largest contributing study to the "childhood trauma" subgroup estimate in [[Severs 2023 — Traumatic life events and dementia risk meta-analysis]]. Checked for retraction via Crossref (empty `relation`, no `update-to`) and web search (no Retraction Watch coverage found) — not retracted. Note: this is an online-only JAMA Network Open article (article ID e1920740, no print pagination) — cite by article ID, not page range.

## Citation
Tani Y, Fujiwara T, Kondo K (2020). Association Between Adverse Childhood Experiences and Dementia in Older Japanese Adults. *JAMA Network Open*, 3(2), e1920740. https://doi.org/10.1001/jamanetworkopen.2019.20740

## Question
Do adverse childhood experiences (parental death, parental divorce, parental mental illness, family violence, physical abuse, psychological neglect, psychological abuse) predict incident dementia in older Japanese adults, in a dose-response pattern, independent of adult-life risk factors including depressive symptoms?

## Method
Prospective cohort (Japan Gerontological Evaluation Study, JAGES), 17,412 community-dwelling adults aged 65+ without long-term-care benefits at baseline (late 2013), followed through 2016 (mean follow-up 3.2 years) for incident dementia via public long-term-care insurance records. Seven ACE types assessed by retrospective self-report. Four progressively adjusted models: Model 1 (age, sex, childhood economic hardship, childhood height as a nutrition proxy, education) → Model 2 (+ hypertension, diabetes, stroke, heart disease) → Model 3 (+ adult income, longest occupation, marital status, social contact/participation, employment, smoking) → Model 4 (+ BMI, depressive symptoms via the 15-item Geriatric Depression Scale, hearing loss).

## Key findings
- 703 dementia cases identified during follow-up (Table 1 reports 704 — a minor, unexplained one-case discrepancy within the paper itself, noted here rather than silently resolved).
- Dose-response hazard ratios vs. 0 ACEs, fully adjusted (Model 4):
  - 1 ACE: HR 1.02 (95% CI 0.87-1.21) — not significant
  - 2 ACEs: HR 1.06 (95% CI 0.78-1.46) — not significant
  - **≥3 ACEs: HR 1.78 (95% CI 1.15-2.75), P=.009 — significant**
- Minimally-adjusted (Model 1) ≥3-ACE HR was higher at 2.18 (95% CI 1.42-3.35) — this is the figure most secondary coverage quotes, but it is **not** the fully-adjusted result. The book should use 1.78 (1.15-2.75) as the defensible number, citing 2.18 only if explicitly labeled "minimally adjusted."
- Sex-stratified, fully adjusted, ≥3 ACEs: men HR 1.81 (95% CI 1.01-3.24); women HR 1.67 (95% CI 0.86-3.23, not significant). Sex × ACE interaction P=.17 (not quite significant).
- The authors estimate roughly 67% of the ACE-dementia association is mediated by "adult domains" collectively (health, socioeconomic, social, and depression factors bundled together in Models 2-4) — but do **not** decompose how much of that mediation is attributable to depression specifically versus the other covariates.

## Limitations
- Dementia ascertainment via long-term-care insurance records (MMSE cutoff ≈16) likely undercounts mild cases.
- Retrospective ACE recall; authors argue bias is "unlikely to be substantial" but do not prove it.
- War experiences not directly measured, despite the cohort being born before 1948.
- 71% response rate; the 2,276 nonresponders to ACE items were older, shorter, lower-SES, and more often unmarried — limits generalizability and may bias the estimate toward null.
- Prevalent dementia excluded at baseline, so early-onset dementia is unstudied.
- Authors state directly: "these findings may not be generalizable to other generations and cultures."
- **Depression not isolated:** depressive symptoms enter only in the most-adjusted model (Model 4), bundled with BMI and hearing loss — this study does not cleanly test "ACEs predict dementia independent of adult depression" as a standalone question.

## Quotes
> "these findings may not be generalizable to other generations and cultures" (Discussion, as reported)

## Why it matters for the book
This is the strongest single primary cohort behind the ACEs-dementia claim, and the correct, more specific substitute for Felitti et al. 1998 (which tests general health outcomes, not dementia). Belongs with [[Abouelmagd 2024 — Adverse childhood experiences and dementia risk meta-analysis]] and [[Severs 2023 — Traumatic life events and dementia risk meta-analysis]] in a new ACEs/childhood-trauma section of [[When the Brain Is Already Struggling — MCI, Depression and Trauma]]. Per Honesty Commitment 5, the book should flag honestly that the dose-response signal only reaches significance at ≥3 ACEs, and that depression's specific mediating contribution is not isolated here either — matching the same gap found in [[Günak 2020 — PTSD as a risk factor for dementia, meta-analysis]] and [[Abouelmagd 2024 — Adverse childhood experiences and dementia risk meta-analysis]].

## Supports claims
<!-- Link claim notes here. -->

## My interpretation
<!-- Your view, separate from the findings. -->
