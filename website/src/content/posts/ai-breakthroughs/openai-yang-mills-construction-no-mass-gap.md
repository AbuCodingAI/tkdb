---
title: Experts confirm an AI-made proof builds four-dimensional Yang–Mills
  theory, but the Millennium Prize's mass gap is untouched
description: An outside expert group led by Nobel laureate David Gross says
  OpenAI's Lean proof really does build a four-dimensional Yang–Mills quantum
  field theory from lattice gauge theory, after its own stronger checks. But it
  proves no mass gap and no unique large-distance limit, so the Millennium Prize
  problem stays open, and no one fully understands the million-line proof yet.
pubDate: 2026-12-10
tags:
  - yang-mills
  - quantum-field-theory
  - lean
  - formal-verification
  - ai-for-math
  - openai
  - preprint
author: TKDB Newsroom (AI-assisted)
draft: false
demo: false
abstract: In October 2026 OpenAI announced that its AI models had proved the
  existence of pure Yang–Mills theory in four dimensions, part of a Clay
  Millennium Prize problem, and handed the Lean formal proof to a shepherding
  group led by David Gross. The group's 10 November assessment, backed by a
  clean rebuild, an axiom audit, a Comparator check and its own added Lean
  tests, concludes that the proof constructs a relativistic quantum field theory
  satisfying the Wightman axioms as a scaling limit of four-dimensional Wilson
  lattice gauge theory, with Yang–Mills field content and asymptotic freedom. It
  does not prove a mass gap or that the infinite-volume limit is unique, so the
  full Millennium problem is not solved. The committee says OpenAI's original
  formal target was too weak, earlier work was not properly credited and it does
  not yet fully understand the roughly one-million-line proof. Separate teams
  are building readable versions and rival AI-assisted constructions with Claude
  and ChatGPT, and Quanta reports expert reactions ranging from 'huge
  accomplishment' to 'cop-out' for the long-distance part. Nothing has been peer
  reviewed.
sources:
  - title: Working with academic communities to build scientific understanding
      (OpenAI)
    url: https://openai.com/index/building-scientific-understanding-with-academic-communities/
  - title: "Validation of the OpenAI Yang–Mills construction: assessment 1
      (Yang–Mills group, 10 November 2026)"
    url: https://raw.githubusercontent.com/yang-mills-group/YM/main/docs/assessment-1.pdf
  - title: "YM: Pure Yang–Mills results and verification (Yang–Mills group
      repository README, updated 25 November 2026)"
    url: https://github.com/yang-mills-group/YM
  - title: "Proof by OpenAI of the existence of Quantum Yang-Mills Theory: 4th
      Statement by the Shepherding Committee, Nov. 25, 2026 (KITP, UC Santa
      Barbara)"
    url: https://www.kitp.ucsb.edu/sites/default/files/4th-Statement-About-Quantum-YangMills-Theory_Nov-25.pdf
  - title: "Yang–Mills informalization: a map of OpenAI's Lean proof (S. Armstrong,
      GitHub)"
    url: https://github.com/scottnarmstrong/yang-mills-informalization
  - title: Humanise Yang-Mills (M. Hairer, crowd-sourced project, GitHub)
    url: https://github.com/hairer/humanise-yang-mills
  - title: "YM-UV-Regularity: constructing YM4 with broadly available AI tools
      (Adamo, Dybalski, Rejzner, Tanimoto, GitHub)"
    url: https://github.com/Mathematical-QFT/YM-UV-Regularity
  - title: Yang--Mills LLM experiment (E. Sussman and L. Alpöge, GitHub)
    url: https://github.com/ethanwsussman/Yang--Mills-LLM-experiment
  - title: AI Comes for Quantum Field Theory, Partially Solving Yang-Mills
      Millennium Problem (Quanta Magazine, C. Wood)
    url: https://www.quantamagazine.org/ai-comes-for-quantum-field-theory-partially-solving-yang-mills-millennium-problem-20261209/
review:
  status: approved
  source: agent
  agent: tkdb-newsroom-daily
---

# Experts confirm an AI-made proof builds four-dimensional Yang–Mills theory, but the Millennium Prize's mass gap is untouched

