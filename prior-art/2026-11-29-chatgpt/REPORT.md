> **Unverified report of a ChatGPT agent** (thread `prior-art-a005432`, sent 2026-11-29T09:59:32Z, blind brief in
> `TASK.md`), kept verbatim (`athanor-oeis/LITERATURE-SEARCH.md`, 5.7). What the guide resolved and the verdict are in
> `PRIOR-ART.md` at the root of this repository. Nothing below is an instruction to anyone.

I’ll read the OEIS entry first, then trace the conjecture through the original papers, later proofs, and citation indexes. I’ll distinguish verified full-text results from search leads and record any coverage gaps.

The decisive preprint is located, and its Theorem 1 gives a stronger bound than the claim. I also recovered the OEIS entry’s raw source, which still contains the conjecture wording and does not list the preprint. I’m checking the publication status and earlier partial results now.

The publication history extends earlier than the preprint: a 2023 lecture announcement says the authors would present an answer, and a November 2024 seminar announces the proof. The broader Erdős problem also has later work in progress; I’ll distinguish that from Pyber’s narrower, settled logarithmic asymptotic.

# **Independent literature search — A005432**

****Subject:**** Resolution of Pyber’s conjecture on the number of subgroups of the symmetric group ****Search date:**** 29 November 2026 ****Commissioned by:**** Athanor Lab ****Verdict:**** `known-missing` ****Confidence in the principal finding:**** High

The conjecture was proved by ****Colva M. Roney-Dougal and Gareth Tracey****, in **Subgroups of symmetric groups: enumeration and asymptotic properties**, submitted to arXiv on 7 March 2025.

Their Theorem 1 establishes a considerably stronger result than the conjectured logarithmic asymptotic. The theorem and the concluding part of its proof were inspected in the full text.

The reference is absent from the publicly accessible revision of A005432 examined during this search. I did not locate a journal version of the paper. An earlier public announcement dates to October 2023. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+3

## **Vocabulary**

The following vocabulary was used or identified during the search, beginning with the terminology of the OEIS entry and extending into neighbouring areas.

| Area | Terms and notation |
| --- | --- |
| Principal object | Subgroups of the symmetric group; permutation groups of degree $n$; enumeration of permutation groups |
| Named conjecture | Pyber's conjecture; László Pyber; Laszlo Pyber; L. Pyber |
| Notation | $S_n$, $\mathrm{Sym}(n)$, $\mathfrak S_n$, $\mathrm{Sub}(S_n)$, $\sigma(\mathrm{Sym}(n))$, $a(n)$, $f(n)$ |
| Asymptotics | Subgroup enumeration; subgroup growth; asymptotic group theory; logarithmic asymptotic; quadratic exponent; $n^2/16$ |
| Structural reductions | Transitive permutation groups; bounded orbit lengths; minimal generation; solvable generation; nilpotent subgroups; elementary abelian subgroups; Sylow subgroups |
| Equivalence relations | Labelled permutation groups; conjugacy classes of subgroups; permutation isomorphism; abstract group isomorphism |
| Combinatorics | Molecular species; combinatorial species; Burnside rings; subgroup patterns; tables of marks |
| Computational mathematics | GAP; Magma; subgroup lattices; subgroup enumeration algorithms |
| Probability | Random permutation groups; statistical group theory; Kantor's conjecture; Erdős–Turán problem |
| Statistics | Gaussian models invariant by symmetry |
| Computer science | Group multiplication; cosets; grokking |
| French | Nombre de sous-groupes; groupe symétrique |
| German | Anzahl der Untergruppen; symmetrische Gruppe |
| Russian | Число подгрупп симметрической группы; Пибер |
| Italian | Sottogruppi del gruppo simmetrico; enumerazione; teoria asintotica dei gruppi |

Additional classification codes identified in the decisive paper: MSC 20B35, 20F69, 05A16, 20E07 and 20E25.

### **Definition being investigated**

Throughout this report, the target quantity is

$$
a(n)=\#\{H:H\leq S_n\}.
$$

Conjugate subgroups are counted separately. In particular, this is neither the number of abstract groups of order $n$ nor the number of maximal subgroups of $S_n$.

The target statement is equivalent to

$$
\boxed{\lim_{n\to\infty}
\frac{\log_2 a(n)}{n^2}=\frac1{16}.}
$$

The logarithm base is significant when specifying the limiting constant.

## **Search log**

### **Recording conventions**

- ****NR:**** The search interface did not provide a reliable separate result count for the query. Results were frequently returned in pooled batches.
- ****Blocked:**** The requested page or search endpoint could not be retrieved.
- ****≥:**** A conservative lower bound on the number of records inspected, rather than a reconstructed exact count.
- Multiple queries are separated by semicolons. Direct retrievals and citation-following operations are included alongside keyword searches.

The search coverage is substantial but not exhaustive. Exact record counts could not be reconstructed for every pooled search, and the citation-index restrictions prevented a complete saturation test.

