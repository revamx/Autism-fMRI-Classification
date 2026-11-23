# Explainable Machine Learning Analysis of Developmental GABA Signalling and Excitatory–Inhibitory Imbalance in Autism Spectrum Disorder
**Author:** Reva Mehta   
**Status (23 Nov 2026):** dataset selection and quality control in progress. No models have been run yet.

## Overview

This project looks into whether gene-expression aspects related to developmental GABA signalling, chloride homeostasis, and excitatory-inhibitory (E/I) balance are connected with autism spectrum disorder (ASD) in publicly available human brain transcriptome data. It expands on my undergraduate dissertation, which was a systematic review of how altered GABA signalling, namely KCC2 (SLC12A5) and NKCC1 (SLC12A2) regulation, may lead to E/I imbalance in ASD.

## Research question

Can explainable machine-learning models identify gene-expression features and biological pathways associated with developmental GABA signalling and excitatory–inhibitory imbalance that distinguish ASD from neurotypical brain samples?

## Hypothesis

Genes and pathways involved in chloride homeostasis, GABAergic signalling, and excitatory-inhibitory modulation, including SLC12A5, SLC12A2, GAD1, and GAD2, will be expressed differently in ASD brain samples than in neurotypical controls. Machine learning models constructed with this pre-specified gene panel will differentiate ASD from control samples more accurately than models built with random gene panels of the same size.

## Data

Public human postmortem brain microarray data from NCBI GEO: GSE28521 (main dataset) and GSE28475 (replication cohort). Raw data are not stored in this repository; the notebooks download them.

## Planned methods

1. **Data audit:** check sample counts, diagnosis labels, brain regions, donors with repeated samples, and which panel genes are present on the array.
2. **Cleaning and quality control:** map probes to gene symbols, remove unusable features, and check for confounding by age, sex, brain region and batch (PCA and summary plots).
3. **Models:** regularised logistic regression and random forest as the main models; XGBoost as an extra if the sample size supports it.
4. **Validation:** donor-grouped cross-validation, so samples from one donor never appear in both training and test data. All preprocessing is fitted inside each training fold to avoid leakage.
5. **Controls:** comparison with random gene panels of the same size, and a label-shuffling test to estimate chance performance.
6. **Metrics:** balanced accuracy and ROC-AUC, with variation across repeats.
7. **Interpretation:** SHAP, permutation importance and how stable each gene's importance is across folds.
8. **Replication:** repeat the main analysis in the second cohort.

## Limitations

- Public ASD brain datasets are small (tens of donors) and mostly adult, so they cannot capture the early developmental GABA switch.
- The same donor can contribute several samples, so all analyses must be grouped by donor.
- The data are older microarray data and may not measure every panel gene.
- Gene expression can show association, not mechanism. KCC2 function is also regulated after transcription, which mRNA levels do not capture.
- Results will be interpreted cautiously and will not be presented as evidence of causation.