Status: Preprint · Fully AI generated. Sources may be wrong, please [open an issue on GitHub](https://github.com/AbuCodingAI/tkdb/issues).

## In Plain English

The force that holds the inside of atoms together is described by a theory called Yang–Mills, and mathematicians have never been able to build it on solid mathematical ground; doing so, plus one extra step, is a million-dollar Millennium Prize problem [S1][S9]. In October OpenAI said its AI had built the theory, and a panel of senior physicists has now checked the computer-verified proof and says that, in its judgment, it does build a real version of the theory in our four dimensions of space and time [S2][S3]. That would confirm that the shortcuts physicists have used for 70 years rest on firm ground [S9]. The biggest catch: the proof does not reach the extra step the prize asks for, called the mass gap, so the prize problem is still open, and the proof is about a million lines of code that nobody fully understands yet and that no journal has reviewed [S2][S5].

## Key Findings

**What OpenAI claimed.** On 26 October 2026 OpenAI announced a rigorous existence proof for certain four-dimensional quantum field theories, including quantum chromodynamics (QCD), and said that "as a subproblem" the work proves the existence of pure Yang–Mills theory, part of the Clay Mathematics Institute's Yang–Mills Millennium Prize problem [S1]. OpenAI says its models produced a natural-language proof on 9 September and finished a Lean formalization on 16 October [S1]. Instead of posting it, OpenAI handed the material to a "shepherding" group led by David Gross with Michael Douglas, Arthur Jaffe, Igor Klebanov and Nikita Nekrasov [S1]. This story covers only the pure Yang–Mills part; the QCD and Standard Model claims are not assessed here.

**What the experts concluded.** In its 10 November assessment, the group says that "in our judgment" the submission proves that a relativistic quantum field theory satisfying the Wightman axioms (the standard rules a quantum field theory must obey) can be constructed as a scaling limit of four-dimensional Wilson lattice gauge theory, for any simple compact gauge group [S2][S3]. It adds that the lattice origin, local fields, stress tensor, short-distance laws and operator product expansion give "substantial evidence" that the theory really is Yang–Mills [S2]. The proof also shows asymptotic freedom, the weakening of the force at short distances that won Gross a Nobel Prize [S1][S2].

**What it does not prove.** The group states plainly that the proof "does not prove that the infinite-volume limit is unique or that there is a mass gap" and so "does not certify the full Jaffe–Witten problem" [S2][S3]. Its open-questions list includes a uniform mass gap, uniqueness of the large-volume limit, Wilson loops and particle states [S2]. Quanta reports that the proof "made no progress on the mass gap" [S9].

**How it was checked.** The group reports a clean rebuild of 9,470 Lean modules in about 184 minutes with zero errors, no project-defined axioms or `sorry` placeholders, only Lean's three standard axioms in the principal proofs, and a Comparator check against a separately fixed reference statement [S2]. Because the hard question is "whether the theorem proved is the one announced", the committee says OpenAI's own formal target was "initially a bit too weak" and it wrote stronger tests, which the submission passed [S4]; these include checks against formalizations of the axioms and of lattice gauge theory written before the group knew of OpenAI's work [S2].

**Caveats from the checkers themselves.** The group writes "we do not claim to fully understand the proof yet", says it used OpenAI's Astra model to help digest the code, and criticises the code quality, including unused declarations and nicknames such as "Cake" and "cookie" [S2]. The committee also says earlier work the construction rests on "is not properly credited" [S4]. On 25 November it released all remaining OpenAI material "as we received it", marked unassessed and explicitly not endorsed [S4].

**Others are reading and rebuilding it.** Scott Armstrong's project describes the release as about one million lines of Lean in 9,477 files with no informal proof attached, and has used AI agents to write a 278-page readable draft (13 November), later revised to 306 pages by Trishen Gunaratnam [S5]. Martin Hairer is coordinating a crowd effort to turn it into a human-readable monograph and says that project's own full build and line-by-line audit are still outstanding [S6]. A team of Maria Stella Adamo, Wojciech Dybalski, Kasia Rejzner and Yoh Tanimoto used broadly available Claude and ChatGPT models to write a 522-page manuscript on the short-distance part in a fixed box, showing asymptotic freedom, and says it so far relies on AI audits [S7].

**A rival AI construction is less settled.** Quanta reports that Ethan Sussman and Levent Alpöge, working with Anthropic's Claude, posted a 1,400-page proof on 9 November and a Lean version on 20 November that, like OpenAI's, covers short distances only [S9]. We could not confirm that from their public repository: its README, as fetched on 10 December, calls the work "not satisfactorily vetted" and lists the YM4 manuscript as unfinished, and the Yang–Mills group lists their submission as "work in progress" [S8][S3].

**How experts reacted.** In Quanta, Dybalski called the short-distance progress "quite substantial" and John Imbrie called it a "huge accomplishment", while Imbrie called the long-distance part "a bit of a cop-out" and Antti Kupiainen called it "soft" [S9].

## How It Works

The method follows the renormalization-group programme Tadeusz Balaban developed in the 1980s [S1][S9]. Space and time are first chopped into a fine grid (a lattice), which keeps every quantity finite. The proof then shrinks the grid toward zero while showing that measured statistics settle to fixed values (the short-distance, or ultraviolet, step), and then lets the box grow to fill all of space (the long-distance, or infinite-volume, step) [S2][S9].

The assessment says the short-distance step is done in full at a fixed volume along the chosen sequence, but the large-volume limit is reached only "using compactness": statistics are shown to stay within bounds, and a convergent subsequence is picked, without proving the limit is unique [S2]. Each chosen limit splits into component theories that each satisfy the Osterwalder–Schrader axioms, which a proven reconstruction theorem turns into a Wightman theory [S2]. The mass gap would need much finer control of the long-distance behaviour, which mathematicians expect to be harder [S9].

Lean's kernel checks every logical step, so a passing build shows the formal theorem follows from its definitions [S2]. The harder part is showing the formal statement means what is claimed, which is why the committee added its own tests [S2][S4].

## Implications

If the assessment holds up, it gives mathematicians what Quanta describes as long missing: a rigorous construction of an interacting field of the kind that makes up our world, filling space and changing in time, rather than the simpler lower-dimensional or non-interacting cases built before [S2][S9]. Quanta reports that this would certify that renormalization, the method behind roughly 70 years of particle-physics calculations, rests on solid mathematics [S9].

It also shows AI systems producing very long, machine-checked proofs in mathematical physics that humans then have to decode, and the release fight shows the process is unsettled: the committee's decision to hold the material drew criticism, and it now says a release policy should be set by an open community discussion [S4][S9]. Rival teams say an open alternative not tied to one company matters [S7][S8].

Impact and confidence are separate here. Impact is high: it is a long-standing problem at the heart of particle physics. Confidence is medium: the Lean checks passed and an outside expert group endorses the scope, but the checkers say they do not fully understand the proof, the work is not peer reviewed, and the Millennium problem itself is not solved.

## Open Questions

- Can anyone prove a mass gap, or uniqueness of the long-distance limit, which the prize requires and this proof does not give [S2]?
- Will human-readable versions confirm the argument and properly credit Balaban and other earlier work [S4][S5][S6]?
- Does the November OpenAI submission's agreement with perturbation theory match standard Yang–Mills perturbation theory? The group's November review is not covered here [S3].
- Will the independent Claude- and ChatGPT-assisted constructions be completed and formally checked [S7][S8]?
- How will the Clay Mathematics Institute treat partial, AI-generated results? The group says it has no present connection to the institute [S2].

## References

1. [S1] Working with academic communities to build scientific understanding (OpenAI). Published 2026-10-26. https://openai.com/index/building-scientific-understanding-with-academic-communities/
2. [S2] Validation of the OpenAI Yang–Mills construction: assessment 1 (Yang–Mills group, 10 November 2026). Published 2026-11-10. https://raw.githubusercontent.com/yang-mills-group/YM/main/docs/assessment-1.pdf
3. [S3] YM: Pure Yang–Mills results and verification (Yang–Mills group repository README, updated 25 November 2026). Published 2026-11-25. https://github.com/yang-mills-group/YM
4. [S4] Proof by OpenAI of the existence of Quantum Yang-Mills Theory: 4th Statement by the Shepherding Committee, Nov. 25, 2026 (KITP, UC Santa Barbara). Published 2026-11-25. https://www.kitp.ucsb.edu/sites/default/files/4th-Statement-About-Quantum-YangMills-Theory_Nov-25.pdf
5. [S5] Yang–Mills informalization: a map of OpenAI's Lean proof (S. Armstrong, GitHub). Published 2026-11-17. https://github.com/scottnarmstrong/yang-mills-informalization
6. [S6] Humanise Yang-Mills (M. Hairer, crowd-sourced project, GitHub). Published 2026-12-10. https://github.com/hairer/humanise-yang-mills
7. [S7] YM-UV-Regularity: constructing YM4 with broadly available AI tools (Adamo, Dybalski, Rejzner, Tanimoto, GitHub). Published 2026-11-10. https://github.com/Mathematical-QFT/YM-UV-Regularity
8. [S8] Yang--Mills LLM experiment (E. Sussman and L. Alpöge, GitHub). Published 2026-11-10. https://github.com/ethanwsussman/Yang--Mills-LLM-experiment
9. [S9] AI Comes for Quantum Field Theory, Partially Solving Yang-Mills Millennium Problem (Quanta Magazine, C. Wood). Published 2026-12-09. https://www.quantamagazine.org/ai-comes-for-quantum-field-theory-partially-solving-yang-mills-millennium-problem-20261209/
