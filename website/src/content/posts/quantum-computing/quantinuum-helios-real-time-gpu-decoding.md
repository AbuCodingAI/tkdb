---
title: Quantinuum ran a full set of error-protected quantum operations while a
  GPU fixed errors on the fly, in a small test that has not been peer reviewed
description: A Quantinuum, NVIDIA and Perimeter Institute preprint reports a
  universal set of error-corrected logic gates on eight logical qubits packed
  into one 30-qubit block of Bring's code on the 98-qubit Helios machine, with
  an NVIDIA GPU decoding errors during the run. The code is small (distance 3),
  a quarter of the hardest circuit's shots were discarded, and the work has not
  been peer reviewed.
pubDate: 2026-12-03
tags:
  - quantum-error-correction
  - qldpc-codes
  - trapped-ions
  - decoding
  - preprint
author: TKDB Newsroom (AI-assisted)
draft: false
demo: false
abstract: "On 1 December 2026 researchers from Quantinuum, NVIDIA and the
  Perimeter Institute posted a preprint describing logical quantum computation
  on Bring's code, a [[30,8,3]] hyperbolic surface code that stores eight
  logical qubits in 30 physical qubits, on Quantinuum's 98-qubit Helios
  trapped-ion processor. Cheap gates come from symmetries of the code;
  non-Clifford T gates are teleported in from a separate seven-qubit Steane code
  block, which makes the gate set universal. An NVIDIA Grace Hopper GPU linked
  to Helios ran a BP+OSD decoder during each shot and decided, in real time,
  whether corrections were needed: across 61,428 decoder calls the median time
  was 1.17 ms, below the 40 ms the authors use for one circuit layer. In a
  mirror benchmark, decoding cut the fitted logical error per layer from 10.79%
  to 0.719%. In the hardest test, a logical Toffoli gate built from seven T
  teleportations, the full eight-qubit result was right in 54.9% of the 75% of
  shots kept after leakage and flag checks, with the final decoding done
  offline. The authors say they did not aim for high-fidelity operations or for
  beating unencoded qubits. Quantinuum calls the result the industry's first
  universal fault-tolerant computation guided by real-time GPU decoding; that
  claim and all the data come from the company team, and the preprint has not
  been peer reviewed."
sources:
  - title: Real-time decoding of quantum kirigami for fast computation with a
      high-rate code (arXiv:2612.02257, Quantinuum, NVIDIA, Perimeter Institute)
    url: https://arxiv.org/abs/2612.02257
  - title: Quantinuum Demonstrates First Fault-Tolerant Quantum Computation Enabled
      by Real-Time GPU Decoding (Quantinuum press release)
    url: https://www.quantinuum.com/press-releases/quantinuum-demonstrates-first-fault-tolerant-quantum-computation-enabled-by-real-time-gpu-decoding
  - title: Quantinuum Demonstrates Real-Time Decoding with Universal Logic
      (Quantinuum blog)
    url: https://www.quantinuum.com/blog/quantinuum-demonstrates-real-time-decoding-with-universal-logic
  - title: NVIDIA NVQLink Architecture Integrates Accelerated Computing with Quantum
      Processors (NVIDIA Technical Blog)
    url: https://developer.nvidia.com/blog/nvidia-nvqlink-architecture-integrates-accelerated-computing-with-quantum-processors/
  - title: Constructions and Noise Threshold of Hyperbolic Surface Codes (Breuckmann
      and Terhal, arXiv:1506.04029)
    url: https://arxiv.org/abs/1506.04029
  - title: Quantinuum Demonstrates Real-Time GPU-Decoded Universal Fault-Tolerant
      Computation on 98-Qubit Helios Processor (Quantum Computing Report)
    url: https://quantumcomputingreport.com/quantinuum-demonstrates-real-time-gpu-decoded-universal-fault-tolerant-computation-on-98-qubit-helios-processor/
  - title: Quantinuum and NVIDIA Cut Logical Error Rate 15-Fold with Real-Time GPU
      Decoding (Explore Quantum)
    url: https://explorequantum.com/article/quantinuum-nvidia-gpu-decoding-error-rate-cut/
  - title: "Quantinuum's quantum kirigami: real-time decoding of a qLDPC code on
      Helios (DesignQuantum)"
    url: https://designquantum.com/news/quantinuum-quantum-kirigami-real-time-qldpc-decoding-helios/
