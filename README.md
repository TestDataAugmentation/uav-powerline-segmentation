# UAV Power Line Segmentation

## Overview

This repository provides the experimental materials, source code, trained models, and supplementary results of a study investigating the influence of data augmentation on overhead power line segmentation for UAV applications.

The research focuses on reducing false positives and false negatives and improving the temporal continuity of visual perception using YOLO11n-seg.

## Experimental Setup

- Architecture: YOLO11n-seg
- Dataset: TTPLA
- Total images: 1,234
- Initial training experiments: 15
- Additional training experiments: 6
- Total trained models: 21
- Independent test images: 220
- Random seeds: 42, 123, and 250

## Repository Structure

| Directory | Description |
|---|---|
| [training](training/) | Training notebooks and experimental configurations |
| [evaluation](evaluation/) | Evaluation notebooks and performance analysis |
| [results](results/) | Experimental results, trained weights, and quantitative metrics |
| [figures](figures/) | Experimental figures in PNG and PDF formats |
| [videos](videos/) | Supplementary videos and temporal evaluation |
| [dataset](dataset/) | Dataset documentation and download links |

## Evaluation Metrics

- Precision and Recall
- mAP50 and mAP50-95
- False Positives and False Negatives
- Mask Coverage
- Intersection over Union (IoU)
- Mask Fragmentation
- Temporal Detection Continuity
- Detection Interruptions
- Computational Performance

## Temporal Evaluation

Three selected models were evaluated using 3,207 video frames at 29.97 FPS:

- Baseline
- Mosaic
- Mosaic + Rotation

The supplementary videos and detailed results are available in the videos directory.

## Reproducibility

The repository provides training configurations, trained weights, evaluation notebooks, and experimental results.

The processed dataset and supplementary videos are hosted externally on Google Drive due to their large file sizes.

The notebooks were developed using Google Colab. Local paths may require adjustment before execution.

## Acknowledgments

The original TTPLA dataset and Celesc video footage are credited to their respective authors and owners.
