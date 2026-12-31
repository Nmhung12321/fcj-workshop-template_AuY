---
title: "Nhật ký công việc tuần 7"
date: 2026-11-23
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**Thời gian:** 23/11/2026 – 27/11/2026

### Mục tiêu

Theo dõi quá trình huấn luyện trên AI4MARS và chọn checkpoint theo mIoU trên tập xác thực.

### DeepLabV3+ qua 10 epoch

![DeepLabV3+ — full training log](../../../images/worklog-cv/deeplabplus-epochs.png)

Ảnh chụp 10 dòng kết quả `[FULL]` của nhóm trong [Notebook 10](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/223d8c50004d4fdb76756ee4eecc410f853a0e3f/notebooks/10_train_deeplabv3plus.ipynb).

| Epoch | Loss huấn luyện | Loss xác thực | mIoU xác thực |
|---:|---:|---:|---:|
| 1 | 0,4371 | 0,2264 | 65,56% |
| 5 | 0,1133 | 0,1418 | 78,67% |
| 6 | 0,0983 | 0,1246 | 79,56% |
| 9 | 0,0581 | 0,1301 | 80,56% |
| 10 | 0,0500 | 0,1350 | 80,34% |

DeepLabV3+ đạt **mIoU trên tập xác thực 80,56% ở epoch 9**. Loss trên tập xác thực ở epoch 6 thấp hơn (0,1246 so với 0,1301), nhưng mIoU chỉ đạt 79,56%.

### Ma trận nhầm lẫn trên tập xác thực

![DeepLabV3+ — confusion matrix](../../../images/worklog-cv/deeplabplus-matrix.png)

Trong hàng Big Rock, mô hình nhận diện đúng 63,4% số pixel đá lớn và nhầm 30,8% thành Bedrock. Tỷ lệ 63,4% là recall của lớp Big Rock. [Notebook 06](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/223d8c50004d4fdb76756ee4eecc410f853a0e3f/notebooks/06_compare_models.ipynb).

### Tài liệu học tập từ AWS

- [Amazon CloudWatch Metrics for Monitoring and Analyzing Training Jobs](https://docs.aws.amazon.com/sagemaker/latest/dg/training-metrics.html) — Theo dõi loss và mIoU theo từng epoch của DeepLabV3+ trong Notebook 10.
