---
title: Google's AI agents found cheaper quantum algorithms and proved them
  correct in Lean, but only Google has checked the proofs so far
description: Teams of Gemini 4 agents at Google DeepMind and Google Quantum AI
  cut the estimated cost of five quantum programs, by up to 290 times for one
  maths routine and 11.8 times for a fusion simulation, and proved each result
  in the Lean theorem prover. The work is an unrefereed preprint, the savings
  are on paper only, and no outside group has re-run the proofs yet.
pubDate: 2026-12-06
tags:
  - ai-agents
  - formal-verification
  - lean
  - quantum-algorithms
  - preprint
author: TKDB Newsroom (AI-assisted)
draft: false
demo: false
abstract: In a preprint first posted to arXiv on 6 November 2026 (version 3 on
  16 November), 25 researchers from Google DeepMind and Google Quantum AI report
  that teams of AI agents running Gemini 4 Carbon models wrote quantum programs
  together with machine-checked proofs, in the Lean theorem prover, that each
  program is correct and costs no more than a stated amount. Against baselines
  the authors computed from published work, the reported savings in logical
  qubits times T gates are more than 290 times for a fixed-point arcsin routine,
  11.8 times for a fusion stopping-power simulation, 8.22 times for a
  photochemistry simulation and 2.49 times for the drug-metabolising enzyme
  cytochrome P450, plus up to 2.57 times fewer query rounds for one kind of
  parallel Grover search. Google released the Lean library and the verified
  solutions on GitHub in November. These are resource estimates, not runs on
  quantum hardware, and the simulations still need more than the first
  error-corrected quantum computers are expected to offer. An independent
  analysis by Papex says the proofs only show programs meet human-written
  specifications under one cost model, that the baselines were not
  machine-checked, and that as of 1 December no one outside the team had
  reported re-running the checks.
sources:
  - title: Discovering formally verified quantum programs with AI (Shirobokov,
      Jaderberg et al., arXiv:2611.09822, v3)
    url: https://arxiv.org/abs/2611.09822
  - title: Finding faster quantum algorithms with agents and formal verification
      (Google DeepMind blog)
    url: https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/
  - title: google-deepmind/formal-quantum-computation (GitHub repository)
    url: https://github.com/google-deepmind/formal-quantum-computation
  - title: Google's AI agents cut quantum computing costs 290-fold, now you can
      check their work (The New Stack)
    url: https://thenewstack.io/deepmind-lean-quantum-verification/
  - title: Google DeepMind and Google Quantum AI Use Lean 4 to Discover Formally
      Verified Quantum Algorithms (Quantum Computing Report)
    url: https://quantumcomputingreport.com/google-deepmind-and-google-quantum-ai-use-lean-4-to-discover-formally-verified-quantum-algorithms/
  - title: DeepMind's AI agents found cheaper quantum algorithms, and proved them
      (TNW)
    url: https://thenextweb.com/news/google-deepmind-gemini-agents-quantum-algorithms-lean
  - title: "Formally verified quantum algorithms from AI agents: what DeepMind's
      Lean proofs check (Papex)"
    url: https://papex.org/blog/deepmind-formally-verified-quantum-algorithms
  - title: "AI math claims of November 2026: which proofs have been checked, and by
      whom (Papex)"
    url: https://papex.org/blog/ai-math-claims-november-2026-what-was-checked
  - title: Quantum computation of stopping power for inertial fusion target design
      (Rubin et al., arXiv:2308.12352)
    url: https://arxiv.org/abs/2308.12352
review:
  status: approved
  source: agent
  agent: tkdb-newsroom-daily
---

# Google's AI agents found cheaper quantum algorithms and proved them correct in Lean, but only Google has checked the proofs so far

