# Landmine Detection using YOLOv8, YOLOv12, Faster R-CNN and SSD

## Overview

Landmines remain a serious threat in many post-conflict regions around the world. Detecting them manually is extremely dangerous and time-consuming. This project explores the use of **deep learning-based object detection models** to automatically detect landmines from images.

The goal of this project is to **train and compare multiple state-of-the-art object detection models** to determine which architecture performs best for landmine detection.

The models explored in this project include:

- YOLOv8
- YOLOv12 (experimental implementation)
- Faster R-CNN
- SSD (Single Shot Detector)

The project uses a **Roboflow dataset** for training and evaluation and implements the models using **Python and deep learning frameworks**.

---

## Table of Contents

1. [Project Structure](#project-structure)
2. [Dataset](#dataset)
3. [Models Used](#models-used)
4. [Training Configuration](#training-configuration)
5. [Evaluation Metrics](#evaluation-metrics)
6. [Requirements](#requirements)
7. [How to Run](#how-to-run)
8. [Results](#results)
9. [Applications](#applications)
10. [Future Improvements](#future-improvements)
11. [Author](#author)

---

## Project Structure

```
landmine-detection
│
├── README.md
│
└── Notebooks
    ├── SSD300.ipynb
    ├── SSDMetrics.ipynb
    ├── bestfrcnn.ipynb
    ├── bestfrcnn (2).ipynb
    ├── yolov12n.ipynb
    └── yolov8n.ipynb
```

### Description of Notebooks

**yolov8n.ipynb**  
Training and evaluation of the YOLOv8 model for landmine detection.

**yolov12n.ipynb**  
Implementation and experimentation with YOLOv12 architecture for detecting landmines.

**bestfrcnn.ipynb / bestfrcnn (2).ipynb**  
Training Faster R-CNN models and evaluating detection performance.

**SSD300.ipynb**  
Implementation of the SSD300 object detection model.

**SSDMetrics.ipynb**  
Calculation of performance metrics such as precision, recall, and mean Average Precision (mAP).

---

## Dataset

The dataset used in this project is obtained from **Roboflow**.

Dataset includes:

- Annotated images containing landmines
- Bounding box labels
- Training, validation, and testing splits

Dataset is automatically downloaded using the **Roboflow API** inside the notebooks.

Example dataset loading:

```python
!pip install roboflow

from roboflow import Roboflow
rf = Roboflow(api_key="YOUR_API_KEY")
project = rf.workspace("workspace-name").project("project-name")
version = project.version(1)
dataset = version.download("yolov8")
```

---

## Models Used

### YOLOv8
YOLOv8 is one of the most recent versions of the YOLO object detection family developed by Ultralytics. It is known for its **high speed and strong accuracy**.

### YOLOv12
YOLOv12 is explored as an experimental architecture to improve detection performance.

### Faster R-CNN
Faster R-CNN is a **two-stage object detector** known for strong detection accuracy.

### SSD (Single Shot Detector)
SSD is a **one-stage object detection model** designed for faster inference with reasonable accuracy.

---

## Training Configuration

Typical training parameters used in experiments:

- Image Size: 640
- Batch Size: 16
- Epochs: 50
- Framework: PyTorch
- Hardware: GPU recommended

Example YOLOv8 training command:

```python
from ultralytics import YOLO

model = YOLO("yolov8n.pt")

model.train(
    data="data.yaml",
    epochs=50,
    imgsz=640
)
```

---

## Evaluation Metrics

Model performance is evaluated using standard object detection metrics:

- Precision
- Recall
- F1 Score
- Intersection over Union (IoU)
- Mean Average Precision (mAP)

These metrics help compare the performance of different detection models.

---

## Requirements

Install the required dependencies before running the notebooks:

```
pip install ultralytics
pip install roboflow
pip install torch
pip install torchvision
pip install opencv-python
pip install matplotlib
```

---

## How to Run

### 1. Clone the repository

```
git clone https://github.com/your-username/landmine-detection.git
```

### 2. Navigate to the project folder

```
cd landmine-detection
```

### 3. Open Jupyter Notebook

```
jupyter notebook
```

### 4. Run the notebooks inside the `Notebooks` folder.

---

## Results

The models are trained and evaluated to compare their performance on landmine detection. The results help determine which architecture provides the best balance between **accuracy and detection speed**.

---

## Applications

Potential real-world applications of this research include:

- Automated landmine detection systems
- Military safety operations
- Post-war landmine clearance
- Humanitarian demining missions

---

## Future Improvements

Possible improvements for this project include:

- Using larger and more diverse datasets
- Deploying the model as a real-time detection system
- Building a web or mobile interface for detection
- Testing additional detection models such as RetinaNet or YOLOv9

---

## Author

**Gautam Kumar B**

**📧 Email: bgautamsurya@gmail.com**

Developed as part of a research project on **deep learning-based object detection for landmine detection**.
