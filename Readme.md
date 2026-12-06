# Globus Pallidus T1-Weighted MRI Radiomics for Hepatic Encephalopathy Severity Stratification in Cirrhosis: An Exploratory Multicenter Study

Official implementation and documentation for the exploratory multicenter study of hepatic encephalopathy (HE) severity stratification using globus pallidus T1-weighted MRI radiomics.

## Scope

The repository reproduces the prespecified radiomic workflow used to evaluate two West Haven Criteria severity thresholds. It does not establish clinical utility or incremental value over the pallidal index or related pallidal T1 signal-intensity ratios.

The healthy-control analysis is an exploratory cirrhosis-versus-control comparison. It evaluates whether the radiomic features capture cirrhosis-related pallidal signal alterations and must not be interpreted as evidence of specificity for HE. Because field-strength distribution was unbalanced with respect to clinical group, residual technical and cohort effects cannot be excluded.

## Repository Contents

- `HE_Radiomics_Pipeline.ipynb`: Main analytical pipeline, including LASSO model development, nested cross-validation, bootstrap optimism correction, decision curve analysis, SHAP interpretation, and external-cohort evaluation.
- `dataset_dictionary.ipynb`: Core utility for documenting the dataset schema and recreating the empty CSV structures required for the analysis.
- `data/`: Target directory for the study datasets.
- `requirements.txt` and `environment.yml`: Dependency specifications for environment replication.

## Radiomic Feature Families

The 30-feature panel comprises:

- 4 first-order features;
- 1 GLCM feature;
- 3 NGTDM features;
- 11 GLRLM features;
- 11 GLSZM features.

Busyness, Coarseness, and Contrast are NGTDM features according to the IBSI/PyRadiomics classification. To preserve exact backward compatibility with the archived 39-column datasets, fitted models, coefficients, SHAP outputs, and analytical code, these three variables retain their historical column names:

- `original_gldm_Busyness`
- `original_gldm_Coarseness`
- `original_gldm_Contrast`

The `original_gldm_` prefix is a legacy technical identifier and must not be interpreted as the IBSI feature-family classification. These columns must not be renamed.

## Dataset Implementation

This repository does not distribute a pre-filled dataset. Running `dataset_dictionary.ipynb` will:

- generate the `data/` directory;
- create the required CSV skeletons with the exact 39-column schema used in the study;
- preserve the legacy `original_` feature names required by the analytical pipeline;
- validate the schema against the expected column order.

The five expected datasets are:

- `radiomic_HE_dataset.csv`
- `radiomic_HE_dataset_extA.csv`
- `radiomic_HE_dataset_extB.csv`
- `healthy_discovery.csv`
- `healthy_signa.csv`

## Quick Start

1. Install dependencies with `pip install -r requirements.txt` or recreate the specified Conda environment from `environment.yml`.
2. Run `dataset_dictionary.ipynb` to generate and validate the empty dataset templates.
3. Populate the CSV files without changing column names or order.
4. Execute `HE_Radiomics_Pipeline.ipynb` to reproduce the models, performance estimates, tables, and figures.

## Interpretation Notes

- Bootstrap selection frequency describes consistency of feature selection across resampled derivation data. It does not establish inter-reader, test-retest, or cross-system feature reproducibility.
- Outcome 0 is an exploratory cirrhosis-versus-control analysis, not a specificity analysis for HE.
- External performance varied by outcome and MRI vendor; broad cross-system generalizability was not established.
- The workflow does not calculate the pallidal index and does not implement PI-only or combined PI-plus-radiomics models.

## Citation Requirements

Users and reviewers are requested to cite the Zenodo DOI associated with this record:

_Anonymous Authors (2026). “Globus Pallidus T1-Weighted MRI Radiomics for Hepatic Encephalopathy Severity Stratification in Cirrhosis: An Exploratory Multicenter Study.” Software and Data Repository. Zenodo. DOI: [Insert Zenodo DOI Here]._  
_Anonymized for Double-Blind Peer Review._
