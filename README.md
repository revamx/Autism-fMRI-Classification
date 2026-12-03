# Explainable Machine Learning Analysis of Developmental GABA Signalling and Excitatory-Inhibitory Imbalance in Autism Spectrum Disorder
**Author:** Reva Mehta   
**Status** (3 Dec 2026): pipeline built and tested on a public AQ-10 child screening dataset; applying for access to ABIDE. 

## Overview

This project looks into whether biological features related to developmental GABA signalling, chloride homeostasis, and excitatory-inhibitory (E/I) balance are connected with autism spectrum disorder (ASD) in publicly available human datasets. It expands on my undergraduate dissertation, which was a systematic review of how altered GABA signalling, namely KCC2 (SLC12A5) and NKCC1 (SLC12A2) regulation, may lead to E/I imbalance in ASD.

## Project update 

Gene-expression datasets I assessed (e.g. GSE30573, GSE28521) are too small for a robust model (tens of donors). I moved to larger datasets: ABIDE (about 2,000 multi-site neuroimaging scans) as the main target, and a 292-row AQ-10 screening dataset to build and test the pipeline first. The gene-expression work, including the 44-gene candidate panel, is kept in gene-expression-stage/.

## Research question (original gene-expression plan)

Can explainable machine-learning models identify gene-expression features and biological pathways associated with developmental GABA signalling and excitatory-inhibitory imbalance that distinguish ASD from neurotypical brain samples?

## Hypothesis (original gene-expression plan)

Genes and pathways involved in chloride homeostasis, GABAergic signalling, and excitatory-inhibitory modulation, including SLC12A5, SLC12A2, GAD1, and GAD2, will be expressed differently in ASD brain samples than in neurotypical controls. Machine learning models constructed with this pre-specified gene panel will differentiate ASD from control samples more accurately than models built with random gene panels of the same size.

## Data

ABIDE I/II (fMRI, ASD vs control): main target; access requested via NITRC/INDI. Raw data not stored in this repository.
AQ-10 Child screening data (Thabtah, 292 rows): used to build and test the pipeline.
Original gene-expression plan (GEO: GSE28521, GSE28475): see gene-expression-stage/.

## Results so far (AQ-10 pipeline test)

| Model | Answers + background (AUC) | Background only (AUC) |
|---|---|---|
| Logistic regression | 1.00 | 0.52 |
| Random forest | 0.98 | 0.47 |
| XGBoost | 1.00 | 0.46 |

5-fold stratified cross-validation, 292 children, ROC-AUC averaged over folds.

![SHAP summary](shap_summary.png)

- The class label in this dataset is a threshold on the total of the ten answers, so models given the answers learn the scoring rule and score near-perfectly.
- Without the answers the models were at chance, so the background columns carry almost no signal.
- So this dataset is used only to test the pipeline, and the main analysis will use data where the label is independent of the features.

Code: [02_aq10_baseline.ipynb](02_aq10_baseline.ipynb)

## Planned methods

1. **Data audit:** check sample counts, diagnosis labels, brain regions, donors with repeated samples, and which panel genes are present on the array.
2. **Cleaning and quality control:** map probes to gene symbols, remove unusable features, and check for confounding by age, sex, brain region and batch (PCA and summary plots).
3. **Models:** regularised logistic regression and random forest as the main models; XGBoost as an extra if the sample size supports it.
4. **Validation:** donor-grouped cross-validation, so samples from one donor never appear in both training and test data. All preprocessing is fitted inside each training fold to avoid leakage.
5. **Controls:** comparison with random gene panels of the same size, and a label-shuffling test to estimate chance performance.
6. **Metrics:** balanced accuracy and ROC-AUC, with variation across repeats.
7. **Interpretation:** SHAP, permutation importance and how stable each gene's importance is across folds.
8. **Replication:** repeat the main analysis in the second cohort.
   
These steps were written for the gene-expression plan and will be adapted for ABIDE, with site-grouped validation.

## Limitations

- Public ASD brain datasets are small (tens of donors) and mostly adult, so they cannot capture the early developmental GABA switch.
- The same donor can contribute several samples, so all analyses must be grouped by donor.
- The data are older microarray data and may not measure every panel gene.
- Gene expression can show association, not mechanism. KCC2 function is also regulated after transcription, which mRNA levels do not capture.
- Results will be interpreted cautiously and will not be presented as evidence of causation.
- The AQ-10 is a screening questionnaire, not a diagnosis, and here its label is derived from its own answers, so results show how the pipeline behaves and say nothing about autism.
- ABIDE is multi-site, so scanner and site differences can mimic group differences, and the participants are mostly older than the stage when the GABA switch occurs. fMRI cannot measure GABA or KCC2 directly.

## Acknowledgements 

AQ-10 Child data: Thabtah (UCI/Kaggle). ABIDE: Autism Brain Imaging Data Exchange (INDI/NITRC)
