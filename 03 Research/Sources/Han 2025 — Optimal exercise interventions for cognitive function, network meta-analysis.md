---
type: source
study_type: network meta-analysis
title: "Optimal exercise interventions for enhancing cognitive function in older adults: a network meta-analysis"
authors: ["Han Han", "Jinhao Zhang", "Fan Zhang", "Fanghui Li", "Zhijian Wu"]
year: 2025
journal: Frontiers in Aging Neuroscience
doi: 10.3389/fnagi.2025.1510773
url: https://pmc.ncbi.nlm.nih.gov/articles/PMC12289702/
sample_size: 58 RCTs; participant total internally inconsistent across the paper's own sections (Introduction states 3,943; abstract/results tables imply 4,349)
population: Older adults, intended inclusion criterion 55+ per Methods though the search strategy targeted 60+ per the authors' own stated inconsistency
peer_reviewed: true
funding: National Social Science Foundation of China (No. 23CTY018); Jiangsu Province Social Science Fund Project 2021 (No. 21TYD005)
conflicts: Authors declare no commercial or financial conflicts of interest
retraction_checked: true
verified: true
tier: contested
created: 2026-12-24
tags:
  - book/brain-training
---
# Optimal Exercise Interventions for Enhancing Cognitive Function in Older Adults: A Network Meta-Analysis

## Citation
Han H, Zhang J, Zhang F, Li F, Wu Z. Optimal exercise interventions for enhancing cognitive function in older adults: a network meta-analysis. *Front Aging Neurosci*. 2025;17:1510773. doi:10.3389/fnagi.2025.1510773.

**Access note:** full text was read up to approximately 100,000 of the article's ~152,600 characters (main Results tables and Discussion were covered; the final section, likely containing the full reference list and some supplementary detail, was not read). Marked `verified: true` because the content needed to extract and assess the paper's own findings and limitations was obtained directly from the primary text, not a secondary summary — but this partial-read caveat is disclosed per this project's standard.

## Question
Across resistance training, aerobic exercise, and mind-body exercise (e.g., Tai Chi/yoga-type practices), which modality produces the largest improvement in global cognition, executive-function subdomains (inhibitory control, task switching, working memory), and memory in older adults — ranked via network meta-analysis across a pooled set of RCTs with varied comparators?

## Method
Network meta-analysis of 58 RCTs. Comparator conditions across included trials were mixed: 22 trials used no-exercise or waitlist controls, 13 used health education, 10 used stretching or balance training, and the remainder involved minimal activity — i.e., a mix of passive and active comparators pooled together in the same network, a comparator-confound the paper itself does not explicitly flag or stratify by. Outcomes assessed: global cognition, executive-function subdomains (inhibitory control, task switching, working memory), and memory. Risk of bias assessed via the Cochrane tool.

## Key findings
*Global cognition (SMD, 95% CI, SUCRA — surface under cumulative ranking curve, higher = better rank):*
- Resistance training: 0.55 (0.21 to 0.89), p=0.002, SUCRA 83.3
- Aerobic exercise: 0.49 (0.23 to 0.75), p<0.001, SUCRA 68.5
- Mind-body exercise: 0.62 (0.38 to 0.86), p<0.001, SUCRA 48.4

*Inhibitory control (executive subdomain):*
- Resistance training: −0.32 (−0.65 to −0.01), p=0.04, SUCRA 82.1
- Aerobic exercise: −0.28 (−0.49 to −0.07), p=0.008, SUCRA 35.1
- Mind-body exercise: −0.45 (−0.72 to −0.18), p<0.001, SUCRA 40.7

*Task switching (executive subdomain):* mind-body SUCRA-ranked highest (−0.58, 95% CI −0.89 to −0.27, p<0.001); resistance training −0.21 (−0.45 to 0.03), p=0.08, not statistically significant; aerobic −0.18 (−0.47 to 0.11), p=0.23, not significant.

