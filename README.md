# Capstone-Project
CS5998 Capstone Project

Project Status: Ongoing – Development and experimentation**

## Overview

This project explores object detection in aerial images using deep learning and the publicly available **VisDrone dataset**.

The objective is to develop an image-based object detection system capable of identifying and localising objects such as pedestrians, cars, buses, bicycles and motorcycles in aerial imagery.

The project uses the Ultralytics YOLO framework, with an initial implementation based on YOLO11n. The intended system will allow users to provide an aerial image and obtain visualised detections, including bounding boxes, class labels and confidence scores.

Potential applications include vehicle monitoring, crowd analysis and aerial surveillance.

## Dataset

The project uses the **VisDrone2019-DET** dataset, which contains annotated aerial images covering ten object classes.

| Dataset split | Images | Purpose |
|---|---:|---|
| Training | 6,471 | Model training |
| Validation | 548 | Evaluation during development |
| Test-dev | 1,610 | Held-out evaluation |

The training and validation sets are used during model development. The Test-dev set is kept separate for held-out testing.

Dataset source: [VisDrone Dataset](https://github.com/VisDrone/VisDrone-Dataset)

Reference:

P. Zhu et al., "Detection and Tracking Meet Drones Challenge," *IEEE Transactions on Pattern Analysis and Machine Intelligence*, vol. 44, no. 11, pp. 7380–7399, 2022. DOI: [10.1109/TPAMI.2021.3119563](https://doi.org/10.1109/TPAMI.2021.3119563).

## Methodology

The current implementation covers the following stages:

1. **Data inspection and preprocessing**
   - Inspection of image and annotation files.
   - Conversion of VisDrone bounding-box annotations into YOLO format.
   - Organisation of images and labels into training and validation directories.
   - Checks for missing or mismatched files and invalid bounding boxes.

2. **Exploratory Data Analysis**
   - Class distribution analysis.
   - Image dimension inspection.
   - Bounding-box dimension and distribution analysis.
   - Visualisation of annotated images.

3. **Model training**
   - Initial baseline using YOLO11n with pretrained COCO weights.
   - Further training and experimentation to investigate model performance.
   - Exploration of higher input resolution to investigate detection of small aerial objects.

4. **Evaluation**
   - Precision and recall.
   - Mean Average Precision (mAP@50 and mAP@50–95).
   - Comparison of experimental configurations.

## Current Progress

### Baseline model – YOLO11n

An initial baseline experiment was conducted using an input resolution of 640 pixels for 20 epochs.

| Metric | Baseline |
|---|---:|
| Precision | 0.405 |
| Recall | 0.300 |
| mAP@50 | 0.271 |
| mAP@50–95 | 0.152 |

Training was subsequently extended from the earlier checkpoint for an additional 30 epochs. The follow-up experiment produced the following validation results:

| Metric | Extended training |
|---|---:|
| Precision | 0.420 |
| Recall | 0.320 |
| mAP@50 | 0.303 |
| mAP@50–95 | 0.169 |

These results provide an initial comparison of training progress. Further evaluation, including class-wise performance and generalisation, remains necessary.

### Ongoing experiment – Higher input resolution

A further experiment is being conducted using YOLO11n with an input resolution of 960 pixels.

The purpose is to investigate whether retaining more image detail can improve the detection of small objects in aerial imagery.

Final validation results are pending.

## Development Environment

- Python
- Google Colab
- NVIDIA T4 GPU (when available)
- Ultralytics YOLO
- PyTorch
- OpenCV
- NumPy and Pandas
- Matplotlib

## Planned Work

- Complete and evaluate the higher-resolution experiment.
- Compare experimental configurations using consistent validation metrics.
- Investigate class-wise performance and detection errors.
- Conduct further model and training experiments.
- Develop an interactive image-upload and object-detection interface.
- Document limitations, trade-offs and reproducibility.

## Repository Structure

```text
Capstone-Project/
│
├── README.md
├── notebooks/
│   └── 01_VisDrone_Object_Detection.ipynb
├── results/
└── app/
```

*The repository is under active development. Code, experiments, results and application components will be updated as the project progresses.*

