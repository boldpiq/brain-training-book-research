---
type: source
study_type: observational/cohort
title: "Contribution of smoking towards the association between socioeconomic position and dementia: 32-year follow-up of the Whitehall II prospective cohort study"
authors: ["Raggi, Martina", "Dugravot, Aline", "Valeri, Linda", "Machado-Fragua, Marcos D.", "Dumurgier, Julien", "Kivimaki, Mika", "Sabia, Severine", "Singh-Manoux, Archana"]
year: 2022
journal: "Lancet Regional Health - Europe"
doi: "10.1016/j.lanepe.2022.100516"
url: "https://doi.org/10.1016/j.lanepe.2022.100516"
sample_size: 9951
population: "Whitehall II cohort — UK civil servants recruited 1985–1988, aged 35–55 at baseline (median 44.3), 67% men, followed via NHS national registers (Hospital Episode Statistics, Mental Health Services Data Set, mortality register) to 31 March 2019"
peer_reviewed: true
funding: "NIH (US National Institute on Aging, grants R01AG056477, R01AG062553); UK Medical Research Council (R024227, S011676); Wellcome Trust (221854/Z/20/Z). Funders had no role in study design, data collection, analysis, interpretation, or writing of the report."
conflicts: "We declare no competing interests."
retraction_checked: true
verified: true
tier: documented
created: 2026-12-23
tags:
  - book/brain-training
---
# Raggi 2022 — Smoking cessation and dementia risk, Whitehall II

## Citation
Raggi M, Dugravot A, Valeri L, Machado-Fragua MD, Dumurgier J, Kivimaki M, Sabia S, Singh-Manoux A (2022). Contribution of smoking towards the association between socioeconomic position and dementia: 32-year follow-up of the Whitehall II prospective cohort study. *Lancet Regional Health – Europe*, 23, 100516. https://doi.org/10.1016/j.lanepe.2022.100516

## Question
Does midlife smoking status (current/ex/never) predict incident dementia over long follow-up, does quitting smoking reduce that risk back toward never-smoker levels, and how much of the well-established socioeconomic gradient in dementia risk is mediated by smoking?

## Method
Longitudinal cohort analysis of 9,951 Whitehall II participants (of 10,308 recruited; 96.5%), median follow-up 31.6 years (IQR 31.1–32.6). Smoking measured at baseline (1985–88) by self-report: status (current/ex/never), age at initiation/cessation, cigarettes per day — from which three smoking measures were derived (status, pack-years, and a combined "smoking history score"). Dementia ascertained via linkage to three national registers (HES, Mental Health Services Data Set, mortality register); 628 incident cases, 2,110 deaths. Cox proportional-hazards models adjusted for age, sex, ethnicity, and education. Counterfactual mediation analysis (R package CMAverse) decomposed the socioeconomic position (SEP)–dementia association into direct and indirect (smoking-mediated) effects.

## Key findings
Compared with never-smokers, adjusted for age, sex, ethnicity, education (Table 3):
- **Current smokers:** HR 1.36 (95% CI 1.10–1.68), p=0.005 — unadjusted-for-SEP figure was HR 1.44 (95% CI 1.17–1.77)
- **Ex-smokers:** HR 0.95 (95% CI 0.79–1.14), p=0.57 — not significantly different from never-smokers — unadjusted-for-SEP figure HR 0.96 (95% CI 0.80–1.15)
- Combining ex- and current smokers together vs never-smokers washed out the signal: HR 1.08 (95% CI 0.92–1.27), underscoring that the excess risk is specific to *continuing* smokers, not "ever smoking"
- Pack-years of smoking: HR 1.04 (95% CI 1.01–1.08) per unit increase (adjusted for SEP); smoking history score: HR 1.33 (95% CI 1.10–1.60)

**Socioeconomic mediation:** Low SEP (lowest vs highest of 6 civil-service grades) was associated with much higher odds of being a current smoker (OR 4.60, 95% CI 3.64–5.83). Mediation analysis found part of the SEP–dementia association is explained by smoking:
- Smoking status as mediator: indirect effect HR 1.09 (95% CI 1.03–1.15), **16% of the total SEP–dementia effect mediated**
- Pack-years as mediator: indirect effect HR 1.03 (95% CI 1.01–1.06), **7% mediated**
- Smoking history score as mediator: indirect effect HR 1.06 (95% CI 1.02–1.10), **11% mediated**

