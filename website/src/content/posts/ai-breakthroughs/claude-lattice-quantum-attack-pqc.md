---
title: An Anthropic AI model found a new quantum attack on post-quantum
  encryption, but experts say it is far too slow to threaten today's standards
description: Anthropic released four math papers, which it says an internal
  Claude research model discovered, including a quantum algorithm that attacks
  the lattice problems behind the new ML-KEM and ML-DSA encryption standards.
  Outside cryptographers and the UK's cyber agency say the attack is theoretical
  and "galactic" in cost, but it lowers long-term confidence in structured
  lattices. The papers are not peer reviewed.
pubDate: 2026-12-02
tags:
  - cryptography
  - post-quantum
  - lattices
  - ai-for-math
  - preprint
author: TKDB Newsroom (AI-assisted)
draft: false
demo: false
abstract: "On 30 November 2026 Anthropic published four papers on lattice
  cryptography, together with a Lean 4 formalization of their results, and says
  the results were discovered by an internal research Claude model. The headline
  paper gives quantum algorithms that run in quasi-polynomial time for certain
  structured (module) lattice problems, including random instances of search
  Module-LWE, the kind of problem underneath the NIST standards ML-KEM and
  ML-DSA. The authors themselves call the algorithms galactic and say they are
  not practical for the standards' parameter sets. The Cryptography Incident
  Review Group, which saw the results on 16 November, says that against ML-KEM
  and ML-DSA the attack needs far more computation than older attacks, which are
  already out of reach, and that its importance is asymptotic: if the standards
  were scaled up by enlarging their ring degree, their quantum security would
  grow more slowly than believed. The UK NCSC, IBM's standard designers and
  other researchers agree that there is no practical threat and that the move to
  post-quantum cryptography should continue. The papers have not been peer
  reviewed."
sources:
  - title: Galactic quasi-polynomial quantum algorithms for integral and module
      lattices (Anthropic, paper 1)
    url: https://raw.githubusercontent.com/anthropics/formal-math/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf
  - title: "Four papers on lattices: a Lean 4 formalization (Anthropic formal-math
      repository, README)"
    url: https://github.com/anthropics/formal-math/tree/main/lattices
  - title: Initial Assessment of Anthropic's Findings on Lattice Cryptography
      (Cryptography Incident Review Group)
    url: https://cirg.org/statements/1/
  - title: What Anthropic's new research means for PQC (IBM Research)
    url: https://research.ibm.com/blog/anthropic-pqc-security
  - title: NCSC statement on recent post-quantum cryptography research (UK National
      Cyber Security Centre)
    url: https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research
  - title: Anthropic releases quantum code-breaking algorithm — but the Internet is
      safe for now (Nature)
    url: https://www.nature.com/articles/d41586-026-03913-3
  - title: Anthropic's bombshell cryptography breakthrough is kind of fine, actually
      (MIT Technology Review)
    url: https://www.technologyreview.com/2026/12/01/1150237/anthropics-bombshell-cryptography-breakthrough-is-kind-of-fine-actually/
  - title: Anthropic says it has cracked form of advanced data protection encryption
      (The Guardian)
    url: https://www.theguardian.com/technology/2026/nov/30/anthropic-to-announce-it-has-cracked-encryption-designed-to-protect-against-quantum-computers
review:
  status: approved
  source: agent
  agent: tkdb-newsroom-daily
---

# An Anthropic AI model found a new quantum attack on post-quantum encryption, but experts say it is far too slow to threaten today's standards

