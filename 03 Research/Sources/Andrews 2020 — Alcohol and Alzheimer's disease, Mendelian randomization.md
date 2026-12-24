---
type: source
study_type: mendelian-randomization-study
title: "Association between alcohol consumption and Alzheimer's disease: A Mendelian randomization study"
authors: ["Andrews, Shea J.", "Goate, Alison", "Anstey, Kaarin J."]
year: 2020
journal: "Alzheimer's & Dementia"
doi: "10.1016/j.jalz.2019.09.086"
url: "https://doi.org/10.1016/j.jalz.2019.09.086"
sample_size: 537349
population: "Two-sample Mendelian randomization using European-ancestry GWAS summary statistics: alcohol consumption (537,349 participants, 41 SNPs), alcohol dependence (46,568: 11,569 cases/34,999 controls, 20 SNPs), AUDIT scores (121,604 UK Biobank participants, 11 SNPs), late-onset Alzheimer's disease outcome (54,162: 17,008 cases/37,154 controls), age-at-onset survival outcome (14,406 cases/25,849 controls)."
peer_reviewed: true
funding: "KJA funded by NHMRC Research Fellowship No. 1002560. SJA supported by the ARC Centre of Excellence in Population Ageing Research (ARC grant CE1101029) and the JPB Foundation. AMG supported by the National Institute on Alcohol Abuse and Alcoholism (U10AA08401) and the JPB Foundation."
conflicts: "AMG (Alison Goate) served on the scientific advisory board for Denali Therapeutics from 2015-2018, and reports consulting roles with Biogen, AbbVie, Pfizer, GSK, Eisai, and Illumina."
retraction_checked: true
verified: true
tier: contested
created: 2026-12-23
tags:
  - book/brain-training
---
# Andrews 2020 — Alcohol and Alzheimer's disease, Mendelian randomization

## Citation
Andrews SJ, Goate A, Anstey KJ (2020). Association between alcohol consumption and Alzheimer's disease: A Mendelian randomization study. *Alzheimer's & Dementia*, 16(2), 345-353. https://doi.org/10.1016/j.jalz.2019.09.086

This is the Lancet Commission's cited reference (210), used to argue that any apparent protective effect of light/moderate drinking on Alzheimer's risk is attributable to survivor bias rather than a causal effect.

## Question
Is the observational association between alcohol consumption and lower Alzheimer's disease risk actually causal, or does it reflect confounding/reverse causation/survivor bias? Mendelian randomization uses genetic variants associated with alcohol-related traits as instruments to test for a causal effect, since genotype is fixed at conception and should not be affected by reverse causation.

## Method
Two-sample MR using genetic instruments for three alcohol-related exposures (overall consumption, alcohol dependence, AUDIT problem-drinking score) against two outcomes (late-onset Alzheimer's disease risk; age-at-onset survival, i.e., how early or late AD symptoms appear). Primary analysis used inverse-variance weighted (IVW) estimates; GGT (a liver enzyme biomarker of alcohol intake) was used as a positive control to confirm instrument validity.

## Key findings
- **Alzheimer's disease risk (IVW):** no significant causal association for alcohol consumption (OR 0.96, 95% CI 0.74-1.25, p=0.775), alcohol dependence (OR 0.98, 95% CI 0.93-1.04, p=0.588), or AUDIT score (OR 0.45, 95% CI 0.12-1.75, p=0.25). In other words: no evidence that genetically predicted alcohol consumption causally changes AD risk in either direction.
- **Age-at-onset (earlier vs later symptom onset):** genetically predicted alcohol consumption was associated with significantly *earlier* onset — HR 2.02 (95% CI 1.42-2.87, p=9.4×10⁻⁵). Genetically predicted alcohol dependence was associated with *later* onset — HR 0.93 (95% CI 0.87-0.99, p=0.031) — but this did not survive Bonferroni correction for multiple testing.
- Positive control: alcohol consumption instruments were associated with higher GGT as expected (β 0.1, SE 0.03, p=0.003), supporting instrument validity.
- Authors' own interpretation: the apparent "protective" effect of alcohol dependence on age of onset is "potentially due to survivor bias" — i.e., people most vulnerable to both heavy drinking's harms and to earlier-onset AD may die or drop out of study samples before being captured, artificially making surviving heavy drinkers/dependents look protected.

## Limitations
- Authors' own: cannot verify the exclusion-restriction assumption (that genetic instruments affect AD risk only through alcohol, not some other pathway) — "we cannot be certain the selected SNPs do not violate the exclusion-restriction assumption." Alcohol-dependence instruments used only nominally significant SNPs, risking weaker instruments. Two-sample MR assumes the exposure and outcome GWAS samples are drawn from comparable populations; population stratification cannot be fully ruled out. European-ancestry-only samples limit generalizability. Non-random participation (especially in UK Biobank, which has well-documented "healthy volunteer" selection bias) may itself bias MR estimates. Canalization (compensatory genetic/biological buffering, e.g., ALDH2 upregulation) could attenuate true effects.
- My own: this paper's null result for Alzheimer's risk (as opposed to earlier age of onset) is itself a genuinely mixed finding — it does not show alcohol is harmless, nor does it replicate a "moderate drinking is protective" effect; the clearest causal result is that heavier genetically-predicted consumption predicts *earlier* symptom onset, which cuts against the protective-drinking narrative even though it doesn't show an elevated overall risk of developing AD.

## Quotes
> "MR... finds a causal relationship between alcohol consumption and earlier age of onset of AD, and suggests that any relationship between not drinking and AD is due to survivor bias." (As summarized and cited by the Lancet Commission 2024 report, reference 210; consistent with the paper's own framing of its age-of-onset finding.)

## Supports claims
<!-- leave as placeholder -->

## My interpretation
This is the essential counterweight to Sabia 2018 and Mewton 2023's observational J-shaped-curve findings — not because it proves alcohol is harmful to AD risk per se (its main AD-risk result is null), but because its age-of-onset result and its explicit survivor-bias argument directly challenge the idea that non-drinkers' apparently elevated dementia risk reflects a true protective effect of moderate drinking. The honest framing for the book is: MR here doesn't find alcohol protective, and offers a specific causal mechanism (survivor bias) for why observational studies might wrongly make it look that way — but MR itself has real limitations (unverifiable assumptions, non-random sample selection) that mean it isn't a trump card either.
