# Conventions — Conformal Field Theory course

Single place to record the house conventions used across the course, so that
signs, factors of $i$, normalisations and signature choices are decided once
and applied everywhere. Add new conventions here as they are settled; move
items from the TODO list below into the relevant section when decided, with
the date and the files that were updated to match.

## Settled conventions

- Metric signature: $\eta = \mathrm{diag}(-,+,+,+)$ (mostly plus).
- Generators as differential operators: $P_\mu = i\partial_\mu$,
  $M_{\mu\nu} = i(x_\mu\partial_\nu - x_\nu\partial_\mu)$,
  $D = -i x\cdot\partial$, $K_\mu = i(2x_\mu x\cdot\partial - x^2\partial_\mu)$.
- Commutators: $[D,P_\mu] = iP_\mu$, $[D,K_\mu] = -iK_\mu$,
  $[K_\mu,P_\nu] = 2i(\eta_{\mu\nu}D - M_{\mu\nu})$.
- Maxwell field strength mass dimension $[F_{\mu\nu}] = d/2$ in $d$ dimensions
  (dimensionless coupling); equals 2 only at $d=4$.
- Virial current: with $j_D^\mu = x^\nu T^\mu{}_\nu + V^\mu$ and conserved
  symmetric $T$, conservation requires $T^\mu{}_\mu = -\partial_\mu V^\mu$.
  (House sign for $V^\mu$ itself still open: see B-1.)
- Scalar unitarity bound $\Delta \ge (d-2)/2$ comes from the level-2
  descendant $P^2|\Delta\rangle$, not level 1. (Presentation and norm
  conventions still open: see B-23, B-24.)
- Quadratic Casimir under the $i$-commutator conventions above: the
  $P\cdot K + K\cdot P$ term needs coefficient $1/(2i)$, not $1/2$, to have
  the real eigenvalue $\Delta(\Delta-d)$ on a scalar primary. (See B-2.)

## Sections to fill in as conventions are settled

- Signature and Wick rotation (Lorentzian vs Euclidean, where each is used): _TODO_
- Generator conventions ($i$ factors, Hermitian vs anti-Hermitian, $P^\dagger$ vs $K$): _TODO_
- Field variations ($\delta\phi$ definition, active vs passive, $\delta\mathcal{O}$ vs commutators): _TODO_
- Stress tensor (definition, trace, virial current, anomaly coefficients): _TODO_
- Normalisations (two-point functions, generating functional, couplings): _TODO_
- Embedding space (signature and group): _TODO_
- RG flow (beta-function and flow-parameter signs): _TODO_
- Anomalies (trace, axial; $R$ sign, $\tilde F$ definition): _TODO_

## Open convention TODOs (assigned to Diego)

From the content review of 2026-12-11 (B-1 to B-23), plus B-24 added
2026-12-11 from the DeepSeek second-opinion test. Each item: where it
occurs, the question, why it needs a decision, and what to provide.

### B-1

- Where: `module-1/appendix-b.tex:169–171`, `appendix-f.tex:76`, `appendix-e.tex:197`
- Question: House sign for the virial current: is scale invariance T^μ_μ=+∂_μV^μ (with j_D=xT−V) or −∂_μV^μ (with j_D=xT+V)?
- Why: Two reputable conventions disagree; both appear in the literature and the files currently mix them (M1-A4). Only he can pick the house convention.
- Needed: State which definition of V^μ / j_D^μ he wants; the other three places will then be flipped consistently.

### B-2

- Where: `module-1/appendix-d.tex:150–162`
- Question: Casimir: which generator convention does C₂ use — the course's i-commutators or the no-i convention of Rychkov/Dolan–Osborn?
- Why: The formula and the eigenvalue cannot both hold under the course's i-convention (M1-B1).
- Needed: Tell us the intended convention, or confirm the coefficient should be 1/2i on the PK term.

### B-3

