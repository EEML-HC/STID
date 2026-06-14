# STID: A Two-Stage Cascade Framework for Defect-Annotation-Free Insulator Defect Detection

This repository provides the implementation for the paper:

**STID: A Two-Stage Cascade Framework for Defect-Annotation-Free Insulator Defect Detection**  
Accepted by *IEEE Transactions on Instrumentation and Measurement*.

## Overview

STID is a two-stage framework for insulator defect detection without requiring defect annotations for anomaly learning.

In Stage I, YOLO11n-seg is used to extract insulator-only regions of interest from complex aerial images. In Stage II, the extracted insulator regions are partitioned into square patches and processed by the proposed SDS-Net for normal-only anomaly detection, pixel-level defect localization, and patch-level anomaly scoring.

This repository currently provides the Stage-II SDS-Net implementation based on the reverse-distillation framework, including the proposed structure-consistency feature bridge, dynamic intensity mechanism, and inference-time score refinement scheme.

The complete two-stage preprocessing and inference scripts will be progressively released.

## Main Components

```text
.
├── main.py                  # Training and evaluation script for Stage-II SDS-Net
├── inference.py             # Inference script using trained checkpoints
├── requirements.txt         # Required Python packages
├── dataset/
│   ├── dataset.py           # Dataset loader
│   └── noise.py             # Data disturbance utilities
├── model/
│   ├── resnet.py            # Encoder-side modules, including SCFB and dynamic intensity mechanism
│   └── de_resnet.py         # Student decoder
└── utils/
    ├── utils_train.py       # Training losses and projection-related utilities
    └── utils_test.py        # Anomaly map generation, score refinement, and evaluation
```

## Stage-I Insulator Segmentation

Stage I uses YOLO11n-seg for insulator instance segmentation. The YOLO implementation is not included in this repository. Please install the official Ultralytics package and train YOLO11n-seg following the official instructions.

Example command:

```bash
yolo segment train model=yolo11n-seg.pt data=dins_seg.yaml imgsz=640 epochs=100
```

The predicted insulator masks are used to extract insulator-only regions of interest, which are further converted into square patches for Stage-II SDS-Net.

## Requirements

Install the required packages with:

```bash
pip install -r requirements.txt
```

The main dependencies include:

```text
torch
torchvision
numpy
opencv-python
Pillow
scikit-learn
scikit-image
scipy
pandas
matplotlib
tqdm
fastprogress
geomloss
numba
```

## Dataset Structure

The current Stage-II implementation follows an MVTec-style dataset structure:

```text
data_root/
└── class_name/
    ├── train/
    │   └── good/
    ├── test/
    │   ├── good/
    │   └── defect/
    └── ground_truth/
        └── defect/
```

For DINS experiments, insulator ROIs should first be extracted by Stage I and converted into square patches before Stage-II training and evaluation.

## Training

Example command:

```bash
python main.py --data_root /path/to/data_root --save_folder ./SDSNet_checkpoint_result --classes class_name --epochs 200 --batch_size 16
```

## Inference

Example command:

```bash
python inference.py --data_root /path/to/data_root --checkpoint_folder ./SDSNet_checkpoint_result --classes class_name
```

## Default Score Refinement Settings

The default inference-time score refinement settings follow the paper:

```text
fusion weights = [0.2, 0.3, 0.5]
Top-k ratio = 0.01
Gaussian sigma = 4
```

## Code Release Note

This repository is being organized for public release. The current version mainly contains the Stage-II SDS-Net implementation. More complete preprocessing, ROI-to-patch construction, and two-stage inference scripts will be updated progressively.

## Citation

If you find this work useful, please cite:

```bibtex
@article{han2026stid,
  title={STID: A Two-Stage Cascade Framework for Defect-Annotation-Free Insulator Defect Detection},
  author={Han, Chao and Wu, Dong and Cui, Benben and Shuang, Feng},
  journal={IEEE Transactions on Instrumentation and Measurement},
  year={2026}
  note={to appear}
}
```

## Acknowledgement

This implementation is built upon the reverse-distillation anomaly detection framework. We thank the authors of RD++ for their open-source contribution.

## Contact

For questions about this work, please contact:

Chao Han: chaohan@gxu.edu.cn
