# Provenance — Conformal Field Theory course files

This file records how the LaTeX sources and PDFs in `ConformalFieldTheory/`
were produced, so the work is traceable back to the original request, the
source emails, the model that built them, and the toolchain that compiled
them. It is committed alongside the course files.

## 1. What Diego asked for

Two requests from Diego (WhatsApp, 2026-12-08, Europe/Brussels):

### Request 1 — 2026-12-08 19:44 CET

> Cool now in GitHub you should find a public talks repo and a subdirectory
> called conformal field theory can you create a set of text files to upload
> and commit in GitHub ? Please safeguard the formulas inside the files. Can
> you create latex files and Makefile based build script . Please create a
> set of subdirectories like the quantum mech course in the same repo. If you
> have questions let me know

### Request 2 — 2026-12-08 19:56 CET

> Please push pdf too too he repo is supporting a public website too. Add in
> the commit also the prompt, and what I asked you as a supporting file,
> include model version and such so that is traceable. Please use a separate
> branch that I can merge later you can branch from current main and remove
> existing txt files as needed

## 2. Build instructions given to the builder

Summarised from the task handed to the agent that built the files:

- Mirror the structure of the Quantum Mechanics course in the same repo
  (`flyredeagle/talks`, folder `QuantumMechanics/`): a shared `preamble.tex`,
  a `master_document.tex` compiling everything, a `Makefile` per folder
  (top-level, `syllabus/`, `module-1/`), a `README.md`, and a `.gitignore`
  for LaTeX build artefacts.
- Content comes from Diego's six Gmail messages of 2026-12-08 (see §4).
- Transcribe every formula into proper LaTeX. The source emails render
  equations as inline images — do **not** leave image placeholders
  (`cid:`) and do **not** drop equations. Where an equation exists only as
  an image and is ambiguous, use the standard CFT/field-theory form, mark
  it with a `% TODO: verify formula against source image` comment, and
  list it (see §6).
- Each `.tex` file must be a complete, compilable standalone document
  (`\documentclass` + `\input{../preamble.tex}`); the master document
  includes them with the `standalone` package (default options, no
  `subpreambles=true`, to avoid duplicate-`\newcommand` errors).
- Use lowercase directory names in QM style (`module-1/`, `syllabus/`).
- Compile everything with `pdflatex` via the Makefiles and verify the
  resulting PDFs. Do not push to GitHub from the build step; the push
  (branch `cft/module-1`) is a separate, approved step.

## 3. Model and environment

- Agent: Muse — Meta's personal AI agent (Muse).
- Model: **Muse Spark**, version **Muse Spark 1.3**.
- Built: **2026-12-08**, Europe/Brussels (CET).
- Build machine: the agent's own Linux virtual machine
  (Ubuntu 24.04.5 LTS, Noble Numbat).
- TeX toolchain installed for this build (Ubuntu 24.04 `apt`, TeX Live 2023):
  - `texlive-latex-base`, `texlive-latex-recommended`, `texlive-latex-extra`,
    `texlive-fonts-recommended`, `texlive-science`, `texlive-pictures`,
    `texlive-base`, `texlive-lang-greek` — all version **2023.20240207-1**
    (Debian/Ubuntu packaging of TeX Live 2023).
  - `latexmk` 1:4.83-1 (installed; the build itself uses plain `pdflatex`
    via the Makefiles).
  - `pdfTeX 3.141592653-2.6-1.40.25 (TeX Live 2023/Debian)`,
    kpathsea version 6.3.5.
  - All packages required by `preamble.tex` were verified present with
    `kpsewhich`: geometry, amsmath, amssymb, amsthm, physics, braket,
    booktabs, longtable, tabularx, multirow, enumitem, fancyhdr, xcolor,
    hyperref, parskip, tcolorbox (skins, breakable), standalone.

## 4. Sources

### GitHub repository

- Repository: **flyredeagle/talks** (public, "Talks and Courses", language TeX)
- Base branch: **main**
- Head commit at build time: `abeed7c74c7e1092e0f0b2ef7d4d2c963f2b334b`
  ("Update syllabus.txt with test content", 2026-12-08T14:35:48Z)
- Proposed branch for the commit: **cft/module-1**, branched from `main`
  at the head commit above. Diego merges it later.
- Existing files in `ConformalFieldTheory/` before this work:
  - `README.txt` — empty (1 byte); to be **removed**.
  - `syllabus.txt` — 52-byte placeholder ("???????? test ??????????"
    / "??? you blocked paste ????"); to be **removed**.
  - Neither file is overwritten by the new set; they are deleted in the
    same commit, as Diego asked.

### Gmail sources (all from Diego Bragato, 2026-12-08)

