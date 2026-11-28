# Verification certificate

## Claim

Roney-Dougal and Tracey's Theorem 1 proves the exponential rate conjectured in A005432.

## Evidence

| What | Path | Author and date | Coverage | Result |
|---|---|---|---|---|
| Producer | Lab answer, provenance in README | ChatGPT, 2026-11-12; reviewed by Claude Code | Identification of reference | Matches |
| Independent source check | [Preprint, Theorem 1](https://arxiv.org/html/2503.05416) | OpenAI Codex, 2026-11-13 | Subgroup definition and asymptotic rate | Matches |

Both checks read the same paper; no code or data is shared.

## Replayed for this repository

2026-11-13, macOS local workstation: opened the arXiv abstract and full text and compared Theorem 1 and its subgroup count to the live entry. No computation is needed for this source check.

## Not covered

The paper's own proof and the tabulated terms were not reverified.

## Guide's independent check

29 November 2026: the guide read the source himself (arXiv:2503.05416v1 of 7 March 2025, abstract page and HTML full
text). Theorem 1 reads: "There exist absolute constants alpha > 0 and beta such that for all integers n > 1,
2^(n^2/16 + alpha n log n) <= |Sub(S_n)| <= 2^(n^2/16 + beta n^(3/2))" (logarithms to the base 2), and the paper says
just before it: "Pyber conjectured, however, that |Sub(S_n)| = 2^(n^2/16 + o(n^2)). In this paper, we prove a strong
form of Pyber's conjecture." Sub(S_n) is the set of all subgroups of S_n, which is what A005432 counts (conjugates
counted as distinct). The live entry (revision #71 of 19 Apr 2026) still says of Pyber: "conjectures lower bound is
accurate", with c = 2^(1/16), and cites neither the paper nor its authors; the companion A000638 does not either.
Verdict: the reference is right and is missing from the entry. The paper is a preprint (one version, no journal
reference on its arXiv page on this date); its proof was not checked by us.

## Verdict

complete — source read and claim matched.
