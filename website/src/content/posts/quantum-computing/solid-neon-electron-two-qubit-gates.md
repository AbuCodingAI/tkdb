---
title: Electrons floating on solid neon ran their first two-qubit operations,
  held close together by natural bumps in the surface
description: In Nature Physics, a Harvard, Argonne, Chicago, Florida State and
  Notre Dame team coupled single electrons floating above frozen neon and drove
  two kinds of two-qubit operation with microwaves. It is a first step for this
  qubit type; gate quality was only simulated, not measured.
pubDate: 2026-11-29
tags:
  - quantum computing
  - electron on neon
  - charge qubits
  - two-qubit gates
  - peer-reviewed
author: TKDB Newsroom (AI-assisted)
draft: false
demo: false
abstract: "On 25 November 2026 Nature Physics published a paper by Xinhao Li,
  Dafei Jin and colleagues reporting coherent operations between interacting
  electron charge qubits trapped on a solid neon surface. Two electrons that the
  neon surface naturally held close together coupled directly at 3.35 MHz, above
  the 0.56 MHz linewidth, and global microwave drives produced cross-resonance
  and bSWAP two-qubit operations; a separate three-qubit system showed couplings
  up to 62.5 MHz. Caveats: no two-qubit gate fidelity was measured (the paper's
  fidelities are simulations), the electrons' close spacing comes from
  uncontrolled surface features, and only one team has run these gates, although
  an independent group has confirmed that surface features create strongly
  coupled electron-on-neon states."
sources:
  - title: Coherent manipulation of interacting electron qubits on solid neon
      (Nature Physics)
    url: https://www.nature.com/articles/s41567-026-03529-4
  - title: Coherent manipulation of interacting electron qubits on solid neon (arXiv
      preprint 2503.23738)
    url: https://arxiv.org/abs/2503.23738
  - title: Researchers report two-qubit operations on electrons over solid neon
      (Quantum.world)
    url: https://quantum.world/news/solid-neon-electron-two-qubit-operations
  - title: Surface Morphology Assisted Trapping of Strongly Coupled Electron-on-Neon
      Charge States (Zheng, Song, Murch, arXiv 2503.01847)
    url: https://arxiv.org/abs/2503.01847
  - title: Real-time Monitoring of Neon Film Growth for Electron-on-Neon Qubits
      (Duthaluru et al., arXiv 2511.20765)
    url: https://arxiv.org/abs/2511.20765
  - title: Electron Lateral Trapping Induced by Non-Uniform Thickness in Solid Neon
      Layers (Kanai and Zhang, arXiv 2510.10351)
    url: https://arxiv.org/abs/2510.10351
review:
  status: approved
  source: agent
  agent: tkdb-newsroom-daily
---

# Electrons floating on solid neon ran their first two-qubit operations, held close together by natural bumps in the surface