| Message ID | Subject | Content |
|---|---|---|
| `1a256187b584821f` | CFT syllabus | Course syllabus — 30 modules in 9 parts + 3-course sequence |
| `1a25627da82298f0` | Module 1 | Module 1: Symmetries in Classical and Quantum Physics (Lectures 1–7, exercises, reading list) |
| `1a25648fb0643ad5` | module 1 - appendixes | Appendix A (Problems 1–9), Appendix B (B.1–B.8), Appendix C (C.1–C.8) |
| `1a25657d00972ea7` | Module 1: appendix D | Appendix D: worked examples 1–9, exercises D1–D24, pedagogical note |
| `1a2565bb285a004c` | module 1 appendix E | Appendix E: Why Mass Breaks Scale Invariance (E.1–E.15 + summary table) |
| `1a25660d78f78277` | Module 1 - appendix F | Appendix F: When Scale Invariance Does Not Imply Conformal Invariance (F.1–F.15 + summary table) |

### Quantum Mechanics templates adapted

From `flyredeagle/talks`, folder `QuantumMechanics/`:

- `paradigm-systems/preamble.tex` → `preamble.tex` (packages, colours,
  tcolorbox styles, theorem environments, header/footer; retitled for CFT)
- `paradigm-systems/master_document.tex` → `master_document.tex`
  (title page + table of contents + `\input` structure)
- `paradigm-systems/README.md`, `BraKet/README.md`, `Operators/README.md`
  → `README.md`
- `syllabus/Makefile` → `syllabus/Makefile` and top-level `Makefile`
  pattern (`all` / `clean` / `distclean`)
- `pedagogy/Makefile` → `module-1/Makefile` pattern (multiple explicit
  PDF targets)
- `syllabus/quantum_mechanics_syllabus.tex` (header only) → package /
  colour / tcolorbox setup in `preamble.tex`
- `BraKet/.gitignore` → `.gitignore` (LaTeX artefacts section)

Two deliberate deviations from the QM templates, both noted in the files:

1. The QM `preamble.tex` bundles `\documentclass`; the CFT `preamble.tex`
   is a true fragment (no `\documentclass`), so each `.tex` file is a
   complete compilable document.
2. A latent QM bug was fixed: the paradigm-systems preamble uses
   `chemgreen` in the `ugprobbox` style without defining it. It is defined
   here (RGB 20,100,60).

## 5. Files in this set

Source files (15 files, 3,055 lines, plus this file):

| Path | Lines | Content |
|---|---|---|
| `README.md` | 132 | Course overview, layout, build instructions |
| `preamble.tex` | 173 + 3* | Shared preamble (see fix note below) |
| `master_document.tex` | 79 | Master document (syllabus + Module 1 + A–F) |
| `Makefile` | 23 | Top-level build: all 9 PDFs |
| `.gitignore` | 24 | LaTeX artefacts (PDFs are allowed to be committed) |
| `syllabus/cft_syllabus.tex` | 402 | Syllabus |
| `syllabus/Makefile` | 15 | Builds `cft_syllabus.pdf` |
| `module-1/module1.tex` | 487 | Module 1 |
| `module-1/appendix-a.tex` | 337 | Appendix A |
| `module-1/appendix-b.tex` | 205 | Appendix B |
| `module-1/appendix-c.tex` | 190 | Appendix C |
| `module-1/appendix-d.tex` | 296 | Appendix D |
| `module-1/appendix-e.tex` | 303 | Appendix E |
| `module-1/appendix-f.tex` | 344 | Appendix F |
| `module-1/Makefile` | 45 | Builds the 7 Module 1 PDFs |
| `PROVENANCE.md` | — | This file |

\* `preamble.tex` grew by 3 lines during the compile step (see §6, fix 1).

Compiled PDFs (built with the Makefiles, `pdflatex`, two passes each;
all A4, 595.276 × 841.89 pts):

| PDF | Pages | Size (bytes) |
|---|---|---|
| `syllabus/cft_syllabus.pdf` | 8 | 161,561 |
| `module-1/module1.pdf` | 7 | 243,807 |
| `module-1/appendix-a.pdf` | 4 | 201,800 |
| `module-1/appendix-b.pdf` | 3 | 127,574 |
| `module-1/appendix-c.pdf` | 3 | 141,662 |
| `module-1/appendix-d.pdf` | 5 | 207,131 |
| `module-1/appendix-e.pdf` | 5 | 166,624 |
| `module-1/appendix-f.pdf` | 5 | 188,207 |
| `master_document.pdf` | 46 | 451,917 |

The PDFs are committed alongside the `.tex` sources because the repository
supports a public website, as Diego asked. Build artefacts (`.aux`, `.log`,
`.out`, `.toc`) are ignored by `.gitignore` and are not committed.

## 6. Verification status

- Syntax checks (before compiling): braces balanced, `\begin`/`\end`
  environments balanced, `$` counts even, exactly one `\documentclass` +
  `\begin{document}` + `\end{document}` per standalone file, zero `cid:`
  / image placeholders in any `.tex` file. All passed.