Authors' own summary (Interpretation): "Our findings suggest that part of the social inequalities in dementia is mediated by smoking."

## Limitations
- Authors' own stated limitations: smoking was self-reported at a single baseline wave (1985–88) and not updated — later-life changes in smoking were not captured, which the authors say "might bias findings but the direction of the bias is unclear"; potential unmeasured confounding, especially between the mediator (smoking) and outcome (dementia); participants are healthier than the general UK population (a well-known "healthy worker" feature of Whitehall II), which likely understates absolute incidence; dementia ascertainment via linked health records is not a "gold standard" and likely misses milder cases, especially those with impairment outside memory/orientation domains.
- The authors explicitly flag reverse causation and survival bias as known problems in this literature generally (citing other work): studies measuring smoking late in life are more likely to be biased by reverse causation, and selection/survival bias may leave a healthier residual group of long-term smokers in cohorts reaching old age. This study's strength is that smoking was measured in midlife (mean age ~45) with a very long (32-year) follow-up specifically to reduce that bias.
- Despite the word "effect" appearing in the mediation-analysis terminology (natural direct/indirect effects), the authors caution their own causal language: "Despite the term 'causal' being used, it is best to see the analyses reported here as an attempt to decompose the total effect into natural direct and natural indirect effects, fundamental to understanding how socioeconomic factors affect the risk of dementia" — i.e., the mediation framework is a formal statistical decomposition, not proof of a causal mechanism, though it is more robust to nonlinearity/interaction than older difference-of-coefficients mediation methods.
- Funding and COI are clean: funded by NIH/NIA, UK MRC, and Wellcome Trust, with an explicit statement that funders had no role in design/analysis/interpretation/writing; no competing interests declared by any author.

## Quotes
> "Compared to never smokers, smokers (Hazard Ratio, HR 1.44 [95% CI 1.17–1.77]) but not ex-smokers (HR 0.96 [95% CI 0.80–1.15]) had a higher risk of dementia. ... The lack of higher risk in ex-smokers was confirmed by reanalysis of smoking status by combining ex- and current smokers and then never and ex-smokers." [Results]

> "Mediation analysis showed low SEP to be associated with higher risk of dementia (HRs between 1.97 and 2.02, depending on the measure of smoking in the model); estimate for the mediation effect was 16% for smoking status (Indirect Effect HR 1.09 [95% CI 1.03–1.15])." [Findings, abstract]

> "One, smoking in midlife is associated with an increased risk of dementia at older ages, irrespective of the manner in which smoking was measured. Two, the social gradient in dementia was partially mediated by smoking... Three... Our findings show smoking to be a risk factor for dementia." [Discussion/Conclusion]

## Supports claims
<!-- Link claim notes here. -->

## My interpretation
This is a stronger piece of evidence than a typical observational cohort paper on the specific question of cessation, precisely because of its design: smoking was measured once, in midlife (mean age ~45), decades before dementia onset, which is the design feature that best protects against reverse causation (the concern that people who are already in dementia's long preclinical phase change their smoking behavior, confounding "quitting" with "getting sick"). The fact that current smokers show elevated risk (HR 1.36) while ex-smokers measured at that same midlife baseline do not (HR 0.95) is more informative about genuine reversibility than most other citations in this chapter, where smoking status was recorded closer to dementia onset and ex-smoker status is more plausibly contaminated by reverse causation (people quitting *because* of early cognitive or health decline).

That said, this single study cannot fully rule out a different confound: who becomes a long-term quitter by midlife may differ systematically (health consciousness, socioeconomic resources net of the adjustment made here, other lifestyle factors) from who continues smoking — "healthy quitter" selection rather than reverse causation from dementia itself. The honest synthesis for the book: the balance of evidence (this midlife-baseline design plus the broader pattern Zhong 2015 and the Commission summarize, where "ever smoking" models show elevated risk but "former vs never" models consistently do not) favors a real reduction in risk with sustained cessation, but the evidence is still observational, and a cleaner causal test (e.g., using genetic instruments for smoking initiation/cessation, Mendelian randomization) is not part of this citation and should not be overstated as settled in the text.
