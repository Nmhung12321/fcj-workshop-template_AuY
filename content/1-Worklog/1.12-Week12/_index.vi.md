---
title: "Nhật ký công việc tuần 12"
date: 2026-12-28
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

**Thời gian:** 28/12/2026 – 31/12/2026

### Mục tiêu

Tổng hợp kết quả phân vùng địa hình và đối chiếu đầu ra của mô hình với lần chạy AWS được nhóm ghi nhận.

### Kết quả trên AWS

Ngày 30/12/2026, lần chạy E1.73 tại Sydney trả về đủ 13 tệp, gồm bốn ảnh, bốn mảng NumPy, bốn ảnh xem trước và một tệp JSON. Các mã băm đều khớp. Phép kiểm tra này xác nhận bộ tệp đầy đủ và toàn vẹn. Để đánh giá chất lượng đường biên, vẫn cần đối chiếu dự đoán với mặt nạ tham chiếu.

### Phạm vi đo hiệu năng

Nhóm đo trên macOS ARM64 với hai luồng CPU và ảnh tổng hợp. Khi mô hình đã được nạp, thời gian dự đoán trung bình là 246,54 ms qua 60 lần chạy. Bộ nhớ đỉnh của tiến trình đạt 267,25 MiB. Các số đo này chỉ áp dụng cho môi trường thử nghiệm đó. Độ trễ từ lúc tải ảnh lên đến khi nhận kết quả trên AWS cần được đo riêng.

### Tổng kết Computer Vision

Kết quả ở [tuần 11](../1.11-week11/) cho thấy lớp Big Rock vẫn cần được kiểm tra kỹ khi đánh giá E1. Khi bàn giao cho backend và giao diện, cần giữ cùng mã tác vụ cho ảnh, mặt nạ và bản đồ độ bất định để người đánh giá có thể đối chiếu đúng vùng dự đoán.

[Workshop 5.7](../../5-workshop/5.7-system-integration-and-testing/) · [GitHub · E1.73](https://github.com/TheGoldenD/fcj-workshop-template_AuY/blob/ae872ff/content/5-Workshop/_index.vi.md) · [GitHub · CPU benchmark](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/223d8c50004d4fdb76756ee4eecc410f853a0e3f/README.md)

### Tài liệu học tập từ AWS

- [Model Registry Models, Model Versions, and Model Groups](https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry-models.html) — Tìm hiểu cách quản lý phiên bản mô hình và liên kết mỗi checkpoint với cấu hình huấn luyện, kết quả đánh giá và thông tin cần bàn giao cho nhóm triển khai.
