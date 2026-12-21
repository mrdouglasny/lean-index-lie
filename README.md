# lean-index-lie

Topical index for Lie algebra formalization in Lean 4. **[How to use this index in your project](https://github.com/mrdouglasny/lean-index/blob/main/docs/use-topic-index.md)**

**58,102 topic-matched declarations** across **26 repositories** (scanned 40 repos, 134,179 declarations).

Tracks Lean declarations related to:
- **Representation theory**: Lie modules, weight spaces, irreducibility, Schur's lemma
- **Lie algebras**: Lie rings, subalgebras, ideals, Killing form, Engel/Lie theorems
- **Root systems**: root pairings, Dynkin diagrams, Weyl/Coxeter groups, Cartan matrices

See [SELECTION.md](SELECTION.md) for exact selection criteria. See [REPOS.md](REPOS.md) for all indexed repositories.

## Indexed Repos

| Repository | Topic Matches | Description |
|-----------|:---:|-------------|
| [mathlib-initiative/Etingof-RepresentationTheory-draft1](https://github.com/mathlib-initiative/Etingof-RepresentationTheory-draft1) | 15,165 |  |
| [mathlib-initiative/EtingofRepresentationTheory](https://github.com/mathlib-initiative/EtingofRepresentationTheory) | 14,216 |  |
| [mathlib-initiative/EtingofRepresentationTheory-bak00](https://github.com/mathlib-initiative/EtingofRepresentationTheory-bak00) | 13,789 |  |
| [leanprover-community/mathlib4](https://github.com/leanprover-community/mathlib4) | 6,454 | Mathlib: the math library for Lean 4 |
| [TimmPeterson/lie-algebras](https://github.com/TimmPeterson/lie-algebras) | 2,777 | This repository formalizes a small part of the theory of Lie algebras in Lean... |
| [ramlaf/lean-LieGroups](https://github.com/ramlaf/lean-LieGroups) | 1,334 | A repository containing Lean formal verifications of basic results in the... |
| [xiaodaonaoyangyang-prog/Lie-Groups-Lie-Algebras-and-Their-Representations-V.-S.-Varadarajan-auth-lean4](https://github.com/xiaodaonaoyangyang-prog/Lie-Groups-Lie-Algebras-and-Their-Representations-V.-S.-Varadarajan-auth-lean4) | 1,302 | 关于李群李代数的形式化 |
| [rootkiller6788/mini-representation-lie-theory](https://github.com/rootkiller6788/mini-representation-lie-theory) | 1,085 | Representation theory and Lie theory built from scratch, learn algebraic... |
| [barriecooper/computational-representation-theory](https://github.com/barriecooper/computational-representation-theory) | 696 |  |
| [LieLean/LowDimSolvClassification](https://github.com/LieLean/LowDimSolvClassification) | 249 | Low-dimensional solvable Lie algebra classification (Lean 4) |
| [dlyakhov/polynomial-lieclosure](https://github.com/dlyakhov/polynomial-lieclosure) | 225 | Algorithm for checking finite-dimensionality of Lie algebras of planar... |
| [mlyean/lean-coxeter](https://github.com/mlyean/lean-coxeter) | 202 | Coxeter groups in Lean 4 |
| [shosonoda/lean-ridgelet](https://github.com/shosonoda/lean-ridgelet) | 171 | Lean formalization and Blueprint for integral-representation neural networks... |
| [rrtrytcg/dani-mainkar-graph-lie-algebras](https://github.com/rrtrytcg/dani-mainkar-graph-lie-algebras) | 93 | Papers, zero-dependency Lean 4 formalizations (58 audited theorems, 0 sorry),... |
| [makai891124-prog/das-distinction-foundations](https://github.com/makai891124-prog/das-distinction-foundations) | 61 | Zero-import Lean 4.35 formalization (90 audited theorems): single-distinction... |
| [bborisggg/gelfand-kirillov-g2-cn](https://github.com/bborisggg/gelfand-kirillov-g2-cn) | 51 | We characterize the obstruction towards existence of Weyl generators for simple... |
| [lean-dojo/FloatLib](https://github.com/lean-dojo/FloatLib) | 47 | Executable numerical representations with proof-backed semantics in Lean 4. |
| [mrdouglasny/TauCeti-reviews-pr62](https://github.com/mrdouglasny/TauCeti-reviews-pr62) | 46 | Supervised, question-driven review of TauCetiRoadmap PR #62... |
| [bjbraams/lean-POLY](https://github.com/bjbraams/lean-POLY) | 43 | Formalization of algebraic theory of polynomials; polynomials in ring theory,... |
| [stalex444/minkowski-lorentz-algebra](https://github.com/stalex444/minkowski-lorentz-algebra) | 39 | Invariant bilinear forms on the Lorentz Lie algebra so(3,1): the two-parameter... |
| [bicmr-ai4math/Group6-Formalization-on-Lie-algebra-rep](https://github.com/bicmr-ai4math/Group6-Formalization-on-Lie-algebra-rep) | 32 | Formalization of finite-dimensional Lie algebra representations (Lean 4) |
| [zhengbojin/COST](https://github.com/zhengbojin/COST) | 9 | Machine-checked Lean 4 core of COST (Consciousness as Operation System Theory):... |
| [awodey/joyal](https://github.com/awodey/joyal) | 6 |  |
| [sntntHb/dniester-problem-2-34-lean4](https://github.com/sntntHb/dniester-problem-2-34-lean4) | 5 | Standalone Init-only Lean 4 disproof of Dniester Notebook Problem 2.34 (A. N.... |
| [sicheng-tan/flag-major-unimodality](https://github.com/sicheng-tan/flag-major-unimodality) | 4 | Formalization in Lean 4 of the Adin–Brenti–Roichman flag-major unimodality... |
| [shubhamphal/arxiv-2510-21499](https://github.com/shubhamphal/arxiv-2510-21499) | 1 | Lean 4 formalization of integral positivity for equivariant K-theory modules... |

## Usage

### As a consumer

```bash
pip install git+https://github.com/mrdouglasny/lean-index.git
lean-index fetch-db mrdouglasny/lean-index-lie
lean-index search "Killing form"
lean-index search --kind theorem --topic lie-algebras
lean-index stats
```

### Building locally

```bash
pip install git+https://github.com/mrdouglasny/lean-index.git
cd lean-index-lie
lean-index init                # Downloads Mathlib cache + creates topic-filtered DB
lean-index update              # Discovers repos + indexes + matches topics
lean-index stats
lean-index preview-topics      # Estimate impact of changing topics.yaml
```

## CI

The database is rebuilt weekly and published as a GitHub release. Download the latest with:

```bash
lean-index fetch-db mrdouglasny/lean-index-lie
```

## License

Copyright 2026 Michael R. Douglas. MIT License.
