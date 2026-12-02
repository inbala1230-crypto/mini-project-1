# Mini-Project #1 — From Data Generation to Scientific Analysis

*Neuroscience Data Analysis with Python*

| Part | Notebook | Topic |
|---|---|---|
| Q1 (50 pts) | [`Q1_neural_spikes.ipynb`](Q1_neural_spikes.ipynb) | Simulating regular, irregular and bursting neurons; ISI analysis; validation checks; variability across realizations; classifying firing patterns from observations |
| Q2 (50 pts) | [`Q2_laptop_analysis.ipynb`](Q2_laptop_analysis.ipynb) | Exploratory analysis of the laptop-price dataset: audit, cleaning (OS mapping, `Storage type`), three analytical questions, outliers, analytical report |

## Repository structure

```
MiniProject_1/
├── README.md
├── requirements.txt
├── Q1_neural_spikes.ipynb
├── Q2_laptop_analysis.ipynb
├── AI_USAGE.md
├── data/
│   └── laptop_price_dataset.csv     # dataset used by Q2
└── figures/                          # all figures, regenerated when the notebooks run
```

## How to run (clean environment)

```bash
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace Q1_neural_spikes.ipynb
jupyter nbconvert --to notebook --execute --inplace Q2_laptop_analysis.ipynb
```

Or open them in Jupyter and choose *Run All*. Run the notebooks from the repository root: they read `data/laptop_price_dataset.csv` and write to `figures/` (created automatically).

* All randomness uses seeded `numpy.random.Generator` objects, so the results are fully reproducible.
* Runtime: about 20 s (Q1) and about 10 s (Q2) on a laptop.
* Tested from scratch in fresh virtual environments with Python 3.13, both with the latest package versions and with older ones (numpy 2.1, pandas 2.2, scipy 1.14, matplotlib 3.9, statsmodels 0.14).

## Summary of findings

**Q1 — Neural spike patterns.** Three simple models fire at 10 Hz on average: a regular neuron (Normal ISIs, mean 100 ms, SD 5 ms), an irregular Poisson neuron with a 2 ms refractory period, and a bursting neuron (bursts of 3–5 spikes about 5 ms apart, separated by gaps of about 385 ms). The mean rate cannot tell them apart. The difference lies in the ISI distribution:

* regular firing: evenly spaced spikes, narrow ISI histogram, CV ≈ 0.05;
* irregular firing: random gaps, broad skewed ISI histogram, CV ≈ 1;
* bursting: tight clusters, two-peaked ISI histogram, median ISI ≈ 5 ms vs. mean ≈ 100 ms, CV ≈ 1.7, about 70 % of ISIs shorter than 10 ms.

Four validation checks: C1 ordering and refractory period (temporal), C2 regularity of the regular neuron (temporal), C3 long-run rates and CV ranges (statistical), and C4 reproducibility and very short/long recordings (edge cases). A simple rule (CV < 0.35 → regular; otherwise more than half of the ISIs below 10 ms → bursting; otherwise irregular) classifies 100 % of 900 unseen recordings with random rates correctly.

**Q2 — Laptop market.** Across 1,275 configurations, prices are right-skewed (median €989).

* **RAM:** price is strongly associated with RAM (Spearman ρ = 0.76). On its own, each doubling of RAM goes with about 90 % higher price. After accounting for type, CPU, GPU, SSD, screen, weight and OS, the figure drops to about 29 %. RAM is mostly a marker of high-end configurations, and the data are observational, so this is not a causal effect.
* **Storage:** SSD laptops have a 2.2× higher median price, but only about 1.35–1.5× at the same RAM level.
* **Outliers:** the price outliers are real high-end machines, not errors. The probable data errors are in screen size and weight (e.g. an "Alienware 17" recorded as 15.6").

See `AI_USAGE.md` for how AI assistance was used and verified.
