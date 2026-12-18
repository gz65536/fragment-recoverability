# Reconstruction from Partial Evidence

## Comparison cost in synthetic jigsaw puzzles and finite-budget audits of multi-agent workflows

**Zhen Gao** · Version 0.4.1 · 18 December 2026 · preprint manuscript

### Evidence index

- [E01](#e01-pilot) **MEASURED**: One paired synthetic CPU pilot; 80 puzzles. The index cut edge-pair comparisons by 67.16% and verifier slot visits by 36.51%. The two candidate tables and placement-attempt counts matched in every pair. Not a real-document study or an estimate of production throughput.
- [E02](#e02-timing) **MEASURED**: Both methods returned 56 planted originals and 14 other compatible arrangements; 10 hit the placement limit. Across all 80 attempts the index took 775.392 ms versus 750.818 ms for the scan. No aggregate speedup and no measured recovery advantage. Ten budget stops are unresolved, not proven impossible.
- [T01](#t01-guarantee) **THEORETICAL**: For the specified finite static-history model, a valid deadline policy must leave only histories with a common target label at each reachable terminal leaf. Not a guarantee for asynchronous, noisy or real networks.
- [T02](#t02-grid) **THEORETICAL**: The square-grid puzzle embeds into a fragment constraint graph by a bijection between legal placements and compatible assignments. General graph structure can be richer. The mapping does not preserve runtime or imply that more evidence is recoverable.
- [P01](#p01-atp) **PROPOSED**: ATP-Teach specifies portable, authorized teaching records and held-out offline tests for capability recovery. No model training, provider call or deployment was run.
- [P02](#p02-p2p) **PROPOSED**: P2P Intelligence separates artifact stewardship, opt-in compute, restart authorization, and independent verification. Related public systems demonstrate components, not end-to-end recovery in this study.

### Abstract

What changes when a fixed canvas is cut into more pieces? Each fragment offers fewer boundary symbols, while the number of potential neighbours grows. We separate these effects in a synthetic square puzzle with visible frame marks, repeated patterns and missing symbols. We derive the expected work of a prefix index, prove that it preserves every feasible contact and bound the probability of recovering the original layout. Two explicit constructions show how different originals can generate identical observations.

In a single-host CPU pilot with 80 paired puzzles, the index reduced edge-pair checks by 67.16% and verifier slot visits by 36.51%. Both methods found 56 original layouts and 14 other feasible arrangements. Each reached the placement limit ten times. The index was faster on 43 of the 70 completed pairs, but its summed solve time across all attempts was 775.392 ms against 750.818 ms for the scan. The search made exactly the same number of placement attempts in each pair. This pilot establishes a reduction in comparison work. It leaves the effect on throughput unresolved.

We then ask whether an authorized auditor can determine one property of a partially observed workflow by a deadline. We give a decision-tree criterion for finite, static histories. In a four-history example, two receipts together decide the property even though each alone conveys zero information about it under a uniform prior. Removing one receipt makes a guarantee impossible.

We also propose a portable Adaptive Teaching Protocol (ATP-Teach) for authorized model capability recovery using versioned source material, adaptive exercises and independent evaluation. We situate it in a self-contained P2P Intelligence framework for authorized artifact, compute and teaching continuity. The integration is an experiment design, not a validated system.

> Evidence status. Sections 3–9 give model results. Sections 10–11.4 report one synthetic pilot. Sections 12–17.2 develop an audit model and unexecuted evaluation protocols. No real documents or operational traces enter the study.

### Keywords

Square edge matching, fragment size, partial observations, identifiability, exact recovery, finite decision trees, workflow provenance, cross-node data flows.

---

# 1. Two different recovery questions

### From a file to a decision

We separate three concerns: exact artifact recovery, what evidence an observer may see, and what actions that observer is currently authorized to take. The present study starts from a synthetic question. If a set of coloured pieces has been shuffled, how much work does it take to find a feasible arrangement, and what warrants calling that arrangement the original? The puzzle target is a permutation of visible labels. No erased value is a target.

The application is a defensive audit of partially observable cross-node data flows in multi-agent systems. An auditor may need to know whether a particular workflow used the same source twice. The full history can remain ambiguous even after that question has a definite answer. Possession of a record conveys no permission to act.

A handoff receipt adds information only if it distinguishes histories that the baseline evidence leaves unresolved. The audit comparison should therefore retain any equivalent progress in the baseline and vary the additional receipt separately, under a fixed disclosure budget. Section 17.2 defines the proposed coordination framework directly.

### Two directions of analysis

In the constructive direction we specify a particular algorithm, count which comparisons it avoids, and give a sufficient event for uniqueness. In the converse direction we exhibit different originals with identical observations, then bound the best possible chance of choosing the right one. These directions need not meet at a sharp threshold. They make different claims about different events.

For the workflow application we define a finite set of possible histories and ask an existence question over policies. The auditor chooses a policy first. A single policy must succeed for every admissible history. The horizon is measured in queries. Choosing a different policy after learning which history occurred would change the question.

> Scope. A low comparison count concerns an implementation. An indistinguishable pair concerns the evidence available to all permitted estimators. A finite deadline also constrains which evidence can be obtained.

---

# 2. What prior results establish

### Image similarity and local compatibility

Cho, Avidan and Freeman [3, §3 and p. 6] compared compatibility measures for square image patches. They also distinguished direct placement from neighbourhood accuracy. We retain that distinction but use exact symbol agreement where both sides are observed. The measure below counts oriented original contacts once each. It is not an implementation of their graphical model or their precise scoring convention.

Rivest [4] studied partial-match retrieval and prefix indexing. In this paper even stored words may have missing symbols. The proposed index enumerates compatible prefix buckets on both sides and verifies every survivor. The contribution here is the finite comparison under the two-sided erasure law.

### Three senses of difficulty

Demaine and Demaine [5, Theorem 3] prove NP-completeness for deciding whether a supplied collection of edge-coloured squares admits a matching square placement. Our generator always plants a valid layout. An existence oracle could answer yes on every generated instance without identifying any labelled tile. That hardness theorem gives no lower bound on our observed time.

Bordenave, Feige and Mossel [6, Theorem 1.1] study a random model with oriented edges. For a board of side $g$ and at least $g^{1+\varepsilon}$ uniformly sampled edge colours, their result includes high-probability reconstruction by an algorithm polynomial in $g$ for fixed positive $\varepsilon$.

Martinsson [7, Theorem 1.1] permits rotations. For at least $(2+\varepsilon)g$ jig types all solutions are similar with high probability in that model. Uniqueness up to global rotation follows when the number of types divided by $g$ tends to infinity. Similarity allows permutations of duplicates and rotations of symmetric pieces.

### Related benchmarks and the scope of the new question

ShredBench [19] evaluates reconstruction of fragmented documents by multimodal language models and studies the contribution of linguistic cues. dm-bench [20] already provides synthetic tear tiers, including missing pieces, and scores geometric placement and adjacency. The DARPA Shredder Challenge [21] already demonstrated deadline-based evaluation. We do not claim these components are new. The proposed extension jointly reports finite-budget recovery and correct abstention on controlled ambiguous inputs: hold evidence fixed when increasing compute, and hold compute fixed when adding one approved discriminating observation. A timeout, a certified ambiguity and an incorrect assertion are scored separately.

### Why the distinction matters

Our exterior marks are informative, centre colours distinguish individual tiles, and repeated patterns create dependence within a seam. Partial visibility permits compatibility without a fully observed joint. Substituting the number of possible words into a random-puzzle threshold would lose these assumptions. We instead derive finite bounds directly.

---

# 3. An explicit observation model

### Geometry and latent seams

Let $g \ge 4$ be the grid side, $N=g^2$ the number of tiles and $s \ge 4$ their side length. The canvas side is $gs$. Throughout, the canvas is a symbolic construction with constant-colour interiors. A tile carries a unique centre colour and four ordered sides. The $L=s-2$ noncorner positions on each internal side carry symbols from an alphabet of size $q \ge 2$. All exterior faces share one frame marker, which is always visible. Orientation is fixed. Opposite sides use the same physical order of slots.

There are $m=g(g-1)$ contacts per axis. Independently for each of the $2m$ seams, force the entire word to the common all-zero pattern with probability $\rho$. Otherwise choose its $L$ symbols independently and uniformly. An ordinary draw can also yield the all-zero word. The two sides of a true contact share this latent word.

Independently erase each half-side symbol with probability $\delta$. Erasure is visible as a wildcard. A pair is compatible if it has no disagreement at any jointly visible slot. No amount of missing evidence creates a positive equality observation. Compatibility with no shared observations is possible.

### What the estimator receives

Assign the $N$ distinct centre colours by a uniform random permutation independent of the words and masks. Shuffle the tiles independently once more for display. The estimator sees the visible tiles, frame marks, orientation and geometry. It may know the probability law. It cannot inspect the realized assignment, seed, latent labels or mask generation state.

The target is the row-major sequence of centre colours. Each logged layout uses indices into the displayed bag, equivalent to those distinct labels. Equivalent rotations are not allowed. A solution is feasible when its frame roles match and every internal contact is compatible. Feasibility need not identify the planted sequence.

> Two sizes change together at fixed canvas width. A smaller tile provides fewer slots per contact and creates more tiles. The pilot also holds tile size fixed and includes two within-grid comparisons to separate these effects.

---

# 4. An exact count for the verifier

### The two algorithms

Scan B compares every east side with each west side and every south side with each north side after dropping outer faces and self-pairs. Index I groups the receiving sides by the first $r$ observed slots, including wildcards, where $1 \le r \le L$. For a visible symbol the matching key slot can be that symbol or a wildcard. For an erased symbol it can be any of the $q+1$ possibilities. I queries their Cartesian product, excludes self-pairs and checks each survivor from slot one. Both stop a comparison at its first conflict.

### Theorem 1. Screening preserves the full table

Write $F=m^2-g(g-2)-m$. Define the probabilities

$$
\alpha=1-(1-\delta)^2(1-1/q), \qquad p_k=\rho^2+(1-\rho^2)\alpha^k.
$$

For completed tables, the deterministic verifier count for B, the mean verifier count for I and the mean number of retained directed contacts $J$ are

$$
C_B=2(m+F), \qquad E[C_I]=2(m+F p_r), \qquad E[J]=2(m+F p_L).
$$

Their final binary support tables coincide on every input. In particular, $C_I \le C_B$ for every completed pair.

### Proof

There are $m$ outgoing and $m$ incoming internal sides on either axis. Exactly $g(g-2)$ tiles have both. Remove their self-pairs, then remove the $m$ planted contacts to obtain $F$ nonplanted pairs per axis. Each nonplanted pair compares different latent seams. Both are forced with probability $\rho^2$. Otherwise, at least one is an independent uniform word. Conditional on those force states, each slot avoids an observed conflict with probability $\alpha$, independently over slots. Thus the first $k$ slots pass with probability $p_k$. Planted pairs always pass.

A receiving side belongs to one bucket. Exactly those sides compatible on the prefix are visited once. No full match can be pruned. Summing indicators proves the expressions without requiring independence between different pairs.

---

# 5. From comparisons to actual work

### Proposition 2. Slots and index overhead

A slot visit compares two aligned symbols, including a wildcard. Let $V_B$ and $V_I$ count visits by the pair verifier. Define $A(r)=r p_r+\sum_{r\le k<L}p_k$, with an empty sum equal to zero. Then

$$
E[V_B]=2[mL+F A(0)], \qquad E[V_I]=2[mL+F A(r)].
$$

A nonplanted pair reaches slot $k+1$ in B exactly when its first $k$ positions pass. In I it must also pass the first $r$. Hence its visit probability is $p_{\max(k,r)}$. Each planted pair costs $L$ visits in both arms. This proves the claim.

I inserts $2m$ keys. Each source prefix slot gives two choices if visible and $q+1$ otherwise. For an implementation probing even empty buckets, the expected number of probes is

$$
E[P_I]=2m[2+(q-1)\delta]^r.
$$

Let $h=2+(q-1)\delta$. For $r<L$, extending the prefix from $r$ to $r+1$ saves $2F(1-\rho^2)(1-\alpha)\alpha^r$ expected verifier calls and adds $2m h^r(h-1)$ expected probes. These differences follow by subtraction. The savings cannot increase while the added probes grow. In a model with fixed costs per call and probe, extend only when the weighted savings exceed the extra charge. Actual verification costs vary. Prefix extraction, memory access and key construction also consume time. This proxy cannot establish a faster runtime.

### Scaling and a sufficient uniqueness event

At fixed $q,r,\rho,\delta$ with positive $p_r$, both mean verifier counts grow quadratically in the tile count. Extending a side beyond the prefix leaves $E[C_I]$ unchanged at fixed $g$. It can still remove false contacts from the completed table. For $g=8$, $q=4$, $r=2$ and no erasures or forced repeats, increasing tile side from six to eight leaves 491 expected calls in both cases. Expected retained contacts fall from 135.6875 to 113.48046875. True contacts require more slot visits.

A false contact has probability $p_L$ of surviving. The probability of any false contact is at most $\min(1,2F p_L)$ by a union bound. Without one, the fixed frame and the true right and down contacts force the layout, starting at the unique top-left corner and following rows. This event suffices for uniqueness. The presence of a false contact need not imply another complete solution.

---

# 6. Two originals, one observation

### Proposition 3. A counterexample needs no stopwatch

Label the centres of a four-by-four board with sixteen distinct colours, shown as integers. Exchange the two interior colours 0 and 11 while leaving all other positions unchanged. The resulting originals differ. The observer receives the tiles in the same display order in both worlds.

| Row | Original A | Original B |
| --- | --- | --- |
| 1 | 8 · 13 · 4 · 2 | 8 · 13 · 4 · 2 |
| 2 | 14 · 0 · 7 · 6 | 14 · 11 · 7 · 6 |
| 3 | 3 · 5 · 11 · 1 | 3 · 5 · 0 · 1 |
| 4 | 9 · 15 · 10 · 12 | 9 · 15 · 10 · 12 |

### Construction A. Repetition alone

Make every internal word all zeros. Both exchanged tiles have four internal sides, the same visible boundary and distinct centres. Each centre remains attached to exactly the same visible sides after exchange. Sorting the two bags by centre colour therefore yields identical observations. Any common shuffle preserves equality.

### Construction B. Missing evidence alone

Choose $q=4$ and $L=3$. Assign words 000 through 113 in base four to the 24 seams, in row-major order of source tile, east before south. Erase all four half-sides of the two selected interior tiles only. Leave the neighbours' sides visible. Exchange the centre colours while keeping the latent seam field and the erasures at their original positions. The exposed neighbouring words still identify the positions' requirements, but neither masked centre can be assigned to one of the positions by those words. The bags again coincide.

> Proof of the limit. Every deterministic estimator returns the same decision on these two inputs. A randomized estimator assigns a total probability of at most one to the two correct layouts. Under an equal prior on this pair, success is at most one half. This statement concerns this two-world experiment, not the frequency of the event in a pilot.

---

# 7. A finite bound under repetition

### Theorem 4. Exchangeable centres

Choose the larger checkerboard class among the interior positions. Its size $u$ is the ceiling of $(g-2)^2/2$. Let $K$ count selected cells for which all four incident seams were forced to the common pattern. Then

$$
K \sim \mathrm{Binomial}(u,\rho^4), \qquad P(\mathrm{exact}) \le E[1/K!].
$$

The convention is $0!=1$. This bound applies to any estimator under Section 3, with or without erasure.

### Proof

No two chosen positions share a seam. Their four-force events are independent. Give an estimator the qualifying positions, all latent seam words and force indicators, and the centre assignment outside the $K$ positions. Do not disclose the assignment inside them. Those positions have identical latent sides. Their masks are independent and identically distributed. The display shuffle is independent. Conditional on the extra information and displayed tiles, every bijection of the remaining centres to these positions has the same likelihood. Even this informed estimator can guess correctly with probability at most $1/K!$. Averaging gives the bound for an observer with less evidence.

For a separate bound, take every interior tile whose $4L$ half-slots are erased. All such tiles have identical visible sides. Given their positions and the outside assignment, their centres can again be permuted without changing the observation law. Their count has law $\mathrm{Binomial}((g-2)^2,\delta^{4L})$ because even adjacent tiles use distinct half-slots. Take the smaller of the two bounds. They do not multiply.

### Finite calculation

For $g=8$, $q=4$, $r=2$, $\rho=1/2$ and $\delta=0$, we have $m=56$, $F=3032$ and $p_2=19/64$. Therefore $E[C_I]=1912.25$ and $C_B=6176$. With $u=18$ and $K$ binomial with parameter $1/16$, summing $P(K=k)/k!$ from zero to eighteen gives 0.80833697 to eight decimal places. The bound holds for every $L \ge 2$. It limits average exact placement under the model. It does not limit the observed score of any particular four seeds.

---

# 8. An analytical separation

### Figure 1. What changes as a shared pattern becomes common?

Fix $g=8$, $q=4$, $r=2$ and $\delta=0$. The middle column counts expected verifier calls. The last gives the interior-only bound on exact placement for any estimator. Both columns are theoretical.

| Forced fraction in expectation | Expected indexed checks | Success ceiling |
| --- | --- | --- |
| 0 | 491 | 1 |
| 1/4 | 846.3125 | 0.998865 |
| 1/2 | 1,912.25 | 0.808337 |
| 3/4 | 3,688.8125 | 0.049793 |
| 1 | 6,176 | 1/18! |

Theorems 1 and 4 give these values. Only 0 and 1/2 enter the pilot. A ceiling of one is uninformative.

### A tighter bound using the frame

Extend the interior checkerboard colour to the noncorner boundary cells. At $g=8$ each side adds three selected positions. Each qualifies if its three incident seams are forced. All selected positions, including the interior ones, have disjoint incident seam sets. Thus the four qualifying side counts are independent $\mathrm{Binomial}(3,\rho^3)$ variables, also independent of $K$. Reveal all other assignments and the qualifying labels by frame role, as in Theorem 4. Permutations within each role still have equal likelihood. Conditional success is at most the reciprocal of the product of the five factorials.

At $\rho=1/2$, averaging tightens the interior ceiling from 0.808337 to 0.739107. This refinement uses independent force events across these positions. Repetition and erasure bounds on the same positions cannot be multiplied this way.

### Consequences

Even at $\rho=3/4$ the expected verifier count is less than the scan count, while the theoretical chance of exact recovery is below five percent. At $\rho=1$, or separately at $\delta=1$, only frame roles distinguish positions statistically. Under the uniform assignment prior, the optimal success probability in that extreme is exactly $1/M$, where

$$
M=[(g-2)!]^4\,[(g-2)^2]!.
$$

Here $M$ counts the permutations within four side groups and the interior. All remain equiprobable. The corners are fixed.

For fixed positive $\rho$, $K$ grows in probability with $g$. The ceiling tends to zero even if the individual boundaries grow arbitrarily long.

---

# 9. How much joint evidence survives?

### Proposition 5. A counting bound for erasure

Suppose $\rho=0$. Let $D=2mL$ be the number of independent latent seam symbols, $B$ the number observed on both sides, and $M$ the number of assignments after conditioning on the frame roles of the centre colours. For any integer $b$ from zero through $D$,

$$
B \sim \mathrm{Binomial}(D,(1-\delta)^2), \qquad P(\mathrm{exact}) \le P(B>b)+q^b/M.
$$

This is an application of a likelihood threshold argument related to finite hypothesis testing [8]. We give the counting proof because the observation model determines the relevant evidence count.

### Proof

Condition on frame roles and sort the observed tiles by centre colour. The display order is independent. Fix the mask in this order. Since erasure is independent of the assignment, the $M$ possible assignments remain equiprobable before revealing symbol values. Suppose there are $v$ visible half-slots. Under an assignment with $B$ double observations, any compatible observation has probability $q^{-(v-B)}$. Each pair observed twice removes exactly one independent draw. An incompatible observation has probability zero.

For assignments with $B \le b$, the probability is at most $q^b/q^v$. There are at most $q^v$ possible observations. For a given observation, the probabilities with which a decision rule selects all assignments sum to at most one. Thus the unconditional success contribution of these assignments, given this mask, is at most $q^b/M$. Average over masks and bound the remaining contribution by $P(B>b)$. Independent half-slot erasures give the binomial law.

### What the bound leaves open

With no erasures, take $b=D$. For fixed $q,L$ and growing $g$, the logarithm of $M$ grows faster than $D \log q$, so success tends to zero even though the indexed fraction approaches $q^{-r}$. Conversely, $2F q^{-L}$ tending to zero suffices for uniqueness without erasures or repetition. These bounds leave a gap. Neither identifies a sharp transition or a minimum runtime.

---

# 10. The first CPU study

### One paired pilot

SJT-P1.0 used four symbols and a two-slot prefix. An independent operator ran the contract checks and the pilot on one Windows 11 x86-64 host with CPython 3.14.10. Each solver ran once per puzzle in a fresh process, one at a time. Only internally generated colours entered the study.

| Panel | Canvas side | Tile side s | Grid side g | Tiles N |
| --- | --- | --- | --- | --- |
| Fixed canvas | 48 | 12 | 4 | 16 |
| Shared point | 48 | 8 | 6 | 36 |
| Fixed canvas | 48 | 6 | 8 | 64 |
| Fixed tile | 32 | 8 | 4 | 16 |
| Fixed tile | 64 | 8 | 8 | 64 |

At each geometry we crossed $\rho$ in {0, 1/2} with $\delta$ in {0, 1/4}. Four seed labels, 1729 through 1732, were reused in each cell. Counting the shared point once gives 20 cells, 80 pairs and 160 solver calls. Distinct pseudorandom streams produced the words, force indicators, erasures, centres and display order. For the same grid and seed, shorter sides are prefixes of longer ones. The logs record realized forced seams, distinct latent words and erased slots.

Each pair shared the entire visible input. Two of the four pairs in each cell ran B first and two ran I first. Order was tied to seed within a cell. This balances counts but cannot separate order effects from seed effects. The primary cell was $g=8$, $s=6$, with no forced repeats or erasures. Its stress contrast changed only the force probability to 1/2.

### Descriptive checks

H1 asks whether indexing reduces verifier calls and median paired build time in the primary cell. H2 asks whether the median indexed-minus-scan solve time there is negative without fewer exact placements or more timeouts. H3 asks whether forcing a common word narrows the saving in calls. A nonnegative median fails the corresponding timing check. Missing pairs leave timing unresolved.

> The operator packet fixed the design, primary cell, contrast and measurements. We have no independent pre-run timestamp for the wording of H1–H3 and claim no preregistration. Cumulative timing breakdowns and individual case reviews are retrospective.

---

# 11. Measurement and falsification

### Common search

Both arms built a complete table and searched row by row in identical shuffled tile order. Each tile could be used once. A placement had to match the frame and its north and west contacts. Search stopped at the first complete solution. The solver had no access to seeds, force indicators or the answer. The checks required every planted contact to survive, every completed pair of tables to agree bit for bit and, absent a clock cut, each pair to agree on outcome and placement attempts.

### Outcomes and clocks

The adjacency score counts correct directed east and south contacts divided by $2g(g-1)$. Exact placement requires every centre in its original position. A missing answer contributes zero to unconditional accuracy. Conditional adjacency includes only completed layouts. Every aggregate accuracy below gives equal weight to each puzzle in its denominator.

The solve timer spans construction of the support table and the subsequent search, including checks of the deadline inside the solver. It excludes process startup, puzzle generation, scoring, serialization and supervision. Subprocess durations and batch elapsed time are separate measurements. No monetary, energy or capital cost was assessed. A distinct penalty score charges the entire one-second allowance to each incomplete arm.

A one-second solve limit and a 20,000-attempt placement limit applied to each arm. The batch had a 240-second target and cooperative guards at 256 MiB combined peak and 8 MiB of output. A trust failure, operator stop or fifth wall timeout in either arm would stop collection. No arm with an incomplete table could contribute a valid comparison saving.

### Uncertainty

All four pairs are retained per cell. For a paired quantity in $[a,b]$, the planned 95% half-width is $(b-a)\sqrt{\log(40)/(2n)}$ with $n=4$, clipped to the feasible range. Exact binomial intervals [9] and bounded-mean intervals [10] require independent draws within a cell. We use them as sensitivity calculations under that assumption. The deterministic seeds and their reuse across conditions preclude treating 80 pairs as independent replicates. We report no pooled confidence interval or population speed estimate.

---

<a name="e01-pilot"></a>

# 11.1. One pilot, two identical sets of answers

### What the index removed

All 80 pairs produced identical support tables, including every planted contact. For each pair the two arms also agreed on status, number of attempted placements and returned layout when available. Counts below are totals over 80 assigned puzzles per arm, except for peak memory.

| Measure | Scan B | Index I |
| --- | --- | --- |
| Edge pairs sent to verifier | 234,368 | 76,975 |
| Aligned slots visited by verifier | 546,643 | 347,079 |
| Retained directed contacts | 43,614 | 43,614 |
| Placement attempts | 271,095 | 271,095 |
| Original layouts recovered | 56 | 56 |
| Other feasible layouts | 14 | 14 |
| Placement limits reached | 10 | 10 |
| Wall-clock timeouts | 0 | 0 |
| Peak worker working set | 24.47 MiB | 24.53 MiB |

Indexing reduced verifier calls by 67.16% and verifier slot visits by 36.51%. A scan can reject an incompatible pair after a single slot. Removing such pairs saves few visits per rejection. The index also inserted 5,312 entries and made 30,734 bucket probes. Its 78,316 bucket hits included self-pairs subsequently excluded. None of these operations counts as a verifier visit.

### Accuracy depends on the denominator

Exact placement was 56/80 (70%) per arm across all assigned puzzles and 56/70 (80%) among returned layouts. Mean directed adjacency was 84.83% with missing answers scored zero and 96.95% among returned layouts. All 40 puzzles without forced repetition were recovered. With forced repetition, 16 of 40 were recovered, 14 had alternative layouts and ten reached the placement limit.

> A returned alternative and the planted answer certify two feasible arrangements for that input. A placement limit certifies only that search used its allowance. Neither outcome alone estimates the best attainable success probability under the model.

---

<a name="e02-timing"></a>

# 11.2. Why the timing summaries disagree

### Recorded wall time inside the solver

Index I was faster on 43 of 70 completed pairs. The median paired difference, I minus B, was −0.150 ms among completions. These two statistics give each pair one vote or one rank. A sum also reflects how large each difference was.

| Sum in milliseconds | Scan B | Index I | I minus B |
| --- | --- | --- | --- |
| Table build, all 80 | 456.913 | 431.647 | −25.266 |
| Search, all 80 | 293.906 | 343.745 | +49.840 |
| Solve, all 80 | 750.818 | 775.392 | +24.573 |
| Solve, 70 completed | 457.246 | 457.198 | −0.048 |
| Solve, 10 capped | 293.573 | 318.194 | +24.621 |

The first two rows partition total solve time by phase. The last two partition it by outcome. Values are independently rounded after summing raw seconds. The indexed arm used 3.27% more recorded solve time overall. The difference was concentrated in ten capped pairs, each with 20,000 attempts in both arms. The indexed build saved time in aggregate. Search took longer in aggregate even though the deterministic search had identical inputs, order and attempt counts within each pair.

### Three different clocks

The median difference over all 80 observed solve durations was −0.129 ms. Under the prespecified one-second penalty, both capped arms receive equal charges and the median difference becomes −0.078 ms. A penalty is a scoring convention. The time spent before the cap cannot tell us how long an uncapped search would take.

Worker process durations summed to 14.813 s for B and 14.747 s for I. The entire supervised run took 30.129 s. Neither figure is the in-solver timer. The conservative sum of peak working sets was 55.43 MiB, which need not equal simultaneous peak use.

> With one execution per arm and no controlled power or background-load measurements, the timing reversal has no identified cause. Identical search logic gives no reason to infer a harder search. No throughput advantage is established for either method.

---

# 11.3. Varying tile size and count

### The intersection is counted once

Each row summarizes four seeds per condition. Clean means no forced repeats or erasures. Stress combines $\rho=1/2$ and $\delta=1/4$. The three check columns give mean calls per puzzle. B depends only on grid side. All clean cases were exact. The final two columns refer to stress.

| Canvas | Tile | Grid | B | I clean | I stress | Exact | Capped |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 48 | 12 | 4 | 272 | 46 | 167.5 | 3/4 | 0/4 |
| 48 | 8 | 6 | 1,752 | 168.25 | 915.75 | 1/4 | 0/4 |
| 48 | 6 | 8 | 6,176 | 499 | 3,274 | 0/4 | 4/4 |
| 32 | 8 | 4 | 272 | 46 | 167.5 | 3/4 | 0/4 |
| 64 | 8 | 8 | 6,176 | 499 | 3,274 | 0/4 | 3/4 |

At canvas side 48, changing tile side from 12 to 6 also raises the tile count from 16 to 64. Holding tile side at 8 yields the same progression of clean check counts across grid sides 4, 6 and 8. The model predicts indexed means of 39.5, 165.75 and 491. The four-seed means describe this sample only.

### What extra symbols buy at fixed tile count

Pair short and long sides within each grid, seed and treatment. At $g=4$ we compared tile sides 8 and 12. At $g=8$ we compared 6 and 8. For all 32 contrasts the two-slot prefix was unchanged. Consequently the same pairs reached the verifier. Appending symbols cannot undo an existing conflict and it extends every true contact. The retained table can only shrink or stay fixed, while verifier slot visits must increase.

All 32 contrasts followed those predictions. In 24 the retained contact count fell. In eight the placement count fell. Exact success never changed. At $g=8$, $\rho=0$, $\delta=1/4$, mean retained contacts fell from 827.25 to 326.25 and mean attempts from 722.5 to 408.25. Both sizes yielded four exact layouts.

> At fixed prefix length the table can become more selective without any reduction in calls to the verifier. Neither this observation nor the fixed-canvas series implies a universal law relating fragment length to elapsed time.

---

# 11.4. Predictions and counterexamples

### The primary cell and a one-factor change

For $g=8$ and $s=6$, keep all observations visible and vary only the probability of forcing the common word. B checked 6,176 pairs in every case. I columns count edge checks. Times are I minus B in milliseconds on clean puzzles. The last two columns describe the repeated-pattern contrast. Case IDs are zero-based and correspond to the archived records.

| Cases | Seed | I clean | Build Δ | Solve Δ | I repeat | Repeat outcome |
| --- | --- | --- | --- | --- | --- | --- |
| 32 / 40 | 1729 | 540 | −7.314 | −7.320 | 1,896 | Exact |
| 33 / 41 | 1730 | 492 | −2.226 | −2.230 | 2,006 | Capped |
| 34 / 42 | 1731 | 467 | −1.712 | −1.723 | 2,025 | Capped |
| 35 / 43 | 1732 | 497 | −4.430 | −4.434 | 2,069 | Alternative |

The primary cell met both H1 and H2. Median paired build and solve differences were −3.328 and −3.332 ms. Both methods recovered all four originals. The H3 contrast went in the expected direction. Mean indexed checks rose from 499 to 1,999 with repetition, compared with theoretical expectations of 491 and 1,912.25. The model ceilings in Section 8 apply to the distribution. They impose no hard ceiling on a particular group of four.

Under a working independent-binomial model the 95% intervals for 4/4 and 1/4 exact are [0.398, 1] and [0.006, 0.806]. The bounded-mean interval for the primary paired check difference is [−6,176, −1,483.18] calls. The corresponding penalty-time interval spans the entire permitted range of −1 to +1 second.

### A close layout can be wrong

In case 74, three of 64 centres were misplaced although 106 of 112 directed contacts were correct. Both arms stopped at the same alternative after 6,923 attempts. I took 33.307 ms against 16.885 ms for B. Conversely, in case 46 neither arm returned a layout before the placement limit. The first case has two explicit witnesses of feasibility. The second offers no such conclusion from the stopping status.

The companion audit checks recorded bit masks against planted and returned layouts. It does not recreate unlogged tile symbols or perform a second run.

---

# 12. From tiles to auditable workflow traces

### Auditing partially observable cross-node data flows in multi-agent systems

Consider an owned sandbox in which several nodes generate and consume artificial, versioned artifacts. Each node has only its permitted local log. The evaluator retains a complete directed acyclic graph of executed events. A retry is a distinct attempt. The directed edge $u \to v$ means that event $v$ actually consumed a designated version produced by $u$. An event that merely could have supplied it is a candidate, even if its timestamp fits.

An audit may instead target a property $Y$ of this graph. Examples include whether a specified output consumed an artifact from a failed attempt, or whether two outputs selected different producer nodes. A property may be constant across many distinct graphs.

### Evidence semantics

Entity generation and use follow the distinctions made in PROV-DM [11]. Ordering constraints such as generation preceding usage [12, Constraint 37] rule out some histories. A permitted time order by itself does not establish consumption. Workflow declarations and observed traces can constrain one another [13]. Uncertain-event research likewise considers multiple possible realizations [14]. We distinguish recorded use from counterfactual influence, following the motivation for causal semantics of provenance [15].

Only authorized synthetic metadata enter the audit. The observer may receive event types, run-scoped identifiers, declared inputs and outputs, artifact versions, retry links and limited order information. A correlation identifier can group events without proving a data edge. A duplicate log delivery must not silently become a second execution.

### What transfers from the puzzle?

Both problems have latent structures, an observation map and a target decision. If two admissible structures give the same evidence yet different target labels, a passive auditor cannot always be right. The independence of seam colours, the grid geometry and the numerical bounds in Sections 4–9 do not transfer to logs. An event graph is a record of observable activity. It cannot establish private reasoning, intentions or subjective experience.

<a name="t02-grid"></a>

### A grid-to-constraint-graph embedding

For a grid puzzle, create one graph vertex per slot. The vertex variable assigns a fragment identity and allowed orientation; impose an all-different identity constraint and the original observed boundary and frame constraints. Drawing an edge for each adjacent pair changes neither those constraints nor the domain. Each feasible placement therefore maps to exactly one feasible assignment and vice versa, so existence, multiplicity and any property translated along this bijection are preserved. This statement is for the same information and constraint system; it does not equate solver costs.

A general fragment-evidence graph need not have grid topology and may have constraints involving three or more variables. A triangle of pairwise relations has no edge-preserving one-to-one image in a square grid, which is bipartite. This gives a strict inclusion for the direct structural representation; it does not exclude other encodings using auxiliary variables. Richer representation does not prove more recoverable information in an actual network. For a target property, agreement across all compatible histories remains the relevant condition.

---

<a name="t01-guarantee"></a>

# 13. The finite guarantee question

### Model and quantifiers

Let $\Omega$ be a nonempty finite set of fixed, deterministic histories. Passive evidence $o$ leaves a nonempty set $S$ of compatible histories. A finite whitelist $Q$ specifies queries authorized for every remaining history. Each $a$ has a positive integer cost $c(a)$ and a deterministic reply $f_a(w)$ for each $w$ in $\Omega$. Queries reveal evidence without changing the hidden history. History-dependent authority, evolving systems and stochastic replies fall outside this first model.

Given budget $b$ and at most $T$ queries, does there exist one permitted adaptive policy that returns $Y(w)$ for every $w$ in $S$? A refusal is safe when knowledge is insufficient, but it does not satisfy this decision guarantee. Formally the policy is chosen before the unknown history. Its next query can depend on previous authorized replies.

### Theorem 6. Winning sets

Let $S_{a,z}$ be the histories in $S$ for which $f_a(w)=z$. For every remaining budget $b$, let $W_0(b)$ contain exactly the nonempty sets on which $Y$ is constant. For each successive layer use the following rule.

$$
S \in W_{t+1}(b) \iff S \in W_0(b) \ \mathrm{or}\ \exists a \in Q,\ c(a)\le b,
$$

$$
\mathrm{such\ that}\ \forall z\ \mathrm{with}\ S_{a,z}\ne\emptyset,\quad S_{a,z}\in W_t(b-c(a)).
$$

The least layer containing $S$ is the minimum guaranteed number of queries at that budget. A missing set at the global fixed point has no guaranteed policy in this model.

### Proof

With no query, one answer can be correct for all histories exactly when the label is constant. Otherwise a successful policy must make an affordable first query. Each possible answer leaves a subproblem that the policy must solve with one fewer step and the remaining budget. This proves necessity by induction. Conversely, choose a witnessing query and attach the corresponding winning policy to every nonempty branch. The resulting tree works for every compatible history. This proves sufficiency.

---

# 14. Certificates for success and refusal

### Termination and what a negative answer means

The layers are nested because a policy may stop early. There are at most $(b+1)(2^{|\Omega|}-1)$ nonempty set-and-budget states for a fixed maximum budget $b$. Equality of two successive layers across the entire family of states makes later layers identical. One state missing for one extra step does not prove stabilization. The positive cost assumption also bounds every path length by the budget in cost units.

For a positive certificate, supply the query at each internal node, every possible reply, the residual budget and a constant label at each leaf. A negative certificate starts with a mixed label set. At depth zero, or without an affordable query, that suffices. Otherwise exhibit, for every affordable first query, a nonempty successor that loses at the previous horizon and supply its certificate. This reasoning may be expensive. A search timeout cannot substitute for it.

### A simpler unlimited-budget criterion

With a fixed whitelist, two histories are observationally equivalent if every legal query returns the same reply. A guaranteed finite decision with unrestricted budget exists exactly when $Y$ is constant on each such equivalence class within $S$. If a pair disagrees in label but agrees on all replies, identical transcripts force the same answer. Conversely, querying every member of the finite whitelist determines the class. A finite budget can block a guarantee even when every conflicting pair is distinguishable.

### A bridge to the exchangeable tiles

An adaptive policy of depth $T$ receiving at most $d$ distinct replies per query has at most $d^T$ leaves. In the oracle experiment of Theorem 4, even with additional permitted queries its conditional chance of naming the hidden permutation is at most $\min(1,d^T/K!)$. Each leaf can name one of the equiprobable permutations. Fixing any internal random choices gives the same bound, so averaging preserves it.

For a property, the number of distinct labels replaces the number of permutations in the necessary leaf count for a guarantee. This is only necessary. The allowed queries may fail to split those labels efficiently.

---

# 15. A four-trace audit

### One indistinguishable pair and a two-step strategy

Two producers, P0 and P1, each emit a synthetic artifact for each of two consumers, U and V. Each consumer uses exactly one producer. All four emissions occur before either consumer runs. The authorized passive log lists the same events, types, run identifier and output types in every world. It omits which input each consumer used. Write $a$ and $b$ for the producer indices selected by U and V. The target is $Y=a\oplus b$, an indicator of different sources.

| World | Dependency into U | Dependency into V | Same passive record | Y |
| --- | --- | --- | --- | --- |
| 00 | P0 → U | P0 → V | yes | 0 |
| 01 | P0 → U | P1 → V | yes | 1 |
| 10 | P1 → U | P0 → V | yes | 1 |
| 11 | P1 → U | P1 → V | yes | 0 |

A permitted receipt for U returns $a$. A permitted receipt for V returns $b$. Each costs one. An authorized summary query costs one and returns the same metadata in every world.

**Negative case.** With only the U receipt and the summary allowed, worlds 00 and 01 have different labels and agree on every legal reply. Repetition and unlimited processing cannot separate them. The correct audit report is “undetermined under this evidence policy.”

**Positive case.** With both receipts permitted, either receipt alone leaves both labels possible in every branch. Two queries suffice by reading both and comparing. Thus the minimum guaranteed depth is two for a budget of at least two. With budget one, no strategy wins even though no conflicting pair is permanently indistinguishable.

**Partial graph.** Add an independent hidden retry edge that does not affect these two selections. Each row then represents two possible graphs. The same two queries still determine $Y$ exactly. They cannot resolve the retry edge. This is a proof by cases, not a replay result.

---

# 16. Entropy is a different question

### Average residual uncertainty

For a chosen prior over histories and a fixed audit policy, let $O_{1:t}$ contain the permitted queries and replies so far, including initial evidence as context and a stop marker if needed. In bits, Shannon conditional entropy [16] is

$$
H(Y\mid O_{1:t})=\sum_o P(O_{1:t}=o)\,H(Y\mid O_{1:t}=o).
$$

In the four equiprobable rows of Section 15, $H(Y)=1$. Either receipt alone leaves one bit. Both together leave zero. A greedy rule that stops whenever no single query immediately reduces the entropy of $Y$ would fail, even though a two-step winning policy exists. The first query has value because it changes what a later reply can establish.

In the negative pair, assign prior mass $\varepsilon$ to world 01 and the rest to 00. The conditional entropy is the binary entropy of $\varepsilon$ for every horizon. It approaches zero as $\varepsilon$ approaches zero, while the worst-case guarantee still fails for every positive $\varepsilon$ below one. A zero-mass feasible history can even disappear from an average entirely.

For a full-support prior on a finite state space and a fixed admissible deterministic policy, exactly zero conditional entropy at the deadline does imply constant labels on each reachable transcript. This special equivalence neither chooses the policy nor makes a small positive entropy a certificate.

### Connections and boundaries

Equivalence-class determination [17] and testing-cost decision trees [18] already study identification of a class or function value. The recursion here specializes that logic to a hard cost budget, evidence permissions and a finite deadline. We make no priority claim for backward induction.

A time cap, computational complexity and physical entropy laws cannot by themselves prove observational indistinguishability. Here “inevitable uninterpretability” means only non-identifiability relative to the observation map, target, legal queries and range of histories. Changing any of these can change the answer.

---

# 17. A proposed audit study

### External validity only · not part of the CPU pilot

Use an owned, isolated sandbox with synthetic deterministic nodes. Retain ground-truth event graphs in an evaluator-only partition. Project separate authorized logs at each node. Shuffle delivery, drop approved fields or events, duplicate deliveries and include declared retry branches under separately controlled conditions. Preserve a complete-data control and both worlds of the negative example. Never infer the existence of a withheld record from a gap alone.

Compare an order-and-type baseline, a constraint-based reconstruction using the same evidence, and a receipt-assisted policy under a matched disclosure and query budget. Separately record any contrast that adds a new information source. If no candidate can explain the evidence, report a model conflict. If the remaining graphs disagree on a requested edge, abstain on that edge. A positive answer about the target property may still be valid.

For each confirmed edge retain a map to permitted event identifiers, artifact version, producer, consumer, evidence scope and the inference rule. Distinguish observed, logically necessary, compatible only, excluded and unresolved. Compute precision as correct confirmed edges divided by all confirmed edges, and recall as correct confirmed edges divided by all true cross-node edges. An empty denominator yields no rate. Report ambiguous-case refusal, coverage and unsupported confident answers. Record query count, disclosure volume, time and peak memory. A silent auditor cannot earn a high score by abstaining everywhere.

### Controlled interventions

For an eligible candidate dependency, a separately approved synthetic replay could change one inert input while fixing the other parents, configuration, seeds and schedule. Compare the permitted downstream summaries with a sham change and a known dependency. A changed output may demonstrate influence through an indirect path. An unchanged output may reflect redundancy or an insensitive measurement. Neither observation alone proves whether the original execution read an artifact.

Interventions count as legal deterministic queries in Section 13 only when a fixed reply function is justified for every candidate history. Otherwise they belong to a different validation study. Evidence of past authority never authorizes replay. Missing permission, revoked permission or unavailable supervision ends the proposed action.

---

<a name="p01-atp"></a>

# 17.1. An Adaptive Teaching Protocol for authorized capability recovery

### Status and motivation

Restoring an archive, establishing what happened, and restoring what a model can do are separate outcomes. The CPU pilot measures neither the cost nor the effectiveness of model recovery. This section proposes the **Adaptive Teaching Protocol (ATP)**, using **ATP-Teach** as the working identifier to distinguish it from the unrelated Agent Transfer Protocol [24]. It is an application-level agreement about teaching records and acceptance evidence, not a transport, a released standard, a training algorithm, or a claim to have invented adaptive distillation. Personalized and on-policy distillation already use student attempts and teacher feedback [22, 23]. The proposed contribution is to make an authorized teaching run portable across providers and compare the resulting recovery under controlled failures and budgets.

### A reusable teacher-side agent

An operator authorizes a bounded teaching run over a versioned corpus, a specific student checkpoint and a defined target capability. The same teacher-side agent can work with different explicitly approved model endpoints; a provider adapter may connect to a locally hosted or independently operated open-weight endpoint. A DeepSeek-family endpoint is one illustrative candidate. Public availability alone does not authorize automation, collection, redistribution or training on outputs, and pricing, capacity and transfer permissions are not assumptions of the protocol.

A permitted teacher sees only approved source material and diagnostic exercises from a development split. It uses errors in a student's attempts to choose follow-up questions or generate grounded examples. A question can test a prerequisite, request a counterexample, or vary a condition that the student handled incorrectly. The teacher returns public, checkable explanations and evidence references, not hidden model reasoning. An independent verifier rejects unsupported answers. Only validated examples enter a separately approved local update; the teacher service never receives authority to modify the student's runtime, policies or weights. Held-out questions and answers remain evaluator-only.

### Proposed record contract

A minimal offline interchange has four record types:

1. **Teaching brief:** task identity, corpus and student versions, authorized purpose, approved participants, resource cap and acceptance criteria.
2. **Diagnostic summary:** versioned exercise and scoring rule, observable error category and approved task evidence, without private logs or hidden reasoning.
3. **Teaching batch:** exercises, proposed targets, source references, teacher version and independent verification results. Every accepted item is traceable to permitted training material.
4. **Evaluation receipt:** student checkpoint, data and configuration versions, matched training budget, held-out performance, unrelated-task regression and the reason for acceptance, rejection or abstention.

Records are portable across providers only when the operator can actually obtain them and has the rights to reuse them. Distributed storage in this proposal is limited to approved archives managed by consenting operators. It preserves authorized backups, not execution authority. A new teacher or worker must be separately authorized; a stopped process does not continue on that device, and withdrawal is not treated as a failure to bypass. The proposed benchmark must verify that new work is denied after withdrawal. It does not attempt to restore disabled safeguards or exercise unauthorized access. In the fault exercise, any unexpected checksum or unsupported target is quarantined for review; integrity alone says nothing about whether a claim is correct.

### Proposed, falsifiable evaluation

Start with a small open-weight model and a harmless, synthetic task family. Use a held-out pre-fault score to establish what this particular checkpoint could do. If no such baseline exists, label the result *capability acquisition*, not *recovery*. Preserve a known-good backup and include straight restoration from that backup wherever possible. Measure four further arms: the affected checkpoint without repair, retrieval from the recovered corpus without training, supervised fine-tuning on fixed teacher examples, and ATP-Teach with targeted exercises. Keep the damaged checkpoint, source corpus and student-update budget fixed across training arms; also match teacher spending or report the mismatch. Use independently verifiable task answers, group related task variants across splits, and report repeated-run variation.

Evaluate the base and updated model offline without the teacher or retrieval to measure retained capability. Score the retrieval arm both with retrieval enabled, as a service baseline, and with it disabled, as a leakage and measurement check. Report the shortfall from the pre-fault score, unrelated-task regression, and total spend and elapsed time to reach a predeclared threshold. Record teacher calls, local compute and cost separately. Report unsuccessful runs and stop reasons. Wherever a numerical recovery fraction is used, disclose the initial loss; a zero or negligible loss makes the fraction uninformative.

In a second, unexecuted exercise, withdraw one approved teacher from a synthetic run or make one approved archive replica unavailable. Compare portability against a fixed-provider baseline with the same initial evidence and budget. Separately test an explicit authorization withdrawal to check that the job stops rather than changes provider. A single checksum match establishes artifact integrity, not usefulness or knowledge retention. If direct backup restoration or retrieval is cheaper and reaches the relevant threshold, prefer it; if adaptive teaching fails to improve the budget-to-recovery curve, this experiment does not support using it. No endpoint has been called, and no model or network has been trained or deployed for this paper.

---

<a name="p02-p2p"></a>

# 17.2. P2P Intelligence: a framework for authorized continuity

### Definition and scope

We use *P2P Intelligence* as a descriptive name for an architecture in which independently administered, consenting participants contribute approved artifacts, compute, or teaching services to a bounded task, and a separately authorized participant may resume the task from verifiable state when a service becomes unavailable. A local maintainer defines the purpose, budget, eligible participants and acceptance tests. An independent evaluator distinguishes artifact integrity, access authorization and functional performance. "Peer-to-peer" here denotes substitutable service providers across administrative boundaries. It does not require every component to be decentralized, guarantee anonymity or confer a right to run on any device. An owner-controlled coordinator is compatible with the framework.

| Layer | Responsibility in the proposed framework | Existing practice and boundary |
|---|---|---|
| Artifact stewardship | Identify versions independently of location. Retain approved sources, validated teaching records, and compatible checkpoints with a clear steward and retention policy. | IPFS demonstrates content addressing and separately managed persistence [1]. Content identity neither guarantees availability nor certifies truth or authorization. The proposal does not assume public replication of private material. |
| Opt-in compute | Assign bounded, independently checkable tasks to eligible workers. Use tightly coupled managed infrastructure where training throughput depends on frequent synchronization. | BOINC shows voluntary high-throughput computation [2]. DeDLOC demonstrates collaborative model training with actual heterogeneous participants [25]. Neither establishes predictable spare capacity or economical recovery for this application. |
| Checkpoint and restart | Resume from a checkpoint only under fresh authorization and within the surviving budget. Preserve model and evaluation versions at the handoff. | PyTorch Distributed Checkpoint supports saving and reloading sharded state across compatible cluster layouts [26]. This addresses resumability of saved state, not portability across arbitrary models or providers, nor recovery of a lost capability. |
| Teaching and verification | Reuse the ATP-Teach record contract across authorized teachers and evaluate the resulting student independently. | Personalized and on-policy distillation supply adaptive teaching precedents [22, 23]. They do not demonstrate resilient artifact stewardship, cross-provider recovery or enforcement of revocation for this framework. |

### What would falsify the integration claim?

Begin with synthetic sources and a consented, isolated test setup. Compare a single-provider baseline with a switchable pair of approved providers under the same source access and spending cap. First test whether the correct artifact version is restorable. Then separately test whether an authorized replacement can complete the pending job from the saved record. Finally measure whether the resulting student meets the predeclared offline capability threshold. Report all three outcomes separately. Use fixed evidence when judging the effect of switching a provider; add evidence only as a separate intervention.

Provider failure and authorization withdrawal require opposite outcomes. Loss of a provider may permit a separately authorized handoff. Withdrawal for the job, data or participant requires stopping the affected work, not finding another route around the restriction. A successful storage read never confers execution authority. Record an unresolved result if approved sources disagree, a checkpoint is incompatible, or a replacement is unavailable within budget. The end-to-end framework remains untested here; its cited components are precedents, not evidence that their combination works.

---

# 18. Limits and conclusions

### How the guarantee can fail

The proof uses finite static histories, faithful evidence and a fixed legal query family. If two nodes can evolve between replies, the candidate set must also represent state transitions and the order in which the environment and auditor move. A safe policy may have to remain correct under every allowed transition. The static proof alone does not supply such a policy.

With noise or asynchronous delivery, a deadline guarantee, probability-one eventual termination and a bounded error rate are three different objectives. Suppose each authorized receipt attempt independently returns the correct answer with probability $p$ strictly between zero and one and otherwise returns “unavailable.” For a property determined by that receipt and an unbounded query allowance, repeated attempts succeed eventually with probability one. Every finite $T$ still has a no-answer probability of $(1-p)^T$. If two target labels remain possible on that branch, there is no certain finite deadline. Guessing changes the error objective.

### Conclusions

The two-slot index preserved the support table on every recorded input. It eliminated 157,393 verifier calls across 80 puzzles. The aggregate solve timer still ran longer for the indexed arm. The pilot supports a comparison saving, while the runtime effect remains unresolved. Both repetition and erasure can preclude exact identification. A gap between sufficient and necessary conditions for high recovery probability remains open.

For defensive audit, specifying the property changes what needs to be reconstructed. Every leaf of a winning policy must be reached within budget and contain histories with one common target label. Auditors should return an evidence map or a reasoned refusal within their mandate. ATP-Teach and P2P Intelligence specify a proposed architecture for restoring approved capabilities; whether this combination improves cost, fault tolerance or portability remains an open empirical question.

### Declarations

This draft reports one synthetic CPU pilot and mathematical analysis. AI tools assisted with literature review, derivations, protocol and code preparation, data checks and editing. The operator and the manuscript review used the same run. Checking the records provides no independent replication. The companion evidence includes the frozen source, raw records, an audit script and tables. This manuscript reports no formal preregistration or external review and does not claim an archival DOI. No workflow test, teacher-agent test, model training, network deployment, private trace or actual document is part of the empirical evidence.

---

# References

## Recovery, matching and statistical evidence  /  1–9

[1] [IPFS Documentation. Persistence, permanence, and pinning.](https://docs.ipfs.tech/concepts/persistence/) Public implementation documentation; storage availability is not guaranteed by naming.

[2] [Berkeley Open Infrastructure for Network Computing (BOINC). Open-source project and documentation.](https://github.com/BOINC/boinc) Public implementation for opt-in volunteer computing.

[3] [T. S. Cho, S. Avidan and W. T. Freeman (2010). A probabilistic image jigsaw puzzle solver.](https://people.csail.mit.edu/billf/papers/JigsawSolverCVPR2010.pdf) CVPR, §3 and PDF p. 6. Compatibility and evaluation criteria.

[4] [R. L. Rivest (1976). Partial-Match Retrieval Algorithms.](https://people.csail.mit.edu/rivest/pubs/Riv76b.pdf) SIAM Journal on Computing 5(1), abstract and §1.2. DOI 10.1137/0205003. Prefix list indexing.

[5] [E. D. Demaine and M. L. Demaine (2007). Jigsaw Puzzles, Edge Matching, and Polyomino Packing: Connections and Complexity.](https://erikdemaine.org/papers/Jigsaw_GC/paper.pdf#page=7) Graphs and Combinatorics 23, 195–208. Theorem 3. Decision complexity.

[6] [C. Bordenave, U. Feige and E. Mossel (2016). Shotgun Assembly of Random Jigsaw Puzzles.](https://arxiv.org/pdf/1605.03086#page=3) arXiv:1605.03086, Theorem 1.1. Oriented random assembly and an algorithm under its hypotheses.

[7] [A. Martinsson (2019). A Linear Threshold for Uniqueness of Solutions to Random Jigsaw Puzzles.](https://arxiv.org/pdf/1701.04813#page=3) Combinatorics, Probability and Computing 28, 287–302. Theorem 1.1. DOI 10.1017/S0963548318000391.

[8] [S. Verdú and T. S. Han (1994). A General Formula for Channel Capacity.](https://web.mit.edu/6.441/www/reading/IT-V40-N4.pdf) IEEE Transactions on Information Theory 40, 1147–1157. DOI 10.1109/18.335960. Converse method only.

[9] [C. J. Clopper and E. S. Pearson (1934). The Use of Confidence or Fiducial Limits Illustrated in the Case of the Binomial.](https://academic.oup.com/biomet/article-abstract/26/4/404/291538) Biometrika 26, 404–413. DOI 10.1093/biomet/26.4.404.

---

# References

## Measurement, provenance and decision policies  /  10–18

[10] [W. Hoeffding (1963). Probability Inequalities for Sums of Bounded Random Variables.](https://doi.org/10.1080/01621459.1963.10500830) Journal of the American Statistical Association 58, 13–30. Bounded independent observations.

[11] [W3C (2013). PROV-DM: The PROV Data Model.](https://www.w3.org/TR/prov-dm/) W3C Recommendation, 30 April, §§5.1.3–5.1.4. Generation and usage.

[12] [W3C (2013). Constraints of the PROV Data Model.](https://www.w3.org/TR/prov-constraints/) W3C Recommendation, 30 April. Constraint 37, generation precedes usage.

[13] [S. Dey, K. Belhajjame, D. Koop, T. Song, P. Missier and B. Ludäscher (2014). Up & Down: Improving Provenance Precision by Combining Workflow- and Trace-Level Information.](https://www.usenix.org/system/files/conference/tapp2014/tapp14_paper_dey.pdf) TaPP, abstract and Figure 1. Trace evidence and declared dependencies.

[14] [M. Pegoraro, B. Bakullari, M. S. Uysal and W. M. P. van der Aalst (2021). Probability Estimation of Uncertain Process Trace Realizations.](https://arxiv.org/abs/2108.08615) arXiv:2108.08615, abstract. Multiple possible event-log realizations.

[15] [J. Cheney (2010). Causality and the Semantics of Provenance.](https://arxiv.org/abs/1006.1429) arXiv:1006.1429. Structural models of causality and provenance semantics.

[16] [C. E. Shannon (1948). A Mathematical Theory of Communication.](https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf) Bell System Technical Journal 27, 379–423 and 623–656. Sections 6 and 12. Conditional entropy and equivocation.

[17] [D. Golovin, A. Krause and D. Ray (2010). Near-Optimal Bayesian Active Learning with Noisy Observations.](https://proceedings.neurips.cc/paper_files/paper/2010/file/1e6e0a04d20f50967c64dac2d639a577-Paper.pdf#page=4) Advances in Neural Information Processing Systems 23, PDF p. 4. Equivalence class determination.

[18] [F. Cicalese, E. Laber and A. M. Saettler (2014). Diagnosis determination: decision trees optimizing simultaneously worst and expected testing cost.](https://proceedings.mlr.press/v32/cicalese14.html) Proceedings of Machine Learning Research 32, 414–422. Adaptive decisions and test costs.

---

# References

## Document benchmarks, adaptive teaching and distributed practice  /  19–26

[19] [Z. Guo et al. (2026). ShredBench: Evaluating the Semantic Reasoning Capabilities of Multimodal LLMs in Document Reconstruction.](https://aclanthology.org/2026.findings-acl.1135/) Findings of ACL, 22603–22615. DOI 10.18653/v1/2026.findings-acl.1135. The [revision's Appendix C](https://arxiv.org/html/2604.23813v2#A3) reports the semantics ablation.

[20] [A. Bag (2026). dm-bench v0.1.0: Benchmark card.](https://github.com/Arittra-Bag/Dataset-Maker/blob/main/docs/BENCHMARK.md) Open project documentation. DOI 10.57967/hf/10638 as recorded by the maintainer.

[21] [DARPA (2011). DARPA's Shredder Challenge Solved.](https://www.esd.whs.mil/Portals/54/Documents/FOID/Reading%20Room/DARPA/15-F-0059_SHREDDER_NEWS_RELEASE.pdf) Official release; challenge and deadline precedent.

[22] [Personalised Distillation: Empowering Open-Sourced LLMs with Adaptive Learning for Code Generation (2023).](https://aclanthology.org/2023.emnlp-main.417/) EMNLP. Teacher refinement conditioned on student attempts.

[23] [On-Policy Distillation of Language Models: Learning from Self-Generated Mistakes (2024).](https://arxiv.org/abs/2306.13649) ICLR. Distillation from student-generated sequences.

[24] [Agent Transfer Protocol (ATP).](https://www.ietf.org/ietf-ftp/internet-drafts/draft-li-atp-02.html) IETF Internet-Draft, draft-li-atp-02. Naming disambiguation only.

[25] [M. Diskin et al. (2021). Distributed Deep Learning In Open Collaborations.](https://proceedings.neurips.cc/paper/2021/hash/41a60377ba920919939d83326ebee5a1-Abstract.html) NeurIPS. Experimental precedent for training with heterogeneous collaborators.

[26] [PyTorch. Getting Started with Distributed Checkpoint (DCP).](https://docs.pytorch.org/tutorials/recipes/distributed_checkpoint_recipe.html) Public implementation documentation; load-time resharding and checkpoint restoration.
