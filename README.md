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
