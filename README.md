# Reconstruction from Partial Evidence

**Zhen Gao | Preprint v0.4.1 | 2026-12-18**

A controlled study separates fragmented-evidence reconstruction cost from identifiability and proposes an audit and authorized recovery framework. Only the synthetic 80-case CPU pilot was run; the network, teaching and model-recovery designs are unexecuted.

## Read or cite

- [Full manuscript (Markdown)](paper.md)
- [Machine-readable claim and evidence index](paper-index.json)
- [Citation metadata](CITATION.cff)

## Findings, theory and proposals

- [E01 · measured](paper.md#e01-pilot): One paired synthetic CPU pilot; 80 puzzles. The index cut edge-pair comparisons by 67.16% and verifier slot visits by 36.51%. The two candidate tables and placement-attempt counts matched in every pair. Not a real-document study or an estimate of production throughput.
- [E02 · measured](paper.md#e02-timing): Both methods returned 56 planted originals and 14 other compatible arrangements; 10 hit the placement limit. Across all 80 attempts the index took 775.392 ms versus 750.818 ms for the scan. No aggregate speedup and no measured recovery advantage. Ten budget stops are unresolved, not proven impossible.
- [T01 · theoretical](paper.md#t01-guarantee): For the specified finite static-history model, a valid deadline policy must leave only histories with a common target label at each reachable terminal leaf. Not a guarantee for asynchronous, noisy or real networks.
- [T02 · theoretical](paper.md#t02-grid): The square-grid puzzle embeds into a fragment constraint graph by a bijection between legal placements and compatible assignments. General graph structure can be richer. The mapping does not preserve runtime or imply that more evidence is recoverable.
- [P01 · proposed](paper.md#p01-atp): ATP-Teach specifies portable, authorized teaching records and held-out offline tests for capability recovery. No model training, provider call or deployment was run.
- [P02 · proposed](paper.md#p02-p2p): P2P Intelligence separates artifact stewardship, opt-in compute, restart authorization, and independent verification. Related public systems demonstrate components, not end-to-end recovery in this study.

## Search terms

shredded document reconstruction, synthetic jigsaw puzzles, edge matching, partial observability, identifiability, finite-budget recovery, workflow provenance, multi-agent audit, P2P Intelligence, adaptive teaching protocol, ATP-Teach, model capability recovery.

## Scope

Synthetic puzzle pilot only. No real documents, production workflow traces, model training or distributed deployment were evaluated. Where a record is absent or the search budget runs out, that alone does not establish impossibility. No public reproduction bundle is attached here.
