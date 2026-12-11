# Dynamical Systems — Graduate Course

**Graduate Course on Dynamical Systems**, in three sub-courses. One of
Diego's three large courses (with Conformal Field Theory and the
extended QFT course). Best-effort teaching project.

## The three sub-courses

| Sub-course | Angle | Syllabus |
|---|---|---|
| Smooth dynamics | Differentiable systems: hyperbolicity, bifurcations, attractors | `smooth-dynamics/syllabus.tex` |
| Ergodic theory | Measure-preserving systems: averages, mixing, entropy, thermodynamic formalism | `ergodic-theory/syllabus.tex` |
| Topological dynamics | Group actions on compact spaces: minimality, symbolic systems, structure theory | `topological-dynamics/syllabus.tex` |

Each syllabus has 12 modules in 4 parts, prerequisites, exercise
themes, an outlook section and references. They share examples
(horseshoes, Anosov systems, shifts, entropy) seen from three angles;
overlaps are cross-referenced rather than duplicated:

- Hyperbolicity: Smooth Dynamics Part II ↔ Topological Dynamics
  Modules 4, 8.
- Entropy and variational principle: Ergodic Theory Module 5 ↔
  Topological Dynamics Module 6.
- Thermodynamic formalism / Ruelle partition function: Ergodic Theory
  Part III, Topological Dynamics Module 12 — the bridge to statistical
  mechanics and, by formal analogy, to partition functions in the
  companion CFT course.
- Pesin theory / SRB measures: Smooth Dynamics Module 7 ↔ Ergodic
  Theory Module 9.
- Multiple recurrence / Ramsey theory: Ergodic Theory Module 10 ↔
  Topological Dynamics Module 11.

## Suggested order

1. **Topological dynamics** Parts I–II (language: minimality,
   symbolic systems) and **Ergodic theory** Part I (measure-preserving
   systems, ergodic theorems) in parallel.
2. **Smooth dynamics** Parts I–II (hyperbolicity) once manifolds/ODE
   background is in place.
3. Entropy and thermodynamic formalism (Ergodic II–III, Topological
   Module 6), then the frontier parts of each sub-course in any order.

## Building

Each sub-course folder has a Makefile (`make < /dev/null`); syllabuses
share `preamble.tex` at this level, adapted from the CFT course
preamble. PDFs are built by GitHub Actions, not committed.

## Provenance

Seed material from Gmail (Diego's old outlines, summer 2026):

- Ergodic theory: "ergodic theory syllabus", 29 Jun 2026
  (id `19f12ccb2292cc10`) — 7 modules, mapped onto the 12-module
  syllabus; thermodynamic formalism (Modules 7–8) newly structured
  2026-12-11.
- Topological dynamics: outlines of 7 Jul 2026
  (ids `19f3be73dd616004`, `19f3bef78309a1cc`) and 2 Sep 2026
  (id `1a062740d2c53bac`) — a 30-chapter outline compressed into
  12 modules, 2026-12-11.
- Smooth dynamics: no dedicated seed mail found (Gmail searched
  2026-12-11); newly structured 2026-12-11, aligned with the other
  two seeds' hyperbolicity/Pesin material.

Each `syllabus.tex` carries the same provenance note in its header
comment. Diego has briefly touched on the Ruelle partition function;
it is placed in Ergodic Theory Module 8 with the statistical-mechanics
connection stated as outlook/analogy, not overclaimed.
