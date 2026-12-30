---
title: "Nhật ký công việc tuần 11"
date: 2026-12-21
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**Thời gian:** 21/12/2026 – 25/12/2026

### Mục tiêu

Nội dung tuần này tổng hợp phần việc Computer Vision đã thực hiện và các kết quả nghiên cứu để hoàn thiện Worklog, đồng thời xác định những việc còn cần kiểm chứng trước khi bàn giao.

### Nội dung công việc

Đã đối chiếu hai run local cá nhân với bảng so sánh trong repo, tách rõ kết quả trên tập con, tập full và `test_min3`. Đã xem lại model card E1, quy tắc chọn checkpoint theo validation, chỉ số hiệu chuẩn và đầu ra suy luận để phần báo cáo không nhầm kết quả của nhóm với một phép đo mới. Ngày 24/12, đã biên soạn lại bản Worklog ban đầu bằng tiếng Việt và tiếng Anh theo vai trò cá nhân.

Đã ghi lại các phần cần phối hợp tiếp: Trí xác nhận split, nhãn và chỉ số; Long/Khoa xác nhận schema, đóng gói và môi trường chạy; nhóm xác minh quyền phân phối dữ liệu/model và thử nghiệm thực tế trên AWS. Những việc dự kiến trao đổi ngày 25/12 chưa được ghi là hoàn thành.

### Chạy thử một ảnh validation ngày 24/12

Ảnh `NLB_444289841EDR_F0260000NCAM00252M1.JPG` có kích thước 1024 × 1024. Khi chạy local bằng `deeplabv3-mobilenetv3-v1`, mô hình dự đoán Soil trên 78,98% diện tích ảnh. Phần đối chiếu với mask chỉ tính trên 218.203 pixel có nhãn hợp lệ, tương đương khoảng 20,81% diện tích ảnh.

Kết quả trên vùng có nhãn cho thấy pixel accuracy đạt 99,37% nhưng mIoU chỉ đạt 49,69%. IoU Soil đạt 99,37%, Big Rock bằng 0%, còn Bedrock và Sand trả về `null`. Trung bình hai lớp có IoU xác định giải thích vì sao mIoU chỉ bằng khoảng một nửa pixel accuracy. Đây là kết quả của một ảnh trong log chạy local, không đại diện cho toàn bộ tập validation.

### Kết quả

Tính đến 24/12, đã có bản Worklog nêu rõ quá trình từ chuẩn bị dữ liệu, baseline, DeepLabV3 local đến E0/E1 và độ bất định, kèm nguồn cho các con số quan trọng. Phần mô hình E1 vẫn cần kiểm chứng ở môi trường triển khai mục tiêu. Nguồn tổng hợp: [Tổng quan nghiên cứu](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/README.md) và [Model card E1](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/services/research_v1/inference/bundle/MODEL_CARD.md).

### Tài liệu học tập từ AWS

- [Inference Recommender – Recommendation results](https://docs.aws.amazon.com/sagemaker/latest/dg/inference-recommender-interpret-results.html) — Đọc kết quả đo độ trễ và mức sử dụng tài nguyên để chuẩn bị benchmark. Tách thời gian chạy mô hình khỏi thời gian tải ảnh và lưu kết quả.
