# MONAI Label + OHIF Viewer - Hướng dẫn Deploy và Khởi chạy

Hướng dẫn này mô tả cách thiết lập và chạy OHIF Viewer tích hợp với MONAI Label để thực hiện AI segmentation trên hình ảnh y tế.

<p align="center">
  <img src="./figures/ohif0.png" alt="OHIF + MONAI Label" width="900"/>
</p>

---

## 📋 Mục lục

- [Khởi chạy OHIF + Orthanc với Docker](#-khởi-chạy-ohif--orthanc-với-docker)
- [Upload dữ liệu DICOM](#-upload-dữ-liệu-dicom)
- [Khởi động MONAI Label Server](#-khởi-động-monai-label-server)
- [Sử dụng OHIF Viewer](#-sử-dụng-ohif-viewer)
- [Auto Segmentation](#-auto-segmentation)
- [Training và Active Learning](#-training-và-active-learning)


---

## 🐳 Khởi chạy OHIF + Orthanc với Docker

### 1. Di chuyển vào thư mục OHIF-AI

```bash
cd OHIF-AI
```

### 2. Khởi động các services

Sử dụng script có sẵn:

```bash
bash start.sh
```

Hoặc chạy trực tiếp lệnh docker compose:

```bash
docker compose -f ./docker-compose.yml up --build
```

### 3. Kiểm tra các services

Sau khi khởi động, các services sẽ chạy tại:

| Service | URL | Mô tả |
|---------|-----|-------|
| OHIF Viewer | http://localhost:1026 | Giao diện web OHIF |
| Orthanc DICOM Server | http://localhost:8042 | DICOM Web Server |
| MONAI SAM2 | http://localhost:8002 | MONAI Label API (nếu dùng SAM2) |

### Cấu trúc Docker Compose

Docker Compose bao gồm 3 services chính:

- **ohif_viewer**: OHIF Viewer với Nginx reverse proxy
- **orthanc**: Orthanc DICOM Server để lưu trữ và quản lý ảnh DICOM
- **monai_sam2**: MONAI Label server với hỗ trợ GPU

---

## 📤 Upload dữ liệu DICOM

### Qua giao diện Orthanc Web

1. Truy cập **http://localhost:8042**
2. Click **Upload** ở góc trên bên trái
3. Chọn **Select files to upload** và chọn tất cả các file DICOM
4. Click **Start the upload** để upload lên Orthanc server


---

## 🚀 Khởi động MONAI Label Server

> **Lưu ý:** Nếu bạn sử dụng service `monai_sam2` trong Docker Compose, server đã được khởi động tự động. Phần này dành cho trường hợp bạn muốn chạy MONAI Label riêng biệt.

### Chạy MONAI Label Server (ngoài Docker)

```bash
monailabel start_server \
    --app apps/radiology \
    --studies http://localhost:8042/dicom-web \
    --conf models <model_name>
```

### Các model được hỗ trợ

| Model Name | Mô tả |
|------------|-------|
| `all` | Load tất cả các model |
| `segmentation_spleen` | Phân đoạn lá lách |
| `segmentation` | Segmentation tổng quát |
| `segmentation_vertebra` | Phân đoạn đốt sống |
| `deepedit` | DeepEdit model |
| `deepgrow_2d` | DeepGrow 2D |
| `deepgrow_3d` | DeepGrow 3D |
| `localization_spine` | Định vị cột sống |
| `localization_vertebra` | Định vị đốt sống |
| `sw_fastedit` | Sliding Window FastEdit |

### Ví dụ khởi chạy

**Một model:**
```bash
monailabel start_server --app apps/radiology --studies http://localhost:8042/dicom-web --port 8000 --conf models segmentation_spleen
```

**Nhiều model:**
```bash
monailabel start_server --app apps/radiology --studies http://localhost:8042/dicom-web --port 8000 --conf models segmentation_spleen,deepgrow_2d
```

**Tất cả model:**
```bash
monailabel start_server --app apps/radiology --studies http://localhost:8042/dicom-web --port 8000 --conf models all
```

---

## 🖼️ Sử dụng OHIF Viewer kết nối với MONAI Label

### Truy cập OHIF Viewer đã kết nối với MONAI Label

Mở trình duyệt và truy cập: **http://localhost:8000/ohif/**


### Giao diện OHIF Viewer đã kết nối với MONAI Label

Sau khi mở OHIF, bạn sẽ thấy danh sách các study đã upload:

<p align="center">
  <img src="./figures/ohif1.png" alt="OHIF Study List" width="900"/>
</p>

### Mở MONAI Label Plugin

1. Click vào study cần annotate
2. Trong trang labeling, click nút **MONAI Label** ở góc trên bên phải

<p align="center">
  <img src="./figures/ohif2.png" alt="MONAI Label Plugin" width="900"/>
</p>

---

## 🤖 Auto Segmentation

### Chạy Auto Segmentation

1. MONAI Label đã load pre-trained weights sẵn
2. Click nút **Run** trong panel MONAI Label bên phải

> **Lưu ý:** Pre-trained models sẽ được download tự động khi khởi động MONAI Label server và lưu tại thư mục `apps/radiology/model/` (ví dụ: `pretrained_segmentation_spleen.pt`)

### Kết quả Segmentation

Kết quả auto segmentation sẽ hiển thị như sau:

<p align="center">
  <img src="./figures/ohif6.png" alt="Auto Segmentation Result" width="900"/>
</p>

### Chỉnh sửa và Submit Label

1. Sử dụng OHIF segmentation editor để chỉnh sửa thủ công nếu cần
2. Click **Submit Label** trên panel plugin bên phải để lưu annotation

> **Lưu ý:** Annotations sẽ được lưu tại thư mục `labels/final` trong dataset

<p align="center">
  <img src="./figures/ohif7.png" alt="Edit and Submit" width="900"/>
</p>

---

## 📚 Training và Active Learning

MONAI Label hỗ trợ active learning và fine-tuning models trong quá trình sử dụng.

### Update Model

1. Sau khi annotate và submit labels
2. Click nút **Update Model** trong MONAI Label plugin
3. Server sẽ fetch ground truth labels và fine-tune model

<p align="center">
  <img src="./figures/ohif8.png" alt="Training Options" width="400"/>
</p>

### Cấu hình Training

Bạn có thể điều chỉnh các tham số training trong panel **options**:
- Max epochs
- Batch size
- Learning rate
- ...

### Active Learning Strategy

MONAI Label hỗ trợ các chiến lược active learning:

| Strategy | Mô tả |
|----------|-------|
| `random` | Chọn ngẫu nhiên |
| `first` | Chọn sample đầu tiên |
| `last` | Chọn sample cuối cùng |

Sau khi train, các images đã được labeled sẽ được đánh dấu và không được chọn lại trong các batch tiếp theo.

<p align="center">
  <img src="./figures/ohif9.png" alt="Active Learning" width="400"/>
</p>

---