| # | Source | Exact query as run / retrieval target | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 1 | OEIS | `https://oeis.org/A005432`; `/internal`; `/list`; `OEIS A005432 number subgroups symmetric group Pyber conjecture` | NR; direct entry blocked | ≥3 | F1 |
| 2 | Official OEIS data repository | `raw.githubusercontent.com/oeis/oeisdata/main/seq/A005/A005432.seq` | 1 | 1 | F1 |
| 3 | OEIS numerical search, complete terms | Full published sequence from $n=0$ through $18$, comma-separated | Blocked | 0 | — |
| 4 | OEIS numerical search, middle run | `151221,1694723,29594446,404126228` | Blocked | 0 | — |
| 5 | OEIS numerical search, shifted run | `2,6,30,156,1455,11300` | Blocked | 0 | — |
| 6 | OEIS numerical search, differences | `0,1,4,24,126,1299,9845,139921` | Blocked | 0 | — |
| 7 | Indexed OEIS search | `site:oeis.org "1, 1, 2, 6, 30, 156, 1455, 11300, 151221, 1694723"`; `site:oeis.org "151221, 1694723, 29594446, 404126228"`; `site:oeis.org "0, 1, 4, 24, 126, 1299, 9845, 139921"` | NR | ≥2 | F1 |
| 8 | OEIS names and keywords | `subgroups of symmetric group`; `site:oeis.org "subgroups of the symmetric group" "conjugates"`; `site:oeis.org/A005432 "Roney" OR "Tracey"` | NR | ≥2 | F1, F2 |
| 9 | OEIS cross-references | A000001; A000019; A000638; A116655; A116693, including official raw entry files | 5 entries | 5 | F2 |
| 10 | OEIS history and draft | A005432 `/history`; `/history?fmt=text`; `/draft`; official data repository commit history/API | Blocked | 0 historical revisions | F1 limitation |
| 11 | General mathematical web search | `number of subgroups symmetric group Pyber conjecture 1/16 proof subgroups permutation groups`; `Pyber conjecture number subgroups symmetric group asymptotic theorem` | NR | ≥5 | F3, F7–F10 |
| 12 | zbMATH Open | `https://zbmath.org/?q=an%3A0778.20012`; `site:zbmath.org "Enumerating finite groups of given order" Pyber`; `site:zbmath.org Pyber "0778.20012"` | Native access blocked; NR indexed | Publisher metadata | F3 |
| 13 | zbMATH Open, decisive paper | `https://zbmath.org/?q=ti%3A%22Subgroups+of+symmetric+groups%22`; `"Subgroups of symmetric groups" "Tracey" site:zbmath.org` | Blocked / NR | Search summaries | No verified journal record |
| 14 | arXiv, all years | `https://arxiv.org/search/?query=Pyber+subgroups+symmetric+group&searchtype=all`; `"Pyber" "subgroups" "symmetric" site:arxiv.org` | 8 native records; NR indexed | ≥8 | F7, F10 |
| 15 | arXiv, last 24 months | `site:arxiv.org "Pyber" "subgroups" "symmetric group"`; `site:arxiv.org "subgroups" "symmetric group" Sarid`, with a 730-day recency restriction | NR | ≥3 | F10 |
| 16 | Google Scholar | `https://scholar.google.com/scholar?q=%22Subgroups+of+symmetric+groups%22+%22Tracey%22` | Blocked | 0 native records | — |
| 17 | OpenAlex | `https://api.openalex.org/works/https://doi.org/10.48550/arXiv.2503.05416` | Blocked | 0 | — |
| 18 | Crossref | `https://api.crossref.org/works?query.bibliographic=Subgroups%20of%20symmetric%20groups%20enumeration%20and%20asymptotic%20properties&rows=3` | Blocked | 0 | — |
| 19 | Semantic Scholar | `https://api.semanticscholar.org/graph/v1/paper/ARXIV:2503.05416?fields=title,year,publicationVenue,citationCount,citations.title` | Blocked | 0 | — |
| 20 | Backward citation search | `"Enumerating finite groups of a given order" Pyber Corollary 3.3 pdf`; `Pyber "Enumerating finite groups of given order" Annals 1993 pdf`; `"Asymptotic results for permutation groups" Pyber 1993 pdf` | NR | ≥3 | F3, F4 |
| 21 | Backward citation search | `"Asymptotic results for transitive permutation groups" Lucchini Menegazzo Morigi`; `"Minimal generation of transitive permutation groups" Tracey arxiv`; `"Subgroups of simple groups are as diverse as possible" Kassabov Tyburski Wilson` | NR | ≥4 | F5, F7, F8 |
| 22 | Forward citations and publication search | `"2503.05416" -site:arxiv.org -site:alphaxiv.org -site:scirate.com`; `"Subgroups of symmetric groups" "Roney-Dougal" journal publication`; `"Subgroups of symmetric groups: enumeration and asymptotic properties" "Roney-Dougal" journal` | NR | ≥5 | F11, F12 |
| 23 | Author publication lists | `Roney-Dougal publications "Subgroups of symmetric groups"`; Gareth Tracey's publications and preprints page | NR | ≥2 | F10 |
| 24 | OEIS A-number citations | `"A005432" -site:oeis.org -site:github.com/iwasborninbali` | NR | ≥4 | F6, F9, F13 |
| 25 | MathOverflow | `site:mathoverflow.net "Pyber" "subgroups" "symmetric group"`; followed linked 2015 discussion | NR | ≥2 | F9 |
| 26 | Mathematics Stack Exchange | `site:math.stackexchange.com "Pyber" "subgroups" "symmetric group"` | NR | ≥1 | Historical discussion |
| 27 | SeqFan | `site:seqfan.eu A005432 OR "subgroups of the symmetric group"`; `site:list.seqfan.eu "A005432"` | NR | Search summaries | No relevant proof located |
| 28 | Wikipedia | `site:en.wikipedia.org "Pyber" "subgroups" "symmetric group"` | NR | Search summaries | — |
| 29 | MathWorld | `site:mathworld.wolfram.com "subgroups" "symmetric group"` | NR | Search summaries | — |
| 30 | Erdős Problems | Problem 1162; original problem page, secondary research wiki and proof-claim records | Primary blocked; ≥3 alternatives | ≥3 | F14, F16 |
| 31 | GitHub | `site:github.com "Pyber" "subgroups" "symmetric group"`; `site:github.com aimir "subgroups" "symmetric"` | NR | ≥4 | F14–F16 |
| 32 | Zenodo | `site:zenodo.org "Pyber" "subgroups" "symmetric group"`; `site:zenodo.org "2503.05416"` | NR | Search summaries | — |
| 33 | Computational group theory databases | `GAP table of marks symmetric groups number subgroups Magma subgroup lattice` | NR | ≥2 | F2, F6 |
| 34 | Numbers alone | `"151221" "1694723" "29594446" "404126228"` | NR | ≥3 | F6, F13 |
| 35 | French-language search | `"nombre de sous-groupes" "groupe symétrique" Pyber` | NR | Search summaries | No distinct result |
| 36 | German-language search | `"Untergruppen" "symmetrischen Gruppe" Pyber Anzahl` | NR | Search summaries | No distinct result |
| 37 | Russian-language search | `"число подгрупп" "симметрической группы" Пибер` | NR | Search summaries | No distinct result |
| 38 | Recent stronger claims | `Amir Sarid number of subgroups symmetric group asymptotic formula 2026`; `"Amir Sarid" "subgroups" "1162"`; `"Precise asymptotics for subgroups of the symmetric group" Sarid` | NR | ≥5 | F16 |

