# Conformal Field Theory — Graduate Course

**Graduate Course on Conformal Field Theory (CFT)**

---

## Overview

A serious graduate-level course in Conformal Field Theory, progressing
from the mathematical foundations through modern research topics:
representation theory, amplitudes, and quantum gravity. The course is
structured in stages — foundations, conformal symmetry in $d$ dimensions,
two-dimensional CFT, advanced 2D CFT, statistical-mechanics applications,
higher-dimensional CFT, mathematical structure, CFT and quantum gravity,
and modern research topics.

**Prerequisites:** Classical mechanics, electrodynamics, special
relativity, basic quantum mechanics.

---

## Repository Structure

```
ConformalFieldTheory/
├── README.md                    ← This file
├── CONVENTIONS.md               ← House conventions + open convention TODOs (B-1…B-24)
├── preamble.tex                 ← Shared LaTeX preamble (all documents)
├── master_document.tex          ← Compiles syllabus + Modules 1–3 + Deep Dives
├── Makefile                     ← Build everything
├── .gitignore                   ← Ignore LaTeX build artefacts (PDFs are kept)
│
├── syllabus/                    ← Course syllabus (Modules 1–30)
│   ├── cft_syllabus.tex
│   └── Makefile
│
├── module-1/                    ← Module 1: Symmetries in Classical and Quantum Physics
│   ├── module1.tex              ← Lectures 1–7 + exercises
│   ├── appendix-a.tex           ← Complete Solutions to Module 1 Exercises
│   ├── appendix-b.tex           ← Noether Derivation of Dilatation and Conformal Currents
│   ├── appendix-c.tex           ← Full Derivation of the Conformal Algebra
│   ├── appendix-d.tex           ← Worked Examples and Exercises on the Conformal Algebra
│   ├── appendix-e.tex           ← Why Mass Breaks Scale Invariance in Free Field Theory
│   ├── appendix-f.tex           ← When Scale Invariance Does Not Imply Conformal Invariance
│   └── Makefile                 ← Builds all seven Module 1 PDFs
│
├── module-2/                    ← Module 2: Geometry of Conformal Transformations
│   ├── module2.tex              ← Lectures 1–12 + exercises (see Appendix E)
│   ├── appendix-a.tex           ← Complete Derivation of the Conformal Killing Equation
│   ├── appendix-b.tex           ← Solution of the Conformal Killing Equation and Liouville's Theorem
│   ├── appendix-c.tex           ← Worked Geometry of Inversions and Special Conformal Transformations
│   ├── appendix-d.tex           ← Full Derivation of the Embedding Space Formalism
│   ├── appendix-e.tex           ← Exercises and Complete Solutions
│   └── Makefile                 ← Builds all six Module 2 PDFs
│
├── module-3/                    ← Module 3: Quantum Field Theory Background for CFT
│   ├── module3.tex              ← Lectures 1–12 + exercises + summary
│   ├── appendix-a.tex           ← Gaussian Path Integrals and Functional Determinants
│   ├── appendix-b.tex           ← Green Functions and Propagators in Position Space
│   ├── appendix-c.tex           ← Wick's Theorem and Correlation Functions
│   ├── appendix-d.tex           ← Ward Identities: The Quantum Implementation of Symmetry
│   ├── appendix-e.tex           ← The Conformal Algebra: From Symmetry Generators to Operator Relations
│   ├── appendix-f.tex           ← Critical Phenomena, Universality, and the Emergence of CFT
│   ├── appendix-g.tex           ← Free Massless Fields as Proto-Conformal Field Theories
│   ├── appendix-h.tex           ← Operator Product Expansions
│   ├── appendix-i.tex           ← Euclidean vs Lorentzian QFT: Wick Rotation, Reflection Positivity
│   └── Makefile                 ← Builds all ten Module 3 PDFs
│
├── module-4/                    ← Module 4: Conformal Algebra and Representation Theory
│   ├── module4.tex              ← Lectures 1–12
│   ├── appendix-summary.tex     ← Appendix roadmap (summaries A–P / A–L; A–F received)
│   ├── appendix-a.tex           ← Full Derivation of Radial Quantization
│   ├── appendix-a-extensions.tex ← Radial Quantization: worked examples + problems
│   ├── appendix-b.tex           ← Complete Proof of the State-Operator Correspondence
│   ├── appendix-c.tex           ← Highest-Weight Representations and Verma Modules
│   ├── appendix-d.tex           ← Descendant Counting, Multiplet Structure, Characters, Null States
│   ├── appendix-e.tex           ← Hermiticity, Radial Conjugation, Reflection Positivity
│   ├── appendix-f.tex           ← Unitarity Bounds in Conformal Field Theory
│   └── Makefile                 ← Builds all nine Module 4 PDFs
│
└── deep-dives/                  ← Advanced deep-dive topics (beyond Modules 1–3)
    ├── m1-deep-dives.tex        ← M1-X1–X5: stress tensors, scale vs conformal, unitarity
    ├── m2-deep-dives.tex        ← M2-X1–X5: Liouville, conformal geometry, AdS
    ├── m3-deep-dives.tex        ← M3-X1–X5: anomalies, Callan–Symanzik, ε-expansion
    ├── m4-preparation.tex       ← M4-X1–X4 + Advanced Material Preparing for Bootstrap
    └── Makefile                 ← Builds all four deep-dive PDFs
```