- Where: `module-1/appendix-a.tex:301–337`; `module-2/appendix-c.tex:100–122`
- Question: SCT composition: I∘T(b)∘I or I∘T(−b)∘I? Is T(b) translation by +b or −b?
- Why: The computation uses −b while the label says T(b) (M1-A5, M2-P1); whether T(b) is defined as +b or −b is the lecturer's convention.
- Needed: Confirm the intended composition and the definition of T(b); correct the label or the computation.

### B-4

- Where: `module-2/appendix-d.tex:32,36–39`; `module2.tex:422`; `deep-dives/m2-deep-dives.tex:195`
- Question: Embedding space: is the house convention ℝ^{d+1,1} with **one** minus sign (group SO(d+1,1)), or the printed diagonal with **two** minuses (signature (d,2), group SO(d,2))?
- Why: Both conventions exist in the literature (one for Euclidean, one for Lorentzian CFT); the text currently asserts both at once (M2-D3, DD-A2). No source image can settle which the course intends — it is a choice.
- Needed: Pick one, and state whether App. D's "two minus signs" sentence and the diagonal should be corrected to a single minus, or the space relabelled ℝ^{d,2}.

### B-5

- Where: `module2.tex:182–199`; `module-2/appendix-a.tex:49–62`
- Question: Infinitesimal metric variation: minus sign (Lecture 3) or plus sign (App. A, Lie derivative)? Related: is g′_μν(x′)=Ω²g_μν (`module2.tex:84`) the active or passive convention?
- Why: Both sign conventions are used in textbooks depending on the definition of δg; the contradiction (M2-D1) can only be resolved by fixing the course's definition.
- Needed: State the definition of δg (at fixed x vs at x′) and which sign follows; confirm or correct Lecture 3 and Appendix A accordingly.

### B-6

- Where: `module-3/appendix-e.tex:50–51` vs `appendix-d.tex:373` vs `appendix-e.tex:258` and `module-1/module1.tex:218`
- Question: Is δ𝒪=i[Q,𝒪] or [Q,𝒪]=δ𝒪, and is δφ the pullback φ(x−a) or the commutator variation U†φU−φ?
- Why: Both conventions exist in the literature (Peskin & Schroeder vs DFMS), and the notes currently use both, which makes the E.2 derivation sign-wrong (M3-A3) and D.4 internally contradictory (M3-A2).
- Needed: State which convention is the house one (one sentence), and confirm whether [P_μ,φ]=−i∂_μφ together with P_μ=i∂_μ as a differential operator is what he intends; the derivations will then be fixed to match.

### B-7

- Where: `module-1/appendix-b.tex:99–108`
- Question: δφ in App. B: define it explicitly (field variation at fixed x under e^{−iεD} / Lie derivative)?
- Why: Sign vs Lecture 2 + App. C/D is unexplained (M1-B4); a one-line definition fixes it, but the definition is his.
- Needed: Provide/approve the one-line definition of δφ (and whether ε^μ or b^μ is the SCT parameter).

### B-8

- Where: `module-1/appendix-a.tex:95–102`
- Question: Translation generator: keep P̂=−i∇ (QM, U=e^{−ia·P}) alongside P_μ=i∂_μ (field theory), and is "active/passive" the explanation?
- Why: Sign difference is a U-exponent convention, not active/passive as stated (M1-B5).
- Needed: Confirm the explanation to print, or the single convention to use throughout.

### B-9

- Where: `module3.tex:275,279`; `appendix-a.tex:202`; `appendix-b.tex:89`; `appendix-c.tex:54`; `appendix-f.tex:283` vs `appendix-d.tex:145`, `appendix-i.tex:89,98`
- Question: Are the +m² actions meant as Euclidean throughout (in which case Lecture 5 needs an explicit "we now work in Euclidean signature" line), or should Lecture 5 / App. B / App. C carry the Lorentzian −m² form with the Euclidean form introduced only at the Wick rotation?
- Why: Both readings are internally used (M3-A1); the correction is a labelling sentence, not a formula change, but only he can decide it.
- Needed: Confirm the intended reading for each file (one line each is enough).

### B-10