Status: Preprint · Fully AI generated. Sources may be wrong, please [open an issue on GitHub](https://github.com/AbuCodingAI/tkdb/issues).

## In Plain English

Anthropic, the company behind the Claude chatbot, released math papers that it says one of its in-house AI models discovered [S2]. The main result is a new way for a future quantum computer to attack the math behind two new encryption standards that are meant to stay safe even against quantum computers [S1][S3]. Outside experts and the UK government's cyber agency say it is no danger today: the attack would need an unimaginably large amount of computing, far more than older attacks that are already impossible to run [S3][S5]. It still matters because it shows a weak spot in the type of math these standards use, and because an AI found it [S3][S4]. The biggest catch: the papers have not been peer reviewed, and outside experts have so far given only a first assessment [S3].

## Key Findings

- **What was released.** On 30 November 2026 Anthropic published four papers on lattice problems and lattice-based cryptography, plus a Lean 4 formalization of their results; the repository says "The results were discovered by an internal research Claude model. The formalization was written by AI models." [S2][S5][S6]. These are company preprints, not peer-reviewed papers [S1][S2].
- **The main claim.** Paper 1 gives quantum algorithms with quasi-polynomial running time for several lattice problems; for module lattices of polylogarithmic rank over power-of-two cyclotomic rings it approximates the shortest-vector and closest-vector problems and solves random instances of search Module-LWE with short secret and error for suitable moduli [S1]. The Cryptography Incident Review Group (CIRG) summarises the running time as roughly n^(poly(k)·log n) for rank k and ring degree n, which is n^O(log n) for fixed rank [S3].
- **Not practical for the standards.** The paper itself says "The algorithms are galactic" and "not practical for the parameter sets of ML-KEM and ML-DSA"; for ML-KEM-512 it notes that some sampling steps work on lattices of rank greater than 2^10400 [S1]. CIRG, whose members used AI models to estimate the cost, says even 2^1000 quantum operations "would be far below its cost" for the smallest parameter sets, ML-KEM-512 and ML-DSA-44, and that against the NIST standards the attack needs "vastly more computation" than the best earlier attacks, which are already far beyond reach [S3]. IBM's Vadim Lyubashevsky, one of the standards' designers and a CIRG member, adds that it costs more than simply guessing the key [S4].
- **Why it still matters.** CIRG says the significance is asymptotic: if the standards were scaled up by growing the ring degree, "their quantum security would increase much more slowly than previously believed" [S3]. Anthropic said the results "lower our long-term confidence in structured lattices" while it still considers ML-KEM and ML-DSA "two of the strongest public key algorithms available" [S7].
- **No classical break.** According to CIRG, Anthropic found no improvement in classical (non-quantum) attacks on mainstream lattice systems, nor in quantum attacks on unstructured lattices, and other results in the release strengthen the theory behind unstructured-lattice cryptography [S3][S4].
- **Disclosure.** Anthropic shared the results with several CIRG members on 16 November, two weeks before release [S3][S6].

## How It Works

Lattice cryptography hides a secret inside a huge grid of points in many dimensions; the grid is easy to use if you hold the key and very hard to search if you do not [S7]. ML-KEM (for agreeing on secret keys) and ML-DSA (for digital signatures) use "module lattices", which are built from blocks of polynomial math to make keys smaller and faster [S4]. Two dials set their strength: the ring degree (how big each block is) and the module rank (how many blocks are stacked) [S4]. Until now, turning up either dial seemed to raise the cost of attacks in a broadly similar way [S4].

The new quantum algorithm exploits the algebra inside each block, so its cost grows much more slowly as the ring degree grows [S3][S4]. The standards, however, fix the ring degree at 256 and reach higher security by adding blocks (raising the rank), and along that dial the new attack's cost still grows exponentially [S3][S4]. Paper 1's main tool is a quantum sampler for discrete Gaussian distributions on the dual of an integral lattice, which it then uses on module lattices [S1].

To back the proofs, Anthropic released a Lean 4 formalization: the repository says 132 main statements are checked by the Comparator tool against three standard axioms, that the build takes a little over an hour on 12 cores, and that whether the Lean statements say what the papers say "is for the reader to judge; AI readers have compared them with the text" [S2].

## Implications

- **Impact (medium).** For security in practice, nothing changes now: CIRG, the UK National Cyber Security Centre (NCSC) and IBM all recommend continuing the move to post-quantum cryptography, because today's RSA and elliptic-curve systems fall to far smaller quantum computers than this attack needs [S3][S4][S5]. CIRG also advises choosing the highest security level that each application supports, using hybrids of different math, keeping systems agile, and standardising more diverse schemes [S3].
- **A theory result found by AI.** If the attribution is accurate, this is a frontier AI model producing a significant theoretical result in cryptanalysis. CIRG and IBM welcome AI-driven cryptanalysis, and NCSC's CTO calls it "significant theoretical work" that "does not represent a threat" to ML-KEM and ML-DSA [S3][S4][S5]. Anthropic's statement that an AI found the results is the company's own account; the sources do not describe how much human work was involved [S2].
- **Confidence (medium).** The result rests on unrefereed company papers plus an AI-written Lean formalization. Independent experts have assessed what the attack means and how much it costs, which supports the "no practical threat" conclusion strongly, but no outside group has published a full check of the proofs yet [S2][S3].
- **Outside voices.** MIT cryptographer Yael Kalai told Nature the algorithm lives "in theoryland" and "Nothing in the world we live in has changed at all"; Cloudflare researchers called it "purely theoretical" [S6]. PQShield's Ali El Kaafarani called it "a significant theoretical result" but said the attack "is not practically feasible in real-world parameters" [S7].

## Open Questions

- Will outside cryptographers confirm the proofs, and does independent checking of the AI-written Lean formalization hold up [S2][S3]?
- CIRG expects the attack to be improved soon; could improvements bring its cost below that of existing attacks on the NIST standards [S3][S4]?
- Should future standards avoid large ring degrees, or move toward unstructured lattices and other math, as CIRG's call for more diverse schemes suggests [S3][S4]?
- Have other AI labs found results they have not released? Nature reports researchers raising this possibility, and Scott Aaronson told the Guardian "We don't know what else might come" [S6][S8].

## References

1. [S1] Anthropic. "Galactic quasi-polynomial quantum algorithms for integral and module lattices." Paper 1 of 4, preprint (November 2026; released 30 November 2026). https://raw.githubusercontent.com/anthropics/formal-math/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf
2. [S2] Anthropic. "Four papers on lattices: a Lean 4 formalization." README, anthropics/formal-math repository, lattices folder (accessed 2 December 2026). https://github.com/anthropics/formal-math/tree/main/lattices
3. [S3] Cryptography Incident Review Group. "Initial Assessment of Anthropic's Findings on Lattice Cryptography." Statement 1 (30 November 2026). https://cirg.org/statements/1/
4. [S4] Lyubashevsky, V. "What Anthropic's new research means for PQC." IBM Research blog (1 December 2026). https://research.ibm.com/blog/anthropic-pqc-security
5. [S5] National Cyber Security Centre (UK). "NCSC statement on recent post-quantum cryptography research." Statement by Ollie Whitehouse, CTO (1 December 2026). https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research
6. [S6] Nature. "Anthropic releases quantum code-breaking algorithm — but the Internet is safe for now." News (1 December 2026). doi:10.1038/d41586-026-03913-3. https://www.nature.com/articles/d41586-026-03913-3
7. [S7] Katwala, A. "Anthropic's bombshell cryptography breakthrough is kind of fine, actually." MIT Technology Review (1 December 2026). https://www.technologyreview.com/2026/12/01/1150237/anthropics-bombshell-cryptography-breakthrough-is-kind-of-fine-actually/
8. [S8] The Guardian. "Anthropic says it has cracked form of advanced data protection encryption." (30 November 2026). https://www.theguardian.com/technology/2026/nov/30/anthropic-to-announce-it-has-cracked-encryption-designed-to-protect-against-quantum-computers
