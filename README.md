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
