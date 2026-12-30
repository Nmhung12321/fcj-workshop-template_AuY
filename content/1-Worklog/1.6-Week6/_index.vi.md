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

Đã rà lại class mapping, nhãn ignore 255, kích thước ảnh và quy trình augment áp dụng đồng bộ cho ảnh–mask. Trước khi train full, cần đảm bảo chỉ lấy ảnh có `has_labels=True`, giữ manifest nhất quán và không trộn các biến thể test vào tập train hay validation. Đồng thời xác định các chỉ số phải xem sau mỗi epoch: train loss, validation loss, mIoU, IoU theo lớp, Dice, pixel accuracy và learning rate.

Từ kết quả baseline, các lựa chọn được xem xét gồm TinyUNet, DeepLabV3+ và SegFormer-B0. Khi so sánh, cần ưu tiên cùng split, cùng quy tắc tiền xử lý và checkpoint được chọn bằng validation. Các yêu cầu này giúp tránh hiểu nhầm rằng một mô hình mạnh hơn chỉ vì được train trên một tập khác.

### Kết quả

Đã có checklist cho việc huấn luyện và so sánh mô hình. Bảng kết quả của nhóm được đưa vào [Tổng quan nghiên cứu](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/README.md) và [notebook so sánh](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/notebooks/06_compare_models.ipynb) về sau; không gán ngày chạy chính xác cho từng mô hình khi repo không ghi nhật ký cá nhân theo ngày.

### Tài liệu học tập từ AWS

- [Tuning a Semantic Segmentation Model](https://docs.aws.amazon.com/sagemaker/latest/dg/semantic-segmentation-tuning.html) — Xem cách chọn mIoU trên tập validation làm mục tiêu khi điều chỉnh siêu tham số. Giữ nguyên tập test để đánh giá cuối cùng.
