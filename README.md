# CEWS — Chokepoint Early Warning System
### Predictive Analytics for India's Semiconductor Mission (ISM 2.0)

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Pandas](https://img.shields.io/badge/Pandas-2.x-green)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.x-orange)
![License](https://img.shields.io/badge/License-MIT-lightgrey)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## The Question

India is spending ₹1.6 lakh crore to build semiconductor fabs. Dholera commissions in 2027.

Everyone is talking about the fabs. Nobody is asking what feeds them.

CEWS is a data-driven framework built to answer that — quantifying supply chain chokepoint risk across 16 critical minerals and equipment categories before Dholera goes live.

---

## Key Finding

**HHI Autocorrelation = 0.9825** (p = 2.17 × 10⁻⁷⁰, n = 96 commodity-year pairs)

If a supply chain was concentrated in 2018, there is a **98.25% chance** it is still concentrated today.

COVID did not fix it. Markets did not fix it. Concentration compounds — it does not dissipate.

Other findings:
- **Manganese Metal**: HHI = 0.890, China share = 94.1%, trending to effective monopoly by 2027
- **Semiconductor Equipment**: 76% China-sourced, 95% import dependent — one restriction halts all Indian fabs simultaneously
- **Monte Carlo Scenario B** (Rare Earth + Ga/Ge squeeze): 81.4% probability of >$1B annual impact — not a tail risk, the base case
- **CR3 is a stronger predictor than China share alone** (GBM feature importance: 38.2% vs 15.9%) — replacing China with one supplier doesn't fix the structural risk. You need 4–6 new countries simultaneously

---

## What We Built

A six-module analytical pipeline on 7 years of UN Comtrade bilateral trade data:

```
Module 1 → Feature Engineering       9 structural risk features per (commodity × year)
Module 2 → CEWS Composite Score      Weighted 0–100 risk index for India
Module 3 → FE-OLS Econometrics       HHI persistence + China share causal effect
Module 4 → ML Chokepoint Predictor   GBM + LR + RF trained on 21-country global panel
Module 5 → Monte Carlo Engine        N=10,000 disruption scenarios, 3 geopolitical shocks
Module 6 → HHI 2027 Projection       Linear trend extrapolation to Dholera commissioning year
```

---

## Model Performance

Trained on 2018–2022 global panel (560 observations), held-out test set 2023 (103 observations). Strict temporal split — no data leakage.

| Model | Test AUC | CV-AUC | F1 |
|---|---|---|---|
| Gradient Boosting | 0.978 | — | 0.778 |
| Logistic Regression | 0.983 | — | 0.727 |
| Random Forest | 0.980 | — | 0.720 |

Model convergence (max AUC − min AUC) = **0.005** — signal is in the data, not the model choice.

All models use isotonic calibration and StratifiedKFold cross-validation.

---

## Repository Structure

```
CEWS/
├── notebooks/
│   └── CEWS_Analysis.ipynb      Main analysis — all 6 modules
├── data/
│   └── README.md                Data sources, HS codes, download instructions
├── outputs/
│   └── figures/                 Exported charts (generated on run)
├── requirements.txt
├── LICENSE
└── README.md
```

---

## How to Run

```bash
git clone https://github.com/YOUR_USERNAME/CEWS-Semiconductor-Supply-Chain.git
cd CEWS-Semiconductor-Supply-Chain
pip install -r requirements.txt
```

Place the four data files in the `data/` folder (see `data/README.md` for sources):
```
data/
├── India_imports.csv
├── Machinery.csv
├── Top_20_importers.csv
└── Import_dependency.csv
```

Then open the notebook:
```bash
jupyter notebook notebooks/CEWS_Analysis.ipynb
```

Run all cells top to bottom. Total runtime ~2–3 minutes.

---

## Data Sources

| File | Source | Description |
|---|---|---|
| `India_imports.csv` | UN Comtrade | India bilateral mineral imports, 15 HS codes, 2018–2024 (2,941 rows) |
| `Machinery.csv` | UN Comtrade | India fab-equipment imports, HS 8486, 2018–2024 (812 rows) |
| `Top_20_importers.csv` | UN Comtrade | 20-country global panel, 5 HS codes, 2018–2024 (10,784 rows) |
| `Import_dependency.csv` | Ministry of Mines, GoI 2020 | India import dependency anchors, 15 critical minerals |

Raw data files are not included in this repository due to UN Comtrade terms of use. See `data/README.md` for exact download instructions.

---

## HS Codes Covered

| HS Code | Commodity | Risk (2024) |
|---|---|---|
| 8111 | Manganese Metal | HIGH (87) |
| 8103 | Tantalum | HIGH (75) |
| 2805 | Rare Earths | HIGH (74) |
| 2610 | Chromium | MEDIUM (62) |
| 2822 | Cobalt Oxide | MEDIUM (58) |
| 8486 | Semiconductor Equipment | MEDIUM (52) |
| 2836 | Lithium | MEDIUM (48) |
| 2504 | Graphite | LOW (33) |
| 2804 | Silicon | LOW (18) |
| + 7 more | | |

---

## Tech Stack

- **Python 3.10+**
- pandas, numpy, scipy
- scikit-learn (GBM, RF, LR, calibration, cross-validation)
- matplotlib
- statsmodels (FE-OLS)

---

## Team

Built as an MBA capstone at **BITS Pilani** (MPBA 2025, MPBA G513 Predictive Analytics)

| Name | ID |
|---|---|
| Anand Vardhan Shukla | 2025H1540849P |
| Souradip Manna | 2025H1540848P |
| Priyangha Devi R | 2025H154059P |
| Yugmita Katyayan | 2025H154066P |

---

## License

MIT License — see `LICENSE` for details.
