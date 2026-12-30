---
title: "Nhật ký công việc tuần 12"
date: 2026-12-28
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

**Thời gian:** 28/12/2026 – 31/12/2026

### Mục tiêu

Hoàn thiện báo cáo thực tập và rà soát những thông tin cần bàn giao cho nhóm triển khai.

### Nội dung công việc

Đã tổng hợp các lần huấn luyện SmallUNet và DeepLabV3, ghi rõ tập dữ liệu dùng cho từng kết quả và đối chiếu với tài liệu E0/E1 của nhóm. Đã bổ sung tài liệu AWS theo từng tuần, hoàn thiện phần tự đánh giá và kiểm tra các trang tiếng Việt, tiếng Anh trên Hugo.

### Những thông tin cần giữ khi bàn giao

- **Để chạy lại:** Ghép đúng checkpoint với cấu hình train, seed, phiên bản dữ liệu và cách đổi kích thước ảnh. Với hai lần train local, có thể tra lại các thông tin này trong phần `provenance` của từng `history.json`.
- **Để kiểm tra kết quả:** Ghi rõ tên split bên cạnh mIoU và giữ bảng IoU từng lớp. Trường hợp Big Rock ở tuần 7 cho thấy chỉ nhìn pixel accuracy sẽ khó nhận ra lỗi nhầm với Bedrock.
- **Để đo trên AWS:** Dùng cùng ảnh và checkpoint cho hai môi trường. Ghi riêng thời gian nạp mô hình, thời gian dự đoán khi mô hình đã sẵn sàng và bộ nhớ cao nhất. Kèm loại máy và số lần chạy để nhóm có thể đối chiếu.

Phần đo trên AWS vẫn là kế hoạch kiểm thử. Thời gian train trên MacBook không dùng để ước tính độ trễ suy luận của dịch vụ.

### Kết quả

Báo cáo đã có đủ 12 tuần. Khi bàn giao mô hình, cần đối chiếu phiên bản checkpoint với cấu hình tiền xử lý và định dạng mask. Việc đo thời gian suy luận và bộ nhớ trên môi trường AWS mục tiêu vẫn cần phối hợp với Long và Khoa.

### Tài liệu học tập từ AWS

- [Model Registry Models, Model Versions, and Model Groups](https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry-models.html)
