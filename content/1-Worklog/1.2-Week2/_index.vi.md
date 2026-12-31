---
title: "Nhật ký công việc tuần 2"
date: 2026-10-19
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**Thời gian:** 19/10/2026 – 23/10/2026

### Mục tiêu

Giai đoạn này bắt đầu bằng việc tìm hiểu đề tài MarsTriage AI và xác định phần việc cá nhân trong nhóm: xây dựng mô hình phân đoạn địa hình từ ảnh rover, chuẩn bị đầu ra suy luận và hỗ trợ đánh giá độ bất định.

### Nội dung công việc

Ở giai đoạn khởi đầu, công việc tập trung vào bài toán phân đoạn theo pixel và cách biểu diễn kết quả bằng mask. Đồng thời ghi lại những vấn đề cần làm rõ trước khi viết mô hình, gồm nguồn ảnh, số lớp địa hình, nhãn trong mask và cách nhóm sẽ đánh giá kết quả.

### Một ảnh đi qua các phần của dự án như thế nào?

- **Dữ liệu:** Trí và phần Computer Vision cần dùng chung mã ảnh để tìm đúng mask gốc và biết ảnh thuộc tập nào.
- **Suy luận:** Mỗi pixel có điểm số cho từng lớp. Lớp có điểm cao nhất quyết định màu hiển thị trên mask. Nếu hai lớp có điểm gần nhau, chỉ nhìn màu sẽ khó nhận ra vị trí mà mô hình còn phân vân.
- **Giao diện:** Long và Khoa cần ghép đúng ảnh, mask và thông tin độ bất định của cùng một lần chạy. Khi xem lại một dự đoán, phiên bản mô hình giúp xác định kết quả đến từ checkpoint nào.

Đây là các yêu cầu phối hợp rút ra từ phạm vi công việc của nhóm.

### Kết quả

Phạm vi Computer Vision gồm phân vùng địa hình và ước lượng độ bất định. Hai nội dung cần thống nhất với Trí là cách chia dữ liệu và cách tính chỉ số. Với Long và Khoa, trọng tâm là định dạng đầu ra để cùng một dự đoán có thể được kiểm tra trên giao diện.

[Phân công nhóm](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/docs/team.md)

### Tài liệu học tập từ AWS

- [What is Computer Vision?](https://aws.amazon.com/what-is/computer-vision/) — Phân biệt việc gán nhãn cho cả ảnh với việc xác định loại địa hình ở từng pixel trên ảnh rover.
- [Video AWS · Build, Train, and Deploy Machine Learning Models using Amazon SageMaker](https://www.youtube.com/watch?v=Z6Y9VIc6nkk)
