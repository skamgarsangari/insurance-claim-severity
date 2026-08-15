# Insurance Claim Severity: Heavy-Tailed Modelling with Hierarchical Small-Segment Estimation

## The business question

Claim severity in motor insurance is heavily skewed — most claims are small,
but a handful of large claims dominate total portfolio cost. Standard models
that predict *mean* claim cost often perform poorly for pricing and reserving
because they fail on the tail, and are unreliable for small or rare
customer segments where there is little historical data.

This project asks:

1. How well do standard severity models perform overall, and where do they
   break down (particularly in the tail)?
2. Can proper heavy-tail modelling (e.g. Log-normal, Generalised Pareto)
   improve calibration and reliability?
3. For small or rare customer segments, do hierarchical / partial-pooling
   models produce more reliable severity estimates than segment-specific
   or fully-pooled alternatives?

## Method

Three stages of modelling, each addressing one of the questions above:

- **Baseline:** Standard GLM (Gamma) severity model on the whole portfolio.
- **Heavy-tail modelling:** Explicit tail modelling and calibration analysis
  in the top severity decile.
- **Hierarchical segment modelling:** Multilevel model borrowing strength
  across related segments to stabilise estimates in rare or small groups.

## Data

Simulated motor insurance dataset kindly provided for portfolio use.
The dataset is stored locally in `personal_data/raw/` and is **not committed
to this repository** (see `.gitignore`).

The target variable is `Incurred` — total claim cost (paid + reserved).

## Repository structure

```
insurance-claim-severity/
├── personal_data/
│   ├── raw/               ← Local CSV (gitignored)
│   └── processed/
├── notebooks/
│   ├── 01_explore.ipynb           ← Data exploration
│   ├── 02_baseline_severity.ipynb ← Standard GLM
│   ├── 03_heavy_tail.ipynb        ← Tail modelling
│   └── 04_hierarchical.ipynb      ← Small-segment hierarchical model
├── src/
│   ├── data_loading.py
│   ├── models.py
│   └── evaluation.py
├── README.md
├── requirements.txt
└── .gitignore
```

## Relation to prior work

This project connects to published methodology on statistical inference under
structured data limitations — specifically hierarchical / small-area
estimation approaches for producing reliable estimates on sparse subgroups
(Kamgar & Navvabpour, 2017, *Journal of Statistical Research of Iran*
14(1):77–99). The same underlying principle — borrowing strength across
related groups to stabilise estimates where data is thin — applies directly
to insurance pricing and severity modelling for rare risk segments.
