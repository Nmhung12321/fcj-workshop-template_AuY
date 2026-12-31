---
title: "Nhật ký công việc tuần 5"
date: 2026-11-09
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**Thời gian:** 09/11/2026 – 13/11/2026

### Mục tiêu

Công việc chuyển từ bước chuẩn bị sang kiểm tra dữ liệu AI4MARS và chạy thử một mô hình phân đoạn cơ bản.

### Nội dung công việc

Đã đối chiếu dữ liệu với bốn lớp Soil, Bedrock, Sand và Big Rock, tương ứng các ID 0–3; giá trị 255 là pixel chưa có nhãn và cần bỏ qua khi tính loss, metric. Tài liệu dự án cũng ghi nhận có ảnh giải mã ở chế độ grayscale `L`, vì vậy loader phải dựa vào dữ liệu thực tế thay vì giả định mọi ảnh đều RGB. Đã trao đổi với Trí về việc giữ nguyên split và kiểm tra ảnh–mask trước khi train.

Trên máy cá nhân, đã chạy thử SmallUNet với ảnh 256×256, seed 42 trong 10 epoch. File `runs/baseline-unet/history.json` lưu best validation mIoU **0,4891** ở epoch 9 trên tập con. Đã lưu checkpoint tốt nhất theo validation; dữ liệu và trọng số được giữ ngoài Git.

### Theo dõi 10 epoch trên máy cá nhân

![SmallUNet — loss và mIoU qua 10 epoch](../../../images/worklog-cv/smallunet-training.png)

Biểu đồ bên trái so sánh loss trên tập train và validation. Chấm cam bên phải đánh dấu checkpoint có mIoU validation cao nhất.

*Nguồn dữ liệu cá nhân* — `runs/baseline-unet/history.json`.

### Vì sao giữ checkpoint ở epoch 9?

| Epoch | Train loss | Validation loss | mIoU validation | IoU Sand |
|---:|---:|---:|---:|---:|
| 5 | 0,7801 | 0,6724 | 39,84% | 42,48% |
| 9 | 0,5610 | 0,4433 | 48,91% | 46,60% |
| 10 | 0,5304 | 0,5138 | 42,03% | 29,09% |

Theo lịch sử SmallUNet trên máy cá nhân, từ epoch 9 sang 10, train loss tiếp tục giảm trong khi validation loss tăng. Lớp Sand giảm hơn 17 điểm phần trăm IoU. Nếu lấy trọng số ở lần lưu cuối, mIoU validation sẽ thấp hơn gần 7 điểm phần trăm. Ngay cả ở epoch 9, IoU Big Rock chỉ khoảng 0,18%, nên đây là lớp cần theo dõi riêng ở lần train tiếp theo.

### Kết quả

Đã có baseline local để kiểm tra vòng train/validation. Con số này thuộc một tập con riêng, không phải kết quả TinyUNet 63,68% trong bảng so sánh của nhóm. Nguồn đối chiếu: [Tài liệu AI4MARS](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/docs/data/README.md) và [commit loader 11/11](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/ba490880390752e7060b55bbfac5c921c3481aab).

### Tài liệu học tập từ AWS

- [Resources for using PyTorch with Amazon SageMaker AI](https://docs.aws.amazon.com/sagemaker/latest/dg/pytorch.html) — Đối chiếu cách tổ chức mã huấn luyện PyTorch với lần chạy SmallUNet trên máy, từ đọc dữ liệu đến lưu checkpoint.
