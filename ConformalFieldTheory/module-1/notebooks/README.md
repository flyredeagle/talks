# CFT Module 1 — Jupyter notebooks

Python experiments and learning material for **Module 1: Symmetries in
Classical and Quantum Physics** (Lectures 1–7, Exercises, Appendices A–F).
Formulas follow the LaTeX sources in `../module1.tex` and
`../appendix-a.tex` — same conventions: $\eta = \mathrm{diag}(-,+,+,+)$,
$P_\mu = i\partial_\mu$, $R(\theta) = e^{\theta G}$ with
$G = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$.

## Notebooks

| File | Lecture / Appendix | Topic |
|---|---|---|
| `01_rotations_so2_so3.ipynb` | Lecture 2, Appendix A Problems 1, 3 | Rotation matrices $SO(2)$/$SO(3)$, generators, exponentiation, $\hat J = -i\partial_\phi$ |
| `05_conformal_maps_2d.ipynb` | Lecture 6, Appendix A Problems 8, 9 | Inversion, dilatation, SCT as inversion–translation–inversion, angle preservation |
| `07_two_point_functions.ipynb` | Lecture 7 | Two-point function $\langle\phi(x_1)\phi(x_2)\rangle = \|x_1-x_2\|^{-2\Delta}$, log–log fit of $\Delta$, three-point preview |

Each notebook has a short theory recap, runnable code, plots, and 2–3
exercises at the end (with brief solution sketches in the final cell).

## How to run

Only NumPy, SciPy, Matplotlib and SymPy are needed, plus Jupyter to run
the notebooks.

```bash
python3 -m pip install numpy scipy matplotlib sympy jupyter
cd module-1/notebooks
jupyter notebook
```

Then open a notebook and run all cells (Kernel → Restart & Run All).

To execute without opening a browser, from this folder:

```bash
jupyter nbconvert --to notebook --execute --inplace 01_rotations_so2_so3.ipynb
jupyter nbconvert --to notebook --execute --inplace 05_conformal_maps_2d.ipynb
jupyter nbconvert --to notebook --execute --inplace 07_two_point_functions.ipynb
```

On Debian systems with an externally-managed Python (PEP 668), `pip
install --user` is refused; use a virtual environment instead:

```bash
python3 -m venv --system-site-packages ~/.venv-cft-notebooks
~/.venv-cft-notebooks/bin/pip install nbconvert ipykernel jupyter_client
~/.venv-cft-notebooks/bin/python -m ipykernel install --user --name python3
~/.venv-cft-notebooks/bin/jupyter nbconvert --to notebook --execute --inplace <notebook>.ipynb
```

## Notes

- Plots use the `%matplotlib inline` backend.
- The notebooks were executed end-to-end with `jupyter nbconvert` on
  2026-12-08 (TeX Live / Python 3.12, NumPy 1.26, SciPy 1.11,
  Matplotlib 3.6, SymPy 1.12, nbconvert 7.17) with zero errors.
- If a formula looks uncertain, it is marked with a `TODO` comment in the
  notebook rather than silently invented — see the 23 `% TODO: verify
  formula` comments in the LaTeX sources (`../PROVENANCE.md` in the
  parent folder, when present).
