---
title: "Nhật ký công việc"
date: 2026-10-23
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

**Hùng** phụ trách Computer Vision và Machine Learning trong dự án MARSTRIAGE-AI. Công việc tập trung vào dữ liệu ảnh AI4MARS, mô hình phân đoạn bốn lớp, đánh giá chất lượng, giao diện suy luận và phương pháp đo độ bất định. Nhật ký này trình bày quá trình làm việc theo 10 tuần có trong template FCJ, từ 23/10 đến 25/12/2026.

Nội dung được tổng hợp lại theo các giai đoạn học tập, vai trò được phân công và kết quả còn lưu trong repo hoặc trên máy cá nhân. Tuần 1–3 là giai đoạn định hướng, không phải bảng chấm công từng ngày. Các run local ở tuần 4 và 6 nằm trong `runs/` bị Git ignore; kết quả mô hình E0/E1 trong repo là thành quả nghiên cứu của nhóm. Báo cáo tách riêng validation, test và các manifest khác nhau khi nêu số liệu. Ngày 25/12 của tuần 10 vẫn là kế hoạch.

### Nhật ký theo tuần

| Tuần | Thời gian | Nội dung chính |
| --- | --- | --- |
| 1 | 23/10/2026 | [Định hướng đề tài và vai trò CV](1.1-week1/) |
| 2 | 26/10/2026 – 30/10/2026 | [Dữ liệu ảnh và chỉ số phân đoạn](1.2-week2/) |
| 3 | 02/11/2026 – 06/11/2026 | [Hợp đồng dữ liệu và kế hoạch baseline](1.3-week3/) |
| 4 | 09/11/2026 – 13/11/2026 | [AI4MARS và SmallUNet local](1.4-week4/) |
| 5 | 16/11/2026 – 20/11/2026 | [Chuẩn bị train và so sánh mô hình](1.5-week5/) |
| 6 | 23/11/2026 – 27/11/2026 | [DeepLabV3 MobileNetV3 local](1.6-week6/) |
| 7 | 30/11/2026 – 04/12/2026 | [Tích hợp đầu ra suy luận E0](1.7-week7/) |
| 8 | 07/12/2026 – 11/12/2026 | [SegFormer-B0 E1 và độ bất định](1.8-week8/) |
| 9 | 14/12/2026 – 18/12/2026 | [Đóng gói và bàn giao mô hình E1](1.9-week9/) |
| 10 | 21/12/2026 – 25/12/2026 | [Tổng hợp Worklog và việc còn lại](1.10-week10/) |

### Tài liệu đối chiếu

- [Phân công nhóm](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/docs/team.md)
- [Tài liệu AI4MARS](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/docs/data/README.md)
- [Tổng quan nghiên cứu](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/README.md)

### Tài liệu học tập từ AWS

Mỗi tuần có thêm tài liệu AWS để tự học theo công việc Computer Vision. Tuần 1 và 3 có video hướng dẫn. Các ví dụ SageMaker dùng để tham khảo quy trình. Hai lần huấn luyện SmallUNet và DeepLabV3 được thực hiện trên máy cá nhân.
