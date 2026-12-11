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

- Hyperbolicity: Smooth Dynamics Modules 0, 5–6, 9 ↔ Topological
  Dynamics Modules 4, 8.
- Entropy and variational principle: Ergodic Theory Module 5 ↔
  Topological Dynamics Module 6.
- Thermodynamic formalism / Ruelle partition function: Ergodic Theory
  Part III, Topological Dynamics Module 12 — the bridge to statistical
  mechanics and, by formal analogy, to partition functions in the
  companion CFT course.
- Pesin theory / SRB measures: Smooth Dynamics Modules 0, 3 ↔
  Ergodic Theory Module 9.
- Multiple recurrence / Ramsey theory: Ergodic Theory Module 10 ↔
  Topological Dynamics Module 11.

## Suggested order

1. **Topological dynamics** Parts I–II (language: minimality,
   symbolic systems) and **Ergodic theory** Part I (measure-preserving
   systems, ergodic theorems) in parallel.
2. **Smooth dynamics** Module 0 and Parts I–II (hyperbolicity) once manifolds/ODE
   background is in place.
3. Entropy and thermodynamic formalism (Ergodic II–III, Topological
   Module 6), then the frontier parts of each sub-course in any order.

## Building

Each sub-course folder has a Makefile (`make < /dev/null`); syllabuses
share `preamble.tex` at this level, adapted from the CFT course
preamble. PDFs are built by GitHub Actions, not committed.

## Provenance

Seed material (Diego's old outlines, summer 2026; Gmail unless noted):

- Ergodic theory: Diego's own Wikipedia sandbox page
  "User:Flyredeagle/sandbox/Ergodic theory" (38.6 KB, 56 headings;
  CC BY-SA), accessed 2026-12-11, plus his supporting sandbox
  drafts "Birkhoff's ergodic theorem", "Kac's lemma" and
  "Mean ergodic theorem" as worked-proof sources for Modules 1–2.
  Earlier Gmail seed "ergodic theory syllabus", 29 Jun 2026
  (id `19f12ccb2292cc10`). Revised 2026-12-11 to align with the
  sandbox headings; thermodynamic formalism (Modules 7–8, Ruelle
  partition function) retained.
- Topological dynamics: Diego's own Wikipedia sandbox page
  "User:Flyredeagle/sandbox/Topological dynamics" (7.3 KB;
  CC BY-SA), accessed 2026-12-11. Earlier Gmail outlines of
  7 Jul 2026 (ids `19f3be73dd616004`, `19f3bef78309a1cc`) and
  2 Sep 2026 (id `1a062740d2c53bac`). Revised 2026-12-11 to align
  with the sandbox headings (definition/scope, recurrence,
  transitivity/shadowing/hyperbolicity, chaos/entropy/complexity,
  minimal systems/group actions).
- Smooth dynamics: Diego's own Wikipedia sandbox page
  "User:Flyredeagle/sandbox/Smooth dynamics" (last edited
  15 Aug 2026; CC BY-SA), accessed 2026-12-11 — the 12 modules
  follow its numbered units 1.1–12.4, preceded by its introduction
  and hyperbolicity overview as Module 0. "Draft:Smooth dynamics"
  is the shorter version. (An earlier newly-structured draft of
  2026-12-11 was replaced by this version the same day.)

Each `syllabus.tex` carries the same provenance note in its header
comment. Diego has briefly touched on the Ruelle partition function;
it is placed in Ergodic Theory Module 8 with the statistical-mechanics
connection stated as outlook/analogy, not overclaimed.
