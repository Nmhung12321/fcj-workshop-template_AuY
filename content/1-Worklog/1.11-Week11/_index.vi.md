---
title: "Nhật ký công việc tuần 11"
date: 2026-12-21
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**Thời gian:** 21/12/2026 – 25/12/2026

### Mục tiêu

Rà soát cách chọn mô hình và cách diễn giải kết quả trước khi tổng hợp báo cáo Computer Vision.

### Đối chiếu kết quả của nhóm

| Mô hình | mIoU xác thực | mIoU trên `test_min3` | IoU Big Rock trên `test_min3` |
|---|---:|---:|---:|
| TinyUNet | 63,68% | 72,34% | 19,18% |
| DeepLabV3+ | 80,56% | 83,35% | 47,22% |
| SegFormer-B0 E0 | 83,04% | 81,61% | 40,27% |
| SegFormer-B0 E1 | 83,11% | 76,97% | 22,88% |

E1 đạt mIoU cao nhất trên tập xác thực. Trên tập kiểm thử, DeepLabV3+ đạt kết quả cao nhất cả về mIoU và IoU của lớp Big Rock. Vì checkpoint được chọn bằng tập xác thực, kết quả kiểm thử dùng để mô tả khả năng tổng quát hóa của mô hình đã chọn.

### Phân tích lỗi

Trong [các ảnh minh họa ở tuần 8](../1.8-week8/), TinyUNet bỏ sót toàn bộ pixel Big Rock ở bốn mẫu được chọn. Những ảnh này giúp nhận biết dạng lỗi. Để xác định mức độ phổ biến của lỗi, cần đọc ma trận nhầm lẫn trên cả tập xác thực.

### Kết quả

Bảng tổng hợp ghi rõ tập dữ liệu và loại chỉ số cho từng cột. Khi bàn giao, cần phân biệt IoU của lớp Big Rock với tỷ lệ nhận diện đúng trên hàng Big Rock của ma trận nhầm lẫn.

[GitHub · MarsTriage AI](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/223d8c50004d4fdb76756ee4eecc410f853a0e3f/README.md) · [Model card E1](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/223d8c50004d4fdb76756ee4eecc410f853a0e3f/services/research_v1/inference/bundle/MODEL_CARD.md)

### Tài liệu học tập từ AWS

- [Inference Recommender – Recommendation results](https://docs.aws.amazon.com/sagemaker/latest/dg/inference-recommender-interpret-results.html) — Đọc kết quả đo độ trễ và mức sử dụng tài nguyên để chuẩn bị benchmark. Tách thời gian chạy mô hình khỏi thời gian tải ảnh và lưu kết quả.