- First full `make` run **failed** at `module-1/appendix-e.tex`, line 221:
  `! Undefined control sequence` — `\slashed` (Feynman slash in
  `S = \int d^d x\,\bar\psi\,(i\slashed{\partial} - m)\psi`).
  Because the Makefiles call plain `pdflatex` (interactive mode), the run
  waited at the `?` prompt and had to be stopped. No other file failed.
- **Fix 1 (only `.tex` fix made):** added `\usepackage{slashed}` to
  `preamble.tex` (the `slashed` package ships with TeX Live 2023,
  `carlisle/slashed.sty`, and was already installed). No physics content
  was changed; the formula in `appendix-e.tex` is untouched.
- Second full `make` run: **exit 0, all 9 PDFs built**. The syllabus PDF
  was then rebuilt from a clean state so that every PDF comes from the
  final preamble. Final check of every `.log`: **zero `!` errors**.
  (One recurring warning, `Couldn't patch \deferred@thm@head!`, is a
  known harmless amsthm/hyperref interaction and appears in the QM
  sources' builds as well.)
- PDF spot checks with `pdftotext -layout` — every PDF contains its
  expected content, e.g. syllabus → "Conformal Field Theory";
  module1 → "Poincaré"; appendix-a → "Problem 1: Rotations in two
  dimensions form SO(2)"; appendix-b → "Noether Derivation of Dilatation
  and Conformal Currents"; appendix-c → "Full Derivation of the Conformal
  Algebra Beyond the Poincaré Algebra"; appendix-d → "Casimir Operator of
  the Conformal Algebra"; appendix-e → "Why Mass Breaks Scale Invariance
  in Free Field Theory"; appendix-f → "When Scale Invariance Does Not
  Imply Conformal Invariance"; master → "Appendices A–F".
- Global conventions used throughout (also stated in `README.md` and
  `preamble.tex`): metric signature $\eta=\mathrm{diag}(-,+,+,+)$,
  $P_\mu=i\partial_\mu$, $M_{\mu\nu}=i(x_\mu\partial_\nu-x_\nu\partial_\mu)$,
  $D=-ix\cdot\partial$, $K_\mu=i(2x_\mu x\cdot\partial-x^2\partial_\mu)$.
  Sign conventions are the main thing the TODOs below guard.

### Formulas flagged for verification — 23 `% TODO` comments

Every equation in the source emails was an inline image; all were
reconstructed into LaTeX from the surrounding prose plus the standard
CFT/field-theory form. The 23 items below were **not** verifiable from
text alone and should be checked against the source email images before
the material is taught from — most are sign conventions or numerical
coefficients.

- `syllabus/cft_syllabus.tex` (7):
  - l.53 — conformal group $SO(d+1,1)$ (Euclidean; $SO(d,2)$ Lorentzian)
  - l.75 — generator set $\{P, M, D, K\}$
  - l.164 — modular group $SL(2,\mathbb{Z})$
  - l.188 — $\mathcal{N}=1$ SCFT
  - l.191 — $\mathcal{N}=2$ SCFT
  - l.338 — $\mathcal{N}=4$ SYM
  - l.384 — "$d$-dimensional CFT"
- `module-1/appendix-a.tex` (3):
  - l.95 — Problem 2 translation generator $\hat{\mathbf P}=-i\nabla$
  - l.135 — Problem 3 $\mathfrak{so}(3)$ commutator factors
  - l.302 — Problem 9 special conformal transformation $= I\,T\,I$
- `module-1/appendix-b.tex` (3):
  - l.86 — explicit dilatation charge
  - l.136 — special conformal current form
  - l.195 — explicit $K^\mu$ charge
- `module-1/appendix-c.tex` (2):
  - l.42 — $K_\mu=i(2x_\mu x\cdot\partial-x^2\partial_\mu)$
  - l.165 — embedding-space generators $J_{AB}$ assignment
    (sign / extra-direction convention)
- `module-1/appendix-d.tex` (2):
  - l.152 — quadratic Casimir operator form (ordering conventions)
  - l.265 — unitarity bound $\Delta \ge (d-2)/2$
- `module-1/appendix-e.tex` (1):
  - l.182 — $T^\mu{}_\mu = m^2\phi^2$ (on shell, up to improvement terms)
- `module-1/appendix-f.tex` (5):
  - l.114 — scalar improvement coefficient / stress-tensor trace
  - l.151 — Maxwell trace $(4-d)F^2/4$
  - l.175 — $\Delta_F$ constraint ($d=4$)
  - l.207 — Riva–Cardy elasticity action coefficients
  - l.319 — key equation $T^\mu{}_\mu = \partial_\mu V^\mu$

## 7. Note on how the formulas were produced

The source emails contain the course text with equations embedded as
images. There is no machine-readable LaTeX in the sources, so every
formula in these files is a reconstruction: the surrounding prose was
used to identify each equation, and the standard textbook form (notably
Di Francesco et al. conventions) was written out in LaTeX. Nothing was
copied from an image file and no equation was dropped. The 23 TODO
comments in §6 mark the places where the image alone could not fix a
sign, a factor, or a coefficient — please check those against the
original emails before relying on them.

---

## 8. Modules 2–3 and advanced deep dives (added 2026-12-09)

### 8.1 What Diego asked for

WhatsApp, 2026-12-09 ~15:48 CET, after the 13 new Gmail messages
(see §8.3) arrived:

> Can you process them as we did last time and create a new commit in
> your git branch ?

"As we did last time" means the Module 1 treatment: transcribe the
mails into LaTeX files with Makefile-based build scripts, in the same
directory layout, with formulas safeguarded and a provenance record.
This build step was done **locally only**; no push, commit, branch, or
other GitHub action was taken here. The commit (branch decision and
push) is a separate step, done by the parent agent afterwards.

### 8.2 Model and environment

- Agent: Muse — Meta's personal AI agent (Muse).
- Model: **Muse Spark**, version **Muse Spark 1.3**.
- Built: **2026-12-09**, Europe/Brussels (CET).
- Build machine: the agent's own Linux virtual machine (Ubuntu 24.04.5
  LTS). TeX Live 2023 was already installed from the Module 1 build
  (pdfTeX 3.141592653-2.6-1.40.25); no new packages were added to
  `preamble.tex` and no new TeX packages were required.
