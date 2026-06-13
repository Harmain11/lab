# lab

A project focused on training object detection models for chemical safety equipment using YOLOv8.

## Overview

This project leverages YOLOv8 for detecting chemical safety equipment in images. It provides a configuration for training a detection model with customized hyperparameters and augmentation strategies, aiming to facilitate accurate safety equipment detection in chemical environments.

## Features

- Object detection task using YOLOv8 architecture
- Training configuration with custom dataset and model weights
- Data augmentation including RandAugment and erasing techniques
- Support for multi-worker data loading for efficient training
- Use of pretrained YOLOv8 small model as a starting point
- Configuration for advanced training options like mixed precision (AMP), deterministic behavior, and cosine learning rate scheduling
- Ability to save training runs and visualize training plots

## Tech Stack

- Python (implied by use of YOLOv8 and training framework)
- Ultralytics YOLOv8 (deep learning model for object detection)
- PyTorch (implied by model naming and typical YOLOv8 setup)
- YAML (for training and dataset configuration)

## Folder Structure

- `runs/detect/train/args.yaml`: Configuration file containing all training hyperparameters and settings.
- `/content/datasets/chemical_safety_equipment１-3/data.yaml`: Dataset specification file referenced for training data (though not included in this snapshot).

## Setup

1. Clone the repository.
2. Ensure Python and required packages (Ultralytics YOLOv8, PyTorch) are installed.
3. Prepare or place dataset in the specified path (`/content/datasets/chemical_safety_equipment１-3/data.yaml`).
4. Adjust paths and hyperparameters in `args.yaml` if necessary.

## Usage

Use the Ultralytics YOLOv8 training command with the provided `args.yaml` configuration:

```bash
yolo train --task detect --mode train --model yolov8s.pt --data /content/datasets/chemical_safety_equipment１-3/data.yaml --epochs 100 --batch 16 --imgsz 800 --name train --cache false --workers 8 --augment false
```

Or directly load the parameters from `args.yaml` in a training script compatible with YOLOv8.

## Status

This project is under active development.