# Enzyme Kinetics Analyzer (Michaelis-Menten Curve Fitting)

A reproducible Python workflow for cleaning enzyme assay data, fitting weighted Michaelis-Menten curves, and generating publication-ready plots.

## Why I Built This
Nonlinear regression in GUI lab software works well for one-off runs, but it gets repetitive when analyzing multiple assays. I built this script in Google Colab using Python (`pandas`, `numpy`, `scipy`, and `matplotlib`) to automate the curve-fitting process and turn raw summary data into clear, shareable results.

## Fitted Parameters
Using weighted nonlinear regression (`scipy.optimize.curve_fit`) on `Michaelis-Menten output.csv` (6 substrate concentrations from 5 µM to 250 µM):

- **Vmax:** 9.868658e-04 ± 6.37e-06
- **Km:** 14.20 ± 1.17 µM

## Output
![Michaelis-Menten Enzyme Kinetics Fit](michaelis_menten_fit.png)

## Files in This Repository
- `enzyme_kinetics_analyzer.ipynb` — Google Colab notebook with the full Python workflow
- `Michaelis-Menten output.csv` — Input dataset (concentration, reaction rate, and error)
- `michaelis_menten_fit.png` — Final high-resolution curve plot

## How to Run It
Open `enzyme_kinetics_analyzer.ipynb` in Google Colab, upload `Michaelis-Menten output.csv`, and run each cell from top to bottom.
