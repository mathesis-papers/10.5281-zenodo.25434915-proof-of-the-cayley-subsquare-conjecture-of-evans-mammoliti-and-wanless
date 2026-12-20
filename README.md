# Proof of the Cayley subsquare conjecture of Evans, Mammoliti and Wanless

**Authors:** Haobo Ma, Wenlin Zhang

We prove Conjecture 4.1 of Evans, Mammoliti and Wanless (arXiv:1911.05912v2, §4, p. 9) by applying Olson's product bound to the missing symbols in a finite subgroup. In the Cayley table of any group, a finite rectangle with exactly m symbols, more than m/2 rows and more than 2m/3 columns lies in a unique Latin subsquare of order m. For a family of rectangles satisfying these bounds in either orientation relative to the total number of symbols, each rectangle already contains all the symbols.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25434916](https://doi.org/10.5281/zenodo.25434916)
- Concept DOI: [https://doi.org/10.5281/zenodo.25434915](https://doi.org/10.5281/zenodo.25434915)
- License: CC-BY-4.0
- Version: 1
- Mathesis record: [evans-mammoliti-wanless-2021-cayley-subsquares](https://mathesis-omega-research.apps.chrono-ai.fun/papers/evans-mammoliti-wanless-2021-cayley-subsquares?version=1)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Proof of the Cayley subsquare conjecture of Evans, Mammoliti and Wanless. Mathesis, version 1. https://doi.org/10.5281/zenodo.25434916

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/950e9e8b5ba2773e375b9afedd83f80ff2d51e2c/D5/S3/Combinatorics/CayleyTables/EvansMammolitiWanless.lean) | No public receipt |
| Lemma (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/950e9e8b5ba2773e375b9afedd83f80ff2d51e2c/D5/S3/Combinatorics/CayleyTables/EvansMammolitiWanless.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/950e9e8b5ba2773e375b9afedd83f80ff2d51e2c/D5/S3/Combinatorics/CayleyTables/EvansMammolitiWanless.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/950e9e8b5ba2773e375b9afedd83f80ff2d51e2c/D5/S3/Combinatorics/CayleyTables/EvansMammolitiWanless.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
