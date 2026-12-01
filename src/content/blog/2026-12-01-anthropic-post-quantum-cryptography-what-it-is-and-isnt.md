---
title: "Anthropic's paper on post quantum cryptography - what it is and isn't"
date: 2026-12-01 12:00:00
tags:
    - cryptography
    - post-quantum
    - anthropic
    - security
    - ml-kem
categories:
    - ai
featured_image: https://img.sglab.ioritro.com/image/7e5c9a80-eea7-4fee-aec0-fcf8fffb2a0f.webp
description: Anthropic published four lattice cryptography papers and a quantum algorithm against the math behind ML-KEM and ML-DSA. What it is, what it isn't, what it means, and how sure anyone can be this early.
---

## TL;DR

Anthropic released four papers on lattice cryptography on Nov 30, 2026. The big one is a quantum algorithm that solves some of the math problems behind ML-KEM and ML-DSA faster than anything known before, as the problem size grows. It does not break RSA, it does not break ML-KEM today, and it needs a quantum computer that doesn't exist. An independent group of 21 cryptographers says the cost against real parameters is "galactic". The story is still moving, so read this as a snapshot of Dec 1.

## A developing story

I'm writing this on Dec 1, 2026, about a day after the papers dropped. The proofs run to roughly 540 pages and independent cryptographers have only just started on them. NIST hasn't commented yet, as far as i can find. Some numbers and claims below come from the group that reviewed the work, not from my own checking, and i say so where it matters. If something here changes, i'll update the post and note the date at the bottom.

## What it is

Four theoretical papers, published on GitHub in a repo called formal-math, with a Lean 4 formalization of the proofs. Anthropic says the results were discovered by an unreleased internal Claude model, and AI models wrote the formal proofs.

The headline paper is titled "Galactic quasi-polynomial quantum algorithms for integral and module lattices". It describes a quantum algorithm that solves certain structured lattice problems, including some versions of Ring-LWE and Module-LWE, in quasi-polynomial time.

Those two problems are the hardness assumption under ML-KEM (FIPS 203, key exchange) and ML-DSA (FIPS 204, signatures). NIST finalized both in August 2024. They're the algorithms the world is moving to so that encrypted traffic survives a future quantum computer.

The other three papers go the opposite direction. They strengthen the case for *unstructured* lattices, by tying their security to well-studied worst-case problems. So the release is one attack on the structured kind and three results saying the unstructured kind looks sturdier than we thought.

