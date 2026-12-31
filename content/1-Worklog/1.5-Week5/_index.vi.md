---
title: "Nhật ký công việc tuần 5"
date: 2026-11-09
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**Thời gian:** 09/11/2026 – 13/11/2026

### Mục tiêu

Theo dõi quá trình huấn luyện trên AI4MARS và chọn checkpoint theo mIoU validation.

Đã đối chiếu dữ liệu với bốn lớp Soil, Bedrock, Sand và Big Rock, tương ứng các ID 0–3; giá trị 255 là pixel chưa có nhãn và cần bỏ qua khi tính loss, metric. Tài liệu dự án cũng ghi nhận có ảnh giải mã ở chế độ grayscale `L`, vì vậy loader phải dựa vào dữ liệu thực tế thay vì giả định mọi ảnh đều RGB. Đã trao đổi với Trí về việc giữ nguyên split và kiểm tra ảnh–mask trước khi train.

### TinyUNet · 10 epochs

![TinyUNet — full training log](../../../images/worklog-cv/tinyunet-epochs.png)

Ảnh chụp 10 dòng kết quả `[FULL]` của nhóm trong [Notebook 03](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/223d8c50004d4fdb76756ee4eecc410f853a0e3f/notebooks/03_train_baseline.ipynb).

| Epoch | Train loss | Validation loss | Validation mIoU |
|---:|---:|---:|---:|
| 1 | 0.7580 | 0.6098 | 0.4455 |
| 5 | 0.3052 | 0.3067 | 0.5788 |
| 8 | 0.2545 | 0.2310 | 0.6368 |
| 10 | 0.2263 | 0.2634 | 0.6194 |

TinyUNet đạt **mIoU validation 63,68% ở epoch 8**. Đến epoch 10, train loss giảm còn 0,2263 nhưng mIoU validation giảm xuống 61,94%. Vì vậy, checkpoint ở epoch 8 được giữ lại.

### Tài liệu học tập từ AWS

- [Resources for using PyTorch with Amazon SageMaker AI](https://docs.aws.amazon.com/sagemaker/latest/dg/pytorch.html) — Đối chiếu cách tổ chức mã huấn luyện PyTorch với lần chạy SmallUNet trên máy, từ đọc dữ liệu đến lưu checkpoint.
