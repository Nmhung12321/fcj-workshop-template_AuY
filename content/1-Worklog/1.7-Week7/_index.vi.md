---
title: "Nhật ký công việc tuần 7"
date: 2026-11-23
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**Thời gian:** 23/11/2026 – 27/11/2026

### Mục tiêu

Trọng tâm là thử một kiến trúc mạnh hơn SmallUNet, theo dõi chỉ số validation trong suốt quá trình train và lưu lại checkpoint tốt nhất.

### Nội dung công việc

Đã chạy DeepLabV3 MobileNetV3 trên dữ liệu AI4MARS có nhãn với ảnh đầu vào 256×256, seed 42 và 10 epoch. Lịch sử local `runs/deeplabv3-mobilenetv3-20261125-093327-3119d7/history.json` ghi best validation mIoU **0,7069** ở epoch 10. Trong quá trình theo dõi, đã quan sát train/validation loss, mIoU, Dice, pixel accuracy và IoU của từng lớp, nhất là Big Rock vì lớp này chiếm ít pixel.

Đã giữ checkpoint tốt nhất theo validation. Đồng thời kiểm tra provenance của run để tránh so sánh trực tiếp với SmallUNet local: hai mô hình dùng manifest khác nhau, nên mức tăng từ 0,4891 lên 0,7069 không thể diễn giải thành cải thiện thuần do kiến trúc.

### Theo dõi 10 epoch trên máy cá nhân

![DeepLabV3 MobileNetV3 — loss và mIoU qua 10 epoch](../../../images/worklog-cv/deeplab-training.png)

Biểu đồ bên trái so sánh loss trên tập train và validation. Chấm cam bên phải đánh dấu checkpoint có mIoU validation cao nhất.

*Nguồn dữ liệu cá nhân* — `runs/deeplabv3-mobilenetv3-20261125-093327-3119d7/history.json`.

### Diễn biến trên tập validation

| Epoch | mIoU | Dice trung bình | Pixel accuracy | IoU Big Rock |
|---:|---:|---:|---:|---:|
| 1 | 59,87% | 66,33% | 91,40% | 0,00% |
| 5 | 64,98% | 73,04% | 91,91% | 11,52% |
| 10 | 70,69% | 79,55% | 93,48% | 26,85% |

Ngay epoch đầu, pixel accuracy đã vượt 91% trong khi IoU Big Rock gần bằng 0. Đến epoch 10, IoU của Soil, Bedrock và Sand lần lượt đạt 87,59%, 91,29% và 77,03%. Big Rock vẫn cách khá xa ba lớp còn lại.

Đọc hàng Big Rock trong ma trận nhầm lẫn ở epoch 10 cho thấy 576.653 pixel đá lớn bị dự đoán thành Bedrock, nhiều hơn cả 415.344 pixel được nhận diện đúng. Khi chọn ảnh để xem lại, nên ưu tiên những vùng đá lớn nằm sát nền đá.

### Ma trận nhầm lẫn ở epoch 10

![DeepLabV3 trên tập validation, tỷ lệ theo từng hàng](../../../images/worklog-cv/deeplab-matrix.png)

Mỗi hàng gồm các pixel cùng nhãn gốc. Đọc hàng cuối từ trái sang phải để thấy mô hình đã gán các pixel Big Rock cho những lớp nào. Ô cuối hàng là tỷ lệ nhận diện đúng Big Rock (recall). IoU còn tính cả những pixel thuộc lớp khác bị dự đoán nhầm thành Big Rock.

### Kết quả

Đã có checkpoint và lịch sử huấn luyện DeepLabV3 MobileNetV3 trên máy cá nhân, được lưu ngoài Git. Bước tiếp theo là chạy suy luận trên ảnh chưa dùng để train, kiểm tra mask/xác suất đầu ra và đo thời gian CPU trước khi bàn giao cho nhóm. Bảng mô hình chung của dự án nằm ở [Tổng quan nghiên cứu](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/README.md).

### Tài liệu học tập từ AWS

- [Amazon CloudWatch Metrics for Monitoring and Analyzing Training Jobs](https://docs.aws.amazon.com/sagemaker/latest/dg/training-metrics.html) — Tìm hiểu cách trích chỉ số từ log huấn luyện. Dùng lịch sử DeepLabV3 để xác định những giá trị cần theo dõi theo epoch, như loss và mIoU.
