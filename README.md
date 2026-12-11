# ReSCAD

**A training-free matching framework for few-shot blade anomaly detection via feature and novelty calibration**

> [!IMPORTANT]
> **Code coming soon**
>
> The source code and full reproduction files will be publicly released upon acceptance of the paper.
>
> This repository currently serves as the ReSCAD project page. The installation, pretrained-weight, inference, and evaluation instructions below describe the planned full release; the corresponding implementation files are not yet included in this project-page snapshot.

## Method overview

ReSCAD is a training-free framework for few-shot anomaly detection and localization in aero-engine blade images. Using features from a frozen visual encoder, **Robust Spatial Calibration (RSC)** removes a shared spatial trend from query-reference feature differences before rematching, while **Complementary Novelty Evidence (CNE)** measures a patch's excess self-novelty relative to its matched normal counterpart. The two cues are combined for each reference and fused patch-wise to produce an anomaly map and an image-level anomaly score.

[![Overview of the ReSCAD framework](assets/rescad_framework.png)](assets/rescad_framework.png)

## Qualitative comparison

The figure below presents two illustrative examples from each dataset. Each row shows the inspected image with ground-truth (GT) contours, the normal reference shared by all methods, and the resulting anomaly maps. Heatmaps are independently min-max normalized for visualization.

![Qualitative comparison on three blade datasets](assets/qualitative_comparison.png)

## Quantitative comparison

I and P denote image-level and pixel-level AUROC (%). Results are mean ± sample standard deviation over five reference configurations. All methods use the same nested 1/2/4-shot reference images and 518 × 518 input/output resolution. The best mean is **bold** and the second best is <ins>underlined</ins>.

AeBAD-S reports the mean AUROC across its four test conditions; BladeSynth and BoreBlade use pooled evaluation. Dataset preparation is described below.

<!-- RESULTS:BEGIN -->

### AeBAD-S

| Method | 1-shot I | 1-shot P | 2-shot I | 2-shot P | 4-shot I | 4-shot P |
|---|---:|---:|---:|---:|---:|---:|
| PaDiM | 52.98±2.27 | 84.63±3.68 | 55.28±5.42 | 89.25±0.85 | 54.05±4.37 | 89.86±0.56 |
| PatchCore | 49.96±3.82 | 88.47±0.48 | 52.89±4.26 | 89.01±0.22 | 56.65±4.97 | 89.76±0.64 |
| WinCLIP+ | <ins>69.72±2.34</ins> | <ins>88.85±0.82</ins> | <ins>69.35±1.56</ins> | 88.98±0.65 | <ins>69.80±1.42</ins> | 88.89±0.52 |
| FADE | 68.59±3.20 | 88.78±0.55 | 68.41±2.56 | 89.22±0.80 | 69.50±1.92 | 88.84±0.88 |
| AnomalyDINO | 63.90±8.73 | 84.55±8.03 | 61.85±4.17 | 84.58±6.92 | 68.39±3.52 | 83.24±3.81 |
| RAD | 57.43±7.20 | 87.77±1.80 | 62.87±3.75 | <ins>90.41±0.68</ins> | 64.84±2.38 | <ins>90.96±0.61</ins> |
| SubspaceAD | 62.00±11.10 | 87.19±2.97 | 65.16±6.73 | 87.24±2.67 | 68.77±5.46 | 88.84±1.48 |
| ReSCAD | **76.10±8.57** | **92.44±2.17** | **75.51±4.03** | **92.50±1.76** | **80.46±4.53** | **91.91±1.18** |

### BladeSynth

| Method | 1-shot I | 1-shot P | 2-shot I | 2-shot P | 4-shot I | 4-shot P |
|---|---:|---:|---:|---:|---:|---:|
| PaDiM | 57.49±5.99 | 93.88±0.34 | 64.74±4.45 | 95.99±0.17 | 70.17±2.51 | 97.08±0.37 |
| PatchCore | 58.13±3.48 | 91.76±1.90 | 69.88±4.09 | 93.72±1.10 | 75.35±1.87 | 95.41±1.03 |
| WinCLIP+ | 70.04±3.35 | 94.53±0.75 | 75.19±2.42 | 95.49±0.65 | 79.13±1.81 | 96.47±0.60 |
| FADE | <ins>73.57±2.83</ins> | <ins>95.04±0.76</ins> | <ins>78.41±2.69</ins> | 95.68±0.82 | <ins>82.21±1.99</ins> | 95.90±0.22 |
| AnomalyDINO | 59.78±1.93 | 85.14±1.94 | 66.30±3.75 | 88.61±2.14 | 77.48±3.75 | 93.12±1.47 |
| RAD | 65.07±2.38 | 93.85±1.27 | 71.14±2.15 | <ins>96.96±0.64</ins> | 76.79±2.93 | <ins>98.00±0.42</ins> |
| SubspaceAD | 62.92±2.80 | 93.72±0.52 | 66.36±4.61 | 94.88±1.04 | 78.37±5.86 | 96.80±0.77 |
| ReSCAD | **89.28±2.75** | **98.24±0.19** | **94.33±1.80** | **98.85±0.11** | **95.58±0.12** | **98.88±0.10** |

