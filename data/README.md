# Dataset Documentation

## Data Source

The data used in this project were obtained from cBioPortal.

- **Study:** Lung Adenocarcinoma (TCGA, PanCancer Atlas)
- **Study ID:** `luad_tcga_pan_can_atlas_2018`
- **Original data source:** The Cancer Genome Atlas (TCGA)

## Data Files

Two datasets were retrieved:

1. **Clinical data:** Included sample IDs, overall survival status, and overall survival time in months.
2. **EGFR mRNA expression data:** RSEM batch-normalised expression values from Illumina HiSeq RNASeqV2.

## Data Processing

- Clinical and gene expression datasets were matched using sample IDs.
- Initial matched samples: 566
- Complete cases included in the final analysis: 501
- Samples excluded due to missing values: 65
- EGFR expression values were log2-transformed before analysis.

## Data Availability

The original datasets can be accessed through [cBioPortal](https://www.cbioportal.org/).

Patient-level data are not included in this repository. Users should obtain the original datasets directly from cBioPortal and follow the applicable data-use terms.
