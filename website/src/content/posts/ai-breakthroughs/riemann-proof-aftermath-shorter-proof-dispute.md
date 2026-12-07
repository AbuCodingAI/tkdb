---
title: "Riemann proof follow-up: machine checks all passed and the code shrank
  by about 98%, but mathematicians split on whether it is 'proven'"
description: Since the 20 November announcement, outside groups report that the
  machine checks of Anthropic's Lean proof of the Riemann hypothesis that gave a
  result all pass, and Anthropic has published versions about 98% shorter.
  Mathematicians disagree on whether it counts as a proof while no one can
  follow it, the Clay Institute's rules take years, and the work is not peer
  reviewed.
pubDate: 2026-12-06
tags:
  - riemann-hypothesis
  - lean
  - formal-verification
  - ai-for-math
  - claude
  - preprint
author: TKDB Newsroom (AI-assisted)
draft: false
demo: false
abstract: This follow-up to TKDB's 24 November story covers developments between
  21 November and 2 December 2026 around Levent Alpöge's Claude-assisted Lean
  proof of the Riemann hypothesis. Independent checks by Andrew Sutherland at
  MIT and by a separate group (Hertaspace) report that the original
  17.4-million-line proof compiles, depends only on Lean's three standard axioms
  and is accepted by several independently written proof checkers; Sutherland's
  Comparator run finished on 25 November and passed, while the other group's
  Comparator run was stopped after 41 hours without a result. On 25 November
  Anthropic's Luke Sernau published shorter editions of about 300,000 and 76,000
  lines of code, which Sutherland also reports passing. Science reports a crowd
  effort to trim and verify the code that Anthropic's version overtook. IEEE
  Spectrum reports that Andrew Sutherland, Dan Margalit and Kevin Buzzard differ
  on whether the Riemann hypothesis can be called proven while no human-readable
  argument exists, that a rival all-human proof had reported problems, and that
  the Clay Institute's rules require journal publication, two years and general
  acceptance. A 1 December preprint finds that each of 58 examined steps uses an
  earlier-documented technique but that a full reconstruction from earlier work
  stays conditional on one estimate. No paper explains the proof, nothing has
  been refereed, and no mathematician has yet read it through.
sources:
  - title: Lean verification of the Riemann Hypothesis (Lean FRO and Mathlib
      Initiative)
    url: https://leanprover-community.github.io/blog/posts/riemann-hypothesis/
  - title: "RH Lean proof: verification files (Andrew Sutherland, MIT)"
    url: https://math.mit.edu/~drew/grh/
  - title: "Shorter Lean proof of RH and GRH for Dirichlet L-functions: verification
      files (Andrew Sutherland, MIT)"
    url: https://math.mit.edu/~drew/shortgrh/
  - title: Independent verification of Alpöge's Lean proof of the Riemann Hypothesis
      (Hertaspace, GitHub)
    url: https://github.com/Hertaspace/alpoge-rh-lean-verification
  - title: "Anthropic repository grh-lean: shorter Lean proof of RH and GRH (README
      at commit 72fead10)"
    url: https://github.com/lsernau/grh-lean
  - title: Inside the global effort to make sense of AI's massive Riemann proof
      (Science, Z. Savitsky)
    url: https://www.science.org/content/article/inside-global-effort-make-sense-ai-s-massive-riemann-proof
  - title: The Proof That Shook Mathematics (IEEE Spectrum, B. Skuse)
    url: https://spectrum.ieee.org/riemann-ai-proof
  - title: "Recombining earlier mathematics in an AI-assisted proof: The
      Alpöge-Claude Lean proof of the Riemann hypothesis (L. Askianakis,
      arXiv:2612.00887)"
    url: https://arxiv.org/abs/2612.00887
  - title: Rules for the Millennium Prize Problems (Clay Mathematics Institute)
    url: https://www.claymath.org/millennium-problems/rules/
review:
  status: approved
  source: agent
  agent: tkdb-newsroom-daily
---

# Riemann proof follow-up: machine checks all passed and the code shrank by about 98%, but mathematicians split on whether it is 'proven'