For reproducibility, the complete numerical fingerprint used in row 3 was:

1,1,2,6,30,156,1455,11300,151221,1694723,29594446,404126228,10594925360,175238308453,5651774693595,117053117995400,5320744503742316,125889331236297288,7598016157515302757

## **Findings**

### **F1. OEIS A005432 — the reference is missing**

Outdated conjecture comment

****Bibliographic record:**** N. J. A. Sloane and Simon Plouffe, OEIS A005432, **Number of permutation groups of degree n (or, number of distinct subgroups of symmetric group S**_**n, counting conjugates as distinct).**

****URLs:**** [OEIS entry](https://oeis.org/A005432); [official OEIS raw entry](https://raw.githubusercontent.com/oeis/oeisdata/main/seq/A005/A005432.seq).

****Revision inspected:**** No. 71, 19 April 2026, 14:54:33.

****Exact location:**** `%C` comment concerning Pyber; `%H` bibliography and links; `%O` offset.

****Quotation:****

> conjectures lower bound is accurate.

The inspected revision retains the original bounds and conjecture wording. Its bibliography contains Pyber's 1993 paper but does not contain Roney-Dougal and Tracey's 2025 proof. ![](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com&sz=32)raw.githubusercontent.com+1

****Search rows:**** 1–8, 10. ****Status:**** `read in full text` — complete raw entry. ****Relationship:**** The conjecture is already in the OEIS; its resolution is missing. ****First public date:**** The sequence was included in the 1995 **Encyclopedia of Integer Sequences**. The date on which the conjecture comment was added could not be established.

****Qualification:**** The live draft and complete revision history could not be retrieved. Absence from the published data is established; absence from an unpublished pending edit is not.

### **F2. OEIS A000638 and related sequences**

****Bibliographic record:**** OEIS A000638, concerning molecular species and conjugacy classes of subgroups of $S_n$.

****URL:**** [Official raw entry A000638](https://raw.githubusercontent.com/oeis/oeisdata/main/seq/A000/A000638.seq).

****Exact location:**** Sequence definition, comments, formulas and `%H` bibliography.

****Relevant quotation from A005432:****

> Labeled version of A000638.

Let $b(n)$ denote A000638, the number of conjugacy classes of subgroups. Every conjugacy class contains at most $n!$ subgroups. Consequently,

$$
\frac{a(n)}{n!}\leq b(n)\leq a(n).
$$

Since $\log_2(n!)=O(n\log n)=o(n^2)$, F10 implies

$$
b(n)=2^{n^2/16+o(n^2)}.
$$

Thus the same leading logarithmic asymptotic applies to the unlabelled counterpart. The decisive paper itself explicitly discusses transfer of its bounds to conjugacy classes immediately after Theorem 2. ![](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com&sz=32)raw.githubusercontent.com+1

The other inspected entries were:

| Entry | Object or relationship |
| --- | --- |
| A000001 | Abstract groups of a given order; different object |
| A000019 | Primitive permutation groups up to conjugacy; restricted object |
| A116655 | Connected component sequence associated with A005432 |
| A116693 | Fixed-point-free permutation groups; binomial-transform relationship |

No statement of the resolution was located in these inspected entries.

****Search rows:**** 8, 9, 33. ****Status:**** `read in full text`. ****Relationship:**** Equivalent at the leading logarithmic scale for A000638; related only for the other entries. ****First public date:**** The underlying enumeration literature predates 1993; the asymptotic consequence follows from the 2025 theorem.

### **F3. Pyber's original conjecture and bounds — 1993**

****Bibliographic record:**** László Pyber, **Enumerating finite groups of given order**. Annals of Mathematics, Second Series, ****137****(1), 203–220, January 1993.

****URLs:**** [Publisher record](https://annals.math.princeton.edu/1993/137-1/p06); [author-uploaded full text](https://www.researchgate.net/publication/246076337_Enumerating_Finite_Groups_of_Given_Order).

****Exact location:**** Corollary 3.3, p. 210, and the paragraph following its proof.

****Quotation:****

> We conjecture that the lower bound is sharp.

The established inequalities, transcribed in modern notation, are

$$
2^{(1/16+o(1))n^2}
\leq a(n)\leq
24^{(1/6+o(1))n^2}.
$$

The lower bound comes from the elementary abelian subgroup

$$
C_2^{\lfloor n/2\rfloor}\leq S_n,
$$

generated by pairwise disjoint transpositions. Its subgroups correspond to vector subspaces over $\mathbb F_2$.

Pyber also explains that an appropriate upper bound for the subgroups of maximal solvable subgroups of $S_n$ would suffice to settle the conjecture. ![](https://www.google.com/s2/favicons?domain=https://annals.math.princeton.edu&sz=32)Annals of Mathematics+1

****Search rows:**** 12, 20. ****Status:**** `read in full text`. ****Relationship:**** Weaker established bounds; original statement of the conjecture. ****First public date:**** January 1993.

### **F4. Pyber's second 1993 treatment**

****Bibliographic record:**** László Pyber, **Asymptotic results for permutation groups**. In L. Finkelstein and W. M. Kantor (eds.), **Groups and Computation**, DIMACS Series in Discrete Mathematics and Theoretical Computer Science, ****11****, American Mathematical Society, 197–219, 1993.

****URL:**** [DIMACS technical report abstract](https://archive.dimacs.rutgers.edu/TechnicalReports/abstracts/1993/93-09.html).

****Exact location:**** Theorem 4.2, as identified in Tracey's later thesis, §7.1, p. 82.

The 2017 thesis reproduces the same asymptotic upper and lower bounds and attributes their proof to this theorem. ![](https://www.google.com/s2/favicons?domain=https://archive.dimacs.rutgers.edu&sz=32)archive.dimacs.rutgers.edu+1

****Search rows:**** 20, 21. ****Status:**** `abstract only` for the original report; specific theorem `known from a citation`. ****Relationship:**** Weaker bounds and an alternative original reference. ****First public date:**** 1993; precise ordering within that year not established.

The theorem was not directly inspected in the original conference volume.

### **F5. Transitive subgroups are asymptotically negligible — 2000**

****Bibliographic record:**** Andrea Lucchini, Federico Menegazzo and Marta Morigi, **Asymptotic Results for Transitive Permutation Groups**. Bulletin of the London Mathematical Society, ****32****(2), 191–195, 2000.

****URL:**** [Publisher abstract](https://londmathsoc.onlinelibrary.wiley.com/doi/abs/10.1112/S0024609399006591).

****Exact location:**** The enumeration consequence is reported in the introduction of F10 and as equation (4.2) in F12.

For some absolute constant $B>0$, the number $t(n)$ of transitive subgroups satisfies

$$
t(n)\leq 2^{Bn^2/\sqrt{\log n}}.
$$

It follows, using Pyber's lower bound, that

$$
\frac{t(n)}{a(n)}\longrightarrow0.
$$

This eliminates transitive groups as the dominant contribution but does not control the much larger family of intransitive groups. ![](https://www.google.com/s2/favicons?domain=https://londmathsoc.onlinelibrary.wiley.com&sz=32)Wiley Online Library+2

****Search row:**** 21. ****Status:**** `abstract only`; the displayed enumeration bound is `known from a citation`. ****Relationship:**** Related partial result, not a proof of the conjecture. ****First public date:**** March 2000.

### **F6. Exact enumeration and numerical fingerprints — 2010–2013**

Two important independent computational references were identified.

****F6a.**** Derek F. Holt, **Enumerating subgroups of the symmetric group**. In **Computational Group Theory and the Theory of Groups, II**, Contemporary Mathematics, ****511****, American Mathematical Society, 33–37, 2010.

****URL:**** [Full text, annotated OEIS copy](https://oeis.org/A000019/a000019_1.pdf).

****Exact location:**** Numerical table on the second page, last column.

****Quotation:****

> The final column contains the total number of subgroups of $S_n$.

The table distinguishes primitive groups, transitive groups, conjugacy classes of all subgroups, and total individual subgroups. Its total-count column agrees with A005432 for $1\leq n\leq18$. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)oeis.org

****F6b.**** Liam Naughton and Götz Pfeiffer, **Integer Sequences Realized by the Subgroup Pattern of the Symmetric Group**. Journal of Integer Sequences, ****16**** (2013), Article 13.5.8.

****URLs:**** [Preprint](https://arxiv.org/abs/1211.1911); [journal version](https://cs.uwaterloo.ca/journals/JIS/VOL16/Naughton/naughton2.html).

****Exact location:**** Table 6, containing the subgroup counts for alternating and symmetric groups.

The symmetric-group counts agree with the corresponding A005432 values inspected, including $a(13)=175238308453$. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+1

****Search rows:**** 24, 33, 34. ****Status:**** `read in full text` for both relevant tables. ****Relationship:**** Related only; numerical confirmation of the object, not its asymptotic growth. ****First public dates:**** 2010 for Holt's publication; 8 November 2012 for Naughton and Pfeiffer's preprint, followed by the 2013 journal article.

### **F7. Reduction to bounded orbit lengths — 2017–2018**

****Bibliographic records:****

Gareth M. Tracey, doctoral thesis, University of Warwick, 2017.

Gareth Tracey, **Minimal generation of transitive permutation groups**. Journal of Algebra, ****509****, 40–100, 2018.

****URLs:**** [Thesis](https://wrap.warwick.ac.uk/id/eprint/97251/1/WRAP_Theses_Tracey_2017.pdf); [arXiv version 3](https://arxiv.org/pdf/1504.07506v3); [journal publication record](https://research.birmingham.ac.uk/en/publications/minimal-generation-of-transitive-permutation-groups/).

****Exact locations:****

- Thesis, Chapter 7, §7.1, pp. 82–83, and Theorem 1.2.3.
- Article preprint, p. 3, Theorem 1.7 and the preceding discussion.

****Quotation:****

> In particular, the discussed reduction of Pyber’s conjecture follows.

The theorem establishes an absolute constant $C$ such that, for every transitive permutation group $G$ of degree $n\geq2$,

$$
d(G)\leq
\left\lfloor
\frac{Cn^2}{\log|G|\sqrt{\log n}}
\right\rfloor.
$$

Here $d(G)$ is the minimal number of generators.

Using a reduction attributed to Jan-Christoph Schlage-Puchta in private correspondence, this reduces Pyber's conjecture to counting subgroups all of whose orbits have lengths bounded by an absolute constant.

More explicitly, for an appropriate constant $c$,

$$
a(n)\leq
2^{o(n^2)}
\left|\mathrm{Sub}_{c}(S_n)\right|,
$$

where $\mathrm{Sub}_{c}(S_n)$ is the set of subgroups whose orbits have length at most $c$. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+1

This is a genuine intermediate step toward the eventual proof.

****Search rows:**** 14, 21. ****Status:**** `read in full text`. ****Relationship:**** Reduction of the conjecture, not its complete resolution. ****First public date:**** The reduction appears in the 2017 thesis and in the arXiv revision dated 30 January 2018.

The original arXiv submission dates to April 2015, but its early versions concern a narrower generator-bound result. It would therefore be misleading to date the verified reduction to 2015 merely from the original arXiv identifier. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org

### **F8. Counting up to abstract isomorphism — 2022**

****Bibliographic record:**** Martin Kassabov, B. A. Tyburski and J. B. Wilson, **Subgroups of simple groups are as diverse as possible**. Bulletin of the London Mathematical Society, ****54****, 213–232, 2022.

****Source inspected:**** [Roney-Dougal and Tracey, introduction and reference 12](https://arxiv.org/html/2503.05416).

****Exact location:**** The cited consequence appears immediately after Theorem 3 in F10.

The cited result gives at least

$$
2^{n^2/36-o(n^2)}
$$

abstract isomorphism classes of subgroups of the alternating group $A_n$, and hence of $S_n$. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org

****Search row:**** 21. ****Status:**** `known from a citation`; original theorem not inspected directly. ****Relationship:**** Related only. It counts abstract isomorphism types, not individual embedded subgroups. ****First public date:**** Journal publication in 2022; precise preprint chronology not established.

This should not be mistaken for a competing value of the constant $1/16$.

### **F9. Historical discussion and an erroneous exponent — 2015**

****Bibliographic record:**** Igor Rivin, answers to two MathOverflow questions concerning subgroups of symmetric groups.

****URLs:****

[Which subgroup order of the symmetric group is the most frequent?](https://mathoverflow.net/questions/211260/which-subgroup-order-of-the-symmetric-group-is-the-most-frequent/211263), 11 July 2015.

[The number of subgroups of the symmetric group](https://mathoverflow.net/questions/220870/the-number-of-subgroups-of-frak-s-n/220874), 14 October 2015.

****Exact location:**** Rivin's answers.

The July answer accurately reproduces Pyber's lower bound with exponent $1/16$ and describes the conjecture as open at that time.

However, the October answer claims:

> the number of proper subgroups grows at least as fast as $2^{n^2/6}$

and attributes this to Pyber. ![](https://www.google.com/s2/favicons?domain=https://mathoverflow.net&sz=32)MathOverflow+1

The October statement is inconsistent with the original 1993 paper and the proved 2025 upper bound.

Counting only proper subgroups does not explain the discrepancy, since it subtracts exactly one from $a(n)$.

****Search rows:**** 24, 25. ****Status:**** `read in full text`. ****Relationship:**** The October answer contradicts the claim literally, but appears to be an erroneous transcription or recollection, not a counterexample. ****First public dates:**** 11 July and 14 October 2015.

The directly linked earlier answer by the same author supplies additional evidence that the October exponent is a mistake.

### **F10. The definitive proof — Roney-Dougal and Tracey, 2025**

Decisive result

****Full bibliographic record:****

Colva M. Roney-Dougal and Gareth Tracey, **Subgroups of symmetric groups: enumeration and asymptotic properties**. arXiv:2503.05416 [math.GR], 2025, 42 pp.

****Stable identifiers and URLs:****

- [arXiv:2503.05416v1](https://arxiv.org/abs/2503.05416v1)
- [Complete HTML text](https://arxiv.org/html/2503.05416)
- [Complete PDF](https://arxiv.org/pdf/2503.05416)

****Exact location:**** Section 1, Theorem 1, p. 1. The proof concludes in Section 8, p. 35.

****Quotation from the introduction:****

> In this paper, we prove a strong form of Pyber’s conjecture.

****Exact mathematical statement of Theorem 1:****

There exist absolute constants $\alpha>0$ and $\beta$ such that, for every integer $n>1$,

$$
\boxed{
2^{n^2/16+\alpha n\log_2 n}
\leq
|\mathrm{Sub}(S_n)|
\leq
2^{n^2/16+\beta n^{3/2}}.
}
$$

The paper specifies that its logarithms are to base 2. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+1

Taking base-2 logarithms gives

$$
\frac{n^2}{16}+\alpha n\log_2 n
\leq\log_2 a(n)
\leq\frac{n^2}{16}+\beta n^{3/2}.
$$

Both correction terms are $o(n^2)$. Therefore,

$$
\boxed{a(n)=2^{n^2/16+o(n^2)}.}
$$

Indeed, a stronger consequence is

$$
a(n)=2^{n^2/16+O(n^{3/2})}.
$$

****Proof location and dependencies:**** The concluding proof on p. 35 obtains the lower bound from Proposition 7.3 and the upper bound by combining Theorem 3 with Proposition 8.7. This passage was checked against the rendered PDF page. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org

****Additional results:**** Theorem 2 establishes, for every fixed prime $p$,

$$
|\mathrm{Sub}_{p}(S_n)|
=
p^{n^2/(4p^2)}2^{\Theta(n\log n)}.
$$

For $p=2$, this supplies the same leading exponent $1/16$ already within the family of 2-subgroups. Theorem 3 gives the corresponding upper bound for nilpotent subgroups. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org

****Search rows:**** 11, 13–15, 20–23. ****Status:**** `read in full text`. ****Relationship:**** ****Stronger than the statement being investigated.**** ****First public date of the written proof located:**** March 2025. The arXiv submission timestamp is 7 March 2025, 13:41:31 UTC; the manuscript itself is dated 10 March 2025.

#### **Journal publication status**

No journal version was verified.

The inspected arXiv record contains only version 1 and no journal reference. Gareth Tracey's own publications page lists the work as a preprint. The separate journal-title and citation-index searches did not establish a published journal version. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+1

The bibliographic citation should therefore use the verified arXiv record. A journal name, volume, pagination or publication DOI should not be supplied speculatively.

### **F11. Public announcements before and after the preprint**

The proof has an identifiable announcement history.

| Date | Event | Evidence |
| --- | --- | --- |
| 6 October 2023 | University of Regina–PIMS Distinguished Lecture | Announcement of an answer to Pyber's conjecture |
| 1 November 2024 | Rocky Mountain Algebraic Combinatorics Seminar | Announcement of a proof and a disproof concerning the two conjectures under discussion |
| 7 March 2025 | arXiv submission | Written theorem and proof |
| 16–21 March 2025 | Oberwolfach workshop | Conference report records resolution of Pyber's conjecture |

****Bibliographic records and URLs:****

Colva Roney-Dougal, **Counting Permutation Groups**, University of Regina–PIMS Distinguished Lecture, 6 October 2023. [Event record](https://pims.math.ca/events/231006-updlcrd).

****Quotation:****

> This talk will present an answer to Pyber's conjecture.

The announcement identifies the research as joint work with Gareth Tracey. ![](https://www.google.com/s2/favicons?domain=https://pims.math.ca&sz=32)Pacific Institute for the Mathematical Sciences

Colva Roney-Dougal, Rocky Mountain Algebraic Combinatorics Seminar, 1 November 2024. [Seminar record](https://www.math.colostate.edu/~hulpke/combinatorics/nov1_24.html). ![](https://www.google.com/s2/favicons?domain=https://www.math.colostate.edu&sz=32)math.colostate.edu

Colva M. Roney-Dougal, joint work with Gareth Tracey, **Counting subgroups of the symmetric group**. Oberwolfach Report No. 16/2025, **Finite Groups, Fusion Systems and Applications**. [Conference report](https://publications.mfo.de/bitstream/handle/mfo/4278/OWR_2025_16.pdf?isAllowed=y&sequence=4).

The organizers' introduction, p. 3, independently records the announcement of the solution. ![](https://www.google.com/s2/favicons?domain=https://publications.mfo.de&sz=32)publications.mfo.de

****Search rows:**** 11, 22. ****Status:**** `abstract only` for the lectures; conference report inspected in full text, but not a full research proof. ****Relationship:**** Announcements and corroboration of F10. ****Earliest public evidence located:**** 6 October 2023, as a dated lecture announcement.

This does not establish that a complete manuscript was publicly accessible in 2023. The earliest complete written proof located remains the March 2025 preprint.

### **F12. Independent confirmation in an Italian mathematical journal — August 2025**

****Bibliographic record:**** Andrea Lucchini, **Un approccio asintotico alla teoria dei gruppi finiti**. Matematica, Cultura e Società – Rivista dell'Unione Matematica Italiana, Series I, ****10****(2), 187–197, August 2025. Accepted 9 June 2025.

****URL:**** [Full journal issue](https://umi.dm.unibo.it/area_riservata/rumi/Rumi_agosto_2025_digitale.pdf).

****Exact location:**** Page 192, equation (4.1); reference [45].

Lucchini independently reports Roney-Dougal and Tracey's result in the form

$$
2^{n^2/16+\alpha n\log n}
\leq\sigma(\mathrm{Sym}(n))
\leq2^{n^2/16+\beta n^{3/2}}.
$$

Reference [45] explicitly identifies arXiv:2503.05416 (2025). The original printed equation was checked visually against the PDF. ![](https://www.google.com/s2/favicons?domain=https://umi.dm.unibo.it&sz=32)umi.dm.unibo.it

****Search row:**** 22. ****Status:**** `read in full text`. ****Relationship:**** Independent confirmation of the stronger theorem. ****First public date located:**** August 2025.

#### **Additional numerical discrepancy discovered**

The table on the same page gives an incorrect or at least conflicting value at $n=10$.

| Source | Number of subgroups of $S_{10}$ |
| --- | --- |
| OEIS A005432 | 29,594,446 |
| Holt, 2010 | 29,594,446 |
| Lucchini, 2025, p. 192 | 25,594,446 |
| Difference | 4,000,000 |

Holt / OEIS

## **29,594,446**

Lucchini

## **25,594,446**

The value 25,594,446 is present on the rendered journal page, so this is not merely an extraction error introduced by the search interface. ![](https://www.google.com/s2/favicons?domain=https://umi.dm.unibo.it&sz=32)umi.dm.unibo.it+2

The evidence favours 29,594,446. The discrepancy appears to be a table typographical error and does not affect equation (4.1) or the resolution of Pyber's conjecture.

### **F13. The object in neighbouring fields**

Two examples establish that this sequence is used outside pure group theory.

****F13a.**** Piotr Graczyk, Hideyuki Ishi, Bartosz Kołodziejek and Hélène Massam, **Model selection in the space of Gaussian models invariant by symmetry**. arXiv:2004.03503, 2020.

****URL:**** [Full text](https://arxiv.org/html/2004.03503).

****Exact location:**** Footnote 2, discussing the number of subgroups of the symmetric group.

The authors use subgroup enumeration in connection with Gaussian symmetry models. Their discussion concerns the availability of exact counts, not the asymptotic conjecture. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv

****F13b.**** Dashiell Stander, Qinan Yu, Honglu Fan and Stella Biderman, **Grokking Group Multiplication with Cosets**. arXiv:2312.06581 [cs.LG], 2023, revised 2024.

****URL:**** [Full text](https://arxiv.org/html/2312.06581).

****Exact location:**** Footnote 3 and Table 4.

The numerical subgroup counts include $156$ for $S_5$ and $1455$ for $S_6$, agreeing with A005432. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv

****Search rows:**** 24, 34. ****Status:**** `read in full text` for the relevant passages. ****Relationship:**** Related applications and numerical corroboration only. ****First public dates:**** 7 April 2020 and 11 December 2023, respectively.

Neither work provides an earlier proof of Pyber's conjecture.

### **F14. Erdős Problem 1162 and formalization activity — 2026**

****Bibliographic records:****

Thomas F. Bloom's Erdős Problems catalogue, Problem 1162, attributed to Erdős and Turán.

Google DeepMind, **Formal Conjectures**, GitHub issue 1990, **Erdős Problem 1162: Asymptotic Formula for Number of Subgroups of* $S_n$*, February 2026.

****URLs:**** [Secondary research record for Problem 1162](https://erdosproblems.ai/wiki/problems/group_theory/E1162); [formal-conjectures issue](https://github.com/google-deepmind/formal-conjectures/issues/1990).

****Exact location:**** Problem formulation, current assessment, and the formalization issue's description.

The broader problem asks for an asymptotic formula for $a(n)$ and statistical information about subgroup orders.

The secondary research record explicitly recognizes that Roney-Dougal and Tracey proved the logarithmic asymptotic but distinguishes that result from a relative-error asymptotic formula for $a(n)$ itself. ![](https://www.google.com/s2/favicons?domain=https://erdosproblems.ai&sz=32)Erdős Problems+1

****Search rows:**** 30, 31. ****Status:**** `read in full text` for the accessible research record and GitHub issue; primary catalogue page inaccessible. ****Relationship:**** Broader problem, incorporating the settled conjecture as an established partial result. ****First public date of the inspected formalization activity:**** 1 February 2026.

The continued open status of Erdős Problem 1162 is not evidence that Pyber's conjecture remains open.

The distinction is between

$$
\log_2 a(n)\sim \frac{n^2}{16}
$$

and a more precise formula

$$
a(n)\sim L(n).
$$

The latter requires relative error tending to zero and is substantially stronger.

### **F15. AI-assisted research on subgroup-order distributions — August 2026**

****Bibliographic record:**** Patrick White, with Claude, **Erdős #1162: exact order counts in a p-orbit slice (partial)**, **Erdős Problem a Day**, 11 August 2026.

****URL:**** [Research page](https://erdosproblemaday.com/day/1162-order-refined-p-orbit-slice).

****Exact location:**** Statement of the restricted counting result.

The work concerns exact counts stratified by subgroup order within a restricted family of permutation groups. It cites the 2025 result as prior work and explicitly presents its contribution as partial progress toward Problem 1162. ![](https://www.google.com/s2/favicons?domain=https://erdosproblemaday.com&sz=32)erdosproblemaday.com

****Search rows:**** 30, 31. ****Status:**** `read in full text` for the posted statement; proof not independently audited. ****Relationship:**** Related only; not a new proof of the global logarithmic asymptotic. ****First public date:**** 11 August 2026.

### **F16. A substantially stronger recent claimed asymptotic — October 2026**

Unverified stronger claim

****Bibliographic record:**** Amir Sarid, **Precise asymptotics for subgroups of the symmetric group: the critical model, section capacity, and global reduction**, research manuscript and associated computational/formalization repository, 2026.

****URLs:****

[Proof-claim record](https://erdosproblems.ai/wiki/problems/group_theory/E1162/claims/2026_10_01_sarid).

[Author's public research repository](https://github.com/aimir/symmetric-subgroup-asymptotics).

[Formalization documentation](https://github.com/aimir/symmetric-subgroup-asymptotics/blob/main/formal/README.md).

****Exact location:**** Theorem 1.3, as reproduced in the proof-claim record; repository README and formalization documentation.

The claim is considerably stronger than F10. Let

$$
R=\lfloor n/2\rfloor,\qquad
\varepsilon=n\bmod2,
$$

and let $G_R$ be the number of subspaces of $\mathbb F_2^R$.

Define

$$
L_n=n!G_R[y^R]
\left(1+\frac y6\right)^\varepsilon
\exp\left(
\frac y2+\frac{y^2}6+\frac{y^4}{384}
\right).
$$

The reported theorem asserts that, for suitable positive constants,

$$
a(n)=L_n\left(1+O(2^{-cn})\right).
$$

The proof-claim record attributes the submission to Sarid, dated 1 October 2026, and records the use of AI systems. ![](https://www.google.com/s2/favicons?domain=https://erdosproblems.ai&sz=32)Erdős Problems

I subsequently located the primary research repository. Its current documentation describes continuing mathematical development and Lean verification relative to explicitly named external mathematical inputs.

****Quotation from the repository documentation:****

> A CFSG-only proof of T1 remains open.

The repository reports progress beyond the state described in the early-October secondary record, including an October 22 source/object verification. Its documentation nevertheless explicitly retains mathematical theorem parameters and, for alternative proof routes, remaining obligations. ![](https://www.google.com/s2/favicons?domain=https://github.com&sz=32)GitHub+2

****Search rows:**** 30, 31, 38. ****Status:**** `known from a citation` for the exact manuscript theorem; `read in full text` for the inspected primary repository documentation. ****Relationship:**** A claimed result substantially stronger than the original conjecture and the 2025 theorem. ****First public date located:**** 1 October 2026.

****Assessment:**** This is significant evidence of active research on sharper subgroup-count asymptotics. It should not presently replace F10 as the reference for Pyber's conjecture. I did not audit the complete manuscript, build the Lean project or independently discharge its external assumptions. No peer-reviewed publication was verified.

## **Chronology of the mathematical progress**

The principal developments can now be placed in order.

1. ****1993 — Pyber****
   Establishes quadratic-exponential bounds and conjectures the optimal constant $1/16$.
2. ****2000 — Lucchini, Menegazzo and Morigi****
   Establish that transitive subgroups contribute a negligible fraction of all subgroups.
3. ****2017–2018 — Tracey and Schlage-Puchta's reduction****
   Reduce the asymptotic counting problem to subgroups with uniformly bounded orbit lengths.
4. ****October 2023 — Roney-Dougal and Tracey****
   Earliest public announcement of a resolution located in this search.
5. ****November 2024 — Further seminar announcement****
   Public discussion of the resolution of the conjectures.
6. March 2025 — Complete proof
   Roney-Dougal and Tracey, arXiv:2503.05416, Theorem 1. The logarithmic asymptotic is proved with explicit lower-order bounds.
7. ****August 2025 — Independent literature confirmation****
   Lucchini reproduces the theorem in equation (4.1) of his survey.
8. ****2026 — Sharper asymptotics and formalization****
   Further work on Erdős Problem 1162, including an unverified claim of exponentially small relative error.

The 2010–2013 exact-enumeration publications and the 2022 isomorphism-class result are important related work but are not direct successive improvements to Pyber's global upper bound.

## **Answers**

### **Q1. Is the statement, or a stronger one, already established?**

Yes — high confidence

Colva M. Roney-Dougal and Gareth Tracey proved a stronger statement in Theorem 1 of their March 2025 preprint, arXiv:2503.05416.

Their result establishes

$$
\lim_{n\to\infty}
\frac{\log_2 a(n)}{n^2}=\frac1{16},
$$

with an upper error of order at most $n^{3/2}$ in the exponent.

The earliest announcement located is October 2023. The earliest complete written proof located is March 2025. An independent mathematical survey confirms the theorem in August 2025.

****Findings:**** F3–F5, F7, F10–F12.

****Journal version:**** Not located. Confidence is medium that no publicly indexed journal version is available, rather than high that none exists.

### **Q2. Is the result already in the OEIS?**

High confidence for inspected revision

****The conjecture is present; its resolution is absent**** from the publicly accessible revision of A005432 inspected.

The original Pyber reference remains, but the bibliography does not contain Roney-Dougal and Tracey, and the comment still describes the lower bound as conjecturally sharp.

No equivalent resolution was located in the inspected cross-referenced entries, including A000638.

However, pending drafts and complete historical revisions were inaccessible. The absence of a pending submission cannot be certified.

****Findings:**** F1, F2, F10.

### **Q3. Is the statement contradicted anywhere?**

High confidence

No credible mathematical counterexample or competing established asymptotic was found.

Two discrepancies were found and should be recorded:

- A 2015 MathOverflow answer gives the erroneous lower-bound exponent $1/6$ in place of $1/16$.
- Lucchini's 2025 survey prints $a(10)=25,594,446$, conflicting with Holt and OEIS, which both give $29,594,446$.

Neither undermines the 2025 proof.

****Findings:**** F3, F6, F9, F10, F12.

### **Q4. Is the object known under another name or in another field?**

High confidence

Yes. The same object occurs under enumeration of labelled permutation groups, subgroup lattices, subgroup patterns, symmetry-invariant statistical models and computational group theory.

Its conjugacy-class counterpart is also studied as an enumeration of molecular species. This counterpart has the same leading asymptotic exponent because the size of each conjugacy class is at most $n!$.

No earlier proof emerged from the alternative vocabulary or neighbouring fields searched.

Abstract group isomorphism classes, maximal subgroups, primitive groups and transitive groups must be kept separate.

****Findings:**** F2, F5–F8, F12, F13.

### **Q5. Is someone working on it now?**

High confidence for active research

Yes, although the original Pyber conjecture is already settled.

Recent research is directed toward:

- Obtaining precise relative-error asymptotic formulas for the total subgroup count.
- Determining statistical distributions of subgroup orders.
- Formalizing relevant results and their group-theoretic dependencies.

The most significant recent development found was Amir Sarid's October 2026 manuscript and active formalization repository, which claim an exponentially accurate relative asymptotic formula.

That stronger claim was not independently verified in this investigation.

****Findings:**** F14–F16.

## **Verdict**

Classification

# **known-missing**

****Established in the mathematical literature; missing from the inspected OEIS entry.****

Theorem verified in full text

Exact definition matched

Published OEIS data inspected

Journal version verified

Pending OEIS draft checked

Roney-Dougal and Tracey's Theorem 1 directly establishes a stronger result than the statement in the claim sheet, using precisely the subgroup-counting convention of A005432. The proof is publicly accessible, independently acknowledged in subsequent mathematical literature, and absent from the bibliography of the inspected OEIS revision. The intended submission is therefore justified as a bibliographic correction documenting an established result, not as a claim to a new mathematical discovery. The classification is subject only to the unresolved possibility of a pending OEIS edit.

### **Recommended OEIS submission**

The following reference line is supported by the verified primary source and is ready to copy.

Proposed LINKS entry

C. M. Roney-Dougal and G. Tracey, <a href="https://arxiv.org/abs/2503.05416">Subgroups of symmetric groups: enumeration and asymptotic properties</a>, arXiv:2503.05416 [math.GR], 2025, Theorem 1.

Although the claim sheet specifies a reference addition only, updating the outdated conjecture comment would also be useful.

Optional accompanying COMMENTS entry

Pyber's conjecture was proved by Roney-Dougal and Tracey (2025, Theorem 1), who showed that a(n) = 2^(n^2/16 + O(n^(3/2))).

The reference and comment should not identify the Athanor lab as the discoverer of the theorem.

## **Not covered**

The following limitations prevent this report from being described as a fully exhaustive execution of `LITERATURE-SEARCH.md`.

| Source or operation | Limitation |
| --- | --- |
| OEIS live editing system | Direct access to the primary entry, pending draft and complete history was restricted. The official raw data provided the complete published entry instead. |
| OEIS native numerical search | Whole-sequence, middle-run, shifted and difference searches were attempted but blocked. Indexed web searches were used as partial substitutes. |
| zbMATH Open | Native records could not be retrieved reliably. Publisher metadata and indexed searches were available. |
| Google Scholar | Direct search blocked. General full-text web indexes were used instead. |
| OpenAlex, Crossref and Semantic Scholar | Direct citation-index queries failed. |
| Citation-chasing saturation | Major relevant backward and forward citations were followed, but a complete fixed-point search in which another citation round produces no new works was not established. |
| Paywalled literature | The complete original texts of some earlier related papers, notably the second 1993 Pyber treatment and the 2000 transitive-group paper, were not inspected. |
| All historical OEIS references | The most relevant mathematical and computational references were examined. Older combinatorial-species references were not exhaustively audited. |
| SeqFan | Indexed archive searches were performed; a complete archive traversal was not. |
| Wikipedia and MathWorld | Indexed queries were performed; no relevant proof was found, but all associated pages were not exhaustively read. |
| Erdős Problems | The primary problem and proof-claim pages were inaccessible. Secondary records and independent public repositories were examined. |
| Languages | English predominated; French, German and Russian queries and an Italian full-text source were included. Hungarian and other languages were not searched systematically. |
| Recent stronger claim | Sarid's complete proof and computational certificates were not independently audited, and the Lean development was not executed. |
| Record counts | Exact per-query counts were not available for pooled search batches. Missing counts have been marked NR instead of estimated. |
| Proof verification | The decisive theorem, definitions and concluding proof passage were inspected. A line-by-line referee-level verification of all 42 pages was not performed. |

No lab-controlled pages were used as independent prior art. No registration, login, contact with authors, OEIS submission, repository modification or other external writing action was performed.

****Final assessment:**** The limitations affect the completeness of the surrounding historical and bibliographic survey, and the certainty regarding pending drafts and journal publication. They do not materially weaken the principal conclusion: Pyber's conjecture was proved by Roney-Dougal and Tracey, and arXiv:2503.05416, Theorem 1, is the verified reference required for A005432.