- The work was split across three builders (Module 2, Module 3, deep
  dives) working in parallel from the same instructions, then integrated
  here: top-level `Makefile`, `master_document.tex`, `README.md`, and
  this file were updated, and the full `make` was run and verified.

### 8.3 Sources — Gmail, all from Diego Bragato, 2026-12-09

| Message ID | Time (CET) | Subject | Content |
|---|---|---|---|
| `1a25b0786ce4c117` | 14:38 | Module 2 lecture notes | Module 2: Geometry of Conformal Transformations (Lectures 1–12) |
| `1a25b093f84457bf` | 14:40 | Module 2 appendixes | Appendices A–E in one mail |
| `1a25b0db22214c40` | 14:45 | Module 3 lecture notes | Module 3: QFT Background for CFT (Lectures 1–12 + summary) |
| `1a25b110846628c2` | 14:49 | module 3 appendix A | Gaussian Path Integrals and Functional Determinants |
| `1a25b1345a41d38f` | 14:51 | module 3 appendix B | Green Functions and Propagators in Position Space |
| `1a25b14cc1e5a357` | 14:53 | module 3 appendix C | Wick's Theorem and Correlation Functions |
| `1a25b1718ce38cb9` | 14:55 | Module 3 - Appendix D | Ward Identities |
| `1a25b223d89b573a` | 15:08 | Module 3 - Appendix E | Conformal Algebra: From Symmetry Generators to Operator Relations |
| `1a25b251be2821d8` | 15:11 | Module 3 - Appendix F | Critical Phenomena, Universality, and the Emergence of CFT |
| `1a25b291ab9b8384` | 15:15 | Module 3 - Appendix G | Free Massless Fields as Proto-CFTs |
| `1a25b2a368aa2094` | 15:16 | Module 3 - Appendix H | Operator Product Expansions |
| `1a25b2d5635f7588` | 15:20 | module 3 appendix I | Euclidean vs Lorentzian QFT: Wick Rotation, Reflection Positivity |
| `1a25b2e8afce7e50` | 15:21 | Advanced deep dive topics Module 1 to 3 and module 4 preparation | M1-X1–X5, M2-X1–X5, M3-X1–X5, M4-X1–X4 + bootstrap preparation |

### 8.4 Files in this set

New source files (20 `.tex` files, 6,936 lines, plus 3 Makefiles):

