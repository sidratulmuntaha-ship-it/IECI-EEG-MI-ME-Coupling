# Reproducibility Guide

## 1. Install the environment

```bash
conda env create -f environment.yml
conda activate ieci
```

Install a CUDA-compatible PyTorch build separately if the default Conda solver
does not match the local GPU driver. CPU execution is supported but full
training is computationally expensive.

## 2. Prepare datasets

Download the three public datasets listed in `docs/DATASETS.md`. Use the default
directory layout or update `physionet_root`, `milimbeeg_root` and `chang_root`
in the notebook `Config` cell.

## 3. Run the smoke test

Open `notebooks/IECI_End_to_End_Workflow.ipynb` and keep:

```python
run_mode = "smoke"
execution_mode = "train_and_evaluate"
```

Run all cells from a fresh kernel. The smoke run verifies dataset loading,
preprocessing, model construction, training, evaluation and export. It is not a
scientific result.

## 4. Run independent full training

After the smoke test passes, change:

```python
run_mode = "full"
execution_mode = "train_and_evaluate"
```

The notebook detects available CUDA devices. With multiple GPUs, independent
fold/seed jobs are distributed across devices. Generated caches, model files and
full outputs are intentionally ignored by Git.

## 5. Understand execution modes

| Mode | Purpose |
|---|---|
| `train_and_evaluate` | Independent training and full evaluation from raw datasets |
| `evaluate_existing` | Replay a trusted, explicitly supplied checkpoint archive |
| `augment_existing` | Reuse trusted checkpoints and add prespecified analyses |

Standard public reproduction should use `train_and_evaluate`. The other modes
exist for provenance and reference-archive verification.

## 6. Reference values versus reruns

Deep-learning training can differ slightly across GPUs, CUDA/cuDNN versions and
library versions even when seeds are fixed. Therefore:

- `results/reference_run/` contains the curated record used for reporting.
- The checksummed release archive contains the complete checkpoints and replay
  records for exact reference verification.
- A fresh `train_and_evaluate` run is an independent reproduction and is not
  guaranteed to match every decimal value in the reference archive.

## 7. Integrity checks

Before interpreting results, verify:

1. `dataset_preflight.csv` reports all required datasets as available.
2. Dataset loading and retention audits contain no unexplained systematic loss.
3. Participant splits match the frozen split records.
4. Locked task and external cohorts were not used for tuning.
5. Development-gate status and reliability results are reported regardless of
   whether they support the hypothesis.

