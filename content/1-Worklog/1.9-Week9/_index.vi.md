---
title: "Nhật ký công việc tuần 9"
date: 2026-12-07
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

**Thời gian:** 07/12/2026 – 11/12/2026

### Mục tiêu

Trọng tâm là tìm hiểu phần Computer Vision của bản nghiên cứu E1: đánh giá SegFormer-B0, hiệu chuẩn xác suất và chọn ảnh cần người đánh giá dựa trên độ bất định.

### Nội dung công việc

Đã đọc model card của SegFormer-B0 E1, đầu vào 256×256. Tài liệu nhóm ghi validation mIoU **83,11%** và `test_min3` mIoU **76,97%**. Việc chọn checkpoint dựa trên validation; test được giữ để đánh giá sau cùng. Cần chú ý rằng E1 không cải thiện khả năng tổng quát hóa trên test so với E0 dù validation nhỉnh hơn, nên không dùng một con số mIoU để khẳng định mô hình tốt ở mọi trường hợp.

Đã xem phần hiệu chuẩn bằng temperature scaling và điểm entropy để ưu tiên ảnh khó. Trong đánh giá phát triển, ECE giảm từ 2,55% xuống 0,57%, nhưng quy tắc yêu cầu review vẫn dùng entropy gốc chưa hiệu chuẩn. Đồng thời xem các trường hợp dự đoán sai nhưng có độ tin cậy cao và giới hạn của lớp Big Rock. Điểm `terrain_concern` là chỉ báo minh họa, không phải đánh giá an toàn di chuyển.

### Những ảnh nào được chuyển sang review?

Quy tắc của nhóm lấy 10% pixel có entropy chuẩn hóa cao nhất trong mỗi ảnh rồi tính trung bình trên vùng đó. Ảnh được đưa vào danh sách xem lại khi điểm này đạt ngưỡng khoảng 0,523. Cách tính này giúp một vùng khó nhỏ ít bị che lấp bởi phần nền rộng mà mô hình dự đoán chắc chắn.

Trong đánh giá phát triển, 145 trên 690 ảnh được chọn (21,01%). Danh sách này bao phủ 44,53% số ảnh có sai số cao. Như vậy, nếu chỉ xem các ảnh được đánh dấu thì vẫn bỏ sót hơn một nửa số ảnh có sai số cao. Đây là lý do cần xem thêm mẫu ngoài danh sách khi đánh giá quy trình.

### Kết quả

Đã nắm được các thành phần CV cần bàn giao cho E1: model, chỉ số theo lớp, hiệu chuẩn, entropy và lỗi điển hình. Kết quả này là minh chứng của nhóm, chưa có phép thử độc lập cho toàn bộ quy trình hiệu chuẩn + người đánh giá. Nguồn: [Model card E1](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/services/research_v1/inference/bundle/MODEL_CARD.md), [Tổng quan nghiên cứu](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/README.md), [notebook hiệu chuẩn](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/notebooks/21_uncertainty_calibration.ipynb) và [notebook lỗi điển hình](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/notebooks/23_failure_case_analysis.ipynb).

### Tài liệu học tập từ AWS

- [Introducing Fortuna: A library for uncertainty quantification](https://aws.amazon.com/blogs/machine-learning/introducing-fortuna-a-library-for-uncertainty-quantification/) — Tìm hiểu vì sao mô hình vẫn có thể dự đoán sai với độ tin cậy cao. Liên hệ với việc E1 hiệu chuẩn xác suất nhưng vẫn dùng entropy gốc để ưu tiên ảnh cần kiểm tra.
