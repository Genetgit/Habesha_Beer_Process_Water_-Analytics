# Habesha Process-Water Analytics

**Individual portfolio project by Genet Wegayehu Lakew**  
**Academic background:** Numerical Analysis (Math3051), Project B1, Group DS-6 — Debre Berhan University

A Python-based numerical-analysis project that turns synthetic process-water sensor readings and a clean-in-place (CIP) rinse model into interpretable numerical results. The notebook implements numerical methods, checks convergence, quantifies uncertainty, performs sensitivity experiments, and generates data summaries and visualizations.

> **Data integrity:** All numerical data in this project are synthetic teaching data. They are not official brewery, factory, or plant operational data.

## Project overview

The analysis is organized into three connected problems:

1. **Flow sensor and batch-water estimate** — calculate mean flow, sample standard deviation, transferred water volume, and first-order worst-case uncertainty. Monte Carlo sampling and bootstrap resampling provide supplementary checks.
2. **CIP rinse endpoint** — solve a nonlinear equation using Bisection, Newton's method, and Fixed-Point Iteration. Compare convergence, investigate a poor Newton starting value, derive the fixed-point convergence condition, and examine parameter sensitivity.
3. **Four process-water zones** — reorder a linear system to obtain strict diagonal dominance, implement Gauss–Seidel iteration, check the residual against the original system, compare with NumPy's direct solver, and test sensitivity to a 5% right-hand-side change.

A Data Science extension combines iteration histories in pandas DataFrames, exports CSV results, and creates visual summaries.

## Key results

| Analysis | Result |
|---|---:|
| Mean flow | 42.60 L/s |
| Transferred volume | **153.4 ± 0.3 m³** (first-order worst-case bound) |
| CIP rinse endpoint | **t* ≈ 5.2387** time units at 0.80 mS/cm |
| Bisection / Newton / Fixed-Point iterations | 15 / 5 / 11 |
| Brewhouse model load | **x₁ ≈ 42.7585** |
| CIP / Bottling / Utilities model loads | 32.0735 / 34.9712 / 22.7417 |
| Gauss–Seidel sweeps | 7 |

These results correspond to the synthetic teaching inputs used in the project, not real operating measurements.

## Repository structure

```text
habesha-process-water-analytics/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── habesha_process_water_analytics.ipynb
└── results/
    ├── results.csv
    └── iteration_history.csv
```

## Methods and tools

- **Python** — implementation and reproducible analysis
- **NumPy** — numerical arrays, calculations, and independent linear-system check
- **pandas** — iteration histories and result tables
- **Matplotlib** — convergence plots, sensitivity plots, and visual summaries
- **SciPy** — independent root-finding check
- **Jupyter Notebook** — executable project walkthrough

The required numerical algorithms (Bisection, Newton, Fixed-Point, and Gauss–Seidel) are implemented in the notebook. SciPy and NumPy's direct linear solver are used as independent checks, not as replacements for those implementations.

## Run the project

1. Install Python 3.10 or newer.
2. Clone this repository or download it as a ZIP.
3. Open a terminal in the project folder.
4. Create and activate a virtual environment (recommended).
5. Install dependencies and launch Jupyter:

```bash
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS/Linux:
source .venv/bin/activate

python -m pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/habesha_process_water_analytics.ipynb`, then choose **Kernel → Restart Kernel and Run All**. The notebook generates `results.csv` and `iteration_history.csv`; the committed versions are stored in the `results/` folder.

## Numerical safeguards and interpretation

- Root-finding uses the tolerance `|f(xₖ)| < 10⁻⁶` and a maximum of 100 iterations.
- Gauss–Seidel stops when `||x⁽ᵏ⁺¹⁾ − x⁽ᵏ⁾||∞ < 10⁻⁵`; the residual is then evaluated on the original, unpermuted system.
- Bisection is robust when a valid sign-changing bracket is available. Plain Newton's method can make an unsafe step from a poor initial guess; a bracketed or safeguarded method is preferable for a controller.
- The rinse endpoint is sensitive to the model's decay parameter. Results should be interpreted with the sensitivity and synthetic-data limitations in mind.

## Individual presentation and academic attribution

This repository is maintained by **Genet Wegayehu Lakew** as an individual portfolio presentation. My stated contribution to the original project was working on the entire project and understanding all three chapters.

The underlying university assignment was completed as **Group DS-6**. The original group members were Tizita Abebe Derseh, Getenesh Goche Erdaw, Redeit Sharew Nigussie, Mihret Demdmie Ejige, and Genet Wegayehu Lakew. This repository presents the project individually for portfolio purposes and does not claim that the original group assignment was solely authored by one person.

## License

No open-source license is currently provided. Please contact the relevant authors before reusing project materials.