- Where: `module-3/appendix-f.tex:330`
- Question: c-theorem sign: with the course's β(g)=μ dg/dμ, does he want μ dc/dμ ≥ 0 (so c_UV ≥ c_IR), or is his t the RG "time" running UV→IR (in which case dc/dt ≤ 0 is right and the β definition needs the matching sign note)?
- Why: The two reputable conventions disagree by exactly this sign (M3-B2).
- Needed: Tell us which flow-parameter convention he uses; no source image can settle it, it is a definitional choice.

### B-11

- Where: `module-3/appendix-f.tex:270`
- Question: Relevant-coupling flow: is g(μ) the dimensionful or the dimensionless running coupling, and in which direction (increasing μ = UV, or decreasing μ = IR) is it supposed to grow for a relevant operator?
- Why: The formula as written is backwards for the dimensionless coupling (M3-B1), but it cannot be corrected without knowing which object he means.
- Needed: Specify the meaning of g(μ) and the flow direction.

### B-12

- Where: `module-3/appendix-g.tex:300`
- Question: Maxwell stress-tensor definition behind G.20 (trace sign +/−(d−4)/4)?
- Why: The trace sign depends on his T_μν definition, which the appendix never writes down (M3-B4). Conclusion (d=4 only) is unaffected either way.
- Needed: Either confirm the sign against the source image, or supply his T_μν for Maxwell so the trace can be recomputed.

### B-13

- Where: `module-3/appendix-a.tex:400`; `module-3/appendix-d.tex:421`
- Question: Confirm the two anomaly coefficients that depend on unstated normalisations: 2D trace anomaly c/24π R (sign depends on his R sign convention, never stated); axial anomaly (coefficient depends on the normalisation of F̃^{μν}, never defined, and on the assumed fermion content).
- Why: Normalisations are his, not derivable from the text (M3-B7, M3-B8).
- Needed: Confirm both against the source images, or state the R sign convention and the F̃ definition (one line each).

### B-14

- Where: `deep-dives/m3-deep-dives.tex:142` vs `module-3/appendix-a.tex:404`
- Question: 2D trace anomaly — pick the house value: −c/12 R or c/(24π) R?
- Why: The two differ by sign and 2π; which is right depends on his R-sign, signature, and T-normalisation conventions, not stated anywhere (DD-A4).
- Needed: State the convention (Euclidean/Lorentzian, sign of R, normalisation of T) and say which of the two formulas — or what corrected third form — is the house one; apply it in both files.

### B-15

- Where: `deep-dives/m1-deep-dives.tex:160` vs `module-3/appendix-d.tex:227`
- Question: Spin-matrix convention Σ_i^{μν}: the i in "+2i x_{iν} Σ_i^{μν}" is correct iff Σ is Hermitian, wrong iff Σ is the anti-Hermitian representation used in App. D; the dive never defines Σ (DD-B2).
- Why: Only the lecturer's definition settles it.
- Needed: Define Σ once (Hermitian vs anti-Hermitian, explicit action on vectors) and confirm or delete the i in the SCT Ward identity.

### B-16

