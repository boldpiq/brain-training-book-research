---
type: source
study_type: retrospective cohort (administrative claims)
title: Obstructive Sleep Apnea Treatment and Dementia Risk in Older Adults
authors: ["Dunietz GL", "Chervin RD", "Burke JF", "Conceicao AS", "Braley TJ"]
year: 2021
journal: Sleep
doi: 10.1093/sleep/zsab076
url: https://pmc.ncbi.nlm.nih.gov/articles/8436135
sample_size: 53321
population: Medicare 5% fee-for-service beneficiaries aged 65+ with a pre-existing OSA diagnosis (59% men, 41% women; 90% non-Hispanic white, 6% non-Hispanic Black, 4% Hispanic/Asian/other); 62% younger than 75
peer_reviewed: true
funding: American Sleep Medicine Foundation Strategic Research Award 115-SR-15 (PI Braley)
conflicts: Braley — University of Michigan patent on a sleep apnea treatment, non-financial support from Biogen-Idec, industry-funded MS studies (Genzyme-Sanofi, Genentech-Roche), past consulting for Jazz Pharmaceuticals and CVS Caremark; Chervin — NIH funding, patented assessment materials, AASM/AASM Foundation board roles (AASM Foundation funded this study), UpToDate author, consulting for Zansors; Burke — NIH R01 funding
retraction_checked: true
verified: true
tier: contested
created: 2026-12-24
tags:
  - book/brain-training
---
# Dunietz 2021 — Obstructive Sleep Apnea Treatment and Dementia Risk in Older Adults

## Citation
Dunietz GL, Chervin RD, Burke JF, Conceicao AS, Braley TJ. "Obstructive Sleep Apnea Treatment and Dementia Risk in Older Adults." *Sleep*. 2021;44(9):zsab076. doi:10.1093/sleep/zsab076. PMID: 33769542. PMCID: PMC8436135.

## Question
Among older adults already diagnosed with OSA, is receiving positive airway pressure (PAP) treatment — and being adherent to it — associated with lower subsequent odds of incident Alzheimer's disease (AD), dementia not otherwise specified (DNOS), or mild cognitive impairment (MCI)?

## Method
Retrospective cohort built from a 5% random sample of Medicare fee-for-service claims (outpatient, durable medical equipment, and carrier files), 2011–2013. 53,321 beneficiaries aged 65+ with an OSA diagnosis before 2011. "Treated" = at least one PAP equipment claim in 2011–2013 (78% of cohort met this). "Adherent" = at least two PAP supply claims ≥1 month apart (74% of treated patients). Outcomes were incident ICD-9-coded diagnoses of AD (n=1,057), DNOS (n=378), and MCI (n=443) during the same ~3-year window. Logistic regression adjusted for sex, age, race/ethnicity, stroke, hypertension, cardiovascular disease, and depression.

## Key findings
- PAP treatment vs. no treatment — adjusted odds ratios: AD 0.78 (95% CI 0.69–0.89); DNOS 0.69 (95% CI 0.55–0.85); MCI 0.82 (95% CI 0.66–1.02, described by authors as "approaching statistical significance").
- PAP adherence vs. non-adherence — adjusted odds ratios: AD 0.65 (95% CI 0.56–0.76); DNOS 0.92 (95% CI 0.70–1.21, not significant); MCI 1.13 (95% CI 0.87–1.45, not significant).
- No p-values are reported in the paper; only odds ratios and 95% CIs.
- Dose-response relationship (e.g., by number of PAP refills) could not be assessed — the claims data did not capture refill counts.

## Limitations
- This is an association in administrative claims, not a trial — the authors state outright: "causality and its direction cannot be established beyond doubt" and "reverse causality cannot be fully ruled out" (i.e., early, undiagnosed cognitive decline could itself reduce the odds that a patient starts or sticks with PAP therapy, producing the appearance of a protective effect).
- Classic "healthy-user"/confounding-by-indication risk: the authors explicitly flag that receiving and adhering to PAP "may also reflect motivation and a health-conscious lifestyle" — the kind of patient who tolerates a CPAP mask nightly may differ systematically, in ways claims data cannot capture (education, diet, socioeconomic status, BMI, smoking were all unavailable).
- Short follow-up: only ~3 years, far shorter than the time course of dementia pathology.
- Claims-based diagnosis misclassification: AD diagnostic sensitivity/specificity in claims data were estimated at 85%/77%; MCI classification is described as "less robust," with no amyloid or other biomarker confirmation.
- OSA severity (AHI) is not available in claims data, and Medicare's CPAP coverage rules (requiring AHI ≥15 for most beneficiaries) mean the cohort likely skews toward moderate-to-severe OSA — a population-composition detail, not a basis for severity-specific claims in the book's prose.
- PAP obtained through other payers, or unrefilled equipment, could cause misclassification of some "untreated" patients as actually treated, or vice versa.
- Population is 59% men — recorded here as a sample-composition fact only; it is not a basis for the book to frame this evidence as more applicable to men.

## Quotes
- "Results suggest that treatment of OSA may reduce the risk of subsequent dementia." (Abstract, Conclusions)
- "PAP treatment and adherence are independently associated with lower odds of incident AD diagnoses in older adults." (Abstract, Conclusions)
- "These risk factors may also reflect motivation and a health-conscious lifestyle." (Discussion, Limitations)
- "...causality and its direction cannot be established beyond doubt." (Discussion, final paragraph)

## Supports claims
- [[CPAP treatment and dementia risk, observational evidence]] (to be created if not already present)

## My interpretation
This is the clearest available *observational* evidence that treating OSA tracks with lower dementia-diagnosis odds — but it is claims-based, short-follow-up, and squarely vulnerable to healthy-adherer bias, which the authors themselves name without fully resolving. It should be presented in the book explicitly as correlational, treatment-adherence evidence, clearly distinguished from randomized-trial evidence (which, per the McMillan/PREDICT RCT note in this folder, does not show a cognitive benefit from CPAP in the one adequately sized trial in non-demented older adults). This contrast — positive observational signal, null in the one large RCT — is the most honest story this literature currently supports.
