---
title: "Nhật ký công việc tuần 6"
date: 2026-11-16
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**Thời gian:** 16/11/2026 – 20/11/2026

### Mục tiêu

Trọng tâm là chuẩn bị thí nghiệm trên dữ liệu có nhãn và xác định cách chọn mô hình phù hợp hơn baseline ban đầu.

### Nội dung công việc

Các bước chuẩn bị gồm đối chiếu mã lớp, kiểm tra nhãn bỏ qua 255 và áp dụng cùng phép biến đổi hình học cho ảnh và mặt nạ. Trước khi huấn luyện trên toàn bộ dữ liệu, cần đảm bảo chỉ lấy ảnh có `has_labels=True`, giữ manifest nhất quán và tách riêng dữ liệu kiểm thử khỏi tập huấn luyện và tập xác thực. Sau mỗi epoch, cần theo dõi giá trị hàm mất mát trên tập huấn luyện và tập xác thực, mIoU, IoU từng lớp, Dice, độ chính xác theo pixel và tốc độ học.

Từ kết quả baseline, các lựa chọn được xem xét gồm TinyUNet, DeepLabV3+ và SegFormer-B0. Khi so sánh, cần ưu tiên cùng cách chia dữ liệu, cùng quy tắc tiền xử lý và checkpoint được chọn trên tập xác thực. Các yêu cầu này giúp tránh hiểu nhầm rằng một mô hình mạnh hơn chỉ vì được huấn luyện trên một tập khác.

### Kiểm tra trước khi chạy toàn bộ dữ liệu

Một mặt nạ chỉ chứa các giá trị `0, 1, 3, 255` vẫn hợp lệ. Việc thiếu ID 2 cho biết không có pixel được gán nhãn Sand. Yêu cầu mỗi ảnh có đủ bốn lớp sẽ loại nhầm mẫu hợp lệ.

Khi tăng cường dữ liệu bằng phép lật ngang, cần lật đồng thời ảnh và mặt nạ phân vùng. Có thể kiểm tra độ khớp bằng cách quan sát vị trí một tảng đá trên ảnh chồng lớp trước và sau khi lật. Đối với tập xác thực, cần giữ nguyên cách tiền xử lý để so sánh các epoch trong cùng điều kiện.

### Kết quả

Khi so sánh mô hình, cần kiểm tra danh sách ảnh, quy trình tiền xử lý và tiêu chí chọn checkpoint. Kết quả của nhóm ở tuần 8 được trình bày riêng theo tập xác thực và tập kiểm thử.

[Tổng quan nghiên cứu](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/README.md) · [notebook so sánh](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/notebooks/06_compare_models.ipynb)

### Tài liệu học tập từ AWS

- [Tuning a Semantic Segmentation Model](https://docs.aws.amazon.com/sagemaker/latest/dg/semantic-segmentation-tuning.html) — Xem cách chọn mIoU trên tập xác thực làm mục tiêu khi điều chỉnh siêu tham số. Giữ nguyên tập kiểm thử để đánh giá cuối cùng.
