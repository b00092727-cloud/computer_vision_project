# Cascaded RGB-T Ensemble for Night-time Pedestrian Segmentation

This project implements a cascaded multispectral pedestrian segmentation pipeline for low-light and night-time scenes. The system combines thermal object detection with promptable foundation-model segmentation.

The main idea is simple:

1. Use a thermal YOLO detector to locate pedestrians in infrared images.
2. Convert YOLO bounding boxes into SAM 2 box prompts.
3. Use SAM 2 to generate pixel-level pedestrian masks.
4. Evaluate the final ensemble using detection and segmentation metrics.

## Project Motivation

RGB-only pedestrian detection and segmentation can fail under night-time, glare, or low-visibility conditions. Thermal images are more reliable for detecting pedestrians in these scenes, but they usually lack detailed object boundaries.

This project combines the strengths of both approaches:

- YOLO provides semantic reliability by detecting pedestrians in thermal images.
- SAM 2 provides geometric precision by converting detections into segmentation masks.

## Repository Structure

```text
notebooks/
    Yolo_detection.ipynb
    final_ensemble_pipeline.ipynb

results/
    threshold_sweep_results.csv
    results_member3_final.png
    sample_visualizations.png

README.md
requirements.txt