The layout mirrors `QuantumMechanics/` in the same repository
(`syllabus/` with its own `Makefile`, a shared `preamble.tex`, and a
`master_document.tex` that compiles everything as one PDF). Directory
names are lowercase with hyphens, as in `QuantumMechanics/paradigm-systems`.

---

## Module 1 — Symmetries in Classical and Quantum Physics

| # | Lecture | Key Topics |
|---|---------|------------|
| 1 | Why Symmetry Matters | What a symmetry is, passive vs active, continuous vs discrete, conservation laws |
| 2 | Lie Groups and Lie Algebras | Lie groups, infinitesimal transformations, Lie algebra, SO(2) |
| 3 | Poincaré Symmetry | Minkowski space, Lorentz transformations, Poincaré group, generators, algebra |
| 4 | Noether's Theorem | Statement, conserved charge, complex scalar field, energy–momentum tensor |
| 5 | Scale Symmetry | Dilatations, scaling dimensions, free massless scalar, critical phenomena |
| 6 | Conformal Symmetry | Definition, 2D example, special conformal transformation, conformal group |
| 7 | From Symmetries to CFT | Synthesis: correlators fixed by symmetry, the bootstrap viewpoint |

---

## Module 2 — Geometry of Conformal Transformations

| # | Lecture | Key Topics |
|---|---------|------------|
| 1 | Geometry of Angle Preservation | Euclidean refresher, what conformal means, why angles survive |
| 2 | Conformal Maps in Two Dimensions | Complex coordinates, holomorphic maps, infinite-dimensional symmetry |
| 3 | Conformal Killing Vectors | The central object: conformal Killing equation |
| 4 | Solving the Conformal Killing Equation | General solution, finite-dimensional group for $d \geq 3$ |
| 5 | Inversion | Inversion as a conformal map, spheres and their images |
| 6 | Building Special Conformal Transformations | SCTs from inversion–translation–inversion |
| 7 | Finite Conformal Group | Translations, rotations, dilatations, SCTs |
| 8 | Compactification of Euclidean Space | One-point compactification, conformal compactification |
| 9 | Conformal Compactification of Minkowski Space | Penrose diagrams, null infinity |
| 10 | Embedding Space | Projective null cone, homogeneous coordinates |
| 11 | Why SO(d+1,1)? | Conformal group as $SO(d+1,1)$ (Euclidean) / $SO(d,2)$ (Lorentzian) |
| 12 | Geometric View of Primary Fields | Primary fields from geometry |

---

## Module 3 — Quantum Field Theory Background for Conformal Field Theory

| # | Lecture | Key Topics |
|---|---------|------------|
| 1 | Why Correlation Functions Replace S-Matrix Elements | Correlators as the observables of CFT |
| 2 | Path Integral Foundations | Path integrals, from particles to fields |
| 3 | Generating Functionals | $Z[J]$, functional derivatives |
| 4 | Correlation Functions | $n$-point functions, connected vs disconnected |
| 5 | Gaussian Path Integrals | Free theory, determinants |
| 6 | Ward Identities | Quantum Noether theorem |
| 7 | Composite Operators | Normal ordering, operator mixing |
| 8 | Renormalization Group | Running couplings, beta functions |
| 9 | Fixed Points | RG fixed points, scale invariance |
| 10 | Critical Phenomena | Second-order phase transitions |
| 11 | Universality | Universality classes, critical exponents |
| 12 | Why CFTs are Fixed Points | The bridge from QFT to CFT |

---

## Module 4 — Conformal Algebra and Representation Theory

