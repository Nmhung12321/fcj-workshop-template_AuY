---
title: "Nhật ký công việc tuần 8"
date: 2026-11-30
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**Thời gian:** 30/11/2026 – 04/12/2026

### Mục tiêu

Trọng tâm là đối chiếu kết quả phân đoạn với giao diện suy luận E0 khi nhóm tích hợp mô hình vào luồng xử lý AWS và web.

### Nội dung công việc

Đã xem lại bảng so sánh của nhóm: TinyUNet đạt validation mIoU 63,68%, DeepLabV3+ 80,56% và SegFormer-B0 E0 83,04%. Cần chú ý IoU từng lớp, nhất là Big Rock, thay vì chỉ nhìn mIoU chung. Các con số trong bảng này là kết quả của quy trình nghiên cứu chung, khác với hai run local cá nhân ở tuần 5 và 7.

Với phần suy luận, đã kiểm tra ý nghĩa của mask ID, ảnh overlay, entropy và `result.json` trong bộ bảy đầu ra E0. Cần thống nhất với Long và Khoa cách truyền phiên bản mô hình, kích thước ảnh và dữ liệu độ bất định để backend và giao diện không hiểu sai kết quả. Đồng thời tách thời gian model chạy khi đã khởi động khỏi độ trễ toàn bộ job.

### Đối chiếu kết quả của nhóm trên cùng tập đánh giá

| Mô hình | mIoU validation | mIoU test_min3 | IoU Big Rock trên test_min3 |
|---|---:|---:|---:|
| TinyUNet | 63,68% | 72,34% | 19,18% |
| DeepLabV3+ | 80,56% | 83,35% | 47,22% |
| SegFormer-B0 E0 | 83,04% | 81,61% | 40,27% |

Trong ba mô hình, E0 dẫn đầu trên validation. Trên `test_min3`, DeepLabV3+ lại cao hơn E0 1,74 điểm phần trăm mIoU và 6,95 điểm phần trăm IoU Big Rock. Chênh lệch này cho thấy thứ hạng thay đổi theo tập đánh giá. Các số liệu test trong bảng dùng để mô tả khả năng tổng quát hóa sau khi chọn checkpoint.

### Kết quả

Nhóm có bản tích hợp E0 được đưa lên Git ngày 30/11. Phần Computer Vision tập trung vào chất lượng mô hình và hợp đồng đầu ra, còn hạ tầng AWS và giao diện thuộc phần việc của Long/Khoa. Minh chứng: [Tổng quan nghiên cứu](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/README.md), [notebook so sánh](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/notebooks/06_compare_models.ipynb) và [commit E0](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/37d01566a6c90ab70e6598415fbea9839dc07951).

### Tài liệu học tập từ AWS

- [Custom Inference Code with Hosting Services](https://docs.aws.amazon.com/sagemaker/latest/dg/your-algorithms-inference-code.html) — Tìm hiểu cách container nhận yêu cầu suy luận và trả kết quả. Đối chiếu với cách E0 nhận ảnh, xuất mask và ghi thông tin phiên bản.
