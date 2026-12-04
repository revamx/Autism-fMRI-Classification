# Explainable Machine Learning Analysis of Developmental GABA Signalling and Excitatory-Inhibitory Imbalance in Autism Spectrum Disorder
**Author:** Reva Mehta   
**Status** (4 Dec 2026): pipeline tested on AQ-10 data; baseline models run on ABIDE I (871 participants).

## Overview

This project looks into whether biological features related to developmental GABA signalling, chloride homeostasis, and excitatory-inhibitory (E/I) balance are connected with autism spectrum disorder (ASD) in publicly available human datasets. It expands on my undergraduate dissertation, which was a systematic review of how altered GABA signalling, namely KCC2 (SLC12A5) and NKCC1 (SLC12A2) regulation, may lead to E/I imbalance in ASD.

## Project update 

Gene-expression datasets I assessed (e.g. GSE30573, GSE28521) are too small for a robust model (tens of donors). I moved to larger datasets: ABIDE (about 2,000 scans across ABIDE I and II; ABIDE I used so far) as the main target, and a 292-row AQ-10 screening dataset to build and test the pipeline first. The gene-expression work, including the 44-gene candidate panel, is kept in gene-expression-stage/.

## Research question (original gene-expression plan)

Can explainable machine-learning models identify gene-expression features and biological pathways associated with developmental GABA signalling and excitatory-inhibitory imbalance that distinguish ASD from neurotypical brain samples?

## Hypothesis (original gene-expression plan)

Genes and pathways involved in chloride homeostasis, GABAergic signalling, and excitatory-inhibitory modulation, including SLC12A5, SLC12A2, GAD1, and GAD2, will be expressed differently in ASD brain samples than in neurotypical controls. Machine learning models constructed with this pre-specified gene panel will differentiate ASD from control samples more accurately than models built with random gene panels of the same size.

## Current question (ABIDE)

Can resting-state fMRI connectivity features (pairwise correlations between 200 brain regions) distinguish autistic from control participants in sites the model has not seen, and which connections contribute most to that distinction?

This is a data-driven question about connectivity. It does not measure GABA, KCC2 or NKCC1 directly, so any result is read as consistent or inconsistent with altered excitatory-inhibitory balance, not as evidence for it. The original gene-expression question above remains the biological motivation.

## Data

ABIDE I: phenotypic file from NITRC, and preprocessed scans (CPAC pipeline, CC200 atlas) downloaded with nilearn. ABIDE II not yet used.
AQ-10 Child screening data (Thabtah, 292 rows): used to build and test the pipeline.
Original gene-expression plan (GEO: GSE28521, GSE28475): see gene-expression-stage/.

## How to run

- The notebooks run in Google Colab (upload the notebook, then run the cells in order).
- AQ-10 data: download the public dataset and upload the file to Colab, as in `02_aq10_baseline.ipynb`.
- ABIDE: the phenotypic file comes from NITRC (login required), and the preprocessed scans are downloaded with `nilearn` in `03_abide_connectivity_baseline.ipynb`. No raw data is stored in this repository.

## Results: ABIDE I (main analysis)

871 participants (ABIDE I, quality-checked, CPAC pipeline, CC200 atlas), 19,900 connectivity features. Site-grouped 5-fold cross-validation; preprocessing fitted inside each training fold.

| Model | Balanced accuracy | ROC-AUC |
|---|---|---|
| Logistic regression (L2, C = 0.001) | 0.69 | 0.75 |
| XGBoost | 0.65 | 0.71 |
| Random forest | 0.61 | 0.67 |

Controls: shuffled labels gave 0.50 balanced accuracy; age + sex alone gave 0.50.

Code: [03_abide_connectivity_baseline.ipynb](03_abide_connectivity_baseline.ipynb)

- Balanced accuracy was 0.61 (random forest), 0.65 (XGBoost) and 0.69 (logistic regression). Chance is 0.50.
- Logistic regression's folds ranged from 0.63 to 0.76, so the result depends on which sites are held out.
- Age + sex alone scored 0.50, and shuffled labels scored 0.50. That argues against demographics as a simple explanation, and against a leakage bug in the pipeline.
- No model was tuned, so the scores aren't inflated by choosing settings on the test data. The flip side is that they could probably be improved with proper tuning inside the folds.

## Pipeline test: AQ-10 screening data

