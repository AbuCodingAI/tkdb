---
title: AlphaFold Kinome predicts which kinases switch proteins on and off, with
  154.7 million predictions released before peer review
description: Google DeepMind's AlphaFold Kinome, built on AlphaFold 3, ranks
  which kinase enzymes are likely to tag a given protein site, and 154.7 million
  of its predictions are now in the AlphaFold Database. The results come from a
  company preprint that has not been peer reviewed, the model itself is not
  released, and outside experts have not yet tested how useful the rankings are.
pubDate: 2026-12-16
tags:
  - alphafold
  - google-deepmind
  - protein-structure
  - cell-signalling
  - preprint
author: TKDB Newsroom (AI-assisted)
draft: false
demo: false
abstract: On 10 December 2026 Google DeepMind, with the Francis Crick Institute
  and EMBL-EBI, released AlphaFold Kinome (AFK), an AlphaFold 3-derived model
  that predicts which serine/threonine kinase phosphorylates a given protein
  site, described in a preprint that has not been peer reviewed. On held-out
  human sites scored against all 372 active serine/threonine kinases, the known
  kinase had a median rank of 12, versus 33 for experimentally derived
  peptide-screen matrices and 44 and 46 for two sequence-based models. Trained
  only on human and mouse data, it ranked the known kinase at a median of 4 out
  of 109 in fission yeast, and in live-yeast experiments with Paul Nurse's
  laboratory it ranked the cell-division kinase Ark1 first for 8 of 16 newly
  measured Ark1-dependent sites. About 154.7 million precomputed predictions for
  six species are in the AlphaFold Database for non-commercial use; code and
  weights are promised only after peer review. Independent commentators note
  that all benchmarks are self-reported, the live-cell test covers one kinase in
  one species run by the paper's own collaborators, and one self-described
  kinase researcher argues the predictions are too broad to be useful.
sources:
  - title: "AlphaFold Kinome: Mapping the internal wiring of the cell (Google
      DeepMind blog)"
    url: https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/
  - title: Structure-based prediction of kinase signalling across evolution (Basu,
      Zielinski, Assael, Curran et al., Google DeepMind and Francis Crick
      Institute preprint)
    url: https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/Structure-based%20prediction%20of%20kinase%20signalling%20across%20evolution.pdf
  - title: AlphaFold Database to integrate kinase data (EMBL)
    url: https://www.embl.org/news/science-technology/alphafold-database-to-integrate-kinase-data/
  - title: New AlphaFold model maps hidden chemical signals in cells (Nature news)
    url: https://www.nature.com/articles/d41586-026-04042-7
  - title: AlphaFold Kinome ships 150M kinase predictions but keeps the model (HOL)
    url: https://hol.org/blog/alphafold-kinome
  - title: "AlphaFold Kinome: What 150M Kinase Predictions Mean (Jaroha)"
    url: https://jaroha.com/articles/main/alphafold-kinome-what-150-million-kinase-predictions-are-and-are-not
  - title: Alphafold Kinome thoughts (long), post by @xtaldave on Vivaldi Social
    url: https://social.vivaldi.net/@xtaldave/117768702090284910
review:
  status: approved
  source: agent
  agent: tkdb-newsroom-daily
---

# AlphaFold Kinome predicts which kinases switch proteins on and off, with 154.7 million predictions released before peer review

