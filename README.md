# IECI: EEG Motor Imagery-Execution Coupling

This repository provides an end-to-end, reproducible workflow for the
**Intention-Execution Coupling Index (IECI)**, an exploratory EEG measure of
movement-specific correspondence between motor imagery (MI) and motor execution
(ME).

The framework uses a partially shared MI/ME dual encoder, a within-subject
contrastive objective, and mu/beta rhythm guidance. IECI is defined as the
difference between matched-movement and mismatched-movement MI-ME prototype
similarity within the same participant.

## Scientific scope

The repository supports three aims:

1. Train a partially shared MI/ME dual encoder using within-subject contrastive
   learning and mu/beta guidance.
2. Evaluate IECI in unseen participants and motor tasks, compare it with
   baselines and ablations, and assess measurement reliability.
3. Evaluate dataset-specific transfer using an independent external EEG
   dataset.

The reported evidence is **exploratory feasibility evidence**. IECI was positive
at group level, but the incremental value of contrastive training over the
architecture and band-power baselines was not consistently established.
Individual-level reliability was also insufficient for biomarker use. The
workflow therefore does not claim clinical validation or universal
cross-dataset generalization.

## Repository contents

| Path | Purpose |
|---|---|
| `notebooks/IECI_End_to_End_Workflow.ipynb` | Authoritative end-to-end training and evaluation workflow |
| `results/reference_run/figures/` | Publication-ready figures in PNG, PDF and SVG |
| `results/reference_run/tables/` | Main result tables in CSV and LaTeX |
| `results/reference_run/protocol/` | Frozen analysis plan, training specification and data splits |
| `results/reference_run/audits/` | Dataset loading, retention, pairing and quality-control records |
| `results/reference_run/metadata/` | Result index and decision report |
| `Archive/` | Historical development notebooks; not authoritative |
| `docs/` | Dataset, reproducibility, results and repository documentation |

## Public datasets

Raw EEG data are not redistributed by this repository.

| Dataset | Role | Source |
|---|---|---|
| PhysioNet EEG Motor Movement/Imagery Dataset | Training and internal unseen-participant/task evaluation | https://physionet.org/content/eegmmidb/1.0.0/ |
| MILimbEEG | Auxiliary development domain | https://data.mendeley.com/datasets/x8psbz3f6x/2 |
| Chang et al. multi-paradigm EEG dataset (`nm000271`) | Locked external evaluation | https://www.nemar.org/dataset/nm000271 |

See [`docs/DATASETS.md`](docs/DATASETS.md) for the expected directory layout and
dataset roles.

## Quick start

```bash
git clone https://github.com/sidratulmuntaha-ship-it/MSc-Thesis-MI-ME-Coupling.git
cd MSc-Thesis-MI-ME-Coupling
conda env create -f environment.yml
conda activate ieci
jupyter lab notebooks/IECI_End_to_End_Workflow.ipynb
```

Place the datasets under the repository root as follows, or set their paths in
the notebook `Config` cell:

```text
Physionet_EEG/files/
MILimbEEG/extracted/
Chang2025_NEMAR/nm000271/
```

Start with:

```python
run_mode = "smoke"
execution_mode = "train_and_evaluate"
```

After the smoke test succeeds, change `run_mode` to `"full"` for an independent
full training run. Detailed instructions are in
[`docs/REPRODUCIBILITY.md`](docs/REPRODUCIBILITY.md).

## Reference results

The curated reference-run figures, tables, protocols and audits are versioned
under `results/reference_run/`. The complete checksummed archive, including
model checkpoints and replay records, is distributed separately through the
repository's [Releases](https://github.com/sidratulmuntaha-ship-it/MSc-Thesis-MI-ME-Coupling/releases).

Fresh training can show small numerical differences across GPU, CUDA and
library versions. The released reference archive is the authoritative record
for the exact reported values; a fresh full run is an independent
reproduction.

## Citation

Citation metadata are provided in [`CITATION.cff`](CITATION.cff). Please also
cite the original datasets used in any analysis.

## Licensing

- Source code and notebooks are licensed under the
  [MIT License](LICENSE).
- Original figures, tables, documentation, metadata and released research
  artifacts are licensed under
  [Creative Commons Attribution 4.0 International](LICENSE-CONTENT.md).
- Public EEG datasets are not redistributed and remain subject to their
  original licenses and terms.

## Development history

Files under `Archive/` document the research and debugging process. Some are
failed, incomplete, bugged or superseded experiments. They are retained for
transparency but must not be used as the final implementation or numerical
reference. Use `notebooks/IECI_End_to_End_Workflow.ipynb` and
`results/reference_run/` instead.

