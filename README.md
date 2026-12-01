# Reproducing EEG-MoCE on EAV

An independent reproduction of the full three-modality EEG-MoCE model on the EAV emotion-recognition task. Two full training conditions each evaluated the same 42 subjects and 4,200 speaking trials using ten subject-disjoint folds. All 20 training folds passed independent audits.

| EAV condition | Folds | Training epochs | Balanced accuracy | Macro-F1 |
|---|---:|---:|---:|---:|
| Original-rate release-compatible baseline | 10 | 738 | 77.57 ± 9.50% | 77.06 ± 9.69% |
| 5 fps controlled protocol alternative | 10 | 721 | 76.67 ± 9.77% | 75.87 ± 10.42% |
| Published EEG-MoCE, Table 4 | 10 | Unreported | 75.88 ± 8.31% | 75.47 ± 8.66% |

Project scores are post-adaptation subject means ± sample standard deviations. The paper reports a 100-epoch schedule with early-stopping patience 20 and gives no actual stopping epochs per fold. The authors' exact trial list, vision feature handling, optimizer groups and Table 4 aggregation remain unverified. The 5 fps alternative changes the video sampling rate and the resulting AU padding. It keeps the released architecture, EEG and audio inputs, folds and optimizer behavior fixed.

[Final research report (PDF)](analyses/eav_paper_protocol/FINAL_EAV_REPORT.pdf) · [Reproduction guide](docs/REPRODUCE.md) · [Aggregate results](results/eav_vision_paired_summary.json)

## Repository layout

| Path | Contents |
|---|---|
| `scripts/` | EAV inventory, preprocessing, loader checks, CUDA smoke test and original-rate training |
| `configs/` | Baseline training configuration |
| `analyses/eav_vision_5fps/` | 5 fps extraction, training and validation |
| `analyses/eav_checkpoint_reset/` | Checkpoint-only adaptation comparison |
| `reports/audit/` | Independent fold-audit code |
| `analyses/eav_paper_protocol/` | Report PDF, editable LaTeX, figures and plotting code |
| `results/` | Aggregate metrics and observed settings |

## Data and upstream code

Obtain authorized [EAV v3 access](https://doi.org/10.5281/zenodo.13799131) before running preprocessing. The dataset, checkpoints, per-trial predictions and local environment are supplied by the research workspace during a reproduction run.

The architecture and loader come from the authors' [EEG-MoCE repository](https://github.com/zhourunhe/EEG-MoCE), pinned to commit `abf2a7ebc82ca0b86cced7914706865262e0ac42`. Clone it separately as described in the guide. The authors' non-commercial CBCR license is recorded in [upstream attribution](docs/UPSTREAM_CBCR_LICENSE.txt). Cite the [ICML paper](https://proceedings.mlr.press/v306/zhou26w.html) and the [EAV dataset paper](https://doi.org/10.1038/s41597-024-03838-4) when using the work.
