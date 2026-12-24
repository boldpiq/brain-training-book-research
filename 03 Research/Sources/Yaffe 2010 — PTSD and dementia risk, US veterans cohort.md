---
type: source
study_type: observational
title: "Posttraumatic Stress Disorder and Risk of Dementia Among US Veterans"
authors: ["Yaffe, Kristine", "Vittinghoff, Eric", "Lindquist, Karla", "Barnes, Deborah", "Covinsky, Kenneth E.", "Neylan, Thomas", "Kluse, Martha", "Marmar, Charles"]
year: 2010
journal: "Archives of General Psychiatry"
doi: "10.1001/archgenpsychiatry.2010.61"
url: "https://pmc.ncbi.nlm.nih.gov/articles/PMC2933793/"
pmid: "20530010"
sample_size: 181093
population: "US veterans aged 55+, dementia-free at baseline, drawn from VA National Patient Care Database medical records, fiscal years 1997-2000 (53,155 with PTSD, 127,938 without); 96.5% male, mean age 68.8"
peer_reviewed: true
funding: "Department of Defense (W81XWH-05-2-0094, PI Yaffe); Dr. Yaffe also partly supported by NIH grant AG031155 and an anonymous foundation. Paper states: \"Representatives of the Department of Defense approved the study design and Human Subjects Review.\""
conflicts: "Yaffe: consultant to Novartis (unrelated to this study). Vittinghoff: grant support from Zelos Therapeutics, Tethys Biosciences, NPS Pharmaceuticals. Marmar: consulting for Sanofi Aventis and Actelion. Neylan: consulting for Actelion/Takeda, lecture fees from Chatham Institute and Pri-Med Institute. Lindquist, Kluse, Barnes, Covinsky: none disclosed."
retraction_checked: true
verified: true
tier: documented
created: 2026-12-23
tags:
  - book/brain-training
---
# Yaffe 2010 — PTSD and dementia risk, US veterans cohort

> [!info] Provenance
> Verified 2026-12-23 directly against full open-access text (PMC2933793), not an abstract or secondary summary. This is the large VA retrospective cohort study that established PTSD as an independent later-life dementia risk factor in a US population, and the study the 2020 Günak meta-analysis ([[Günak 2020 — PTSD as a risk factor for dementia, meta-analysis]]) pools as its single largest contributing study. Checked for retraction via Crossref (no `update-to` field) — not retracted.

## Citation
Yaffe K, Vittinghoff E, Lindquist K, Barnes D, Covinsky KE, Neylan T, Kluse M, Marmar C (2010). Posttraumatic Stress Disorder and Risk of Dementia Among US Veterans. *Archives of General Psychiatry*, 67(6), 608-613. https://doi.org/10.1001/archgenpsychiatry.2010.61

## Question
Among older US veterans without baseline dementia, does a PTSD diagnosis predict incident dementia over long-term follow-up, independent of demographic factors and other medical/neuropsychiatric comorbidities?

## Method
Retrospective cohort, 181,093 veterans aged 55+ without dementia at baseline (fiscal years 1997-2000), followed October 2000-December 2007 (median follow-up 7.2 years) via VA National Patient Care Database records. PTSD (53,155 veterans, 29.4%) and dementia diagnoses were identified by ICD-9-CM codes from ≥2 clinical visits. The PTSD group was younger on average but carried far more baseline comorbidity, notably major depression (38.0% of the PTSD group vs. 3.3% of the non-PTSD group) — a large imbalance that makes the adjustment strategy below central to interpreting the result.

## Key findings
- 31,107 veterans (17.2%) developed incident dementia over follow-up.
- 7-year cumulative dementia incidence: **10.6% (PTSD) vs. 6.6% (no PTSD)**, P<.001.
- Cox proportional-hazards models (age as time scale), hazard ratio for PTSD vs. no PTSD, progressively adjusted:
  - Unadjusted: HR 2.31 (95% CI 2.24-2.39)
  - + demographics: HR 2.28 (2.21-2.36)
  - + medical comorbidities: HR 2.21 (2.13-2.28)
  - + neuropsychiatric comorbidities (depression, substance abuse, head injury, entered as one combined block): HR 1.84 (1.76-1.91)
  - **Fully adjusted: HR 1.77 (1.70-1.85)**
- A sensitivity analysis excluding veterans with depression, substance abuse, or head injury gave results "almost identical" to the main analysis — the paper's own strongest evidence that the PTSD-dementia association is not simply a proxy for depression.

## Limitations
- Depression, substance abuse, and head injury were entered into the model as a single combined covariate block, not individually — the paper does not report a depression-only-adjusted hazard ratio, so no clean number exists yet isolating depression's specific contribution to the attenuation from 2.21 to 1.84.
- PTSD and dementia diagnoses rely on ICD-9-CM clinician-assigned codes, which the authors themselves call "an insensitive assessment of symptoms compared with structured research diagnostic interviews" and which differ somewhat from DSM criteria; subclinical cases of either condition are not captured.
- Population is 96.5% male and entirely VA-treated, limiting generalizability to women veterans and to non-VA-treated populations. The paper states this limitation itself: "our population included primarily male veterans followed by the VA system, and therefore, we need to determine whether our findings generalize to women... and to those patients not cared for at VA medical centers" (full text, generalizability discussion) — and separately reports it reran the analysis excluding women veterans, with "similar" results, though no separate female-only hazard ratio is given.
- **Trauma type is not assessed or characterized at all** (2026-12-23 addition, re-verified against full text): PTSD is identified purely from ICD-9-CM diagnostic codes, with no exposure/trauma-type data collected on any veteran. Combat is mentioned only as generic background framing ("PTSD is... a common sequela of combat and other trauma exposure"), not as a cohort-level variable; military sexual trauma is never mentioned. This cohort therefore cannot be used to make any claim about combat-specific vs. sexual-trauma-specific dementia risk — it is silent on trauma type entirely, not combat-specific by design.

## Quotes
> "an insensitive assessment of symptoms compared with structured research diagnostic interviews" (Limitations discussion, full text, on PTSD/dementia ascertainment via ICD-9-CM codes)

## Why it matters for the book
This is the founding large-cohort evidence behind the claim that PTSD is an independent dementia risk factor, distinct from depression — it belongs in a new PTSD/trauma section of [[When the Brain Is Already Struggling — MCI, Depression and Trauma]], alongside [[Günak 2020 — PTSD as a risk factor for dementia, meta-analysis]], explicitly separated from that chapter's existing depression material. The sensitivity analysis excluding depression/substance abuse/head injury is the single best piece of evidence this study offers for genuine independence from depression, but it stops short of a clean depression-isolated hazard ratio — a real evidence gap worth naming in the text per the project's Honesty Commitment 5.

## Supports claims
<!-- Link claim notes here. -->

## My interpretation
<!-- Your view, separate from the findings. -->
