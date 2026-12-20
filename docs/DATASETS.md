# Datasets

This workflow uses three public EEG datasets. Raw recordings are not included
in the repository and remain subject to their original licenses and citation
requirements.

## Dataset roles

| Dataset | Experimental role | Tuning permitted? |
|---|---|---:|
| PhysioNet EEGMMIDB unilateral tasks | Development and internal unseen-participant evaluation | Yes, only within designated development partitions |
| PhysioNet EEGMMIDB bilateral tasks | Unseen-task evaluation | No |
| MILimbEEG | Auxiliary development domain | Yes |
| Chang2025 (`nm000271`) | Primary external replication | No |

The locked test and external data must not be used to select hyperparameters.
Exact participant partitions are stored in
`results/reference_run/protocol/split_record_physionet_subject_splits.csv`.

## Sources

### PhysioNet EEG Motor Movement/Imagery Dataset

- Description: https://physionet.org/content/eegmmidb/1.0.0/
- DOI: https://doi.org/10.13026/C28G6P
- Expected path: `Physionet_EEG/files/`

### MILimbEEG

- Description: https://data.mendeley.com/datasets/x8psbz3f6x/2
- DOI: https://doi.org/10.17632/x8psbz3f6x.2
- Expected path: `MILimbEEG/extracted/`

### Chang et al. multi-paradigm EEG dataset

- NEMAR record: https://www.nemar.org/dataset/nm000271
- Dataset DOI: https://doi.org/10.82901/nemar.nm000271
- Expected path: `Chang2025_NEMAR/nm000271/`

## Required layout

```text
PROJECT_ROOT/
├── Physionet_EEG/
│   └── files/
├── MILimbEEG/
│   └── extracted/
├── Chang2025_NEMAR/
│   └── nm000271/
└── notebooks/
    └── IECI_End_to_End_Workflow.ipynb
```

The notebook also accepts explicit absolute dataset paths in its `Config` cell.
Dataset manifests, loading failures, retained trials and pairing counts are
reported under `results/reference_run/audits/`.

