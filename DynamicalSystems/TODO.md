# TODOs — Dynamical Systems course

## Proof fixes from verification (2026-12-11, see ergodic-theory/VERIFICATION.md)
- [ ] Kac's lemma: replace forward-image tower proof with classic pre-image
      proof (valid for non-invertible measure-preserving T), in course
      material and, if Diego decides, on Wikipedia mainspace.
- [ ] Birkhoff L^p convergence: correct endpoint claim — strong convergence
      1 <= p < infinity; p = infinity weak-* only.
- [ ] Von Neumann: fill decomposition gap ker(I-U) = ker(I-U*) for
      isometries; add telescoping bound 2/N and density argument.
- [ ] Birkhoff proof: course version from sandbox maximal-ergodic-lemma
      proof (mainspace has statement only); verify step by step before use.
- [ ] Poincare: fix "forward images" mislabel for T^{-n}(B); supply
      Kronecker approximation step in quantum version.

## Wikipedia provenance / moderation
- [ ] Sandbox pages are seed material; mainspace versions generated with
      Claude assistance. Moderation risk is AI-content/verifiability/sourcing,
      not only correctness. Anchor any mainspace proof to published sources
      (Walters, Petersen, Einsiedler-Ward, Reed-Simon).
- [ ] Diego moved course work to GitHub because Wikipedia was getting messy;
      the "Dynamical system" page was subject to attempted edit wars
      (Diego, 2026-12-11). GitHub repo is source of truth for the course.

## Course scope
- [x] First three sub-courses: smooth dynamics, ergodic theory, topological
      dynamics (syllabuses on branch dynamical-systems/syllabuses).
- [ ] Nested topics (Birkhoff, Kac, mean ergodic theorem) as worked-proof
      units inside ergodic theory, after proof fixes above.

## Lean formalizations (checked 2026-12-11)
- Von Neumann mean ergodic theorem: IN Mathlib
  (Mathlib.Analysis.InnerProductSpace.MeanErgodic;
  ContinuousLinearMap.tendsto_birkhoffAverage_orthogonalProjection).
- Maximal ergodic inequality: IN Mathlib.
- Birkhoff pointwise ergodic theorem: NOT in Mathlib. External formalizations:
  mseri/BET (Birkhoff ergodic theorem project), facebookresearch/atlas-lean
  MathlibExt/Dynamics/Ergodic/Birkhoff.lean, AI-written ergodic-theory/Oseledets
  project (Claude-generated, kernel-checked), Shannon information theory Lean
  library (birkhoff_ergodic_ae).
- Poincare recurrence / Kac's lemma: no Mathlib formalization found in search;
  verify before claiming absence.
- Google AI repo: DeepMind "Formal Papers" (Gemini-generated Lean formalizations
  of ~28k papers, PaperLib + yearly repos; expect errors per README) and
  google-deepmind/formal-conjectures (statements benchmark). Classic ergodic
  theorems would appear only via formalized papers, not as curated entries;
  check PaperLib before relying on it.
