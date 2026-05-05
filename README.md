# MDS Transcriptomic Classification

## Overview

This project explores machine learning approaches to distinguish **myelodysplastic syndrome (MDS)** samples from healthy controls using public gene expression datasets from the Gene Expression Omnibus (GEO).

The goal is not to build a clinically validated diagnostic tool, but rather to develop a reproducible biomedical data science pipeline for:

- curation of public transcriptomic datasets;
- harmonization of multi-cohort gene expression data;
- classification of MDS vs healthy controls;
- validation across independent cohorts;
- interpretation of selected probes and genes.

This project is positioned as a **biomedical data science research prototype**.

---

## Context

Myelodysplastic syndromes (MDS) are heterogeneous hematological disorders characterized by ineffective hematopoiesis and a risk of progression to acute myeloid leukemia (AML).

Transcriptomic data can provide useful information about molecular differences between MDS patients and healthy controls. However, public biomedical datasets often present several challenges:

- small sample sizes;
- high-dimensional data;
- class imbalance;
- differences between cohorts;
- batch effects and platform-related biases.

This project focuses on building a robust and interpretable pipeline while explicitly addressing these challenges.

---

## Datasets

The analysis uses public GEO datasets generated on the **Affymetrix Human Genome U133 Plus 2.0 Array (GPL570)** platform.

The main datasets used are:

| Dataset | Description | Samples |
|---|---|---:|
| GSE19429 | Bone marrow CD34+ cells from MDS patients and healthy controls | 200 |
| GSE4619 | CD34+ cells from MDS patients and normal controls | 66 |
| GSE58831 | Bone marrow CD34+ cells from MDS patients and healthy controls | 176 |

The final dataset contains:

- **442 samples**
- **54,675 Affymetrix probes**
- binary target:
  - `1` = MDS
  - `0` = healthy control

Raw GEO files are not versioned in this repository due to their size. They should be downloaded manually from GEO and placed in `data/raw/`.

---

## Project Structure

```text
MDS-DIAGNOSTIC-TOOL/
│
├── data/
│   ├── raw/                 # Raw GEO files (not versioned)
│   ├── interim/             # Intermediate files
│   └── processed/           # Cleaned datasets (not versioned if large)
│
├── models/
│   └── svm_mds_harmonized_k100_C001.pkl
│
├── notebooks/
│   ├── 01_prepare_datasets.ipynb
│   ├── 02_exploratory_analysis_pca.ipynb
│   ├── 03_model_selection_baseline.ipynb
│   ├── 04_external_validation_and_batch_effect.ipynb
│   ├── 05_final_modeling_harmonized.ipynb
│   └── 06_gene_interpretation.ipynb
│
├── outputs/
│   ├── figures/
│   └── reports/
│
├── results/
│   ├── final_harmonized_model_summary.csv
│   ├── final_harmonized_leave_one_dataset_out_results.csv
│   └── selected_genes_final_harmonized_k100_annotated.csv
│
├── src/
│   ├── data_loading.py
│   ├── preprocessing.py
│   ├── modeling.py
│   └── interpretation.py
│
├── tests/
├── README.md
├── requirements.txt
└── .gitignore