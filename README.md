# Anti-MRSA-ML-Discovery
Machine learning-guided virtual screening, molecular explainability and experimental evaluation for anti-MRSA hit discovery and drug repurposing.


## Trained Models and Preprocessing Artifacts

The original trained machine learning models, fitted preprocessing objects, feature configurations and dataset partitions are archived on Zenodo:

**DOI:** [10.5281/zenodo.25286281](https://doi.org/10.5281/zenodo.25286281)

The archive (`Anti-MRSA_Model_Artifacts.zip`) contains:

- Four trained models (RF1, NN1, RF2 and NN2).
- Two fitted descriptor imputers and two fitted standardisation objects.
- The preprocessing configuration and frozen model manifest.
- The original dataset with training, validation and test assignments.

These artifacts enable the screening and explainability workflows to be performed without retraining the models or refitting the preprocessing transformations.

## Virtual Screening Datasets

### ZINC compound library

The ZINC database (https://zinc.docking.org/) was used for large-scale virtual screening of 13,188,658 compounds.

The screening workflow processes the molecular library in 14 CSV chunks containing compound identifiers and SMILES representations.

### FDA-approved drug library

The FDA-approved drug library was obtained from DrugBank (https://go.drugbank.com/).

Following molecular structure processing and feature eligibility assessment, 2,638 compounds were screened using the four trained models.

The screening datasets should be obtained from their respective providers in accordance with their data access and licensing terms.

### Trained Models and Dataset Partitions

The original trained models, fitted preprocessing objects and dataset partitions are available through Zenodo:

https://doi.org/10.5281/zenodo.25286281

### Licence

The source code in this repository is distributed under the MIT Licence. Third-party datasets remain subject to their respective providers' licensing and usage terms. Archived model artifacts are subject to the licence specified in the associated Zenodo record.

# Computational Workflow

## Environment Setup

Install the required Python dependencies from the repository root:

```bash
pip install -r requirements.txt
```

## Notebook Execution Order

| Notebook | Purpose |
|---|---|
| 01 | Data preparation and feature selection |
| 02 | Model training and performance evaluation |
| 03 | Large-scale ZINC virtual screening |
| 04 | FDA-approved drug virtual screening |
| 05 | Post-screening analysis and candidate prioritisation |
| 06 | Global and local model explainability |

## Using the Original Trained Models

The original trained models, fitted preprocessing objects and dataset partitions are archived on Zenodo:

https://doi.org/10.5281/zenodo.25286281

Users wishing to apply the original trained models can obtain these artifacts without repeating model training.

The virtual screening workflows additionally require the corresponding molecular libraries, as described in `data/README.md`.

## Reproducibility

The notebooks document the computational methodology, including molecular feature generation, preprocessing, model development, virtual screening, candidate prioritisation and SHAP-based model interpretation.

## Model Artifact Installation

Download `Anti-MRSA_Model_Artifacts.zip` from the associated Zenodo record:

https://doi.org/10.5281/zenodo.25286281

Extract and organise the archived files according to the following repository structure:

```text
Anti-MRSA-ML-Discovery/
├── README.md
├── LICENSE
├── requirements.txt
├── data/
│   └── MRSA_Dataset.csv
├── notebooks/
└── outputs/
    ├── 04_Master_Dataset_With_Splits.csv
    ├── 04_Frozen_Dataset_Splits.joblib
    ├── Model_Inputs/
    │   └── Frozen_Model_Inputs.joblib
    ├── Preprocessing/
    │   ├── Initial_Descriptor_Imputer.joblib
    │   ├── NN1_StandardScaler.joblib
    │   ├── Expanded_Descriptor_Imputer.joblib
    │   ├── Expanded_StandardScaler.joblib
    │   └── Preprocessing_Configuration.json
    └── Trained_Models/
        ├── RF1_MIC4.pkl
        ├── NN1_MIC8.keras
        ├── RF2_MIC8.pkl
        ├── NN2_MIC8.keras
        └── Model_Manifest.json
```

After extraction, rename the following files to match the notebook conventions:

| Archived filename | Required filename |
|---|---|
| Master_Dataset_With_Splits.csv | 04_Master_Dataset_With_Splits.csv |
| Frozen_Model_Manifest.json | Model_Manifest.json |

The archived artifacts provide the original trained models, fitted preprocessing transformations, prepared model inputs and dataset partitions, allowing users to work with the original models without repeating model training.

For notebook execution instructions, refer to `notebooks/README.md`. For screening dataset information, refer to `data/README.md`.
