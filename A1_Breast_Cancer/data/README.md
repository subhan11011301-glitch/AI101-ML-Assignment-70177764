# Task A1 — Breast Cancer Wisconsin (Diagnostic) Dataset

## Data Sources

- **UCI Machine Learning Repository ID:** `17` — *Breast Cancer Wisconsin (Diagnostic)* ([UCI Dataset #17](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic))
- **Scikit-learn Source:** Loaded directly via `sklearn.datasets.load_breast_cancer()` (no manual CSV download required; no raw data files are committed to this directory).

## Dataset Summary

- **Samples:** 569 instances
- **Features:** 30 numeric (`float64`) features computed from digitized images of a fine needle aspirate (FNA) of a breast mass, capturing **mean**, **standard error (`error`)**, and **worst (largest)** values across 10 nuclear characteristics (`radius`, `texture`, `perimeter`, `area`, `smoothness`, `compactness`, `concavity`, `concave points`, `symmetry`, `fractal dimension`).
- **Missing Values:** 0 (0.00%)
- **Class Distribution & Label Encoding:**
  - Note: `sklearn.datasets.load_breast_cancer()` defaults to `0 = malignant`, `1 = benign`.
  - In `A1_notebook.ipynb`, labels are remapped to **`malignant = 1`** (212 samples, 37.26%) and **`benign = 0`** (357 samples, 62.74%).
- **Split Protocol:** 80/20 stratified train/test split (`455` train / `114` test) with `random_state = 42`.
