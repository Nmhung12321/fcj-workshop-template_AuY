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

### Đối chiếu với TinyUNet của nhóm

Bốn hình dưới đây lấy từ hai notebook của nhóm trên tập validation AI4MARS. TinyUNet dùng trong thí nghiệm này khác với SmallUNet chạy trên máy cá nhân ở tuần 5.

![Loss và mIoU validation của TinyUNet](../../../images/worklog-cv/tinyunet-training.png)

Train loss tiếp tục giảm ở hai epoch cuối, trong khi mIoU validation không vượt được mức đã đạt ở epoch 7–8. [Notebook 03](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/223d8c50004d4fdb76756ee4eecc410f853a0e3f/notebooks/03_train_baseline.ipynb)

![Ma trận nhầm lẫn TinyUNet trên tập validation](../../../images/worklog-cv/tinyunet-matrix.png)

Trong số pixel được gán nhãn Big Rock, **76,2% bị dự đoán thành Bedrock** và chỉ 7,8% được nhận diện đúng. Các tỷ lệ này được tính theo hàng.

#### Đối chiếu nhãn gốc và dự đoán

Bốn cột từ trái sang phải lần lượt là ảnh rover, nhãn gốc, dự đoán trên toàn ảnh và bản đồ lỗi. Trên nhãn gốc, màu đen đánh dấu vùng bỏ qua. Trên bản đồ lỗi, màu xanh biểu thị dự đoán đúng và màu đỏ biểu thị dự đoán sai.

![Các mẫu validation có dự đoán sát nhãn gốc](../../../images/worklog-cv/tinyunet-comparison.png)

#### Khi mô hình bỏ sót đá lớn

![Bốn ảnh validation có recall Big Rock bằng 0](../../../images/worklog-cv/tinyunet-big-rock.png)

Ở hàng đầu, ảnh `NLB_490189395EDR_F0482200NCAM07752M1.JPG` (mẫu 7751) có 26.612 pixel Big Rock màu đỏ cam trong mask gốc. TinyUNet không nhận diện đúng pixel Big Rock nào. Cả bốn mẫu được chọn để minh họa lỗi này đều có recall Big Rock bằng 0%. Tỷ lệ của toàn tập được thể hiện trong ma trận phía trên.

Nguồn ma trận và hai bộ ảnh — [Notebook 04 · TinyUNet](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/223d8c50004d4fdb76756ee4eecc410f853a0e3f/notebooks/04_evaluate_baseline.ipynb).

### Kết quả

Nhóm có bản tích hợp E0 được đưa lên Git ngày 30/11. Phần Computer Vision tập trung vào chất lượng mô hình và hợp đồng đầu ra, còn hạ tầng AWS và giao diện thuộc phần việc của Long/Khoa. Minh chứng: [Tổng quan nghiên cứu](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/README.md), [notebook so sánh](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/notebooks/06_compare_models.ipynb) và [commit E0](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/37d01566a6c90ab70e6598415fbea9839dc07951).

### Tài liệu học tập từ AWS

- [Custom Inference Code with Hosting Services](https://docs.aws.amazon.com/sagemaker/latest/dg/your-algorithms-inference-code.html) — Tìm hiểu cách container nhận yêu cầu suy luận và trả kết quả. Đối chiếu với cách E0 nhận ảnh, xuất mask và ghi thông tin phiên bản.
