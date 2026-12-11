# Verification of ergodic-theory proofs (Wikipedia mainspace)

Verified 2026-12-11 by Muse (step-by-step check) with DeepSeek web chat as
second opinion. Both agreed on all four items. Pages fetched in full from
mainspace en.wikipedia.org.

## Birkhoff ergodic theorem
- No standalone article; "Birkhoff's ergodic theorem" redirects to
  "Ergodic theory", which states the theorem (pointwise + Birkhoff-Khinchin
  probabilistic form) but gives no proof.
- Statement correct. The L^p convergence claim as printed ("strong operator
  topology for 1 <= p <= infinity") is wrong at p = infinity: strong
  convergence holds for 1 <= p < infinity; p = infinity gives weak-*
  convergence in suitable settings, not strong.
- Diego's sandbox draft (User:Flyredeagle/sandbox/Birkhoff's ergodic
  theorem) contains a complete proof via the maximal ergodic lemma, which
  mainspace lacks.

## Kac's lemma
- Mainspace proof uses forward-image towers T^j(A_k). WRONG as stated for
  general (non-invertible) measure-preserving T: forward images need not be
  disjoint and mu(T^j(A_k)) = mu(A_k) need not hold. Valid if T is invertible
  (or invertible-equivalent). The classic pre-image proof (Walters, Petersen)
  is the correct general argument; the article's comparison section
  acknowledges the injectivity issue.
- Second version (integral = mu(M) - mu(E_0^*)) is the correct general form.

## Poincare recurrence theorem
- Proof CORRECT: B = non-returning subset of A; B, T^{-1}B, T^{-2}B, ...
  mutually disjoint; measure preservation + finite measure force mu(B) = 0.
- Minor: article calls T^{-n}(B) "forward images" [sic]; they are pre-images.
- Quantum version: correct sketch; existence of arbitrarily large return
  times (Kronecker approximation) asserted without proof.

## Von Neumann mean ergodic theorem
- No standalone article; redirects to "Ergodic theory" section.
- Proof sketch CORRECT for isometries (surjectivity not needed):
  H = ker(I-U) (+) closure of ran(I-U) (uses ker(I-U) = ker(I-U*) for
  isometries, not shown), telescoping averages (1/N)(I-U^N) -> 0 with bound
  2/N, density + uniform boundedness completes it. Gaps are fillable.

## Note on provenance
Diego generated these pages with Claude assistance; they are more complete
than the sandbox versions. Mathematical correctness as above; Wikipedia
moderation risk is about AI-generated content, verifiability and sourcing
(original-research appearance), not only correctness.