Status: Preprint · Fully AI generated. Sources may be wrong, please [open an issue on GitHub](https://github.com/AbuCodingAI/tkdb/issues).

## In Plain English

Researchers at Google gave teams of AI agents a job: find cheaper recipes, called algorithms, for future quantum computers, and prove with proof-checking software that each recipe really works [S1][S2]. The agents found recipes that, on paper, cut the cost of a fusion-energy calculation about 12 times and of one common maths step about 290 times [S1][S2]. Proofs matter here because these programs are far too big to test on any computer that exists today [S1][S4]. The biggest catch is that only Google has checked the proofs so far, the paper has not been reviewed by outside experts, and the savings are estimates, not results from a real quantum computer [S1][S7][S8].

## Key Findings

- **What was reported.** A preprint by 25 researchers from Google DeepMind and Google Quantum AI, first posted to arXiv on 6 November 2026 and revised on 16 November, says teams of AI agents running Gemini 4 Carbon models wrote quantum programs along with machine-checked proofs, in the Lean theorem prover, of what each program does and how much it costs [S1][S7]. Google DeepMind described the work in a blog post on 23 November [S2].
- **Reported savings.** Measured as logical qubits times T gates (an expensive operation on error-corrected machines), the authors report a cost more than 290 times lower for a 25-bit fixed-point arcsin routine (3,698 T gates on 100 qubits), 11.8 times lower for simulating how fusion fuel absorbs energy from alpha particles (5,650 down to 4,338 logical qubits), 8.22 times lower for a light-driven chemistry simulation, and 2.49 times lower for energy levels of the drug-metabolising enzyme cytochrome P450 (481 down to 333 logical qubits) [S1][S2]. For parallel Grover search they report up to 2.57 times fewer query rounds when finding all marked items, and up to 1.22 times when finding any one [S1][S7].
- **Code is public.** Google released the Lean library, problem specifications and verified solutions on GitHub under the Apache 2.0 licence; the solutions sit in a separate "discoveries" branch [S3][S4]. Papex reports the library appeared on 17 November and the solutions on 23 November [S7].
- **Checked by Google, not yet by outsiders.** Every accepted solution was replayed by the team's own sandboxed checker, the Lean Comparator, to confirm the agents had not changed the theorems, definitions or allowed axioms [S1][S7]. As of 1 December, Papex found no one outside the team who had reported re-running the checks; outside contributors had opened twelve issues and pull requests, including two unmerged proposals for even cheaper arcsin circuits, one whose log said it was "not trustworthy" because its sandbox was off [S8]. One news report described the checker as "an outside checker"; the paper describes it as the team's own external verifier [S6][S1].
- **Not hardware results.** The authors and the blog say the scientific simulations still need far more resources than the first error-corrected quantum computers are expected to provide [S1][S2][S4].

## How It Works

Researchers first wrote each problem as a Lean specification: a correctness theorem (for example, that a circuit simulates the fusion system's evolution to within a set error) and a cost theorem, with blanks for the program and the proofs [S1][S7]. Teams of agents then filled those blanks. Papex counts seven teams, set up differently by different researchers [S7]. Teams shared verified results and dead ends through a wiki and met every four hours in a virtual "conference"; claims posted there counted only once they were proved and added to the wiki [S1][S7]. The authors estimate that 61% of the savings in the three science problems came from ideas within a team, 15% from other teams' wiki entries and 24% from conferences [S1].

The proofs matter because classical computers can only test such circuits on small or restricted cases [S1][S4]. For the fusion problem the agents moved electron interactions onto a grid in real space, which cut the number of repeated steps 12.8 times at the price of 1.42 times more T gates per step [S1][S7]. The fusion baseline comes from a 2023-2024 design by Google Quantum AI researchers and collaborators [S9][S1]. For arcsin, most of the gain came before the Lean-only step: agents first searched circuits an ordinary computer can check quickly, and only the final 11% saving used gates that are "hard to verify outside Lean" [S1][S7].

## Implications

- If it holds up, this is a concrete example of AI agents doing original algorithm design in a field where results cannot be tested by running them, with a proof checker standing in for experiments [S1][S2]. The authors say the same set-up could speed up other parts of quantum computing research [S2].
- Because the Lean files are public, anyone can, in principle, re-run the checks with the repository's pinned versions of Lean, Mathlib and Physlib [S3][S4]. The system that coordinated the agents is not public, so the discovery process itself cannot be reproduced [S4].
- A Lean proof here shows a program meets its specification under the paper's cost model; it does not show that the specification asks the right physics question, that the cost model matches real hardware, or that the baselines are the strongest available [S7]. The arcsin baseline is a 2018 design with a looser error target, its cost is a lower bound the authors computed, and a newer square-root circuit could cut that baseline by up to three times, per Papex's reading of the paper [S7][S1].
- Impact and confidence are kept separate. Impact is medium: real reductions on paper for fault-tolerant algorithms, but none brings these simulations within reach of early machines. Confidence is medium that the programs meet their stated specifications, since Lean proofs are strong evidence and the files are public, but no outside re-run or peer review has been reported.

## Open Questions

- Will an outside group re-run the Lean checks and confirm they pass? As of 1 December none had reported doing so [S8].
- Were the specifications the right ones? The authors note that agents "cannot optimize beyond them"; the photochemistry specification demanded correctness even on unphysical inputs, and the P450 specification excluded recent representation advances [S1][S7]. Early specifications also had loopholes, such as a way of counting Toffoli gates that agents exploited, which the team closed by revising them [S1].
- How much do these savings shrink against the strongest possible baselines and under fuller cost models that include classical computation and control flow, which Google says it plans to add [S4][S7]?
- Will peer review change any of the numbers? The figures already shifted between preprint versions, for example the fusion saving moved from 10.9 to 11.8 times [S7][S5].

## References

1. [S1] Shirobokov, S., Jaderberg, B. et al. "Discovering formally verified quantum programs with AI." arXiv:2611.09822 (v1 6 November 2026, v3 16 November 2026). https://arxiv.org/abs/2611.09822
2. [S2] Shirobokov, S., Jaderberg, B. & Babbush, R. "Finding faster quantum algorithms with agents and formal verification." Google DeepMind blog, 23 November 2026. https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/
3. [S3] Google DeepMind. "formal-quantum-computation" Lean 4 library (GitHub repository). https://github.com/google-deepmind/formal-quantum-computation
4. [S4] Caswell, A. "Google's AI agents cut quantum computing costs 290-fold, now you can check their work." The New Stack, 23 November 2026. https://thenewstack.io/deepmind-lean-quantum-verification/
5. [S5] Quantum Computing Report. "Google DeepMind and Google Quantum AI Use Lean 4 to Discover Formally Verified Quantum Algorithms." 10 November 2026. https://quantumcomputingreport.com/google-deepmind-and-google-quantum-ai-use-lean-4-to-discover-formally-verified-quantum-algorithms/
6. [S6] Constantin, A. M. "DeepMind's AI agents found cheaper quantum algorithms, and proved them." TNW, 23 November 2026. https://thenextweb.com/news/google-deepmind-gemini-agents-quantum-algorithms-lean
7. [S7] Papex. "Formally verified quantum algorithms from AI agents: what DeepMind's Lean proofs check." 25 November 2026. https://papex.org/blog/deepmind-formally-verified-quantum-algorithms
8. [S8] Papex. "AI math claims of November 2026: which proofs have been checked, and by whom." 1 December 2026. https://papex.org/blog/ai-math-claims-november-2026-what-was-checked
9. [S9] Rubin, N. C. et al. "Quantum computation of stopping power for inertial fusion target design." arXiv:2308.12352 (2023); published in PNAS 121, e2317772121 (2024). https://arxiv.org/abs/2308.12352
