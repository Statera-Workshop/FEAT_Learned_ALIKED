# FEAT_Learned_ALIKED

**PAI-SG Phase 11 `ALIKED` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

> Trained and tested on KITTI Object (CC BY-NC-SA 3.0): **the released weights are for non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| ALIKED | `representation.feature_embedding` | supervised (synthetic homographies) | from_scratch, S budget | pass | 0.926 | 5 / 5 |

## Method

ALIKE-style detection with a sparse deformable descriptor head. Reference: the same matches shuffled; minimum = reference + 0.20.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Zhao et al., ALIKED: A lighter keypoint and descriptor extraction network via deformable transformation, IEEE TIM 2023

## Results

Data: KITTI Object images (grey, 128x416, frames 0-2999, every 5th frame is test) and random homographies of them with exact ground truth; 300 test pairs.

Value: MMA@3px of mutual matches of 256 key points.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `fm_aliked` | 0.926 | 0.004 | 0.204 | 0.855 -> 0.549 | pass |
| 778 | `fm_aliked_s778` | 0.926 | 0.005 | 0.205 | 0.861 -> 0.552 | pass |
| 779 | `fm_aliked_s779` | 0.929 | 0.005 | 0.205 | 0.858 -> 0.551 | pass |
| 780 | `fm_aliked_s780` | 0.928 | 0.004 | 0.204 | 0.882 -> 0.549 | pass |
| 781 | `fm_aliked_s781` | 0.928 | 0.006 | 0.206 | 0.912 -> 0.547 | pass |

All 5 finished seeds: mean 0.927, range 0.926 - 0.929 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 459658 |
| bs | 8 |
| mutual_matches | 175.9933 |
| simple_reference | 0.0042 |
| train_min | 8.4 |
| peak_vram_gb | 0.9 |

</details>

Planar synthetic motion only: this says nothing about real viewpoint change, day/night or indoor benchmarks.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `fm_aliked_model.pth` (1.9 MB), SHA-256 `0a8e048d5c37aafb097953741b55aaa4b02331451ddeef351e778ba3d52d9ddc`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_match.py --model aliked --name fm_aliked
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
