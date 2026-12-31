---
title: "Nhật ký công việc tuần 4"
date: 2026-11-02
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

**Thời gian:** 02/11/2026 – 06/11/2026

### Mục tiêu

Trọng tâm là chuẩn bị cách tổ chức thí nghiệm để khi bắt đầu huấn luyện, kết quả có thể kiểm chứng và bàn giao cho Trí.

### Nội dung công việc

Đã phác thảo hợp đồng dữ liệu gồm thứ tự mã lớp, nhãn cần bỏ qua, định dạng ảnh–mask và manifest cho ba tập huấn luyện, xác thực và kiểm thử. Ảnh có thể được nội suy khi đổi kích thước, nhưng mask phải dùng nearest-neighbor để không tạo ra ID lớp mới. Đồng thời đưa ra yêu cầu cố định seed, lưu cấu hình cùng checkpoint và chỉ dựa vào validation để chọn mô hình.

Mục tiêu đặt ra cho hàm suy luận: nhận một ảnh chưa thấy khi huấn luyện, trả mask có đúng kích thước và logits hoặc xác suất từng pixel. Giao diện này sẽ được dùng tiếp cho phần độ bất định của dự án.

### Quy tắc kiểm tra một dòng manifest

Đối chiếu với manifest AI4MARS được dùng về sau, có thể kiểm tra một mẫu theo ba bước.

1. Dùng `sample_id` để đối chiếu tên ảnh JPG trong `image_path` với tên mask PNG trong `mask_path`. Hai tệp cùng kích thước vẫn có thể bị ghép nhầm.
2. Kiểm tra `split` và tra thêm `group_id` khi rà soát các ảnh cùng nhóm. Trước khi so sánh hai lần huấn luyện, cần xác nhận cả hai dùng cùng danh sách mẫu.
3. Giữ lại `source_release`, `image_sha256` và `mask_sha256` để có thể kiểm tra phiên bản dữ liệu khi kết quả giữa hai máy khác nhau.

### Kết quả

Tiêu chí kiểm tra trước khi huấn luyện gồm ghép đúng ảnh với mặt nạ, giữ nguyên mã lớp khi thay đổi kích thước và loại pixel 255 khỏi phép tính. Đây là cơ sở để trao đổi với Trí trước khi chạy mô hình đầu tiên.

[Phân công nhóm](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/docs/team.md) · [Tổng quan nghiên cứu](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/README.md)

### Tài liệu học tập từ AWS

- [Labeling job output data](https://docs.aws.amazon.com/sagemaker/latest/dg/sms-data-output.html) — Theo dõi cách một dòng manifest liên kết ảnh gốc với kết quả gán nhãn. Với AI4MARS, kiểm tra thêm pixel mang giá trị 255 trước khi tính chỉ số.
- [Video AWS · Get Started with Amazon SageMaker Ground Truth](https://www.youtube.com/watch?v=_FPI6KjDlCI)
