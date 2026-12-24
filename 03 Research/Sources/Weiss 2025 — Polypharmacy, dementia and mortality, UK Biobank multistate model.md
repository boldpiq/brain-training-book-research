---
type: source
study_type: observational
title: "Polypharmacy and its association with dementia, Parkinson's disease, and mortality risk in UK adults: a multistate modeling approach"
authors: ["Weiss, Jordan", "Beydoun, May A.", "Georgescu, Michael F.", "Maldonado, Ana I.", "Beydoun, Hind A.", "Noren Hooten, Nicole", "Tsai, Jason", "Song, Minkyo", "Nieva, Alexander", "Evans, Michele K.", "Zonderman, Alan B."]
year: 2025
journal: "GeroScience"
doi: "10.1007/s11357-025-01586-w"
url: "https://doi.org/10.1007/s11357-025-01586-w"
sample_size: "361,970 (UK Biobank participants free of dementia and Parkinson's disease at baseline; 967 with prior PD/dementia excluded)"
population: "UK adults aged 50+, baseline assessment 2006–2010, followed up to October 31, 2021 (up to 15 years)"
peer_reviewed: true
funding: "Open access funding provided by the National Institutes of Health. Partially funded by the Intramural Research Program of the NIH, specifically through the National Institute on Aging, under NIH Project AG000513 (as stated by authors)."
conflicts: "Authors declared no competing interests (as stated in the paper)."
retraction_checked: true
verified: true
tier: synthesis
created: 2026-12-23
tags:
  - book/brain-training
---
# Weiss 2025 — Polypharmacy, dementia and mortality, UK Biobank multistate model

## Citation
Weiss, J., Beydoun, M. A., Georgescu, M. F., Maldonado, A. I., Beydoun, H. A., Noren Hooten, N., Tsai, J., Song, M., Nieva, A., Evans, M. K., & Zonderman, A. B. (2025). Polypharmacy and its association with dementia, Parkinson's disease, and mortality risk in UK adults: a multistate modeling approach. *GeroScience*, 47(3), 4349–4367. https://doi.org/10.1007/s11357-025-01586-w

## Question
Does polypharmacy predict transitions from a healthy state to dementia, Parkinson's disease, and death in a large general-population cohort of older UK adults, and does this association survive adjustment for comorbidity burden, self-rated health, and cardiovascular health?

