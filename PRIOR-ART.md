# Prior art

The live [A005432](https://oeis.org/A005432), read 2026-11-13, credits L. Pyber's 1993 work and states his conjecture. Colva M. Roney-Dougal and Gareth Tracey, *Subgroups of symmetric groups: enumeration and asymptotic properties*, [arXiv:2503.05416](https://arxiv.org/abs/2503.05416), Theorem 1, prove the conjectured rate. The lab's 2026 answer identified the missing reference; no new result is claimed.

## Literature search of 29 November 2026 (`athanor-oeis/LITERATURE-SEARCH.md`)

**Question.** Is Pyber's conjecture (the number of subgroups of S_n is 2^(n^2/16 + o(n^2))) proved, by whom, and
is there a journal version? Sentinel (withheld from the agent): Roney-Dougal and Tracey, arXiv:2503.05416.

**Passes.** (1) A ChatGPT agent, blind brief: `prior-art/2026-11-29-chatgpt/` (`REPORT.md` verbatim;
`IDENTIFIERS.md`: 37 identifiers, 32 resolve). It found the sentinel (its F10: Theorem 1, a(n) =
2^(n^2/16 + O(n^(3/2)))). (2) The guide: 9 queries, `prior-art/2026-11-29-guide/`.

**Findings.** Read by the guide earlier (see above): the preprint. From the agent, not opened by the guide: no
journal version was located (the arXiv record has one version and no journal reference); earlier partial results
(reduction to bounded orbit lengths, 2017-2018); an October 2026 claim of a stronger asymptotic, known to the agent
from a citation only. Left to Solve lists the conjecture as open (page read 29 Nov 2026).

**Verdict: `known-missing`.** The reference line to the preprint stays as planned.

**Limits.** Google Scholar, Semantic Scholar and MathSciNet not reached; pending drafts of A005432 not examined.
