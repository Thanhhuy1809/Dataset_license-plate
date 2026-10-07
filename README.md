# Vietnamese License Plate Dataset (YOLO Format) 🚗🏍️

Bộ dữ liệu phục vụ cho bài toán phát hiện và định vị biển số xe máy, ô tô tại Việt Nam được gán nhãn theo định dạng chuẩn **YOLO (YOLOv8, YOLOv9, YOLOv10, YOLO11, YOLO12)**.

---

## 📥 Tải dữ liệu (Download Dataset)

Toàn bộ hình ảnh và nhãn annotation đã được lưu trữ trên Google Drive. Bạn có thể tải về tại liên kết bên dưới:

👉 **[Link Google Drive tải Dataset](https://drive.google.com/drive/folders/1FYqUEbGXC49_oouu9gjT3wO-Mz05TSAZ?usp=drive_link)**

---

## 📊 Thống kê tập dữ liệu (Dataset Statistics)

- **Tổng số lượng ảnh**: ~4,600 ảnh
- **Tập huấn luyện (Train)**: 3,454 ảnh kèm 3,433 file nhãn
- **Tập kiểm định (Validation)**: 1,145 ảnh kèm 1,145 file nhãn

---

## 🏷️ Phân loại nhãn (Classes)

Bộ dữ liệu phân loại thành 2 dạng biển số phổ biến tại Việt Nam:
- **`0 - BSD`**: Biển số dài (Long License Plate - thường thấy ở ô tô hoặc xe máy đời mới).
- **`1 - BSV`**: Biển số vuông (Square License Plate - phổ biến ở xe máy và một số dòng xe ô tô).

---

## 📁 Cấu trúc thư mục (Directory Structure)

Sau khi tải dữ liệu từ Google Drive, bạn sắp xếp theo cấu trúc thư mục chuẩn YOLO như sau:

```text
dataset/
├── data.yaml            # File cấu hình dataset
├── images/
│   ├── train/          # Thư mục ảnh huấn luyện (3,454 images)
│   └── val/            # Thư mục ảnh kiểm định (1,145 images)
└── labels/
    ├── train/          # File nhãn YOLO tương ứng (.txt)
    └── val/            # File nhãn YOLO tương ứng (.txt)
```

### Định dạng file nhãn (.txt):
Mỗi dòng đại diện cho một bounding box với cú pháp:
```text
<class_id> <x_center> <y_center> <width> <height>
```
*(Các tọa độ đã được chuẩn hóa về khoảng `[0, 1]` tương ứng với kích thước ảnh).*

---

## ⚙️ Cấu hình huấn luyện (data.yaml)

Nội dung file `data.yaml`:

```yaml
path: ./dataset # Đường dẫn tới thư mục dataset
train: images/train
val: images/val

names:
  0: BSD # Biển số dài
  1: BSV # Biển số vuông
```

---

## 🚀 Hướng dẫn huấn luyện với Ultralytics YOLO

### 1. Cài đặt Ultralytics
```bash
pip install ultralytics
```

### 2. Huấn luyện qua lệnh CLI
```bash
yolo task=detect mode=train model=yolov8n.pt data=data.yaml epochs=100 imgsz=640 batch=16
```

### 3. Huấn luyện bằng Python Script
```python
from ultralytics import YOLO

# Khởi tạo mô hình tiền huấn luyện
model = YOLO('yolov8n.pt')

# Bắt đầu quá trình huấn luyện
results = model.train(
    data='data.yaml',
    epochs=100,
    imgsz=640,
    batch=16,
    name='license_plate_detection'
)
```

---

## 👤 Tác giả
- GitHub: [@Thanhhuy1809](https://github.com/Thanhhuy1809)