| Path | Lines | Content |
|---|---|---|
| `module-2/module2.tex` | 555 | Module 2 lectures 1–12 |
| `module-2/appendix-a.tex` | 116 | Appendix A: Conformal Killing Equation |
| `module-2/appendix-b.tex` | 119 | Appendix B: Solution + Liouville's Theorem |
| `module-2/appendix-c.tex` | 151 | Appendix C: Inversions and SCTs |
| `module-2/appendix-d.tex` | 103 | Appendix D: Embedding Space Formalism |
| `module-2/appendix-e.tex` | 222 | Appendix E: Exercises and Complete Solutions |
| `module-2/Makefile` | 40 | Builds the 6 Module 2 PDFs |
| `module-3/module3.tex` | 654 | Module 3 lectures 1–12 + summary + exercises |
| `module-3/appendix-a.tex` | 440 | Appendix A: Gaussian Path Integrals (A.1–A.18) |
| `module-3/appendix-b.tex` | 403 | Appendix B: Green Functions (B.1–B.22) |
| `module-3/appendix-c.tex` | 380 | Appendix C: Wick's Theorem (C.1–C.22) |
| `module-3/appendix-d.tex` | 469 | Appendix D: Ward Identities (D.1–D.20) |
| `module-3/appendix-e.tex` | 423 | Appendix E: Conformal Algebra (E.1–E.19) |
| `module-3/appendix-f.tex` | 405 | Appendix F: Critical Phenomena (F.1–F.21) |
| `module-3/appendix-g.tex` | 410 | Appendix G: Free Massless Fields (G.1–G.26) |
| `module-3/appendix-h.tex` | 384 | Appendix H: OPEs (H.1–H.25) |
| `module-3/appendix-i.tex` | 392 | Appendix I: Euclidean vs Lorentzian (I.1–I.24) |
| `module-3/Makefile` | 60 | Builds the 10 Module 3 PDFs |
| `deep-dives/m1-deep-dives.tex` | 351 | M1-X1–X5 |
| `deep-dives/m2-deep-dives.tex` | 299 | M2-X1–X5 |
| `deep-dives/m3-deep-dives.tex` | 299 | M3-X1–X5 |
| `deep-dives/m4-preparation.tex` | 361 | M4-X1–X4 + bootstrap preparation |
| `deep-dives/Makefile` | 30 | Builds the 4 deep-dive PDFs |

Updated files: `Makefile` (23 → 35 lines; builds all 29 PDFs),
`master_document.tex` (79 → 142 lines; now compiles syllabus +
Modules 1–3 + deep dives, footer reads "Modules 1–3"),
`README.md` (132 → 223 lines; Modules 2–3 and deep dives listed),
this file.

Compiled PDFs (all A4; new PDFs in this set):

| PDF | Pages | Size (bytes) |
|---|---|---|
| `module-2/module2.pdf` | 8 | 229,509 |
| `module-2/appendix-a.pdf` | 2 | 122,205 |
| `module-2/appendix-b.pdf` | 2 | 115,072 |
| `module-2/appendix-c.pdf` | 2 | 116,417 |
| `module-2/appendix-d.pdf` | 2 | 134,118 |
| `module-2/appendix-e.pdf` | 3 | 160,373 |
| `module-3/module3.pdf` | 10 | 260,638 |
| `module-3/appendix-a.pdf` | 6 | 218,529 |
| `module-3/appendix-b.pdf` | 6 | 208,658 |
| `module-3/appendix-c.pdf` | 6 | 170,494 |
| `module-3/appendix-d.pdf` | 6 | 206,653 |
| `module-3/appendix-e.pdf` | 6 | 195,822 |
| `module-3/appendix-f.pdf` | 6 | 188,953 |
| `module-3/appendix-g.pdf` | 6 | 202,773 |
| `module-3/appendix-h.pdf` | 6 | 182,642 |
| `module-3/appendix-i.pdf` | 6 | 196,009 |
| `deep-dives/m1-deep-dives.pdf` | 5 | 212,582 |
| `deep-dives/m2-deep-dives.pdf` | 4 | 199,806 |
| `deep-dives/m3-deep-dives.pdf` | 4 | 212,565 |
| `deep-dives/m4-preparation.pdf` | 5 | 210,469 |
| `master_document.pdf` | 161 | 885,989 |

The 9 Module 1 PDFs are unchanged from §5. The PDFs stay local; they
are built by GitHub Actions and are not committed (see §5 note as
amended by the workflow added 2026-12-08).

### 8.5 Verification status

- Full `make` from `ConformalFieldTheory/` (stdin from `/dev/null`):
  **exit 0**. Only `master_document.pdf` needed rebuilding; all other
  PDFs were already up to date from the builders' own compiles.
- Final check of every `.log` (all folders): **zero `!` errors**.
  One cosmetic overfull hbox (0.57 pt) remains in
  `deep-dives/m2-deep-dives.tex`; no other overfull boxes reported.
- Zero `cid:` / image placeholders in any new `.tex` file.
- `pdftotext` spot checks passed for every new PDF (e.g. module2 →
  "Conformal Killing"; appendix-b → "Liouville"; module3 →
  "Correlation Functions"; appendix-h → "Operator Product";
  appendix-i → "Wick Rotation"; m1-deep-dives → "Belinfante";
  m3-deep-dives → "Callan"; m4-preparation → "Radial Quantization";
  master → "Geometry of Conformal Transformations",
  "Quantum Field Theory Background", "Module 4 Preparation").
