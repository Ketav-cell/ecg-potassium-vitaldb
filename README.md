# Single-lead intra-operative ECG and hypokalaemia

Analysis code for:

> Karthikeyan K. *Single-lead intra-operative electrocardiogram and hypokalaemia: a patient-level study in VitalDB with a small external test.* Preprint, Research Square, 2026. https://doi.org/10.21203/rs.3.rs-11963850/v1

## What is here

`ECG_potassium_calcium.ipynb` is a Google Colab notebook that runs the whole study from top to bottom:

- links VitalDB potassium measurements to the lead II ECG and extracts 30 s windows plus non-invasive vital signs;
- measures 20 ECG features from the median beat (NeuroKit2);
- trains random forests with patient-grouped 5-fold cross-validation, patient-level bootstrap confidence intervals and label-shuffle tests;
- checks the features against known potassium physiology;
- compares hand-crafted features with a CNN on Gramian Angular Field images of the median beat;
- tests a frozen VitalDB model on the MIMIC-IV-ECG Demo and MIMIC-IV Clinical Database Demo.

The notebook also contains exploratory ionized calcium analyses that are not part of the paper.

## Data

All data are open access and no credentialing is needed:

- VitalDB: https://vitaldb.net
- MIMIC-IV-ECG Demo: https://doi.org/10.13026/4eqn-kt76
- MIMIC-IV Clinical Database Demo: https://doi.org/10.13026/dp1f-ex47

No patient data are stored in this repository.

## Running it

Open the notebook in Google Colab and run the cells in order. Results are saved to `MyDrive/ecg_potassium`. Pulling the ECG windows for 2,000 patients takes about 6 to 10 hours and is resumable. Python packages: `vitaldb`, `neurokit2`, `wfdb`, `numpy`, `pandas`, `scipy`, `scikit-learn`, `statsmodels`, `matplotlib`, `torch`.

## Licence

MIT (see `LICENSE`).