| # | Lecture | Key Topics |
|---|---------|------------|
| 1 | From Fields to Representations | Operators classified by $(\Delta, \text{spin})$ |
| 2 | Radial Quantization | Euclidean space, cylinder, dilatation as Hamiltonian |
| 3 | State-Operator Correspondence | Local operators ↔ states |
| 4 | Primary Operators | $K_\mu \mathcal{O}(0) = 0$ |
| 5 | Descendant Operators | $P_\mu$ descendants, levels |
| 6 | Conformal Multiplets | Conformal families |
| 7 | Highest-Weight Representations | Verma modules |
| 8 | Hermiticity Structure | Radial conjugation, reflection positivity |
| 9 | The Quadratic Casimir | Casimir eigenvalues |
| 10 | Unitarity Bounds | Scalar/vector/spin bounds |
| 11 | Short Multiplets and Conserved Currents | Null states, shortening |
| 12 | Representation-Theoretic View of Correlation Functions | OPE data, conformal blocks |

Appendices received so far: Summary/roadmap, A (radial quantization),
A Extensions (worked examples and problems), B (state-operator
correspondence), C (highest-weight representations and Verma modules),
D (descendant counting, characters, null states), E (hermiticity and
reflection positivity), F (unitarity bounds). The two summary mails
disagree on the full appendix list (A–P vs A–L); appendices G onwards
have not been received yet.

---

## Advanced Deep Dives — Beyond Modules 1–4

Second-layer material normally omitted even in graduate CFT courses,
aimed at a full PhD-level curriculum progressing toward bootstrap,
AdS/CFT, celestial CFT, modular forms, and modern research topics.

| File | Topics |
|---|--------|
| M1-X1–X5 | Improved stress tensors; scale vs conformal invariance; Noether currents; conformal algebra as $\mathfrak{so}(d+1,1)$; unitarity and positivity |
| M2-X1–X5 | Liouville's theorem in full detail; differential geometry of conformal transformations; conformal compactification; embedding space formalism; conformal geometry and AdS |
| M3-X1–X5 | Functional methods in QFT; conformal anomalies; Callan–Symanzik equation; universality and the $\epsilon$-expansion; free theories as exact bootstrap solutions |
| M4-X1–X4 + Bootstrap prep. | Highest weight representations; radial quantization; state-operator correspondence; unitarity bounds; advanced material preparing for bootstrap |

---

## Building the Materials

### Prerequisites

```bash
# LaTeX (TeX Live or MiKTeX)
pdflatex --version
```

### Build Everything

```bash
make
```

### Build a Single Document

```bash
# Syllabus only
cd syllabus && make

# One Module 1 file
cd module-1 && make module1.pdf

# One Module 2 file
cd module-2 && make module2.pdf

# One Module 3 file
cd module-3 && make module3.pdf

# One Module 4 file
cd module-4 && make module4.pdf

# One deep-dive file
cd deep-dives && make m1-deep-dives.pdf
```

### Clean

```bash
make clean       # remove .aux/.log/.out/.toc (keeps PDFs)
make distclean   # also remove PDFs
```

Each `.tex` file is a complete, compilable document: it declares its own
`\documentclass` and loads the shared preamble with `\input{../preamble.tex}`
(or `\input{preamble.tex}` at the top level).

---

## Conventions

- Metric signature $\eta_{\mu\nu} = \mathrm{diag}(-1, +1, +1, +1)$ unless
  stated otherwise.
- Generators are written with the convention
  $P_\mu = i\partial_\mu$, $M_{\mu\nu} = i(x_\mu\partial_\nu - x_\nu\partial_\mu)$,
  $D = -ix^\mu\partial_\mu$,
  $K_\mu = i(2x_\mu x^\nu\partial_\nu - x^2\partial_\mu)$.
  A few formulae reconstructed from equation images in the source emails
  are marked `% TODO: verify formula against source image` in the `.tex`
  files; please check them against the originals before presenting.
- The Euclidean conformal algebra is $\mathfrak{so}(d+1,1)$; the
  Lorentzian form is $\mathfrak{so}(d,2)$.

---

## Primary References

- Di Francesco, Mathieu & Sénéchal, *Conformal Field Theory*
- Ginsparg, *Applied Conformal Field Theory* (lectures)
- Simmons-Duffin, *TASI Lectures on the Conformal Bootstrap*
- Rychkov, *EPFL Lectures on Conformal Field Theory*
- Poland, Rattazzi & Simmons-Duffin, *The Conformal Bootstrap*

---

*Graduate Course on Conformal Field Theory · Modules 1–4 · Appendices A–F / A–E / A–I / Summary+A–F · Advanced Deep Dives*
