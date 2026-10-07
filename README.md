# Vietnamese License Plate Dataset (YOLO Format)

A dataset for vehicle (motorcycles and cars) license plate detection and localization in Vietnam, annotated in standard YOLO format (compatible with YOLOv8, YOLOv9, YOLOv10, YOLO11, YOLO12).

---

## Dataset Download

All images and annotation files are hosted on Google Drive. You can download the dataset directly from the following link:

- Google Drive Download Link: [https://drive.google.com/drive/folders/1FYqUEbGXC49_oouu9gjT3wO-Mz05TSAZ?usp=drive_link](https://drive.google.com/drive/folders/1FYqUEbGXC49_oouu9gjT3wO-Mz05TSAZ?usp=drive_link)

---

## Dataset Statistics

- Total Images: ~4,600 images
- Training Set: 3,454 images and 3,433 label files
- Validation Set: 1,145 images and 1,145 label files

---

## Classes

The dataset contains 2 classes representing common license plate formats in Vietnam:
- 0 - BSD: Long license plate (commonly used on cars and newer motorcycles).
- 1 - BSV: Square license plate (commonly used on motorcycles and certain car models).

---

## Directory Structure

After downloading the dataset from Google Drive, organize the files according to the standard YOLO structure:

```text
dataset/
├── data.yaml            # Dataset configuration file
├── images/
│   ├── train/          # Training images (3,454 images)
│   └── val/            # Validation images (1,145 images)
└── labels/
    ├── train/          # Corresponding YOLO label files (.txt)
    └── val/            # Corresponding YOLO label files (.txt)
```

### Label File Format (.txt):
Each line represents a bounding box in normalized coordinates:
```text
<class_id> <x_center> <y_center> <width> <height>
```
*(All coordinates are normalized in the range [0, 1] relative to image dimensions).*

---

## Training Configuration (data.yaml)

```yaml
path: ./dataset # Dataset root directory
train: images/train
val: images/val

names:
  0: BSD # Long license plate
  1: BSV # Square license plate
```

---

## Training with Ultralytics YOLO

### 1. Install Ultralytics
```bash
pip install ultralytics
```

### 2. Train via CLI
```bash
yolo task=detect mode=train model=yolov8n.pt data=data.yaml epochs=100 imgsz=640 batch=16
```

### 3. Train via Python Script
```python
from ultralytics import YOLO

# Load pre-trained model
model = YOLO('yolov8n.pt')

# Train the model
results = model.train(
    data='data.yaml',
    epochs=100,
    imgsz=640,
    batch=16,
    name='license_plate_detection'
)
```

---

## Author
- GitHub: [Thanhhuy1809](https://github.com/Thanhhuy1809)