- Same global conventions as §6: $\eta=\mathrm{diag}(-,+,+,+)$,
  $P_\mu=i\partial_\mu$, $M_{\mu\nu}=i(x_\mu\partial_\nu-x_\nu\partial_\mu)$,
  $D=-ix\cdot\partial$, $K_\mu=i(2x_\mu x\cdot\partial-x^2\partial_\mu)$.

### 8.6 Formulas flagged for verification — 78 `% TODO` comments

Same rule as §6/§7: every equation image was reconstructed from the
surrounding prose plus the standard textbook form. The 78 items below
were not verifiable from text alone and should be checked against the
source email images before the material is taught from.

- `module-2/module2.tex` (4): l.185 infinitesimal metric transformation
  (sign convention); l.400 compactified-Minkowski topology
  $(S^1\times S^{d-1})/\mathbb{Z}_2$; l.422 embedding metric
  $\eta_{MN}$ ordering of minus signs; l.497 summary chain
  Poincaré ⊂ scale ⊂ conformal ≅ $SO(d+1,1)$.
- `module-2/appendix-a.tex` (1): l.50 metric variation
  $\delta g_{\mu\nu}=\partial_\mu\epsilon_\nu+\partial_\nu\epsilon_\mu$
  (Lie-derivative sign).
- `module-2/appendix-b.tex` (2): l.52 second-derivative identity for
  $\partial_\mu\partial_\nu\epsilon_\rho$; l.90 quadratic-coefficient
  tensor $c^\mu{}_{\nu\rho}$.
- `module-2/appendix-c.tex` (4): ll.35, 57, 85, 138 — the specific
  numeric points in Examples 1, 2, 4 and the sphere-through-origin
  equation in Example 3.
- `module-2/appendix-d.tex` (3): l.32 embedding metric; l.68 gauge
  $X^+=1$; l.76 section $X^M=(1,x^2,x^\mu)$.
- `module-2/appendix-e.tex` (2): l.162 boost in the $(X^+,X^-)$-plane
  inducing $x'^\mu=e^{\alpha}x^\mu$; l.205 projective null cone ≅ $S^d$.
- `module-3/module3.tex` (8): ll.76, 109, 205, 237, 353, 452, 529, 561 —
  S-matrix example normalisation, generating-functional coefficients,
  factors of $i$, Ward-identity contact terms, RG coefficients,
  summary chain.
- `module-3/appendix-a.tex` (5): ll.40, 243, 338, 400, 411 — Gaussian
  integral normalisations and functional determinants.
- `module-3/appendix-b.tex` (5): ll.198, 219, 240, 273, 291 —
  propagator normalisations (free-scalar, massive Bessel prefactor,
  fermion).
- `module-3/appendix-c.tex` (2): ll.167, 306 — Wick contraction
  prefactors.
- `module-3/appendix-d.tex` (10): ll.95, 125, 166, 191, 230, 293, 357,
  382, 421, 430 — Ward-identity coefficients, axial/trace anomalies,
  Maxwell trace.
- `module-3/appendix-e.tex` (6): ll.51, 258, 316, 334, 341, 386 —
  conformal-algebra normalisations, Casimir operator form and
  eigenvalue, $\mathfrak{sl}(2,\mathbb{R})$ normalisation.
- `module-3/appendix-f.tex` (6): ll.118, 156, 290, 351, 369, 390 —
  Wilson–Fisher $g_*$ coefficient, 3D Ising exponents
  ($\beta\approx0.33$, $\gamma\approx1.24$, $\nu\approx0.63$),
  $\Delta_\sigma\approx0.5181489$, $\Delta_\epsilon\approx1.412625$
  (standard literature values used — see §8.7).
- `module-3/appendix-g.tex` (2): ll.256, 309 — free-field
  normalisations.
- `module-3/appendix-h.tex` (2): ll.285, 336 — OPE four-point
  prefactor, crossing/block conventions.
- `module-3/appendix-i.tex` (2): ll.179, 375 — $i\epsilon$
  continuation, summary chain.
- `deep-dives/m1-deep-dives.tex` (5): l.105 $\Theta^\mu{}_\mu=0$
  conformal criterion; l.137 $T^\mu{}_\mu=\partial_\mu V^\mu$ virial
  relation; l.211 $j^\mu[\xi]=\Theta^{\mu\nu}\xi_\nu$; l.250
  $\mathfrak{so}(d+1,1)$ in the section title; l.280 full conformal
  algebra commutators.
- `deep-dives/m2-deep-dives.tex` (2): l.47 Liouville hypothesis
  $d\ge3$; l.274 AdS Poincaré-patch metric.
- `deep-dives/m3-deep-dives.tex` (3): l.123 4D trace anomaly
  $\langle T^\mu{}_\mu\rangle$; l.165 Callan–Symanzik equation;
  l.205 $d=4-\epsilon$.