## Method
Multistate (four-state: healthy, dementia, Parkinson's disease, death) survival modelling using UK Biobank data on 361,970 participants aged 50+, followed for up to 15 years (baseline 2006–2010 to October 2021). Polypharmacy was defined two ways: (1) primary exposure as 0–1 vs. 2+ medications (UKB field 137), and (2) a secondary, stricter cutoff of 0–4 vs. 5+ medications, citing prior systematic-review consensus that 5+ is the most common polypharmacy threshold. Both standard Cox models and fully adjusted Weibull/Royston-Parmar multistate models were fit. Fully adjusted models included a comorbidity index derived from self-reported cancer and non-cancer chronic conditions (UKB fields 134/135), self-rated health, and the Life's Essential 8 cardiovascular health score.

## Key findings
- **Healthy → dementia**, Cox model, 2+ vs 0–1 medications: HR 1.15 (95% CI 1.08–1.22), p<0.001. By sex: men HR 1.18 (1.08–1.29); women HR 1.11 (1.01–1.22).
- **Healthy → dementia**, fully adjusted multistate model (Weibull), 2+ vs 0–1: HR 1.15 (1.07–1.23), p<0.001; Royston-Parmar specification: HR 1.15 (1.08–1.23), p<0.001.
- **Healthy → dementia**, stricter cutoff, 5+ vs 0–4 medications (Weibull, fully adjusted): HR 1.33 (1.25–1.42), p<0.001 — a larger effect size at the higher polypharmacy threshold.
- **Parkinson's → dementia**: no significant association at either cutoff (2+: HR 1.03, 0.78–1.37, p=0.82; 5+: HR 0.94, 0.71–1.23, p=0.64).
- **Dementia → death**: not significant at the 2+ cutoff (HR 1.09, 0.98–1.20, p=0.11) but significant at the 5+ cutoff (HR 1.14, 1.04–1.26, p=0.006).
- Authors report that including the comorbidity index, self-rated health, and cardiovascular health score in the fully adjusted models accounted for a substantial share of the attenuation seen in the healthy→dementia and healthy→death associations relative to minimally adjusted models — i.e., multimorbidity-type adjustment reduced but did not eliminate the polypharmacy–dementia association.
- No continuous dose-response curve across number of medications was reported; only the two threshold comparisons (2+ vs 0-1, and 5+ vs 0-4) were modelled.

## Limitations
As stated by authors:
- UK Biobank participants are healthier, more affluent, and less ethnically diverse than the general UK population ("healthy volunteer" selection bias), limiting generalisability.
- Measurement error in both exposure (medication count) and outcome ascertainment, particularly from self-reported data, may introduce bias.
- Purely observational design — cannot establish causation.
- Multistate survival models rely on structural assumptions (including the Markov assumption) that may not fully reflect real disease-transition processes.

Additional limitations noted by this reviewer:
- Medication count (UKB field 137) is based on self-report at baseline and does not distinguish drug class, dose, duration, or appropriateness of prescribing — so this is a measure of raw pill-count polypharmacy, not of inappropriate prescribing specifically.
- The comorbidity index used is built from self-reported condition checklists rather than a validated instrument like the Charlson Comorbidity Index, which may under- or over-capture true chronic disease burden compared to claims-based studies such as Park et al. (2017).
- Note found during verification: the paper's own abstract contains an apparent typographical error in the healthy→death hazard ratio confidence interval (printed as "1.11; 95% CI 1.08–1.09," which is mathematically inconsistent since the point estimate falls outside the stated interval); Table 3 in the body gives 1.08–1.14 instead. This note uses the Table 3 figures where discrepancies exist. This typo does not affect the dementia-specific figures reported above, which were consistent between abstract and tables.

## Quotes
> "2+ medications" and "5+ medications" used as the two polypharmacy thresholds, the latter cited as "the most common cutoff" in prior systematic reviews (Methods)

> Healthy→dementia HR 1.15 (95% CI 1.07–1.23), p<0.001, fully adjusted Weibull multistate model, 2+ vs 0–1 medications (Results/Table 2)

> Healthy→dementia HR 1.33 (95% CI 1.25–1.42), p<0.001, fully adjusted Weibull model, 5+ vs 0–4 medications (Results/Table 3)

## Supports claims
<!-- No existing claim note in the vault specifically addresses polypharmacy as of this research pass; link here once a "Polypharmacy and cognitive decline" claim note is created. -->

## My interpretation
This large, population-based, prospective cohort (as opposed to Park et al. 2017's case-control design) independently corroborates a modest but statistically robust dose-dependent association between polypharmacy and incident dementia: effect size roughly doubles in magnitude going from the looser (2+) to the stricter (5+) medication threshold (HR 1.15 → 1.33), which is the kind of dose-response pattern that argues against the association being pure noise. That the association survives adjustment for a comorbidity index, self-rated health, and a cardiovascular health score — while being substantially attenuated by that adjustment — fits the same picture as the Korean study: multimorbidity explains a meaningful share of the raw association but not all of it. Both papers together still leave the polypharmacy-specific literature at synthesis tier rather than documented tier, because neither can fully rule out that residual, imperfectly-measured multimorbidity, or reverse causation (sicker/more cognitively affected people accumulating more prescriptions in the run-up to diagnosis), accounts for the remaining association. The null Parkinson's→dementia finding is a useful negative control in this dataset, showing the method doesn't mechanically produce significant results for every transition.