| Model | Answers + background (AUC) | Background only (AUC) |
|---|---|---|
| Logistic regression | 1.00 | 0.52 |
| Random forest | 0.98 | 0.47 |
| XGBoost | 1.00 | 0.46 |

5-fold stratified cross-validation, 292 children, ROC-AUC averaged over folds.

![SHAP summary](shap_summary.png)

- The class label in this dataset is a threshold on the total of the ten answers, so models given the answers learn the scoring rule and score near-perfectly.
- Without the answers the models were at chance, so the background columns carry almost no signal.
- So this dataset was used only to test the pipeline. The main analysis uses ABIDE, where the label comes from a clinical diagnosis.

Code: [02_aq10_baseline.ipynb](02_aq10_baseline.ipynb)

## Planned methods (original gene-expression plan)

1. **Data audit:** check sample counts, diagnosis labels, brain regions, donors with repeated samples, and which panel genes are present on the array.
2. **Cleaning and quality control:** map probes to gene symbols, remove unusable features, and check for confounding by age, sex, brain region and batch (PCA and summary plots).
3. **Models:** regularised logistic regression and random forest as the main models; XGBoost as an extra if the sample size supports it.
4. **Validation:** donor-grouped cross-validation, so samples from one donor never appear in both training and test data. All preprocessing is fitted inside each training fold to avoid leakage.
5. **Controls:** comparison with random gene panels of the same size, and a label-shuffling test to estimate chance performance.
6. **Metrics:** balanced accuracy and ROC-AUC, with variation across repeats.
7. **Interpretation:** SHAP, permutation importance and how stable each gene's importance is across folds.
8. **Replication:** repeat the main analysis in the second cohort.

## Next steps (ABIDE)

1. Tune the regularisation strength and model settings inside the training folds (nested cross-validation), so the scores are not inflated by tuning.
2. Inspect the connections the logistic regression weights most heavily, and check whether they are stable across folds. Region pairs are interpreted cautiously, since CC200 parcels are data-driven and fMRI correlations do not measure GABA.
3. Test on ABIDE II as an external dataset: train on ABIDE I, test on ABIDE II.
4. If time allows, compare a small neural network on the connectivity features against the baselines.

## Limitations

**Original gene-expression plan**
- Public ASD brain datasets are small (tens of donors) and mostly adult, so they cannot capture the early developmental GABA switch.
- The same donor can contribute several samples, so all analyses must be grouped by donor.
- The data are older microarray data and may not measure every panel gene.
- Gene expression can show association, not mechanism. KCC2 function is also regulated after transcription, which mRNA levels do not capture.

**AQ-10 pipeline test**
- The AQ-10 is a screening questionnaire, not a diagnosis, and here its label is derived from its own answers, so results show how the pipeline behaves and say nothing about autism.

**ABIDE analysis**
- ABIDE is multi-site, so scanner and site differences can mimic group differences, and the participants are mostly older than the stage when the GABA switch occurs. fMRI cannot measure GABA or KCC2 directly.
- ABIDE results use 5-fold site-grouped cross-validation and untuned models, so the estimates are rough and vary between folds (balanced accuracy 0.63 to 0.76 for logistic regression).
- The signal is modest (about 0.69 balanced accuracy), so these models are not usable as a diagnostic tool.
- Head motion during scanning is a known confound in resting-state fMRI and has not been measured or controlled for here.
- Participants in the analysed subset range in age from 6.5 to 58, and about 83% are male, so results may not generalise to girls and women or to younger children.

Results will be interpreted cautiously and will not be presented as evidence of causation.

## Acknowledgements

- **AQ-10 Child screening data:** Thabtah (UCI/Kaggle).
- **ABIDE I:** Autism Brain Imaging Data Exchange, distributed through the 1000 Functional Connectomes Project / INDI on NITRC (licence: CC BY-NC-SA 3.0, non-commercial use). Primary support for the work by Adriana Di Martino was provided by NIMH K23MH087770 and the Leon Levy Foundation. Primary support for the work by Michael P. Milham and the INDI team was provided by gifts from Joseph P. Healy and the Stavros Niarchos Foundation to the Child Mind Institute, and by NIMH R03MH096321.
- **Preprocessed scans:** ABIDE preprocessed data (CPAC pipeline, CC200 atlas) from the Preprocessed Connectomes Project, accessed with nilearn.