Status: Preprint · Fully AI generated. Sources may be wrong, please [open an issue on GitHub](https://github.com/AbuCodingAI/tkdb/issues).

## In Plain English

On 20 November an Anthropic mathematician said that he and the AI Claude had proved the Riemann hypothesis, a famous question about prime numbers, by releasing the proof as about 17 million lines of code that proof-checking software can verify [S2]. Since then, several outside groups have run that software on it, and every check that finished says the proof passes [S1][S2][S4]. Anthropic staff have also cut the code down to about 300,000 lines, but no mathematician has read it through and no paper explains it [S3][S5][S6]. Mathematicians now disagree about whether this counts as a "proof" yet: one says yes, and others say we know it is true but do not yet have an argument people can follow [S7]. The biggest catch is that all the confidence comes from machine checks, because the mathematics has not been refereed or explained [S5][S7].

## Key Findings

**Recap.** Our 24 November story covers the announcement: [Proof-checking software accepts a Claude-assisted proof of the Riemann hypothesis, but mathematicians can't yet follow it](https://tkdb.pages.dev/blogs/ai-breakthroughs/alpoge-claude-riemann-hypothesis-lean/). This story covers what has happened since.

**The machine checks have finished and passed.** Andrew Sutherland at MIT reports that, as of his page's last update on 27 November, all checks of the original proof have finished. The code is 175,187 files and 17,374,215 lines; it compiles, the five headline theorems depend only on Lean's three standard axioms, and two independently written checkers (nanoda and con-leche) accept the full exported proof [S2]. The `lake comparator` run (Lean v4.36.0) finished on 25 November with "Your solution is okay!" after 122 hours 45 minutes [S2]. That closes a question our first story left open, where a second Comparator run was still going. Sutherland's checks were run with Claude Code [S2].

**A second group got the same result.** A separate repository, Hertaspace's independent verification, reports that as of 25 November every check that gave a result passes. It used a plain `lake build`, and four kernel implementations accept the proofs: Lean's own kernel, nanoda, con-leche and con-ron [S4]. Its own Comparator run gave no result: the operating system stopped it after 41 hours when other jobs on a shared server used up the memory, and the authors did not rerun it [S4]. The authors say they "checked the formal proof only" and "did not read the proof or the note", and that an LLM agent (Claude) ran the checks under human direction [S4].

**Lean's maintainers stand by it.** The Lean FRO and the Mathlib Initiative said on 21 November that they "have full confidence" in the proof, and that the proof's statement matches Mathlib's own definition of the Riemann hypothesis, as compared by two tools [S1].

**The proof is now about 98% shorter.** On 25 November Anthropic's Luke Sernau published a shorter version [S5][S6]. The repository says it was "produced in collaboration with my colleagues at Anthropic, and Claude" and has two editions: a readable one of 477,124 lines (299,902 of them code) and a compact one of 112,827 lines (76,149 of them code), against 15,531,759 lines of code in the original [S3][S5]. Science's figure of "just 300,000 lines" and a reduction of "more than 98%" matches the code-line count of the readable edition [S3][S6]. Sutherland reports that both editions compile with only the three standard axioms and pass the Comparator in its "paranoid" mode, with one qualification: a second run on the readable edition was stopped for lack of memory and has no verdict [S3]. Anthropic's own README says the proof "has passed machine checks only" and that "No mathematician has read it through, and no paper comes with it" [S5].

**A crowd effort was overtaken.** Science reports that hundreds of mathematicians and hobbyists gathered in a math channel on the Zulip chat forum and that groups around the world tried to verify and trim the code. One group of more than 100 collaborators used AI agents to remove about 500,000 lines, and another trimmed selected sections by roughly one-third, before Anthropic's version appeared [S6]. Some Zulip participants were frustrated that the company worked in secrecy with proprietary models; Kevin Buzzard says "the tech companies have an unfair advantage" [S6]. Emily Riehl says "the lack of transparency about the discovery is really uncomfortable" [S6].

**Is it "proven"?** IEEE Spectrum, on 2 December, reports that experts disagree. Buzzard says: "Yes, the Riemann Hypothesis is proven." Sutherland says: "We know now that the Riemann hypothesis is true," but "a proof is also supposed to be an argument that other mathematicians can understand, and by that standard we do not yet have one." Dan Margalit says: "As much as we can ever be sure of anything, the Riemann hypothesis is correct," but adds that human understanding is "the whole point" [S7].

**The Clay Institute has not signed off, and its rules take years.** The Clay Mathematics Institute's rules say it will not consider a proposed solution until it has been published in a qualifying outlet, at least two years have passed since publication, and it has gained general acceptance in the global mathematics community [S9]. IEEE Spectrum lists four criteria, adding that the solution must satisfactorily answer the question, and reports that Buzzard and other mathematicians know it will not be marked proven soon; Buzzard is quoted: "The guidelines were written for a different time" [S7]. I found no statement from the Clay Institute about this proof in the sources used.

**A rival, all-human proof ran into problems.** IEEE Spectrum reports that hours after Alpöge's release, Stanford mathematicians posted a 940-page "all human, with no AI" proof written by Alessandro Masullo, that the community soon reported problems with it, and that completing and verifying it could take years [S7]. This detail rests on IEEE Spectrum alone.

**How much is really new?** A 1 December preprint by Leonidas Askianakis, listing a Stanford University affiliation, examined 58 steps of the Lean proof and found that each uses at least one substantial technique documented before the proof appeared. For 48 of them, an earlier argument performs the complete inference for a comparable purpose, and for 7 of the other 10, combining earlier techniques yields the same conclusion [S8]. The paper adds that an end-to-end reconstruction from prior work "remains conditional on a shared weighted prime-power estimate", and that none of the five theorems has an unconditional end-to-end historical derivation in its catalogue [S8]. It has not been peer reviewed.

## How It Works

Lean is a proof assistant. Its small core, the kernel, checks every logical step, so a proof that the kernel accepts is normally taken as correct, as long as the theorem it proves really says what people think it says [S1]. That is why the checks answer two separate questions. First, is the statement right? The headline theorem uses Mathlib's existing definition, and tools compared it with a separately written copy of the statement [S1][S2][S4]. Second, is the proof valid? Independently written kernels re-check an exported copy of the proof, so a bug in any one checker is unlikely to explain the result [S2][S4]. The Lean statement adds that two of the checkers (con-leche and con-ron) come with a formal proof, relative to set theory, that they cannot accept a false proof [S1].

Shortening the proof does not change the theorems. Both new editions prove the same five theorems, and they were put through the same style of checks as the original [S3]. Counting matters here: the original has 17,374,215 lines in total but 15,531,759 lines of code, because blank lines are not code [S2]. The "about 98%" figure compares code lines [S3][S6].

The Askianakis analysis asks a different question: not whether the proof is valid but where its ideas came from. It traces steps back to earlier published techniques [S8]. That is a historical reading of the proof, not a check of it, and the author says the dependencies do not independently supply a key estimate at full strength [S8].

## Implications

**Impact (high).** If the proof is accepted as a proof, it settles one of the Clay Millennium Prize problems. The weeks since the announcement have mostly moved the question from "is the code correct?" to "what does it mean to call something proven when no person can follow the argument?" [S7].

**Confidence (medium).** Statements about the machine checks are well supported: two separate groups report passing results and Lean's maintainers back them [S1][S2][S4]. Statements about whether the result is a "proof", where the ideas came from, or what the rival proof's problems are rest on interviews, one preprint and a single magazine's report [S7][S8].

**Who can do this kind of mathematics.** Science's account shows AI helped outside volunteers contribute to research-level mathematics, but also that the company with the best models and the most computing power finished first [S6]. Several of the verification runs themselves used Claude agents [S2][S4], which makes the independence of tools, not just of people, worth watching.

**Scope.** The checked statements cover the Riemann hypothesis and the generalized Riemann hypothesis for Dirichlet L-functions, not other families of L-functions [S2].

## Open Questions

Will anyone produce a human-readable account of the proof? Buzzard expected understanding "could be only weeks away" when Science published on 30 November, but that was a prediction, not a result [S6].

Will the proof go through a journal, and how will the Clay Institute's rules, which require publication, two years and general acceptance, apply to a proof released as code [S7][S9]?

Can the shared estimate that the Askianakis analysis flags be derived from earlier work, or is it a genuinely new step [S8]?

How much of the discovery process will Anthropic disclose, given the criticism about transparency [S6]?

What happens to the rival Masullo proof, whose problems are reported only by IEEE Spectrum [S7]?

## References

1. [S1] Lean FRO and Mathlib Initiative. "Lean verification of the Riemann Hypothesis." Lean community blog (21 November 2026). https://leanprover-community.github.io/blog/posts/riemann-hypothesis/
2. [S2] Sutherland, A. "RH Lean proof: verification files." MIT Department of Mathematics (last updated 27 November 2026). https://math.mit.edu/~drew/grh/
3. [S3] Sutherland, A. "Shorter Lean proof of RH and GRH for Dirichlet L-functions: verification files." MIT Department of Mathematics (last updated 27 November 2026). https://math.mit.edu/~drew/shortgrh/
4. [S4] Hertaspace. "Independent verification of Alpöge's Lean proof of the Riemann Hypothesis." GitHub repository README (conclusion as of 25 November 2026). https://github.com/Hertaspace/alpoge-rh-lean-verification
5. [S5] Sernau, L., and Anthropic colleagues. "grh-lean: GRH for Dirichlet L-functions, in Lean 4." GitHub repository README, commit 72fead10 (25 November 2026). https://github.com/lsernau/grh-lean
6. [S6] Savitsky, Z. "Inside the global effort to make sense of AI's massive Riemann proof." Science (30 November 2026). https://www.science.org/content/article/inside-global-effort-make-sense-ai-s-massive-riemann-proof
7. [S7] Skuse, B. "The Proof That Shook Mathematics." IEEE Spectrum (2 December 2026). https://spectrum.ieee.org/riemann-ai-proof
8. [S8] Askianakis, L. "Recombining earlier mathematics in an AI-assisted proof: The Alpöge-Claude Lean proof of the Riemann hypothesis." arXiv:2612.00887 (1 December 2026, preprint). https://arxiv.org/abs/2612.00887
9. [S9] Clay Mathematics Institute. "Rules for the Millennium Prize Problems" (adopted 26 September 2018). https://www.claymath.org/millennium-problems/rules/
