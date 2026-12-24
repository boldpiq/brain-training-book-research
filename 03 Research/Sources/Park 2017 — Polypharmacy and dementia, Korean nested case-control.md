---
type: source
study_type: observational
title: "The Association between Polypharmacy and Dementia: A Nested Case-Control Study Based on a 12-Year Longitudinal Cohort Database in South Korea"
authors: ["Park, Hae-Young", "Park, Ji-Won", "Song, Hong Ji", "Sohn, Hyun Soon", "Kwon, Jin-Won"]
year: 2017
journal: "PLOS ONE"
doi: "10.1371/journal.pone.0169463"
url: "https://doi.org/10.1371/journal.pone.0169463"
sample_size: "5,562 dementia cases and 5,562 matched controls, nested within a cohort of 1,025,340 (NHIS-NSC database); 39,013 community-dwelling outpatients aged 65+ were the eligible base population"
population: "Community-dwelling outpatients aged 65 and older, South Korea, National Health Insurance Service National Sample Cohort, 2002–2013"
peer_reviewed: true
funding: "National Research Foundation of Korea grant (no. 2015R1C1A2A01052768); funders had no role in study design, data collection/analysis, decision to publish, or manuscript preparation (as stated by authors)."
conflicts: "Authors declared no competing interests (as stated in the paper)."
retraction_checked: true
verified: true
tier: synthesis
created: 2026-12-23
tags:
  - book/brain-training
---
# Park 2017 — Polypharmacy and dementia, Korean nested case-control

## Citation
Park, H.-Y., Park, J.-W., Song, H. J., Sohn, H. S., & Kwon, J.-W. (2017). The Association between Polypharmacy and Dementia: A Nested Case-Control Study Based on a 12-Year Longitudinal Cohort Database in South Korea. *PLOS ONE*, 12(1), e0169463. https://doi.org/10.1371/journal.pone.0169463

## Question
Is polypharmacy (use of multiple concurrent prescription drugs) in older outpatients associated with later dementia diagnosis, and does this association hold after adjusting for comorbidity burden and potentially inappropriate medication (PIM) use?

## Method
Nested case-control design within the South Korean National Health Insurance Service National Sample Cohort (NHIS-NSC), 2002–2013 (n=1,025,340 total cohort). From 39,013 eligible community-dwelling outpatients aged 65+, 5,562 incident dementia cases were identified and matched 1:1 with controls on age, sex, and index year. Exposure was average daily number of prescribed drugs over a 2-year look-back period (combination drugs for hypertension/diabetes counted by active ingredient), categorised as <1, 1–<5, 5–<10, and ≥10 drugs/day. Comorbidity burden was measured with the Charlson Comorbidity Index (CCI). Multiple logistic regression modelled dementia odds by polypharmacy category, with and without interaction terms for comorbidity status and specific PIM classes (anticholinergics, benzodiazepines, H2-receptor antagonists).

## Key findings
- Crude (unadjusted) odds ratios for dementia, relative to <1 drug/day: 1–<5 drugs OR 1.72 (95% CI 1.56–1.88); 5–<10 drugs OR 2.64 (2.32–3.05); ≥10 drugs OR 3.35 (2.38–4.71).
- After multivariable adjustment (comorbidity, demographics): 1–<5 drugs OR 1.39 (1.25–1.53); 5–<10 drugs OR 1.92 (1.67–2.21); ≥10 drugs OR 2.23 (1.57–3.18).
- Clear dose-response: odds of dementia rose monotonically with number of concurrent drugs, both before and after adjustment.
- Dementia cases had substantially higher comorbidity burden than controls (mean CCI 3.65 vs 1.51).
- Adjustment for comorbidity attenuated the polypharmacy–dementia association markedly (e.g., ≥10 drugs OR fell from 3.35 unadjusted to 2.23 adjusted) but did not eliminate it — an independent association with polypharmacy remained even accounting for comorbidity burden as measured by CCI.
- Interaction terms: comorbidity status interacted significantly with polypharmacy (p<0.001); anticholinergic use and H2-receptor-antagonist use also interacted significantly with polypharmacy (p<0.0001), and anticholinergic use itself carried an adjusted OR of 1.29 (1.18–1.42) for dementia independent of overall polypharmacy count.
- Paper does not report explicit p-values for the primary polypharmacy odds ratios themselves (only for interaction terms).

## Limitations
As stated by authors:
- Findings may not generalise beyond the Korean population and health system studied.
- Limited clinical/laboratory data available (e.g., no BMI).
- Drug exposure is prescription-claims-based only — no over-the-counter or complementary medicine data, and no dosage/strength information, only drug counts.
- No access to underlying medical records, so some ICD-10-coded dementia diagnoses could be misclassified.
- Limited ability to analyse by dementia subtype.
- Results are sensitive to the statistical approach taken (authors note this explicitly).
- Causal direction cannot be established from this design — authors state the causal relationship "remains unclear and needs further study."

Additional limitation noted by this reviewer:
- Case-control design using a 2-year look-back window for drug exposure cannot rule out reverse causation: prodromal dementia symptoms (confusion, falls, behavioural symptoms) can themselves prompt new prescriptions in the 1–2 years before diagnosis, inflating the apparent polypharmacy–dementia association independent of any causal mechanism. The CCI adjustment addresses chronic disease burden but not this specific form of reverse causation.
- The Charlson Comorbidity Index, while a standard tool, does not capture the full burden of multimorbidity (e.g., it omits many common non-fatal chronic conditions), so residual confounding by multimorbidity beyond what CCI captures remains possible even in the adjusted estimates.

## Quotes
> "an average use of ≥5 prescription drugs daily" (definition of polypharmacy used throughout, Methods)

> Adjusted OR 2.23 (95% CI 1.57–3.18) for ≥10 drugs/day vs. <1 drug/day (Table 3/4, multivariable model)

> Mean Charlson Comorbidity Index 3.65 in cases vs. 1.51 in controls (Results)

## Supports claims
<!-- No existing claim note in the vault specifically addresses polypharmacy as of this research pass; link here once a "Polypharmacy and cognitive decline" claim note is created. -->

## My interpretation
This is the strongest single cohort-style estimate currently verified in the vault for polypharmacy and dementia risk specifically (as distinct from any single drug class). The dose-response gradient across drug-count categories, in both crude and adjusted models, is the most persuasive feature — a true confound (e.g., multimorbidity alone) would be expected to produce a weaker, flatter, or less consistent gradient once CCI is in the model, not a monotonic one that merely shrinks. That said, the roughly 30-40% reduction in effect size after adjusting for comorbidity shows multimorbidity is doing real confounding work here, and the significant interaction with anticholinergic/PIM use suggests at least part of what looks like a "polypharmacy effect" is actually concentrated in specific higher-risk drug classes within the polypharmacy count, not an undifferentiated "more pills" effect. I'd classify this as synthesis-tier: a real, non-trivial, dose-dependent association survives adjustment, but the literature (this paper included) cannot yet cleanly separate "polypharmacy as independent risk factor" from "polypharmacy as a marker of both multimorbidity and specific high-risk prescribing" from "reverse causation via prodromal prescribing."
