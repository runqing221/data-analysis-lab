# Exploratory Analysis of Laser Ablation Experiments

This project turns a wide experimental table into a reproducible analysis of how input voltage and pulse count affect nanosecond laser-ablation depth in 6061 aluminium alloy.

![Interpolated ablation-depth contour](figures/depth_contour.png)

## Project scope

The repository covers the **exploratory and scientific-computing stage** of the work:

- reshape 120 measurements from an 8 × 15 experimental grid into tidy data;
- check completeness and summarize the observed depth range;
- visualize voltage and pulse-count trends;
- quantify Pearson correlations;
- interpolate the measured response surface; and
- fit a quadratic surface to summarize the experimental relationship.

The analysis finds that ablation depth increases most strongly with pulse count, while voltage has a weaker positive effect. The fitted and interpolated surfaces are descriptive summaries of the measured region, not tools for extrapolation.

## Repository relationship

This is the analysis stage of a two-repository laser-ablation project:

1. **This repository:** data preparation, exploratory analysis, interpolation, and scientific visualization.
2. **[laser-ablation-ML](https://github.com/runqing221/laser-ablation-ML):** predictive modelling, baseline comparison, cross-validation, feature importance, and robustness checks.

The same measurements are included in both repositories so that each project remains independently reproducible. The notebooks and analytical objectives are different: the quadratic surface here describes the observed experiment, while quadratic regression in the ML repository serves only as a prediction baseline.

## Files

- `laser_ablation_analysis.ipynb` — complete analysis and interpretation
- `data/ablation_data.xlsx` — original measurement table
- `data/ablation_data_tidy.csv` — tidy dataset used for analysis
- `figures/` — generated trend, contour, heatmap, and fitted-surface plots

## Reproduce the analysis

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Open `laser_ablation_analysis.ipynb` from the repository root and run all cells. The notebook uses relative paths and regenerates the derived CSV and analysis figures.

## Tools

Python · pandas · NumPy · SciPy · Matplotlib · Jupyter

## Limits

The dataset is small and structured around fixed experimental settings. Results should be interpreted only within 460–600 V and 10–150 pulses; no causal or out-of-range claims are made.
