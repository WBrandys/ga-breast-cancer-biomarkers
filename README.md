# ga-breast-cancer-biomarkers
Genetic Algorithm for sparse gene panel selection on TCGA-BRCA  

A wrapper-based feature selection pipeline for identifying gene biomarker panels from RNA-sequencing data of breast cancer.
RNA-sequencing measures the activity of approximately 60 000 human genes per sample. The TCGA-BRCA dataset contains only about 1200 samples, creating a classical "curse of dimensionality" problem: many more features than observations, high overfitting risk and models that can no be interpreted biologically.

This project uses a Genetic Algorithm (GA), implemented from scratch as a eature selector that searches for gene panels which classify tumour vs normal breast tissue with high accuracy while remaining biologically interpretable.

---

## Data
- **Source:** [TCGA-BRCA](https://portal.gdc.cancer.gov/projects/TCGA-BRCA) (The Cancer Genome Atlas - Breast Invasive Carcinoma), publicly available via the NCI Genomic Data Commons.
- **Shape:** 1217 samples x 60 660 genes (raw RNA-seq counts).
- **Labels:** Normal vs Tumour.
- **Data files are not included in this repository.** Please download them directly from the source above.

Three input files are expected:
- `TCGA_BRCA_geneexpression.csv` - expression matrix
- `TCGA_BRCA_labels.csv` - sample IDs with Normal/Tumour labels
- `TCGA_BRCA_metadata.csv` - gene metadata (Ensembl IDs, symbols, gene types)

---

## Pipeline overview

1. **Train-test split:** divide the samples into stratified training and test sets using a 70:30 split (851 training and 366 test samples).
2. **Preprocessing:**  keep protein-coding genes; low-expression filter; normalize expression values to counts per million (CPM); log1p transformation; select top 5000 HVGs.
3. **Genetic Algorithm:** chromosome= binary vector of length 5000; Fitness combines cross-validated balanced accuracy with a penalty for the proportion of selected genes. The GA uses tournament selection, one-point crossover, bit-flip mutation, elitism and sparse initialization.
4. **Cross-validation:** 3-fold stratified CV inside fitness function.
5. **Baseline comparison:** tune Logistic Regression, linear SVM and Random Forest baselines using 5-fold stratified GridSearchCV on all 5000 feature training set and evaluate all final models on the same independent test set.
6. **Biological interpretation:** compare GA-selected genes with the 100 most important features from each baseline model and identify genes shared across multiple panels.

---

## Test-set results

| Method | Number of genes | Balanced accuracy | AUC |
|---|---:|---:|---:|
| Logistic Regression baseline | 5000 | 0.9838 | 0.9998 |
| GA-Logistic Regression | 252 | 0.9823 | 0.9997 |
| Linear SVM baseline | 5000 | 0.9970 | 0.9999 |
| GA-SVM | 276 | 0.9955 | 0.9993 |
| Random Forest baseline | 5000 | 0.9676 | 0.9993 |
| GA-Random Forest | 324 | 0.9544 | 0.9997 |

The best-performing GA-selected panel was while using SVM. It reduced the feature count from 5000 to 276 genes, an approximately eighteen-fold reduction, while balanced accuracy decreased by only 0.0015 on the independent test set.

---

## Biological interpretation

`CLEC3B`, `COL10A1`, `SEMA6B` and `ALDH3A1` each appeared in four of the six analysed gene sets, indicating partial agreement between the GA-selected panels and baseline feature-importance rankings. No gene was shared by all six gene sets.

---

## Repository structure

```
Toy_data.ipynb                GA validation on synthetic dataset
GA.ipynb                      Main GA runs on TCGA-BRCA
ML_baseline.ipynb             ML baseline (LogReg, SVM, RF) with GridSearchCV
results/                      CSV outputs (grid search, classifier comparison, gene lists)
requirements.txt              Python dependencies
LICENSE
README.md                     This file
```
---

## Requirements

Python 3.10+ with the packages listed in `requirements.txt`.

```bash
pip install -r requirements.txt
```

---

