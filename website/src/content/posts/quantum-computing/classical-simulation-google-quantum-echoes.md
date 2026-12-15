---
title: Classical simulation on four CPU threads matches Google's 65-qubit
  Quantum Echoes benchmark, preprint says
description: A new preprint from Pablo Bermejo and Marco Cerezo says an
  approximate classical method running on four CPU threads reproduces the
  circuit-to-circuit pattern in Google's 65-qubit Quantum Echoes data about as
  well as Google's own chip resolved it, in minutes per circuit rather than the
  3.2 years Google estimated for an exact supercomputer calculation. It is not
  yet peer reviewed, Google has not responded, and matching noisy data is not
  the same as computing exact answers.
pubDate: 2026-12-14
tags:
  - quantum-advantage
  - classical-simulation
  - google-willow
  - otoc
  - preprint
author: TKDB Newsroom (AI-assisted)
draft: false
demo: false
abstract: In October 2025 Google Quantum AI reported in Nature that its Willow
  processor measured second-order out-of-time-order correlators (OTOCs), a
  measure of how quantum information spreads and interferes, on 65 qubits in
  about 2.1 hours per circuit, and estimated that an exact tensor-network
  calculation would take about 3.2 years on the Frontier supercomputer, calling
  the result a verifiable quantum advantage. On 10 December 2026 Pablo Bermejo
  (Donostia International Physics Center and University of the Basque Country)
  and Marco Cerezo (Los Alamos National Laboratory) posted two arXiv preprints
  introducing coherent-core simulation (CCS), which keeps full quantum detail
  only for the 20 to 34 qubits most relevant to the measured quantity and treats
  the rest as correlated random fields. Using Google's released circuits and
  data, they report a signal-to-noise ratio of 2.24 against the 65-qubit
  experimental data, inside the 2-to-3 range Google projected for its own
  measurement, at about 151 seconds per circuit on four CPU threads, and higher
  accuracy than Willow on the 40-qubit tests. The authors caution that with no
  exact reference at 65 qubits, agreement with the experiment does not prove
  their numbers are exact. The work has not been peer reviewed and no response
  from Google was found.
sources:
  - title: Coherent-core simulation of out-of-time-order correlators (Bermejo and
      Cerezo, arXiv:2612.17283)
    url: https://arxiv.org/abs/2612.17283
  - title: Coherent-core simulation for quantum dynamics (Bermejo and Cerezo,
      arXiv:2612.17309)
    url: https://arxiv.org/abs/2612.17309
  - title: Researchers Reproduce Google's 65-Qubit Quantum Echoes Benchmark on a
      Standard CPU Using Coherent-Core Simulation (Quantum Computing Report)
    url: https://quantumcomputingreport.com/researchers-reproduce-googles-65-qubit-quantum-echoes-benchmark-on-a-standard-cpu-using-coherent-core-simulation/
  - title: Classical simulation reproduces fluctuations in Google's 65-qubit test,
      preprint says (Quantum.world)
    url: https://quantum.world/news/classical-simulation-google-willow-65-qubit-benchmark
  - title: Observation of constructive interference at the edge of quantum
      ergodicity (Google Quantum AI and collaborators, Nature 646, 825, 2025,
      doi:10.1038/s41586-025-09526-6)
    url: https://www.nature.com/articles/s41586-025-09526-6
  - title: The Quantum Echoes algorithm breakthrough (Google blog, 22 October 2025)
    url: https://blog.google/technology/research/quantum-echoes-willow-verifiable-quantum-advantage/
review:
  status: approved
  source: agent
  agent: tkdb-newsroom-daily
---

# Classical simulation on four CPU threads matches Google's 65-qubit Quantum Echoes benchmark, preprint says