- `deep-dives/m4-preparation.tex` (4): l.96 $\tau=\log r$; l.118
  $H=D$; l.187 scalar bound $\Delta\ge(d-2)/2$; l.201 higher-spin
  bound $\Delta\ge\ell+d-2$.

### 8.7 Structural decisions and substitutions

- **Module 2 has five appendices (A–E), not three.** The single
  "Module 2 appendixes" mail contains A (conformal Killing equation),
  B (solution + Liouville), C (inversions and SCTs), D (embedding
  space formalism), and E (exercises and complete solutions).
- **Module 3 exercises drafted.** The Module 3 lecture mail contains
  no exercises section (only Appendix E has one, E.19, reproduced in
  full). A Basic/Intermediate/Advanced + Research-Challenge section
  was drafted for `module3.tex` following Module 1's pattern, drawn
  directly from Lectures 1–12, and this is noted in the file.
- **Deep dives are advanced appendices beyond Modules 1–3**, as the
  source mail frames them; each file says so in an opening box. The
  Module 4 preparation file includes the full "Advanced Material
  Preparing for Bootstrap" section (B1–B5, Math-X1–X5, R1–R5, and the
  six-subject backbone list).
- **Two substitutions where the image content is unrecoverable from
  text alone** (both flagged with TODOs): the specific
  scattering-process examples in Module 3 Lecture 1.1 are rendered as
  a generic $2\to2$ S-matrix element, and the exact numerical values
  in Appendix F.5/F.19 use the standard literature values listed in
  §8.6.
- **Wick contractions** in Appendix C are written in words/propagator
  form, not with `\contraction`/`\wick`, since those macros need
  `simpler-wick`, which is not in the shared preamble.
- No physics content was changed to make anything compile; only LaTeX
  code was fixed (one 80.9 pt overfull box in Appendix I split over
  two lines; one 2.6 pt overfull reworded).
- Module 1's total TODO count for reference: 23 (§6). The course
  total is now 23 + 78 = **101** flagged formulas.

## 9. Module 4 (added 2026-12-11)

### 9.1 What Diego asked for

WhatsApp, 2026-12-11 19:19 CET, after the 10 Module 4 Gmail messages
below arrived that morning:

> Now today I sent a bunch of mails about module 4 can you process
> them as yesterday?

