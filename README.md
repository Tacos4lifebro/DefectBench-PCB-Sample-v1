---
license: apache-2.0
task_categories:
  - object-detection
  - image-segmentation
tags:
  - pcb
  - aoi
  - synthetic-data
  - manufacturing
  - industrial-vision
  - commercial-safe
size_categories:
  - n<1K
---

# DefectBench PCB v1 (Public 100-Image Sample)

Commercial-safe synthetic Automated Optical Inspection (AOI) dataset for rare PCB defect detection — **ZERO `MVTec AD` (CC BY-NC-SA excluded), ZERO `Ultralytics YOLO` (AGPL excluded)**.

![DefectBench QA Contact Sheet](qa_contact_sheet.png)

## Classes (Balanced)
1. `solder_bridge` — Metallic solder blob bridging adjacent QFP gull-wing pins
2. `missing_component` — Bare exposed gold SMD pads with missing 0603 chip
3. `surface_scratch` — Diagonal copper-exposing scratch across solder mask
4. `clean_hard_negative` — High-glare oblique LED reflections with zero defects

## Reproducible Benchmark (`torchvision` Faster R-CNN MobileNetV3-FPN, BSD-3)
Evaluated on **40 unseen domain-shifted test boards** (altered PCB mask color, lighting temperature, camera distance & roll):

| Run | Train Images | Precision | Recall | F1 Score | Mean IoU |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `baseline_seed_24` | 24 | 41.7% | 66.7% | **51.3%** | 0.722 |
| `defectbench_full_160` | 160 | **96.8%** | **100.0%** | **98.4%** | **0.807** |

**Net Lift:** `+47.1 pts F1` · `+33.3 pts Recall` (see `benchmark_results.json`).

> **Honest Disclosure:** This public scorecard evaluates synthetic-to-domain-shifted-synthetic generalization. Real factory-line holdout calibration (30+ real customer defect photos under NDA, isolated cloud GPU) is performed during the **$490 Custom-Line Pilot**.

## Contents
- `images/` — 100 `512x512` RGB PCB renders (Blender Cycles GPU)
- `masks/` — 100 pixel-aligned segmentation mask PNGs
- `annotations.json` — Exact COCO-format bounding boxes
- `benchmark_results.json` — Full baseline vs augmented metrics
- `qa_contact_sheet.png` — 4x4 visual verification grid

## License
Apache-2.0 — free for commercial training, fine-tuning, and internal inspection pipelines.
