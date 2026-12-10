# EGFR mRNA Expression and Overall Survival in Lung Adenocarcinoma (LUAD)

## Project Overview

This project investigates whether epidermal growth factor receptor (EGFR) mRNA expression is associated with overall survival in patients with lung adenocarcinoma (LUAD).

The analysis uses publicly available data from The Cancer Genome Atlas (TCGA), accessed through cBioPortal. EGFR expression was examined in relation to patient survival using Kaplan–Meier survival analysis, the log-rank test, and Cox proportional hazards regression.

The project also includes exploratory model diagnostics to assess the Cox regression model and examine potential deviations from model assumptions.

## Research Question

**Is EGFR mRNA expression associated with overall survival in patients with lung adenocarcinoma?**

## Study Objective

To evaluate the relationship between EGFR mRNA expression and overall survival in patients with LUAD using statistical survival analysis.

## Dataset and Data Source

The data used in this project were obtained from cBioPortal, using the following study:

- **Study:** Lung Adenocarcinoma (TCGA, PanCancer Atlas)
- **Cohort:** TCGA Lung Adenocarcinoma (LUAD)
- **Study ID:** `luad_tcga_pan_can_atlas_2018`
- **Gene analysed:** EGFR
- **Expression data:** mRNA Expression, RSEM (Batch normalized from Illumina HiSeq_RNASeqV2)

### Data Processing

Clinical and EGFR expression data were matched using sample IDs.

- Initial matched samples: 566
- Complete cases included in the final analysis: 501
- Samples excluded due to missing values: 65

EGFR expression values were log2-transformed before survival analysis. Patients were divided into high- and low-expression groups using the median expression value for Kaplan–Meier analysis.

## Methods and Statistical Analysis

The association between EGFR mRNA expression and overall survival was evaluated using:

1. **Kaplan–Meier survival analysis:** Used to estimate survival probabilities in the high- and low-EGFR expression groups.
2. **Log-rank test:** Used to compare survival distributions between the two groups.
3. **Cox proportional hazards regression:** Used to assess EGFR expression as a continuous predictor of overall survival.
4. **Model diagnostics:** Schoenfeld and Martingale residuals were examined to explore model assumptions and functional form.

Statistical analyses were performed in Python using Pandas, NumPy, Matplotlib, and Statsmodels.

## Key Findings

- A total of 501 patients were included in the final analysis.
- Kaplan–Meier analysis showed no statistically significant difference in overall survival between the high- and low-EGFR expression groups (log-rank p = 0.6975).
- Cox regression showed a hazard ratio of 1.0878 (95% CI: 0.9861–1.2000; p = 0.0929).
- The association between EGFR mRNA expression and overall survival was not statistically significant at the 0.05 level.

## Repository Contents

- [Jupyter Notebook](notebooks/EGFR_LUAD_SURVIVAL_ANALYSIS.ipynb) – Complete analysis, including data preprocessing, survival analysis, Cox regression, and diagnostics.
- [Figures](figures/) – Visualisations generated during the analysis.
-  [Dataset Documentation](data/README.md) – Data source, dataset description, and preprocessing details.

  
## Figures and Visualisations
### EGFR Expression
![EGFR Expression Distribution](figures/12_EGFR_Expression_Distribution.png)

![Log2-transformed EGFR Expression](figures/14_Log2_EGFR_Distribution..png)

### Survival Analysis
![Kaplan-Meier Survival Curves](figures/KM_07_Final_Extended_Survival_Curves.png.png)

### Cox Model Diagnostics
![Schoenfeld Residuals](figures/COX_01_Schoenfeld_Residual_Plot.png)

![Martingale Residuals](figures/COX_02_Martingale_Residual_Plot.png)

![LOWESS Martingale Residuals](figures/COX_03_LOWESS_Martingale_Residuals.png.png)

## Key Findings

- A total of 501 patients were included in the final analysis.
- Kaplan–Meier analysis showed no statistically significant difference in overall survival between the high- and low-EGFR expression groups (log-rank p = 0.6975).
- Cox proportional hazards regression showed an estimated hazard ratio of 1.0878 (95% CI: 0.9861–1.2000; p = 0.0929).
- The association between EGFR mRNA expression and overall survival was not statistically significant in this cohort.

## Conclusion

The analysis did not find statistically significant evidence of an association between EGFR mRNA expression and overall survival in patients with lung adenocarcinoma. Further investigation using adjusted models and independent patient cohorts may help clarify this relationship.
