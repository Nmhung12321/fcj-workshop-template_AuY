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

### Kết quả

Đã có checkpoint và lịch sử huấn luyện DeepLabV3 MobileNetV3 trên máy cá nhân, được lưu ngoài Git. Bước tiếp theo là chạy suy luận trên ảnh chưa dùng để train, kiểm tra mask/xác suất đầu ra và đo thời gian CPU trước khi bàn giao cho nhóm. Bảng mô hình chung của dự án nằm ở [Tổng quan nghiên cứu](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/README.md).

### Tài liệu học tập từ AWS

- [Amazon CloudWatch Metrics for Monitoring and Analyzing Training Jobs](https://docs.aws.amazon.com/sagemaker/latest/dg/training-metrics.html) — Tìm hiểu cách trích chỉ số từ log huấn luyện. Dùng lịch sử DeepLabV3 để xác định những giá trị cần theo dõi theo epoch, như loss và mIoU.
