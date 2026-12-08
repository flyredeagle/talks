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
├── preamble.tex                 ← Shared LaTeX preamble (all documents)
├── master_document.tex          ← Compiles syllabus + Module 1 + Appendices A–F
├── Makefile                     ← Build everything
├── .gitignore                   ← Ignore LaTeX build artefacts (PDFs are kept)
│
├── syllabus/                    ← Course syllabus (Modules 1–30)
│   ├── cft_syllabus.tex
│   └── Makefile
│
└── module-1/                    ← Module 1: Symmetries in Classical and Quantum Physics
    ├── module1.tex              ← Lectures 1–7 + exercises
    ├── appendix-a.tex           ← Complete Solutions to Module 1 Exercises
    ├── appendix-b.tex           ← Noether Derivation of Dilatation and Conformal Currents
    ├── appendix-c.tex           ← Full Derivation of the Conformal Algebra
    ├── appendix-d.tex           ← Worked Examples and Exercises on the Conformal Algebra
    ├── appendix-e.tex           ← Why Mass Breaks Scale Invariance in Free Field Theory
    ├── appendix-f.tex           ← When Scale Invariance Does Not Imply Conformal Invariance
    └── Makefile                 ← Builds all seven Module 1 PDFs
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

*Graduate Course on Conformal Field Theory · Module 1 · Appendices A–F*
