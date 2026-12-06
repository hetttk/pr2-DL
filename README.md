# Deep Learning PR 2 - Computer Vision Project

## Overview

This project covers classical image processing, face detection and object detection using Python. It is organised into five tasks: morphological operations, bitwise operations and histograms, YuNet face detection, YOLOv8 object detection, and an integrated detection pipeline.

## Project structure

```text
PR2_Deep_Learning_Project/
├── CV_PR3.ipynb
├── README.md
├── requirements.txt
├── data/
│   └── images/
├── models/
├── plots/
└── results/
```

## Setup

Use Python 3.11 if possible. Create and activate a virtual environment, then install the packages:

```bash
python -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

For macOS/Linux, activate the environment with:

```bash
source .venv/bin/activate
```

The notebook uses OpenCV's contrib distribution because it provides the OpenCV Python modules in one package. Do not install `opencv-python` and `opencv-contrib-python` together in the same environment because both provide the `cv2` module.

## Images and model weights

Place suitable real photographs in `data/images`. Include images with faces and everyday objects. The YuNet ONNX model is downloaded by the notebook when possible. YOLOv8 Nano weights are downloaded by Ultralytics when the model is first loaded.

## Run

Open `CV_PR3.ipynb` in Jupyter Notebook or VS Code and run the cells in order. Webcam cells must be run on a computer with a working camera. Hosted notebook environments may not have direct access to the local webcam.

## Tasks

1. **Morphological operations:** erosion, dilation, opening, closing, and kernel comparisons.
2. **Bitwise operations and histograms:** AND, OR, XOR, NOT, region masking, grayscale and colour histograms, brightness and contrast.
3. **YuNet face detection:** static image detection, confidence thresholds, landmarks, webcam detection and face-region blur.
4. **YOLOv8 object detection:** static image detection, webcam detection, confidence and IoU experiments, and per-class counts.
5. **Integrated pipeline:** combined face and object detection, morphology demonstration, FPS benchmarking and final comparison.

## Outputs

Plots are saved in `plots/`. CSV summaries are saved in `results/`. FPS values must be generated on the machine used for testing and should not be copied from another computer.

## Data and model references

- OpenCV sample images: https://github.com/opencv/opencv/tree/master/samples/data
- OpenCV Zoo YuNet model: https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet
- Ultralytics YOLO documentation: https://docs.ultralytics.com/
- COCO dataset: https://cocodataset.org/

## Notes

The notebook includes generated sample images for demonstrating morphology and bitwise operations. Real photos are required to demonstrate meaningful face and object detection. The recorded video component from the assignment brief is not included in this project package.
