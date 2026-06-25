# LTD_DD-PIKAN-result

This repository contains the experimental results and visualizations for the **LTD-DD-PIKAN** model.

The project focuses on evaluating a data-driven / physics-informed learning approach for approximating electromagnetic field quantities, including the magnetic vector potential (A_z) and magnetic flux density magnitude (|B|). The repository provides validation metrics, comparison plots, error distributions, field visualizations, and training curves.

---

## Repository Contents

```text
LTD_DD-PIKAN-result/
│
├── dd_validation_metrics.csv      # Quantitative validation metrics
├── dd_training_metrics.png        # Training/validation metric curves
│
├── dd_compare_Az.png              # Comparison between reference and predicted A_z
├── dd_compare_B.png               # Comparison between reference and predicted |B|
│
├── dd_error_hist_Az.png           # Error histogram for A_z
├── dd_error_hist_B.png            # Error histogram for |B|
│
├── dd_scatter_Az.png              # Scatter plot for A_z prediction
├── dd_scatter_B.png               # Scatter plot for |B| prediction
│
├── dd_vector_potential.png        # Vector potential visualization
├── dd_field_magnitude.png         # Magnetic field magnitude visualization
├── dd_field_lines.png             # Magnetic field line visualization
├── dd_collocation_points.png      # Collocation points used in the experiment
├── dd_profile_comparison.png      # Profile comparison result
│
└── *.pdf                          # High-quality PDF versions of the figures
```

---

## Results Summary

The validation results are reported for two physical quantities:

| Quantity |                   MAE |                  RMSE |                    R² |                  MAPE |          |        |
| -------- | --------------------: | --------------------: | --------------------: | --------------------: | -------- | ------ |
| (A_z)    | (5.50 \times 10^{-7}) | (1.07 \times 10^{-6}) |              0.999539 |                1.704% |          |        |
| (        |                     B |                     ) | (4.71 \times 10^{-4}) | (1.03 \times 10^{-3}) | 0.974824 | 5.808% |

The results show that the proposed model achieves high prediction accuracy for both vector potential (A_z) and magnetic field magnitude (|B|), with especially strong agreement for (A_z).

---

## Visual Results

### Collocation Points

![Collocation Points](dd_collocation_points.png)

---

### Vector Potential (A_z)

![Vector Potential](dd_vector_potential.png)

---

### Magnetic Field Magnitude (|B|)

![Field Magnitude](dd_field_magnitude.png)

---

### Field Lines

![Field Lines](dd_field_lines.png)

---

## Prediction Comparison

### (A_z) Comparison

![Az Comparison](dd_compare_Az.png)

---

### (|B|) Comparison

![B Comparison](dd_compare_B.png)

---

## Error Analysis

### Error Histogram for (A_z)

![Az Error Histogram](dd_error_hist_Az.png)

---

### Error Histogram for (|B|)

![B Error Histogram](dd_error_hist_B.png)

---

## Scatter Plots

### (A_z) Prediction Scatter

![Az Scatter](dd_scatter_Az.png)

---

### (|B|) Prediction Scatter

![B Scatter](dd_scatter_B.png)

---

## Training Metrics

![Training Metrics](dd_training_metrics.png)

---

## Profile Comparison

![Profile Comparison](dd_profile_comparison.png)

---

## How to Use

Clone this repository:

```bash
git clone https://github.com/Datthanhly/LTD_DD-PIKAN-result.git
cd LTD_DD-PIKAN-result
```

Open the figures directly, or inspect the validation metrics:

```bash
cat dd_validation_metrics.csv
```

The `.png` files are suitable for quick visualization, while the `.pdf` files can be used for reports, papers, or presentations.

---

## Notes

This repository is intended to store and present the experimental results of the LTD-DD-PIKAN model. It does not currently include the full training source code or dataset. The main purpose is to provide reproducible result figures and validation metrics for analysis and documentation.

---

## Citation

If you use these results in your work, please cite the corresponding paper or project:

```bibtex
@misc{ltd_dd_pikan_result,
  title  = {LTD-DD-PIKAN Results},
  author = {Datthanhly},
  year   = {2026},
  note   = {GitHub repository}
}
```

---

## Contact

For questions or further information, please open an issue in this repository.