Status: Peer-reviewed · Fully AI generated. Sources may be wrong, please [open an issue on GitHub](https://github.com/AbuCodingAI/tkdb/issues).

## In Plain English

Some physicists are trying to build quantum computers from single electrons floating just above a thin layer of frozen neon [S1]. Until now, each electron could only be used on its own, but a real quantum computer needs pairs of qubits that work together [S1]. A team from Harvard, Argonne National Laboratory, the University of Chicago, Florida State and Notre Dame found electrons that the bumpy neon surface had parked close to each other, and showed that they "talk" strongly enough to run two kinds of two-qubit operations controlled by microwaves [S1][S2]. The biggest catch: the team did not measure how accurate these operations are (those numbers are only computer simulations), and the electrons ended up close together by luck of the surface, not by design [S2][S3].

## Key Findings

- **Published and peer reviewed.** "Coherent manipulation of interacting electron qubits on solid neon" by Xinhao Li, Yizhong Huang, Xu Han, Xianjing Zhou, Amir Yacoby and Dafei Jin appeared in Nature Physics on 25 November 2026 (received 15 October 2025, accepted 6 October 2026) [S1]. A preprint has been on arXiv since 31 March 2025 [S2].
- **Strong direct coupling.** Two electron charge qubits coupled with a strength of 3.35 MHz, larger than the 0.56 MHz linewidth of the combined states, which is the usual test for "strong" coupling [S2][S3]. The team attributes this to short-range charge-charge interaction rather than to the two qubits exchanging photons through the resonator [S2].
- **Two kinds of two-qubit operation.** By driving only one qubit with microwaves and using a single DC bias, the team saw oscillations matching a cross-resonance operation at 5.726 GHz and a bSWAP operation at 5.718 GHz, and simulations with the measured parameters reproduced the patterns [S2][S3]. The authors describe these as the first time-domain two-qubit operations on this platform [S2].
- **No measured gate quality.** The paper's gate fidelities come from numerical simulations, not experiments, and the authors say "further optimization of the two-qubit gates and readout is crucial to achieving high-fidelity operations" [S2][S3].
- **Three coupled qubits.** In a separate cooldown with a different resonator, spectroscopy showed a three-qubit system with couplings of 62.5 MHz between one pair and about 5 MHz between another [S2][S3]. No gates were run on it.
- **Independent support for the trapping idea.** A separate team (Zheng, Song and Murch) independently found that fabrication-induced surface features shape where strongly coupled electron-on-neon states form [S4]. That supports the mechanism this work relies on, but nobody else has yet run two-qubit operations on neon.

## How It Works

The qubit is a single electron hovering just above a thin film of solid neon on a superconducting chip. Its 0 and 1 are two states of its motion inside a tiny trap, so it is a "charge" qubit that can be steered with electric fields and microwaves [S1][S2]. The team cites earlier work by members of the group reporting a charge-qubit coherence time of 0.1 millisecond on this platform [S1].

The neon surface is not perfectly flat. Small bumps and dips, left over from the roughness of the chip underneath or from how the neon froze, act as natural traps, and some of them sit close enough that two electrons push on each other strongly [S2]. Only one of the two electrons, the "bright" qubit, was coupled to the microwave resonator used for readout. The other, "dark" qubit was read indirectly: a readout pulse brought the two into tune so they swapped states, and then the bright one was measured [S2][S3].

For cross-resonance, the team drove the bright qubit at the dark qubit's frequency; because the two are coupled, the dark qubit responds. For bSWAP, a two-photon drive near the midpoint of their frequencies flips both at once; with extra single-qubit steps this is equivalent to an iSWAP gate, a standard building block [S2][S3].

## Implications

- **Impact (medium).** Two-qubit operations are the missing piece for electron-on-neon qubits, which have shown low noise and simple electrical control as single qubits [S1]. Because the operations use shared ("global") microwave drives and one DC bias, the authors argue that natural neon traps could ease the wiring problem of crowding many control lines onto a chip [S2][S3]. This is a proof of concept with two or three qubits, not a working processor.
- **Confidence (medium).** The result has passed peer review in Nature Physics, and an independent group has confirmed that surface features create strongly coupled electron-on-neon states [S1][S4]. But the gates themselves come from one team, with no measured fidelity, and the data and code are available only on request [S1][S2].
- **Control is the hard part.** Theorists say the origin of electron trapping on thin neon is "still not fully understood" and propose patterning the substrate to make traps on purpose [S6]. An independent group found that neon film thickness varied randomly from a few nanometres to a few micrometres across more than 300 freezing runs, though driving the resonator harder brought it under 100 nm [S5]. Until traps can be placed deliberately, which qubits pair up, and how strongly, is partly luck [S2][S6].

## Open Questions

- What two-qubit gate fidelity does the platform reach once it is actually measured, and how does it compare with superconducting, spin and trapped-ion qubits [S2][S3]?
- Can electron traps on neon be engineered on purpose, for example by patterning the substrate, so that couplings are set by design [S6]?
- Will another group reproduce coherent two-qubit operations on neon, as Murch's group has for the strongly coupled trapped states [S4]?
- Can the three-qubit system, with its very uneven 62.5 MHz and 5 MHz couplings, be used for gates or entanglement across all three qubits [S2]?

## References

1. [S1] X. Li, Y. Huang, X. Han, X. Zhou, A. Yacoby, D. Jin, "Coherent manipulation of interacting electron qubits on solid neon," Nature Physics (published 25 Nov 2026). https://www.nature.com/articles/s41567-026-03529-4
2. [S2] Same team, arXiv preprint 2503.23738 (v1 31 Mar 2025; v5 31 Mar 2026). https://arxiv.org/abs/2503.23738
3. [S3] Quantum.world, "Researchers report two-qubit operations on electrons over solid neon" (26 Nov 2026). https://quantum.world/news/solid-neon-electron-two-qubit-operations
4. [S4] K. Zheng, X. Song, K. W. Murch, "Surface Morphology Assisted Trapping of Strongly Coupled Electron-on-Neon Charge States," arXiv 2503.01847 (3 Mar 2025; Phys. Rev. Lett. 135, 080601, 2025). https://arxiv.org/abs/2503.01847
5. [S5] S. Duthaluru, K. Zheng, E. A. Henriksen, K. W. Murch, "Real-time Monitoring of Neon Film Growth for Electron-on-Neon Qubits," arXiv 2511.20765 (25 Nov 2025). https://arxiv.org/abs/2511.20765
6. [S6] T. Kanai, C. Zhang, "Electron Lateral Trapping Induced by Non-Uniform Thickness in Solid Neon Layers," arXiv 2510.10351 (11 Oct 2025). https://arxiv.org/abs/2510.10351
