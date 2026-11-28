# Multi-Source Deep Learning Framework for Office Activity Recognition from CCTV Footage

## System Architecture

<p align="center"><img src="office_activity_pipeline.png" alt="System Architecture" width="600"></p>

[![Domain](https://img.shields.io/badge/Domain-Computer%20Vision-orange)](#overview)
[![Focus](https://img.shields.io/badge/Focus-Office%20Activity%20Recognition-blue)](#novelty--contributions)
[![Explainability](https://img.shields.io/badge/Explainability-Grad--CAM-green)](#key-results)

## Overview

This research presents a multi-source deep learning framework for single-label image classification across nine office activity categories. A YOLO-format detection dataset and a folder-structured Human Action Recognition (HAR) dataset are integrated into a common taxonomy. ImageNet-pretrained ResNet-18 and MobileNetV3-Large backbones are evaluated under three transfer-learning strategies.

> **Note:** This repository provides a public overview and experimental summary. Raw datasets, source code, model checkpoints and sample images are not included.

---

## Novelty & Contributions

- **Multi-Source Dataset Integration:** Unifies detection and classification datasets into a nine-class taxonomy.
- **Comparative Transfer Learning:** Evaluates linear probing, partial fine-tuning and full fine-tuning.
- **Class-Imbalance Handling:** Uses training-only oversampling and class-weighted cross-entropy.
- **Backbone Freezing Ablation:** Examines six frozen fractions.
- **Explainability and Statistical Evaluation:** Uses Grad-CAM, gradient saliency, bootstrap confidence intervals and paired McNemar tests.

---

## Key Results

### 1. Office Activity Recognition (Unseen Test Set)

ResNet-18 with full fine-tuning achieved the highest macro F1 on 4,352 held-out images.

| Metric | Result |
| :--- | :---: |
| Accuracy | 0.9465 |
| Macro Precision | 0.8726 |
| Macro Recall | 0.8881 |
| Macro F1 | 0.8789 |
| Weighted F1 | 0.9467 |
| Macro ROC-AUC | 0.9919 |
| 95% Bootstrap CI (Macro F1) | [0.8616, 0.8951] |

### 2. Comparative Model Performance

| Backbone | Strategy | Macro F1 |
| :--- | :--- | :---: |
| ResNet-18 | Full fine-tuning | **0.8789** |
| MobileNetV3-Large | Partial fine-tuning | 0.8714 |
| MobileNetV3-Large | Full fine-tuning | 0.8690 |
| ResNet-18 | Partial fine-tuning | 0.8667 |
| ResNet-18 | Linear probing | 0.7190 |
| MobileNetV3-Large | Linear probing | 0.7186 |

### 3. Ablation and Explainability

Full fine-tuning achieved macro F1 of 0.8789 compared with 0.7190 for the fully frozen ResNet-18 backbone. Grad-CAM and gradient saliency were used to inspect model attention. The evaluation concerns static image classification, not continuous video tracking or employee productivity.

---

## Authors

- **Abir Hussain Shah Bipu** — Department of Computer Science, American International University-Bangladesh (AIUB)
- **Md. Mahrab Hasan Chowdhury** — Department of Computer Science, American International University-Bangladesh (AIUB)
- **Rifath Mahmud** — Department of Computer Science, American International University-Bangladesh (AIUB)

---

## Citation

```bibtex
@unpublished{bipu2026office,
  title={Multi-Source Deep Learning Framework for Office Activity Recognition from CCTV Footage},
  author={Bipu, Abir Hussain Shah and Chowdhury, Md. Mahrab Hasan and Mahmud, Rifath},
  note={Research manuscript, American International University-Bangladesh (AIUB)},
  year={2026}
}
```