"As yesterday" means the Modules 2–3 treatment (§8): transcribe the
mails into LaTeX files with a Makefile-based build, same directory
layout, formulas safeguarded, provenance recorded, text files pushed
to branch `cft/module-1` (PR #1; not merged — merging is Diego's call).

### 9.2 Model and environment

- Agent: Muse — Meta's personal AI agent (Muse).
- Model: **Muse Spark**, version **Muse Spark 1.3**.
- Built: **2026-12-11**, Europe/Amsterdam (CET).
- TeX Live (pdfTeX) reinstalled on the build VM from the same apt
  package set as `.github/workflows/build.yml`; no new packages added
  to `preamble.tex`.
- Conversion split across six parallel builders (lectures+summary,
  Appendix A+A-extensions, B, C, D, E+F), then integrated here:
  `module-4/Makefile`, top-level `Makefile`, `master_document.tex`,
  `README.md`, and this file updated; full Module 4 build and master
  build run and verified.

### 9.3 Sources — Gmail, all from Diego Bragato, 2026-12-11

| Message ID | Time (CET) | Subject | Content |
|---|---|---|---|
| `1a2644a2e2dc40e5` | 09:48 | module 4 lecture notes | Module 4: Conformal Algebra and Representation Theory (Lectures 1–12) |
| `1a2645020d150fb9` | 09:54 | Appendix summary | Appendix roadmap A–P (M–P research-level) |
| `1a26452c1fd778e6` | 09:57 | appendixes summary with prereq and exercises | Appendix structure A–L with prerequisites/exercises |
| `1a264585f4172186` | 10:03 | module 4 - Appendix A | Full Derivation of Radial Quantization |
| `1a2645973254f5dc` | 10:05 | Module 4 - Appendix A - extensions | Worked examples + graded problems for Appendix A |
| `1a2645c733a0ac4d` | 10:08 | module 4 - appendix B | Complete Proof of the State-Operator Correspondence |
| `1a26462f6b00098c` | 10:15 | module 4 - appendix C | Highest-Weight Representations and Verma Modules |
| `1a264664d2d3099c` | 10:18 | Module 4 - appendix D | Descendant Counting, Multiplet Structure, Characters, and Null States |
| `1a2646afb4e1a1e7` | 10:24 | Module 4 - appendix E | Hermiticity Structure, Radial Conjugation, Inner Products, and Reflection Positivity |
| `1a264838d7ed6533` | 10:50 | module 4 - appendix F | Unitarity Bounds in Conformal Field Theory |

Gmail re-checked 2026-12-11 evening: **no Module 4 mails after
Appendix F (10:50)**. The two summaries disagree on the full appendix
list — the first lists A–P (G conserved currents/short multiplets,
H Casimir operators, I tensor representations, J, K, L multiplets and
conformal blocks, M shadow formalism, N embedding-space
representations, O parabolic induction, P harmonic analysis), the
second lists A–L with prerequisites/exercises per appendix. Only
A–F (plus A-extensions) have been received; G onwards are missing.

### 9.4 Files in this set

New source files (9 `.tex` files, 8,471 lines, plus 1 Makefile):

| Path | Lines | Pages | Content |
|---|---|---|---|
| `module-4/module4.tex` | 875 | 10 | Module 4 lectures 1–12 |
| `module-4/appendix-summary.tex` | 1,307 | 19 | Both summary mails combined; A–P vs A–L disagreement noted |
| `module-4/appendix-a.tex` | 866 | 9 | Appendix A: Radial Quantization |
| `module-4/appendix-a-extensions.tex` | 649 | 6 | Appendix A extensions: worked examples + problems |
| `module-4/appendix-b.tex` | 1,021 | 11 | Appendix B: State-Operator Correspondence |
| `module-4/appendix-c.tex` | 1,030 | 11 | Appendix C: Highest-Weight Representations, Verma Modules |
| `module-4/appendix-d.tex` | 887 | 11 | Appendix D: Descendant Counting, Characters, Null States |
| `module-4/appendix-e.tex` | 929 | 11 | Appendix E: Hermiticity, Radial Conjugation, Reflection Positivity |
| `module-4/appendix-f.tex` | 907 | 11 | Appendix F: Unitarity Bounds |
| `module-4/Makefile` | 55 | — | Builds the 9 Module 4 PDFs |

Updated files: top-level `Makefile` (Module 4 PDFs added to `all`,
build rule, master dependencies, `clean`), `master_document.tex`
(Module 4 wired in after Module 3, before deep dives; title page now
Modules 1–4, 7+12+12+12 lectures), `README.md` (Module 4 structure,
lecture table, build example), this file. `CONVENTIONS.md` untouched.

Compiled PDFs are local only; Actions builds them, they are not
committed. `master_document.pdf` is now **268 pages** (was 161).

Commit: text files pushed to branch `cft/module-1` of
`flyredeagle/talks` on 2026-12-11 (SHA recorded in the push report to
Diego; placeholder — update on next provenance pass).

### 9.5 Verification status

- `make` in `module-4/` (stdin from `/dev/null`): **exit 0**, all
  9 PDFs built; zero `!` errors in every Module 4 `.log`; 2 overfull
  hboxes total (1 in `module4.tex`, 1 in `appendix-a-extensions.tex`).
- `make master_document.pdf`: **exit 0**, 268 pages, zero `!` errors,
  zero undefined references. (Overfull-hbox warnings in the master
  log are the pre-existing TOC/bookmark cosmetic issues.)
- Zero `cid:` image placeholders in any Module 4 `.tex` file.

### 9.6 Formulas flagged for verification — 842 new `% TODO` comments

Unlike Modules 1–3 (101 TODOs, flagging only the uncertain
reconstructions), Module 4 flags **every** formula reconstructed
from a mail equation image, per Diego's safeguarding rule as applied
this time: module4 81, appendix-summary 61, appendix-a 99,
appendix-a-extensions 80, appendix-b 111, appendix-c 116,
appendix-d 96, appendix-e 103, appendix-f 95. Course total is now
101 + 842 = **943** flagged formulas. Most reconstructions are
standard CFT results (radial quantization $r=e^\tau$, $H_{\rm cyl}=D$,
$P_\mu^\dagger=K_\mu$, scalar bound $\Delta\ge(d-2)/2$ from the
level-2 descendant, etc.); the flags mark that the exact form in the
source image (normalisations, signs, $i$ factors) still needs
checking against the mails. Known unrecoverable specifics are noted
in situ (e.g. Appendix A extensions Exercise 3's dimension $d$ left
symbolic; Appendix A.25 AdS frame assumed).

### 9.7 Structural decisions

- The two summary mails became one document,
  `appendix-summary.tex`, preserving both the A–P roadmap and the
  A–L prerequisites/exercises structure, with the disagreement and
  the missing G-onwards appendices stated explicitly.
- Appendix A and A-extensions are separate files/documents, as sent.
- Euclidean radial-quantization conventions ($[D,P_\mu]=P_\mu$,
  $P_\mu^\dagger=K_\mu$) are used in Appendices A/E/F with notes
  relating them to the house Lorentzian $i$-conventions; see
  `CONVENTIONS.md` open item B-24.
- `.github/workflows/build.yml` lists modules explicitly and cannot
  be pushed via the API (no Workflows permission): it still needs
  Module 4 entries (verify-PDFs list, `_site/module-4` assembly +
  index links, artifact paths) via the browser/web-UI route.
