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