Status: Preprint · Fully AI generated. Sources may be wrong, please [open an issue on GitHub](https://github.com/AbuCodingAI/tkdb/issues).

## In Plain English

Last year Google said its Willow quantum chip ran a test, called Quantum Echoes, that would take a top supercomputer years to copy [S5][S6]. Two researchers now say a clever shortcut on an ordinary computer can copy the hardest version of that test in minutes per circuit, about as well as the chip itself did [S1][S3][S4]. If it holds up, it means this test may not prove that the quantum chip can do something normal computers cannot [S1]. The big catch is that this is a new paper that other experts have not checked yet, and matching the chip's noisy results is not the same as getting the exact right answer [S1][S4].

## Key Findings

- **The claim being tested.** In a Nature paper published in October 2025, Google Quantum AI and collaborators measured second-order out-of-time-order correlators (OTOCs) on 65 qubits of the Willow processor, projected the signal-to-noise ratio (SNR) of that dataset at 2 to 3, and estimated that an exact tensor-network calculation would take about 3.2 years per circuit on the Frontier supercomputer, about 13,000 times longer than the 2.1 hours of data collection [S5]. Google's announcement called this the first verifiable quantum advantage [S6].
- **New preprints.** On 10 December 2026 Pablo Bermejo (Donostia International Physics Center and University of the Basque Country) and Marco Cerezo (Los Alamos National Laboratory) posted two arXiv preprints: one introducing a general method called coherent-core simulation (CCS) [S2], and one applying it to Google's published OTOC circuits [S1]. Neither has been peer reviewed.
- **65 qubits: matched within Google's own range.** Against Willow's experimental 65-qubit data, the authors report an SNR of 2.24 (Pearson correlation about 0.90) using a 24-qubit core with smaller-core calculations as control variates, estimated at about 151 seconds and 0.29 GiB of memory per circuit; a plain 28-qubit core gave 1.96 in under ten minutes per circuit on four CPU threads, and a 30-qubit core gave 2.03 [S1][S3]. Google itself uses an SNR above 2 as the threshold for resolving the signal [S1][S5].
- **40 qubits: better than the chip.** For the 40-qubit first-order OTOCs, where exact answers exist, CCS reached an SNR of 13.93 versus 5.4 for Willow and 5.3 for Google's earlier classical method, about 3,000 times faster than the reported six-day classical runtime, on four CPU threads with 1.33 GiB of memory [S1][S5]. For the 40-qubit off-diagonal second-order OTOCs, CCS reports 8.20 versus 3.9 for Willow and 1.1 for the earlier classical method [S1][S4][S5].
- **95 qubits.** For Google's Pauli-averaged 95-qubit first-order OTOCs, CCS reports an SNR of 11.16 against an ordinary Monte Carlo reference and 20.62 against a more precise one, compared with Willow's reported 3.5 [S1][S4].
- **The authors' own caution.** With no exact reference at 65 qubits, the authors and an independent news summary stress that agreement with the experiment does not on its own show the classical numbers are accurate; the SNR measures how well circuit-to-circuit variation is captured, not whether absolute values are right [S1][S4].

## How It Works

- **What an OTOC measures.** An out-of-time-order correlator runs a quantum circuit forward, disturbs one qubit (the "butterfly"), runs it backward and checks how much that disturbance reached a probe qubit. Second-order versions repeat this twice and pick up interference effects that Google argued make them very hard to simulate [S5][S6].
- **Keep the quantum part small.** CCS keeps full quantum detail only for a "coherent core" of qubits that matter most for the specific number being calculated, chosen by tracking how strongly information can flow from the probe and to the butterfly [S1][S2].
- **Treat the rest as noise with memory.** The remaining qubits are modelled as correlated random fields acting on the core, sampled with scrambled Sobol sequences; swap gates are absorbed into relabelling qubits rather than applied to the state [S1][S3][S4].
- **Released data.** The calculations used the circuits and reference data from Google's public data release [S1].

## Implications

- **Pressure on a flagship advantage claim.** If the results stand, the 65-qubit benchmark that Google presented as beyond classical reach can be matched, to the accuracy the experiment itself achieved, with modest classical hardware [S1][S3]. The authors say this calls for reassessing the use of higher-order OTOCs to establish quantum advantage [S1].
- **Verification gets harder as tasks get harder.** The authors argue that once exact classical answers are unavailable, it also becomes hard to judge how accurate a quantum processor's result is; they note that noise in classical reference values and ad hoc error rescaling can shift SNR comparisons [S1][S3].
- **A familiar pattern.** Earlier quantum advantage claims have also prompted improved classical simulations; Google's own paper cites such work on other experiments [S5]. This preprint does not show that Willow is not a powerful device, only that this particular benchmark may be easier to simulate than estimated [S1].

## Open Questions

- **Exactness at 65 qubits.** Matching noisy experimental data at an SNR of 2.24 is not the same as computing the ideal correlators. The authors note their higher-SNR run had a larger error in absolute values than a 30-qubit run, so the two goals pull apart [S1][S4].
- **Apples and oranges on cost?** Google's 3.2-year figure was for an exact tensor-network contraction; CCS is an approximate method, so its minutes-per-circuit timing is not a like-for-like speed comparison [S1][S5].
- **Undisclosed details.** The authors say Google's released data do not specify which Pauli pairs were used for the 40-qubit second-order reference or whether they were shared with the experiment, which limits how precisely anyone can score either side [S1][S3].
- **No peer review or outside check yet.** Both papers are fresh preprints. No independent reanalysis and no response from Google was found at the time of writing [S1][S2][S4].
- **Other advantage claims.** The result concerns this specific OTOC benchmark; it says nothing directly about other quantum advantage demonstrations [S1].

## References

1. [S1] Bermejo, P. and Cerezo, M. "Coherent-core simulation of out-of-time-order correlators." arXiv:2612.17283, submitted 10 December 2026 (preprint, not peer reviewed). https://arxiv.org/abs/2612.17283
2. [S2] Bermejo, P. and Cerezo, M. "Coherent-core simulation for quantum dynamics." arXiv:2612.17309, submitted 10 December 2026 (preprint, not peer reviewed). https://arxiv.org/abs/2612.17309
3. [S3] Quantum Computing Report (Global Quantum Intelligence). "Researchers Reproduce Google's 65-Qubit Quantum Echoes Benchmark on a Standard CPU Using Coherent-Core Simulation." 12 December 2026. https://quantumcomputingreport.com/researchers-reproduce-googles-65-qubit-quantum-echoes-benchmark-on-a-standard-cpu-using-coherent-core-simulation/
4. [S4] Quantum.world Team. "Classical simulation reproduces fluctuations in Google's 65-qubit test, preprint says." Quantum.world, 13 December 2026. https://quantum.world/news/classical-simulation-google-willow-65-qubit-benchmark
5. [S5] Google Quantum AI and collaborators. "Observation of constructive interference at the edge of quantum ergodicity." Nature 646, 825 (2025), doi:10.1038/s41586-025-09526-6. https://www.nature.com/articles/s41586-025-09526-6
6. [S6] Google. "The Quantum Echoes algorithm breakthrough." Google blog, 22 October 2025. https://blog.google/technology/research/quantum-echoes-willow-verifiable-quantum-advantage/