### BoreBlade

| Method | 1-shot I | 1-shot P | 2-shot I | 2-shot P | 4-shot I | 4-shot P |
|---|---:|---:|---:|---:|---:|---:|
| PaDiM | 58.79±5.52 | 70.31±2.11 | 59.40±6.53 | 75.00±0.75 | 59.31±4.81 | 75.94±0.87 |
| PatchCore | 47.16±1.38 | 74.92±2.02 | 49.40±5.27 | 76.20±0.89 | 47.18±0.47 | 76.63±0.44 |
| WinCLIP+ | 68.97±3.98 | 79.14±0.66 | 72.76±0.50 | 78.86±0.45 | 71.08±0.57 | 79.29±0.14 |
| FADE | 63.96±5.89 | 76.05±1.65 | 70.25±3.19 | 75.37±1.43 | 68.16±1.41 | 75.52±0.51 |
| AnomalyDINO | <ins>80.09±2.65</ins> | 80.68±2.78 | 81.44±4.86 | 80.97±1.69 | 81.23±1.51 | 81.36±0.32 |
| RAD | 51.07±4.50 | 77.61±1.56 | 56.47±8.57 | 83.30±1.03 | 61.53±1.93 | <ins>85.01±0.52</ins> |
| SubspaceAD | 79.16±6.47 | <ins>83.09±1.64</ins> | <ins>84.16±6.46</ins> | <ins>83.33±0.73</ins> | <ins>85.49±2.40</ins> | 83.43±0.61 |
| ReSCAD | **81.69±4.44** | **86.82±1.28** | **87.90±0.74** | **86.85±0.54** | **88.83±1.45** | **87.33±0.09** |

<!-- RESULTS:END -->

## Installation

Use Python 3.10 or later with a compatible PyTorch/torchvision installation for your CPU or CUDA environment.

```bash
git clone https://github.com/suhexing00-droid/ReSCAD-JMS.git
cd ReSCAD-JMS
python -m pip install -r requirements.txt
python -m pip install -e . --no-deps
```

## Dataset preparation

Dataset preparation instructions and the evaluation protocols will be released upon acceptance of the paper.

## Pretrained weights

Download the official DINOv2 ViT-S/14 checkpoint without registers:

```bash
python scripts/download_weights.py
```

Alternatively, download [dinov2_vits14_pretrain.pth from Meta](https://dl.fbaipublicfiles.com/dinov2/dinov2_vits14/dinov2_vits14_pretrain.pth) and save it to `weights/dinov2_vits14_pretrain.pth`. The helper verifies the checkpoint automatically. The required [DINOv2 encoder source](https://github.com/facebookresearch/dinov2) is included in `third_party/dinov2/` with its original license; no target-domain network training is required.

## Inference

Run the included one-reference example without downloading a full dataset:

```bash
python scripts/infer.py --query examples/query.png --references examples/reference.png --dinov2-repo third_party/dinov2 --weights weights/dinov2_vits14_pretrain.pth --device cpu --output outputs/example
```

Use `--device cuda` for GPU inference. Replace the query and reference paths to inspect your own images; append additional normal images after `--references` for multiple references.

`outputs/example/prediction.npz` contains the image score (`image_score`), the unsmoothed patch grid (`patch_grid`), and the final 518 × 518 anomaly map (`anomaly_map`).

## Evaluation

Run all five reference configurations and the nested 1-, 2-, and 4-shot settings:

```bash
python scripts/evaluate.py --protocol protocols/AeBAD_S.json --data-root datasets/AeBAD_S --dinov2-repo third_party/dinov2 --weights weights/dinov2_vits14_pretrain.pth --device cuda --output outputs/AeBAD_S

python scripts/evaluate.py --protocol protocols/BladeSynth.json --data-root datasets/BladeSynth --dinov2-repo third_party/dinov2 --weights weights/dinov2_vits14_pretrain.pth --device cuda --output outputs/BladeSynth

python scripts/evaluate.py --protocol protocols/BoreBlade.json --data-root datasets/BoreBlade --dinov2-repo third_party/dinov2 --weights weights/dinov2_vits14_pretrain.pth --device cuda --output outputs/BoreBlade
```

Each output directory contains per-configuration metrics (`metrics.csv`), image scores (`image_scores.csv`), and the evaluation protocol (`protocol.json`). This repository provides the ReSCAD implementation; the tables also include the seven compared baselines.

Full datasets, pretrained checkpoints, and generated outputs are excluded from Git.

## License

This project is licensed under the Apache License 2.0. See [LICENSE](LICENSE) for details.