![Map of which families of cryptography the result touches](https://img.sglab.ioritro.com/image/c7e734ca-49d4-4b35-a6a1-8f7ea1f63fc1.webp)

## What it isn't

- **It isn't an RSA break.** None of the four papers is about RSA. The weekend rumours said otherwise, and they were wrong.
- **It isn't a break of ML-KEM or ML-DSA as deployed.** The authors say they tried to extend the method into a practical attack on deployed schemes and couldn't.
- **It isn't a classical attack.** It needs a large quantum computer. Anthropic reports no improvement to classical attacks on any mainstream lattice system.
- **It isn't an attack on all lattices.** It uses the extra algebraic structure that ML-KEM and ML-DSA add for efficiency. Unstructured lattices, per the reviewers, saw no quantum improvement.
- **It isn't a proof that P = NP**, or that "AI broke encryption". Which is what half of social media decided on Sunday.

![A 2D lattice with one secret point nudged off the grid](https://img.sglab.ioritro.com/image/7b5e6e6e-cab3-4ca7-a851-7a650de19182.webp)

## Explained technically

ML-KEM is built on Module-LWE. The attack targets search Module-LWE over power-of-two cyclotomic rings, which is the setting NIST standardized.

The repo's own statement of the main result: for every fixed rank, all sufficiently large power-of-two degrees n, and moduli above a polynomial bound, a quantum program solves search Module-LWE for almost all instances in time 2^(c · rank^8 · log²(n)). That's quasi-polynomial, n^(O(log n)), not the 2^(Ω(n)) that lattice security estimates assume.

![ML-KEM parameter sets sit at fixed n=256 and grow only in rank k](https://img.sglab.ioritro.com/image/1ed48e86-23d5-4036-ac23-61098c60a969.webp)

So why isn't ML-KEM dead? Three reasons, and they all come back to parameters.

1. **The constant and the exponent are huge.** The exponent has rank^8 in it. The README says plainly that the algorithms "are not practical for the parameter sets of ML-KEM and ML-DSA".
2. **The standards don't scale the way the speedup needs.** The attack's advantage shows up as the ring degree n grows. ML-KEM and ML-DSA keep n fixed at 256 and get higher security levels by raising the module rank k. The reviewers say that if the standards had been scaled by growing n, their quantum security would rise much more slowly than people believed. They weren't, so it doesn't bite.
3. **The cost is just too high at real sizes.** The review group says even 2^1000 quantum operations would fall far short of the attack's cost against the smallest sets, ML-KEM-512 and ML-DSA-44, and that comparison already favours the attacker.

The part that matters for the field is the asymptotics. Quantum security of structured lattices no longer looks like it grows with n the way everyone assumed, and the reviewers expect the attack to be improved. Asymptotic results are exactly how practical breaks usually begin. The open question is whether improvements can cut the cost enough to matter for the real standards, and nobody knows yet.

Worth knowing about the proofs: the Lean bundle states 132 main theorems and 190 further statements, checked with a tool called Comparator against Lean's kernel and a second independent kernel. Anthropic leaves it to readers to judge whether the formal statements faithfully match the papers. That's a real caveat, because a proof that checks a statement nobody meant is still a checked proof of the wrong thing.

## Explained for non-technical people

Picture a huge grid of dots, like graph paper, but with hundreds of dimensions instead of two. Someone hides a secret by picking a point and nudging it off the grid a tiny bit. Finding the nearest grid point is easy in two dimensions. In hundreds of dimensions it becomes insanely hard, even for a quantum computer. Lattice cryptography is built on that.

To make it fast enough for your phone, the standards use a grid with a lot of repeating pattern in it. The pattern makes things efficient. It also gives a clever mathematician something to grab onto.

What Anthropic's model found is a way to use that pattern on a quantum computer. In theory the shortcut gets better and better as the grid gets bigger. But for the grid sizes actually used, running it would still cost more than the best attacks we already know, and those are already out of reach.

Think of finding a faster route between two cities that only becomes faster if the cities were the size of galaxies. Real cities aren't. Mathematicians even use the word "galactic" for algorithms like that, and it's right there in the paper title.

The reason people still care: now we know the pattern *can* be exploited. The next question is whether someone makes the shortcut work at normal sizes.

## What it means for cryptography

- **Structured lattices lost some confidence.** Anthropic itself says it now has less long-term confidence in structured lattices, and calls this a limited signal that more weaknesses could be found. Scott Aaronson goes further and says Ring-LWE and Module-LWE can no longer be considered quantumly hard, assuming the result is correct. That's his read, not the review group's wording, and it's the stronger claim.
- **Unstructured lattices look better.** Three papers point that way. The reviewers call them meaningful evidence for unstructured-lattice systems. The trade-off is bigger keys, which is why NIST didn't pick them.
- **Diversify.** The review group wants NIST and others to standardize more public-key designs built on different math, even at some efficiency cost. HQC, Classic McEliece and SLH-DSA are the existing alternatives.
- **Don't pause the migration.** Everyone says this, Anthropic and the review group both. Delaying means relying longer on RSA and elliptic curves, which a quantum computer breaks with far fewer resources than this attack needs.
- **Use the highest level you can afford.** ML-KEM-1024 over ML-KEM-512, same for ML-DSA. Use hybrids, and build systems where one algorithm can be swapped quickly.
- **AI as a cryptanalysis tool is now a fact.** This is Anthropic's second result in four months. In July a Claude model found a key-recovery attack on HAWK-256, a signature candidate in NIST's process, and the HAWK team withdrew it the next day. The review group asked frontier labs to keep working with cryptographers and to share what they tried and what held up.

## What it means for regular people

For you, today: nothing to do. Banking, messaging and HTTPS aren't affected. Browsers and apps that use ML-KEM pair it with classical X25519 in a hybrid, so an attacker would have to break both.

![Hybrid key exchange combining X25519 and ML-KEM into session keys](https://img.sglab.ioritro.com/image/845cfc3b-1a45-462d-9c10-97650f4366a2.webp)

The honest footnote is that "hybrid" has limits. X25519 falls to a big enough quantum computer via Shor's algorithm. So the hybrid protects you if ML-KEM alone turns out to be weak, but it doesn't help if both end up broken by a quantum machine. That's the "harvest now, decrypt later" worry, where someone records traffic today and decrypts it years later. Nothing in this release makes that worry bigger for today's sizes, but it's why migration timelines and algorithm diversity matter. Also, not every website negotiates hybrid key exchange just because your browser supports it.

If you run systems rather than just use them, the job is the usual unglamorous one: know where your crypto is, be able to swap it, and stay on the migration schedule.

## How sure are we

| Claim | How sure | Why |
|---|---|---|
| Papers and Lean repo exist, and say the attack is impractical today | Very sure | It's on GitHub, you can read it |
| It doesn't break RSA | Very sure | Not what the papers are about |
| It's impractical against ML-KEM/ML-DSA as standardized | Fairly sure | Anthropic and a 21-member review group say so, and the review group got the papers on Nov 16. But it's their analysis, and they used AI models to help estimate the cost |
| The algorithm and proofs are correct | Probably, not settled | Lean checks the formal statements, and outside experts saw drafts. About 540 pages of proof have had one day of public scrutiny. Whether the formal statements match the papers is left to readers |
| It stays impractical | Nobody knows | The review group expects improvements. The question is how much they cut |

Two things about the sourcing. The review group, CIRG, is 21 academic and industry cryptographers acting in a personal capacity, with members from places like Stanford, MIT, EPFL and IBM Research. Independent of Anthropic, per their own statement, but not a standards body. And the press coverage mostly repeats the same two primary documents, so five articles saying the same thing is one source, not five.

## Sources

Primary:

- Anthropic, lattices folder in the formal-math repo (four papers, Lean 4 proofs, README with limits): https://github.com/anthropics/formal-math/tree/main/lattices
- Cryptography Incident Review Group, Statement 1, initial assessment: https://cirg.org/statements/1/ (see note below)
- Cryptography Incident Review Group, member list: https://cirg.org/
- NIST FIPS 203, ML-KEM: https://csrc.nist.gov/pubs/fips/203/final
- NIST FIPS 204, ML-DSA: https://csrc.nist.gov/pubs/fips/204/final
- Anthropic announcement on X: https://x.com/AnthropicAI/status/2127538548119339339
- Anthropic, earlier work on cryptographic weaknesses (July 2026): https://www.anthropic.com/research/discovering-cryptographic-weaknesses

Reporting and commentary:

- The Hacker News, "Claude AI Finds Quantum Attack on ML-KEM and ML-DSA Math, but It Is Far From Practical": https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html
- Cyber Kendra, "Anthropic Lattice Papers: Quantum Attack on ML-KEM Math": https://www.cyberkendra.com/2026/12/anthropic-lattice-papers-quantum-attack-ml-kem.html
- AP News, "Anthropic says it found a theoretical way to crack encryption that protects the internet": https://apnews.com/article/anthropic-encryption-cryptography-lattice-88c9148acb39fb23fc344f0f53cd1596
- Scientific American, "Anthropic AI challenges the math behind quantum-safe encryption": https://www.scientificamerican.com/article/anthropic-ai-challenges-the-math-behind-quantum-safe-encryption/
- explainx.ai, "Anthropic Lattice Crypto: GitHub Papers + CIRG Verdict": https://explainx.ai/blog/anthropic-lattice-papers-lean-formal-math-github-november-2026
- Scott Aaronson, "Now It Can Be Told" (written before the release, assumes the result is correct): https://scottaaronson.blog/?p=10405

*Last updated Dec 1, 2026. Developing story, this post will change.*
