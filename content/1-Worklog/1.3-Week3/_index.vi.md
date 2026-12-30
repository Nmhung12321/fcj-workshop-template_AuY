---
title: "Nhật ký công việc tuần 3"
date: 2026-10-26
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

**Thời gian:** 26/10/2026 – 30/10/2026

### Mục tiêu

Trọng tâm là chuẩn bị kiến thức cần thiết để đọc dữ liệu ảnh và đánh giá một mô hình phân đoạn bốn lớp.

### Nội dung công việc

Nội dung tìm hiểu gồm sự khác nhau giữa ảnh đầu vào và mask nhãn. Với mỗi cặp ảnh–mask, cần kiểm tra kích thước có khớp, mask chứa những giá trị nào và pixel chưa gán nhãn phải được xử lý ra sao. Đồng thời xem lại các chỉ số IoU từng lớp, mIoU và pixel accuracy để sau này theo dõi mô hình mà không chỉ nhìn vào loss.

Từ góc độ triển khai, cần ghi nhận rằng mô hình cần chạy suy luận trên CPU và trả về cả mask lẫn điểm số theo pixel. Đầu ra này sẽ giúp nhóm tính độ bất định và chuyển các ảnh khó cho người đánh giá.

### Kết quả

Đã có danh sách kiểm tra dữ liệu và chỉ số cần thống nhất trước khi train. Các quy ước cụ thể của nguồn AI4MARS được đối chiếu với [Tài liệu AI4MARS](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/docs/data/README.md) ở giai đoạn dự án sau đó; tuần này chưa có kết quả thí nghiệm để báo cáo.

### Tài liệu học tập từ AWS

- [Semantic Segmentation Algorithm](https://docs.aws.amazon.com/sagemaker/latest/dg/semantic-segmentation.html) — Đối chiếu cách biểu diễn vùng phân đoạn trong mask với bốn lớp địa hình của AI4MARS.
