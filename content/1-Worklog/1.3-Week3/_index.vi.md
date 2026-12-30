---
title: "Nhật ký công việc tuần 3"
date: 2026-11-02
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

**Thời gian:** 02/11/2026 – 06/11/2026

### Mục tiêu

Trọng tâm là chuẩn bị cách tổ chức thí nghiệm để khi bắt đầu train, kết quả có thể kiểm chứng và bàn giao cho Trí.

### Nội dung công việc

Đã phác thảo hợp đồng dữ liệu gồm thứ tự class ID, nhãn ignore, định dạng ảnh–mask và manifest cho train/validation/test. Ảnh có thể được nội suy khi đổi kích thước, nhưng mask phải dùng nearest-neighbor để không tạo ra ID lớp mới. Đồng thời đưa ra yêu cầu cố định seed, lưu cấu hình cùng checkpoint và chỉ dựa vào validation để chọn mô hình.

Mục tiêu đặt ra cho hàm suy luận: nhận một ảnh chưa thấy lúc train, trả mask có đúng kích thước và logits hoặc xác suất từng pixel. Giao diện này sẽ được dùng tiếp cho phần độ bất định của dự án.

### Kết quả

Đã có khung yêu cầu để trao đổi với Trí trước khi triển khai baseline. Đây là nội dung chuẩn bị được dựng lại theo [Phân công nhóm](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/docs/team.md) và [Tổng quan nghiên cứu](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/README.md); không có run hoặc commit cá nhân trong tuần 3 để ghi nhận một kết quả đã hoàn thành.
