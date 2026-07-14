# ga-breast-cancer-biomarkers
Genetic Algorithm for sparse gene panel selection on TCGA-BRCA  

A wrapper-based feature selection pipeline for identifying gene biomarker panels from RNA-sequencing data of breast cancer samples.
RNA-sequencing measures the activity of approximately 60,000 human genes per sample. The TCGA-BRCA dataset contains only about 1,200 samples, creating a classical "curse of dimensionality" problem: many more features than observations, high overfitting risk, and models that are impossible to interpret biologically.

This project uses a Genetic Algorithm (GA), implemented from scratch, as a **wrapper feature selector** that searches for compact gene panels which classify tumour vs normal breast tissue with high accuracy while remaining biologically interpretable.


**Result:** balanced accuracy **0.9982** on the held-out test set using only **264 genes** (out of 5,000 highly variable genes), outperforming a full-feature Logistic Regression baseline (0.9823) with 19× fewer features.

---

## Data
- **Source:** [TCGA-BRCA](https://portal.gdc.cancer.gov/projects/TCGA-BRCA) (The Cancer Genome Atlas - Breast Invasive Carcinoma), publicly available via the NCI Genomic Data Commons.
- **Shape:** 1,217 samples × 60,660 genes (raw RNA-seq counts).
- **Labels:** Normal vs Tumor.
- **Data files are not included in this repository.** Please download them directly from the source above

Three input files are expected:
- `TCGA_BRCA_geneexpression.csv` - expression matrix
- `TCGA_BRCA_labels.csv` - sample IDs with Normal/Tumor labels
- `TCGA_BRCA_metadata.csv` - gene metadata (Ensembl IDs, symbols, gene types)

---

## Pipeline overview

1. **Preprocessing** keep protein-coding genes; remove low-expression; log(1+x) transform; select top 5,000 highly variable genes.
2. **Genetic Algorithm** chromosome = binary vector of length 5,000; fitness = balanced_accuracy − α·sparsity; tournament selection, one-point crossover, mutation, elitism, sparse initialisation.
3. **Cross-validation** 3-fold stratified CV inside fitness function.
4. **Baseline comparison** Logistic Regression, SVM, Random Forest tuned via `GridSearchCV` on all 5,000 features.
5. **Biological interpretation** consensus genes across GA and ML methods, cross-referenced with known breast cancer biomarkers.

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

