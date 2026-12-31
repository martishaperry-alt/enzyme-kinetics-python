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

## Phase 2: Automated Initial Rate Extraction
Expanded the notebook to process raw time-course data (`Example data file for ICEKAT.csv`, 0–600 s at 8 s intervals) rather than starting from pre-computed rates.

- **Method:** Extracted initial velocities from the 0–60 s linear window using `scipy.stats.linregress`, then passed the rates and standard errors into a weighted Michaelis-Menten nonlinear fit.
- **Fitted Parameters:** Vmax = 1.054886e-03 ± 4.67e-05 | Km = 16.43 ± 1.82 µM (consistent with Phase 1).
- **Data Quality Insight:** The 5 µM run had a lower linearity (**R² = 0.7838**) than 10–250 µM (**R² = 0.95–0.99**). Low substrate concentrations deplete more quickly within a fixed 60-second window and have a lower signal-to-noise ratio. Weighting the nonlinear regression by standard error accounts for this variance rather than letting the noisier point skew the curve.

![Phase 2 Raw Progress Curves and Michaelis-Menten Fit](phase2_icekat_pipeline.png)