- Where: `deep-dives/m3-deep-dives.tex:220–223` vs `module-3/module3.tex:448–451`
- Question: Wilson–Fisher coupling normalisation: g\* = 6ε/(N+8) vs 16π²/3 ε (N=1) — a factor 8π² (DD-B4).
- Why: The factor is a coupling-definition choice (O(N) Lagrangian and what g multiplies are never given in the dive).
- Needed: Give the O(N) Lagrangian and coupling definition used in M3-X4, confirm the intended rescaling (reviewer's derivation: g_dive = g_module3/(8π²) for N=1), and add one sentence bridging the two values.

### B-17

- Where: `deep-dives/m3-deep-dives.tex:51` vs `module-3/module3.tex:261`
- Question: Generating functional: W[J] = −i log Z[J] or W[J] = ln Z[J]?
- Why: Each is standard in its signature; the files currently use both (DD-B6).
- Needed: Pick one house definition and have it applied uniformly.

### B-18

- Where: `module-1/module1.tex:413` vs `module-3/module3.tex:104–110` vs `deep-dives/m2-deep-dives.tex:216–222`
- Question: Two-point-function normalisation: unit, 1/4π²x² in d=4, or free C₁₂?
- Why: Unit vs 1/4π² are both standard; only he can declare the house normalisation (DD-A5).
- Needed: Declare one normalisation for the course and say whether M3-X5's 4-point function (coefficient 1) or Module 3's 2-point (1/4π²) is to change.

### B-19

- Where: `module2.tex:479–487`
- Question: Primary-field law: φ′(x′)=Ω^{−Δ}φ(x) — is this the lecturer's active/passive convention, and is Δ defined elsewhere in his source?
- Why: The sign of the exponent flips between active and passive conventions in different texts; Δ is never defined in Module 2. Internal consistency of the two printed forms was verified, not the convention choice.
- Needed: Confirm the exponent sign is as intended and say where Δ should be defined / cross-referenced (Module 1 Lecture 5, or a new definition in Lecture 12).

### B-20

- Where: `module-2/appendix-b.tex:105–116`; `module2.tex:354–363`
- Question: Liouville's theorem: what hypotheses (domain, regularity, orientation, local vs global) did the lecturer intend?
- Why: The printed statement (M2-P4) omits qualifications textbooks include; tightening it requires knowing how much rigour the course aims at.
- Needed: State the intended hypotheses (e.g. connected domain, C¹/smooth, orientation-preserving) and whether reflections/inversion should be mentioned.

### B-21

- Where: `deep-dives/m2-deep-dives.tex:126–130`
- Question: Weyl tensor: does [μν] include the ½ or not (decides R/6 vs R/3 in the scalar term)?
- Why: Both bracket conventions exist; the formula as written is correct only under one (DD-B7).
- Needed: Pick the bracket convention and confirm the coefficient.

### B-22

- Where: `deep-dives/m1-deep-dives.tex:173–186` vs `module-1/appendix-f.tex:270–290` and `module-3/appendix-f.tex:324–336`
- Question: Polchinski 4D status and Riva–Cardy unitarity: is the 4D claim a theorem, a theorem-under-assumption, or open? Which assumption does Riva–Cardy evade?
- Why: Expert judgements about the literature (DD-B3, DD-B5).
- Needed: Say how to phrase the 4D statement (assumptions named) and which assumption Riva–Cardy evades (discrete spectrum / stress-tensor status / unitarity), so M1-X2 and App. F agree.

### B-23

- Where: `module-1/appendix-d.tex:255–266`; `deep-dives/m4-preparation.tex:176–180`
- Question: Scalar bound: confirm the intended derivation of Δ≥(d−2)/2 is via level-2 descendants, and what norm/computation to show.
- Why: Level-1 route as written is mathematically wrong (M1-A3, DD-B1); the correct route needs his choice of presentation.
- Needed: Confirm the level-2 route, or supply the computation from his lecture notes.

### B-24

- Where: `module-1/appendix-d.tex:255–266`; `deep-dives/m4-preparation.tex:176–180` (scalar bound derivation)
- Question: Under the course's $i$-conventions ($P_\mu=i\partial_\mu$, $D=-ix\cdot\partial$, $[D,P_\mu]=iP_\mu$), $P_\mu$ shifts the $D$-eigenvalue by $i$, not by 1, and the level-1 descendant "norm" $\langle\Delta|K_\mu P^\mu|\Delta\rangle = 2id\Delta$ is imaginary. How should the unitarity-bound derivation be presented: (a) switch to Hermitian generators ($P_\mu=-i\partial_\mu$, $[D,P_\mu]=-iP_\mu$, $P_\mu^\dagger=K_\mu$) for the representation-theory part, (b) keep the $i$-conventions and define the norm with the extra factors of $i$ made explicit, or (c) state the bound in Euclidean conventions and say so?
- Why: Raised by DeepSeek in the 2026-12-11 second-opinion test (it disagreed with the level-2 claim on exactly these grounds). The physics (bound from level 2) is not in dispute; the presentation under the house $i$-conventions is. Closely related to B-2 (Casimir $1/(2i)$) and B-23 (level-2 route).
- Needed: Pick (a), (b) or (c); the appendix derivation will then be written to match, and the choice recorded in the generator-conventions section above.
