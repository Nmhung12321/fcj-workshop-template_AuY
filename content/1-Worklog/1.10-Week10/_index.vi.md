---
title: "Nhật ký công việc tuần 10"
date: 2026-12-14
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Thời gian:** 14/12/2026 – 18/12/2026

### Mục tiêu

Trọng tâm là rà soát cách đóng gói mô hình E1 và hợp đồng đầu ra để nhóm có thể kiểm thử trong môi trường chạy mục tiêu.

### Nội dung công việc

Đã đối chiếu phiên bản `segformer-b0-e1-20261201`, mã SHA-256 của checkpoint, kích thước đầu vào và nội dung model card với metadata của gói inference. E1 vẫn giữ bảy tệp đầu ra E0 và bổ sung sáu tệp về confidence, entropy đã hiệu chuẩn và `terrain_concern`. Cần chú ý giữ ý nghĩa cũ của entropy chưa hiệu chuẩn để các phần tiêu thụ kết quả không bị đổi ngầm.

Đã ghi lại những điều nhóm cần kiểm tra khi chạy trên AWS: file trọng số đúng phiên bản, ảnh đầu vào hợp lệ, mask có đúng ID, xác suất hợp lệ, thời gian và bộ nhớ CPU, cùng sự khớp giữa kết quả local và môi trường Linux ARM64. Các thay đổi về hạ tầng, IAM, CI và Lambda trong tuần này là công việc chung của nhóm; không được ghi nhận là phần triển khai riêng.

### Kiểm tra đầu ra khi tích hợp

| Tệp | Cách kiểm tra |
|---|---|
| `input_resized.png`, `overlay.png` | Đặt cạnh nhau để phát hiện mask bị lệch hoặc ảnh bị lật. |
| `mask_ids.png`, `mask_color.png` | Đọc ID từ mask gốc để tính chỉ số. Dùng bản màu để đối chiếu vùng hiển thị trên giao diện. |
| `entropy.npy`, `calibrated_entropy.npy` | Kiểm tra tệp mà backend dùng để tính điểm review. Đổi sang entropy đã hiệu chuẩn sẽ làm thay đổi ý nghĩa của ngưỡng đã chọn. |
| `result.json` | Đối chiếu thông tin lần suy luận với phiên bản mô hình cần bàn giao. |

Nếu giao diện hiển thị đúng màu nhưng điểm review khác giữa hai môi trường, bước đầu tiên là đối chiếu mảng entropy đầu vào và cách chọn 10% pixel có điểm cao nhất.

### Kết quả

Đã có danh sách kiểm tra để bàn giao mô hình cho Long/Khoa. Repo có đặc tả 13 đầu ra, nhưng chưa có bằng chứng đầy đủ về worker E1 chạy với trọng số riêng trên AWS hoặc benchmark tải thật. Nguồn: [Model card E1](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/services/research_v1/inference/bundle/MODEL_CARD.md), [Hợp đồng đầu ra E1](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/services/research_v1/inference/bundle/README.md) và [commit đóng gói 17/12](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/375e0fa7fc2147201a22c3ac693ea35934b98a05).

### Tài liệu học tập từ AWS

- [Model Registry Models, Model Versions, and Model Groups](https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry-models.html) — Xem cách quản lý nhiều phiên bản của một mô hình. Đối chiếu phiên bản E1 với checkpoint, cấu hình tiền xử lý và tài liệu bàn giao.