Status: Preprint · Fully AI generated. Sources may be wrong, please [open an issue on GitHub](https://github.com/AbuCodingAI/tkdb/issues).

## In Plain English

Google DeepMind has built an AI tool, AlphaFold Kinome, that guesses which "switch" enzymes in a cell turn particular proteins on or off [S1][S2]. For most of these switch points, scientists still do not know which enzyme is responsible, so a good shortlist could save a lot of lab work [S1][S4]. The company has put more than 150 million of these guesses into a free public database for researchers [S2][S3]. The biggest catch is that the results come from DeepMind's own paper, which has not been peer reviewed, the tool itself is not released, and no outside lab has yet checked how often its top guesses are right [S4][S5][S6].

## Key Findings

- **What was released.** On 10 December 2026 Google DeepMind announced AlphaFold Kinome (AFK), a model built on AlphaFold 3 that ranks which serine/threonine kinase is most likely to phosphorylate (attach a phosphate tag to) a given site on a protein [S1][S2][S4]. The work is described in a preprint by Google DeepMind and the Francis Crick Institute that has not been peer reviewed [S2][S4].
- **The gap it targets.** For more than 95% of known phosphorylation sites, the responsible kinase is unknown, according to the authors and EMBL-EBI [S2][S3][S4].
- **Benchmark on human sites.** On held-out human sites scored against all 372 catalytically active human serine/threonine kinases, the known kinase had a median rank of 12, compared with 33 for experimentally derived peptide-screen scoring matrices (12 versus 31 when limited to the 310 kinases those screens cover) [S2]. Two sequence-based machine-learning models retrained on the same split scored median ranks of 44 and 46, and plain AlphaFold 3 used as a ranker also performed poorly [S2][S5]. These are the authors' own numbers; no other group has rerun the test [S5].
- **Trust scores.** Each site gets a trust score; across five trust tiers the median rank of the known kinase improves from 51 in the lowest tier to 5 in the highest, and setting aside the lowest tier still keeps 89.8% of test sites [S2]. Of more than 211,000 human sites, 78.8% fall in the four trusted tiers [S2].
- **A species it was not trained on.** Trained only on human and mouse data, AFK ranked the known kinase at a median of 4 out of 109 kinases for 284 fission yeast sites, versus 17 for human peptide-screen matrices matched to yeast kinases; the authors note part of the gain reflects yeast's smaller kinase set [S2]. It placed 33 of 42 (79%) annotated links in six yeast signalling pathways in its top 5, versus 17% expected by chance [S2].
- **Live-cell test.** With Paul Nurse's laboratory at the Crick, the team rapidly switched off the cell-division kinase Ark1 in engineered fission yeast and saw fast, specific loss of phosphorylation at 16 sites on 14 proteins, 11 of them not previously linked to Ark1; AFK had ranked Ark1 first for 8 of the 16 sites and in its top 5 for 13 [S2][S1].
- **What is public.** About 154.7 million kinase-site predictions covering roughly 550,000 sites and 1,303 kinases in human, mouse, fruit fly, nematode worm, budding yeast and fission yeast are in the AlphaFold Protein Structure Database at EMBL-EBI, free for non-commercial use under CC BY-NC 4.0 [S2][S3][S5]. Methods, code and model weights will be released only on final peer-reviewed publication [S2][S5].

## How It Works

- **Modelling the pair in 3D.** Earlier kinome-wide predictors mostly score the short run of amino acids around a phosphorylation site. AFK instead models the kinase, the full-length target protein and the cofactors magnesium and ADP together, so it can pick up contacts far from the site itself, such as docking surfaces [S2][S3].
- **Adapting AlphaFold 3.** The AlphaFold 3 weights are kept fixed and small trainable add-on modules (low-rank adapters) are trained for the kinase task [S2].
- **Ranks plus confidence.** For each site the model ranks every kinase in the organism, gives each pair a calibrated probability, and sums the top-10 probabilities into a site trust score (ETD@10). The lowest tier is meant as a signal to abstain rather than trust the guess [S2][S3][S5].
- **Fair testing.** Test sites were kept out of training, heavily studied kinases such as CDK1 and AKT1 were confined to training, and test sites were balanced across the eight major kinase groups, so the model cannot score well just by guessing popular kinases [S2].

## Implications

- **Shorter shortlists for lab work.** DeepMind says a typical shortlist of candidate kinases would shrink by nearly two-thirds, from top 33 to top 12 [S1]. A dozen candidates per site is still a dozen experiments, so the tool narrows rather than replaces lab testing; the authors themselves describe its main role as generating hypotheses [S2][S6].
- **Organisms without screening data.** Because it transferred to fission yeast without yeast training data, the authors argue it can map signalling in model organisms that lack experimental kinase profiles [S2][S3].
- **Hypotheses, not cures.** No source reviewed shows a prediction producing a validated drug target or disease mechanism; the cancer example in the release is a retrospective illustration of an already-known pathway [S2][S6].
- **Access is limited.** Without code or weights, outside groups cannot apply the model to a new species or rerun the benchmarks until after peer review [S5].

## Open Questions

- **Independent checks.** All benchmark figures are self-reported, and HOL found no independent validation or outside expert comment on release day [S5]. The live-cell experiment covers one kinase in one yeast species and was run by the paper's own collaborators [S5][S6].
- **Too many hits?** A pseudonymous Mastodon user who says they are a structural biologist studying kinases (identity not verified) wrote that one kinase their group studies is predicted to have over 2,100 "very high confidence" substrates and that the predictions ignore regulation, location and context; they called the practical utility "zero" [S7]. The authors themselves say the model predicts biochemical compatibility, which is "necessary but not sufficient" for phosphorylation in a living cell [S2].
- **Benchmark bias.** Known kinase-site annotations lean towards well-studied kinases, so accuracy on the unknown 95% may differ, and the authors note that some apparent false positives may be true but uncharacterised substrates, which cuts both ways [S2][S6].
- **What is not covered.** Tyrosine kinases were not evaluated or released, and recognition that depends on partner proteins such as cyclins is not modelled [S2].
- **Peer review.** It is not yet known whether the published version will change the numbers.

## References

1. [S1] Google DeepMind. "AlphaFold Kinome: Mapping the internal wiring of the cell." 10 December 2026. https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/
2. [S2] Basu, S., Zielinski, M., Assael, Y., Curran, J. et al. "Structure-based prediction of kinase signalling across evolution." Preprint, Google DeepMind and the Francis Crick Institute, 10 December 2026 (not peer reviewed). https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/Structure-based%20prediction%20of%20kinase%20signalling%20across%20evolution.pdf
3. [S3] Allueva y Álava, B. "AlphaFold Database to integrate kinase data." EMBL, 10 December 2026. https://www.embl.org/news/science-technology/alphafold-database-to-integrate-kinase-data/
4. [S4] Callaway, E. "New AlphaFold model maps hidden chemical signals in cells." Nature (news), 10 December 2026. https://www.nature.com/articles/d41586-026-04042-7
5. [S5] HOL. "AlphaFold Kinome ships 150M kinase predictions but keeps the model." 10 December 2026. https://hol.org/blog/alphafold-kinome
6. [S6] De La Cruz, S. "AlphaFold Kinome: What 150M Kinase Predictions Mean." Jaroha, 12 December 2026. https://jaroha.com/articles/main/alphafold-kinome-what-150-million-kinase-predictions-are-and-are-not
7. [S7] @xtaldave. "Alphafold Kinome thoughts (long)." Vivaldi Social (Mastodon), 11 December 2026. https://social.vivaldi.net/@xtaldave/117768702090284910