*Working memory (executive subdomain):* aerobic 0.58 (0.12 to 1.04), p=0.01; mind-body 2.45 (1.48 to 3.42), p<0.001 — this mind-body estimate is implausibly large relative to every other effect size in the paper and should be treated with suspicion rather than cited; no resistance-training estimate was reported for this outcome.

*Memory:* mind-body 0.58 (0.34 to 0.82), p<0.001; aerobic 0.42 (0.23 to 0.61), p<0.001; resistance training 0.35 (0.12 to 0.58), p=0.003 — all three significant, with resistance training ranked lowest of the three point estimates (though still significant and non-trivial).

## Limitations
- **Multiple internal inconsistencies found directly in the paper, disclosed here rather than smoothed over:** (1) total participant count differs between sections (3,943 vs. 4,349); (2) the abstract/conclusion state aerobic exercise is most effective for memory, but the paper's own Table 10 gives mind-body exercise the larger memory SMD (0.58 vs. 0.42); (3) the Discussion calls mind-body exercise most effective for global cognition, but the paper's own Table 3 gives resistance training the highest SUCRA rank (83.3 vs. 48.4) for that same outcome; (4) inhibitory-control effects are reported as negative values in the results table but as a positive 0.31 in the Discussion text; (5) the working-memory SMD of 2.45 for mind-body exercise is far outside the range of every other reported effect size in the paper; (6) eligibility criteria state 55+ in Methods but the literature search targeted 60+; (7) the Methods describe a seven-domain risk-of-bias assessment but the Results report only five domains; (8) some citations for statistical methods (risk-of-bias tool, Egger's test) appear misattributed to unrelated papers.
- **Comparator types are pooled without explicit active-vs-passive stratification** — 22 of 58 trials used no-exercise/waitlist (passive) controls while the remainder used health education, stretching, or balance training (active) comparators, all entered into the same network without a sensitivity analysis separating them. This is exactly the comparator-confound issue this book's Movement chapter already names for dance and Tai Chi, and it applies to all three modalities ranked here, including resistance training.
- Risk-of-bias assessment found allocation concealment was low risk in only 62.1% of included studies and blinding of outcome assessors in only 51.7% — meaning roughly half the underlying evidence base carries meaningful risk of detection or selection bias.
- Given the number and nature of the inconsistencies above, this paper's specific numeric rankings (e.g., "resistance training is best for global cognition") should be treated as indicative at most, not as a settled finding to repeat verbatim in the book.

## Quotes
(No quotes given — the abstract/discussion text itself contains the self-contradictions noted above, so paraphrase with the above caveats rather than quoting a specific ranking claim as if settled.)

## Supports claims
(To be linked during integration — primarily useful as a worked example of the "look closely at a splashy meta-analytic ranking and it doesn't hold together" pattern, alongside Rodriguez-Rodríguez 2024's small, more consistent null-for-resistance-training result in healthy adults.)

## My interpretation
This network meta-analysis initially looks like the single most comprehensive, decisive comparison available — 58 RCTs ranking three exercise modalities head-to-head — but close reading turns up enough internal contradictions (mismatched totals, a table that contradicts its own abstract on two separate headline claims, an implausible outlier effect size, inconsistent risk-of-bias domain counts) that it cannot be treated as a reliable ranking. It is being kept in this bibliography specifically as an honest example of exactly the pattern this book already documents elsewhere: a meta-analysis's abstract/discussion framing outrunning what its own results tables show. The individual effect-size point estimates (e.g., resistance training's global-cognition SMD of 0.55) are consistent in rough magnitude with the directly-read RCTs (Liu-Ambrose 2010, Nagamatsu 2012) and with Li 2022's MCI-specific meta-analysis, so the general direction — resistance training produces a modest, real cognitive benefit, concentrated more in some subdomains than others — is corroborated elsewhere. The specific numeric superiority claims from this paper alone should not be.
