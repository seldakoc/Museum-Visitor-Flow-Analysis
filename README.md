# AI-Based Visitor Flow Analysis and Crowd Management System for Museums

## Project Overview

This graduation project presents an AI-based system designed to analyze visitor movement and monitor crowd density in museums using computer vision and deep learning.

The system detects, tracks, and counts visitors, generates crowd density heatmaps, identifies crowded areas, and analyzes visitor movement between predefined museum zones.

## Dataset

A custom museum dataset was created using footage collected from 15 museum videos.

| Dataset Information | Value |
|---|---:|
| Total Images | 4,030 |
| Person Annotations | 25,313 |
| Training Images | 2,821 |
| Validation Images | 806 |
| Test Images | 403 |

The dataset was automatically annotated and manually reviewed to improve annotation quality. The dataset was split by source video to prevent frame-level data leakage between subsets.

## Model Comparison

Two object detection models were trained and evaluated using the same museum dataset.

| Metric | YOLO11n | Faster R-CNN |
|---|---:|---:|
| Precision | 84.23% | 65.76% |
| Recall | 88.04% | 91.92% |
| F1-Score | 86.09% | 76.67% |
| mAP@50 | 91.90% | 90.72% |
| mAP@50–95 | 67.99% | 61.94% |
| Counting MAE | 0.85 | 2.33 |
| Inference Time | 14.08 ms | 43.49 ms |
| Detection FPS | 71.01 | 22.99 |

YOLO11n was selected as the primary detection model because of its detection performance, lower counting error, smaller model size, and faster inference speed.

## System Features

- Person detection and counting
- Multi-object tracking with individual tracking IDs
- Crowd density heatmap visualization
- Crowd level classification
- Crowd management alerts
- Zone-based visitor flow analysis
- Zone occupancy monitoring
- Visitor transition analysis
- Estimated dwell time analysis
- Statistical dashboards and CSV reports

## Technologies

- Python
- PyTorch
- Torchvision
- Ultralytics YOLO11
- Faster R-CNN
- BoT-SORT
- ByteTrack
- OpenCV
- CLIP
- NumPy
- Pandas
- Matplotlib
- Flask
- Google Colab

## Project Structure

- `notebooks/` — Dataset preparation, annotation, model training, evaluation, and visitor flow analysis.
- `models/` — Trained model weights.
- `configs/` — Dataset and tracking configuration files.
- `demo/` — Final demonstration videos.
- `results/model_comparison/` — Model evaluation results and performance graphs.
- `results/crowd_management/` — Crowd density and visitor counting analytics.
- `results/visitor_flow/` — Zone occupancy, transitions, and dwell time analytics.

## Demonstrations

### Crowd Management

The system detects and tracks museum visitors, displays the current visitor count, visualizes crowd density, and generates crowd level alerts.

Video: `demo/final_crowd_management.mp4`

### Visitor Flow Analysis

The system analyzes visitor movement between predefined zones using fixed-camera museum footage.

Video: `demo/zone_based_visitor_flow.mp4`

## Execution Environment

The notebooks were developed using Google Colab with Google Drive storage. Model training and evaluation were performed using GPU acceleration.

The notebooks retain their original Google Drive paths. Local execution requires adapting these paths and providing the required dataset and model files.

## Limitations

Tracking IDs may change due to occlusion or missed detections. Crowd density is estimated in image space rather than physical units. Crowd alert thresholds are experimental, and zone-based movement and dwell time results depend on tracking continuity.

The tracking configuration was optimized using a short demonstration video and has not been independently validated across additional museum environments.

## Conclusion

This project demonstrates how artificial intelligence and computer vision can support museum visitor monitoring, crowd management, and data-driven visitor flow analysis.

## Author

Selda Koç

Artificial Intelligence Engineering

Near East University

2026