review:
  status: approved
  source: agent
  agent: tkdb-newsroom-daily
---

# Quantinuum ran a full set of error-protected quantum operations while a GPU fixed errors on the fly, in a small test that has not been peer reviewed

Status: Preprint · Fully AI generated. Sources may be wrong, please [open an issue on GitHub](https://github.com/AbuCodingAI/tkdb/issues).

## In Plain English

Quantum computers make errors, so the plan is to spread each piece of information over many qubits and have an ordinary computer spot and fix errors while the program runs [S1]. Quantinuum says it has now done this with a complete set of quantum operations on its Helios machine, using an NVIDIA graphics chip (GPU) to work out the fixes during the run [S1][S2]. It packed eight protected qubits into one block of 30 physical qubits, which is more efficient than giving each protected qubit its own block [S1][S3]. The catch: the test is small and still error-prone, a quarter of the hardest test's runs were thrown out, and the paper has not been peer reviewed or checked by anyone outside the team [S1][S8].

## Key Findings

- **What was shown.** A preprint posted on 1 December 2026 by researchers from Quantinuum, NVIDIA and the Perimeter Institute reports "an end-to-end demonstration of universal fault-tolerant quantum computation" using a high-rate code on Helios, Quantinuum's 98-qubit trapped-ion processor [S1]. Quantinuum's press release calls it what it "believes to be the industry's first universal, fault-tolerant logical computation guided by real-time GPU decoding" [S2]; that "first" is the company's own claim.
- **The code.** Data are stored in Bring's code, a [[30,8,3]] hyperbolic surface code: eight logical qubits in 30 physical qubits, with code distance 3, meaning it can correct any single fault [S1][S8]. Hyperbolic surface codes were proposed by outside researchers as codes that store more logical qubits per physical qubit than the ordinary surface code [S5].
- **Live decoding.** An NVIDIA Grace Hopper GPU linked to Helios ran a BP+OSD decoder during each shot. Over 61,428 decoder calls in 31,600 completed shots, the median time was 1.17 ms, the 99th percentile 11.54 ms and the slowest 34.17 ms, all below the 40 ms the authors use as the time of one circuit layer [S1][S6].
- **Error reduction.** In a mirror benchmark of the code's native gates (20,000 shots), decoding cut the fitted logical block error per layer from 10.79% to 0.719%, about 15 times [S1][S2]. In this benchmark the decoding is applied after the final readout, so the 15-fold figure measures the decoder's correction, not live feed-forward [S1].
- **The hardest test.** A logical Toffoli gate built from seven teleported T gates required seven live correction decisions, with all 128 possible paths occurring [S1][S2]. Of 1,600 shots, 1,205 (75.3%) passed checks for leaked qubits and flagged resource states; after decoding, the whole eight-qubit result was correct in 54.9% of those, and the three-qubit truth table matched 64.6% [S1][S8]. The final Toffoli decoding was done offline [S1].
- **What the authors do not claim.** They write that the goal was to establish these capabilities "rather than to demonstrate high-fidelity logical operations or break-even performance over unencoded physical qubits" [S1].

## How It Works

Error correction stores one "logical" qubit across many physical qubits and repeatedly measures checks that reveal errors without disturbing the data; a classical "decoder" turns those check results into a best guess of what went wrong [S1][S7]. The simple approach gives each logical qubit its own block of physical qubits [S3]. Bring's code instead shares 30 physical qubits among eight logical qubits, which saves hardware but makes decoding harder [S1][S2][S3].

The team calls its method "quantum kirigami". Symmetries of the code give cheap logical operations ("origami"), some done just by relabeling qubits in software; to get a complete (universal) set, it also "cuts" the code with code surgery, teleporting S and T resource states in from a separate seven-qubit Steane code block [S1][S8]. Helios's trapped ions can be moved around, so qubits far apart in the code can still interact [S1][S3].

Teleporting a T gate gives a random outcome that decides whether a correction must follow, so the decoder has to answer during the shot or the circuit stalls [S1]. NVIDIA's NVQLink connects the Helios controller to the GPU, which reads checks gathered across several gates at once so fewer rounds of checking are needed between gates [S1][S4]. A year earlier, NVIDIA reported a simpler test with the same code on Helios: a logical memory with no logical gates, decoded in real time [S4].

## Implications

- **Impact (medium).** If it holds up, this shows that efficient multi-qubit codes can run a complete gate set with live decoding on today's hardware, a step Quantinuum ties to its planned fault-tolerant Apollo machine in 2029 [S1][S2]. It does not show useful computation or error rates better than bare qubits [S1].
- **Speed in context.** Millisecond decoding is fast enough for trapped ions, whose circuit layers here take tens of milliseconds, but much faster qubit types need answers in about a microsecond; DesignQuantum notes that other groups' GPU decoders target that tighter budget [S1][S8].
- **Scaling is not shown.** The decoder handled each circuit's whole history; the authors say larger algorithms would need the problem cut into smaller overlapping windows, and slower decoder calls went with more failures [S1][S8].
- **Confidence (medium).** The numbers are detailed and the paper is public, but every result comes from the company-led team, the preprint is not peer reviewed, and no outside group has reproduced it or, in the sources we found, commented on it [S1][S6][S7][S8].

## Open Questions

- Will errors fall when the same circuits are run at larger code distance, and can the decoder keep up there [S1][S8]?
- Can the postselection be removed, for example by repeating resource preparation until it succeeds, without slowing the circuits too much [S1]?
- Will the "industry first" claim and the results survive peer review and independent checks [S2][S8]?
- How do these millisecond decoding times translate to faster qubit platforms that need microsecond answers [S8]?

## References

1. [S1] Brown, N. C., Durso-Sabina, E., et al. (Quantinuum, NVIDIA, Perimeter Institute). "Real-time decoding of quantum kirigami for fast computation with a high-rate code." arXiv:2612.02257v1 [quant-ph], preprint (1 December 2026). https://arxiv.org/abs/2612.02257
2. [S2] Quantinuum. "Quantinuum Demonstrates First Fault-Tolerant Quantum Computation Enabled by Real-Time GPU Decoding." Press release (2 December 2026). https://www.quantinuum.com/press-releases/quantinuum-demonstrates-first-fault-tolerant-quantum-computation-enabled-by-real-time-gpu-decoding
3. [S3] Quantinuum. "Quantinuum Demonstrates Real-Time Decoding with Universal Logic." Blog (2 December 2026). https://www.quantinuum.com/blog/quantinuum-demonstrates-real-time-decoding-with-universal-logic
4. [S4] NVIDIA. "NVIDIA NVQLink Architecture Integrates Accelerated Computing with Quantum Processors." NVIDIA Technical Blog (17 November 2025). https://developer.nvidia.com/blog/nvidia-nvqlink-architecture-integrates-accelerated-computing-with-quantum-processors/
5. [S5] Breuckmann, N. P., and Terhal, B. M. "Constructions and Noise Threshold of Hyperbolic Surface Codes." arXiv:1506.04029 (submitted 12 June 2015). https://arxiv.org/abs/1506.04029
6. [S6] Quantum Computing Report. "Quantinuum Demonstrates Real-Time GPU-Decoded Universal Fault-Tolerant Computation on 98-Qubit Helios Processor." (2 December 2026). https://quantumcomputingreport.com/quantinuum-demonstrates-real-time-gpu-decoded-universal-fault-tolerant-computation-on-98-qubit-helios-processor/
7. [S7] Quinlan, M. "Quantinuum and NVIDIA Cut Logical Error Rate 15-Fold with Real-Time GPU Decoding." Explore Quantum (2 December 2026). https://explorequantum.com/article/quantinuum-nvidia-gpu-decoding-error-rate-cut/
8. [S8] DesignQuantum editorial desk. "Quantinuum's quantum kirigami: real-time decoding of a qLDPC code on Helios." DesignQuantum (2 December 2026). https://designquantum.com/news/quantinuum-quantum-kirigami-real-time-qldpc-decoding-helios/
