---
type: project
status: active
priority: high
created: 2026-12-20
due: 2027-01-08
working_title: TBD
pen_name: TBD
tags:
  - book/brain-training
---
# Book 2 — Brain Training

> Working title. Rename this note when the title is settled; links update automatically.

## Goal
Finished manuscript by **Friday 8 January 2027**, the end of the first week of January.

![[Book 2.base#Deadline]]

## Plan (suggested; adjust freely)

| Dates | Phase | Done when |
|---|---|---|
| 20–23 Dec | Research intake | Every source has a note in `03 Research/Sources`; key claims listed |
| 24–27 Dec | Outline | A note for every chapter, each with a one-paragraph purpose |
| 28 Dec – 4 Jan | Draft | Every chapter drafted |
| 5–6 Jan | Evidence check | "Claims needing work" and "Sources to check" are both empty |
| 7–8 Jan | Final edit | Full read-through; references formatted |

## Research
- **Start here:** [[Brain training — state of the evidence]] (synthesis; compiled 2026-12-20, last updated 2026-12-23)
- **112 sources now in `03 Research/Sources`** (up from 29), after three research passes:
  - **First pass (2026-12-22):** post-2020 working-memory bias meta-analysis (Rodas 2024), an ADHD/children cognitive-training meta-analysis (Westwood 2023), a direct critique of the video-games evidence (Hilgard 2019), and verified conflict-of-interest text for Edwards 2017 and the Coe 2026 critique (Science Media Centre).
  - **Second pass (2026-12-22):** scope confirmed as "improving the mind" broadly, not just commercial brain-training games (see Open decisions below). 11 parallel research agents covered MCI/dementia-specific cognitive training, global multidomain prevention trials (MAPT, PreDIVA, POINTER, J-MINT), named commercial products (Lumosity in-house, Nintendo Brain Age, Peak), non-Western RCTs (China, Korea, Japan), WHO guidelines + UFOV training, aerobic exercise, meditation/mindfulness, sleep, mnemonic techniques (method of loci/memory athletes), bilingualism, and nootropics/supplements.
  - **Third pass (2026-12-23):** extended into neuroscience and psychiatry dimensions, per the brief to go "as deep as possible across different dimensions — neuroscience, psychiatry, brain exercises etc." 8 parallel research agents covered cognitive reserve theory, the adult hippocampal-neurogenesis controversy, novel skill acquisition and neuroplasticity, cognitive remediation in schizophrenia, music training, chess/strategy games (children and older adults), depression/anxiety and cognitive function, and social isolation/dementia risk. **All 8 have now reported and been written up as source notes** (43 new notes).
- **Known gaps/caveats surfaced across all passes** (see the evidence brief for detail): China-based MCI meta-analysis (Wei 2024) has implausibly large effect sizes, likely domestic publication bias. US POINTER (Baker 2025) was co-designed by its own funder (Alzheimer's Association). PreDIVA has no cognitive-training arm at all. **New in the third pass:** a direct parallel to the brain-training-industry conflict-of-interest pattern was found in an entirely different field — Til Wykes (schizophrenia cognitive remediation, creator of CIRCuiTS), Cambridge Cognition's CANTAB ties in depression research, and Chess in Schools & Communities staff co-authoring chess-transfer reviews. Several sources across all passes have confirmed citations but only paraphrased, not verbatim, abstracts — flagged in each note.
- Still open: Coe 2026's own COI statement, the Cognitive Training Data 2014 letter's authorship (Wayback Machine attempt failed), the WHO 2026 guideline's direct primary-source confirmation, and Draganski 2004 (weakest-verified source in the whole bibliography — no retrievable abstract, confirmed paywalled by two independent agent passes).

## Chapters
![[Book 2.base#Chapters]]

## Claims needing work
![[Book 2.base#Claims needing work]]

## Sources to check
![[Book 2.base#Sources to check]]

---

## Evidence standard

**Tiers** (the same system as the first book):
- `documented`: settled by peer-reviewed research, a systematic review or meta-analysis, or an official record.
- `synthesis`: a conclusion assembled from documented parts. Argued, not asserted.
- `contested`: researchers disagree. Name the disagreement and cite both sides.

**Study types:** `meta-analysis` · `systematic-review` · `rct` · `experimental` · `observational` · `case-study` · `narrative-review` · `preprint` · `report` · `book` · `article`

**Source rules**
1. Cite the original paper, never a news report about it.
2. Check every source against the original before publication (`verified: true`).
3. Check every key source for retraction (Retraction Watch, via Crossref) (`retraction_checked: true`).
4. Label preprints and non-peer-reviewed work as such in the text.
5. Record who funded the study. Brain-training companies funding their own studies is a known issue.
6. Quote briefly, with page numbers. Redraw figures from the data, or use CC BY figures with attribution. Third-party figures can't be relicensed under the book's own licence.
7. Health claims stay within the evidence: say *"in this trial"* and *"for this population"*.

**Background:** in 2016 the US FTC fined Lumos Labs (Lumosity) $2 million for brain-training claims the science didn't support. That is exactly the line this book has to stay on the right side of.

## How to work
- **New research arrives:** drop it in `03 Research/Inbox`.
- **Process a source:** create a note in `03 Research/Sources` and insert the template *Book — Source* (Command palette → "Templates: Insert template").
- **New claim:** create a note in `Claims/` from *Book — Claim*, then link its sources.
- **New chapter:** create a note in `Chapters/` from *Book — Chapter*, and set `number` and `target_words`.

## Open decisions
- [x] **Book angle (2026-12-22):** confirmed — the book covers improving the mind broadly ("with more techniques"), not just commercial brain-training games. Scope now includes: aerobic exercise, meditation/mindfulness, sleep, mnemonic techniques, bilingualism, and nootropics/supplements, alongside computerised cognitive training.
- [ ] Working title — should probably now reflect the broader scope, not just "brain training"
- [ ] Pen name: the same as the first book, or a new one?
- [ ] Licence and publication route
- [ ] Target length (total words) — broader scope likely means a longer book or a tighter per-technique treatment; worth deciding once all research lands
