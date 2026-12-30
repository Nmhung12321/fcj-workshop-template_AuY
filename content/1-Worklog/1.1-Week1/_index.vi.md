---
title: "Nhật ký công việc tuần 1"
date: 2026-10-13
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

**Thời gian:** 13/10/2026 – 16/10/2026

### Mục tiêu

Tìm hiểu cách ứng dụng thị giác máy tính vào việc phân tích ảnh địa hình trên sao Hỏa.

### Nội dung công việc

Với ảnh chụp từ xe tự hành, một khung hình có thể chứa cả đất, cát và đá. Việc gán một nhãn chung cho cả ảnh sẽ làm mất thông tin về vị trí của từng vùng. Vì vậy, hướng tìm hiểu ban đầu là cách mô hình dự đoán một nhãn cho mỗi pixel và cách hiển thị kết quả trên ảnh gốc.

### Cách đọc kết quả phân vùng

Khi xem một ảnh địa hình, câu hỏi đầu tiên là vùng nào trong ảnh được mô hình nhận diện là đất, cát hoặc đá. Cách dễ kiểm tra nhất là đặt ảnh gốc cạnh mask màu, sau đó xem ảnh chồng màu (overlay). Ảnh gốc giữ lại chi tiết bề mặt, còn overlay giúp quan sát đường biên giữa hai vùng liền kề.

Một vị trí đáng chú ý là mép của tảng đá nằm trên nền đất. Nếu màu của vùng đất phủ luôn phần mép đá, cần đối chiếu với mask do người gán nhãn cung cấp trước khi kết luận mô hình dự đoán sai. Đây là ví dụ về cách đọc ảnh cho giai đoạn chuẩn bị.

### Kết quả

Xác định được lý do chọn bài toán phân vùng ảnh và những bước cần tìm hiểu tiếp, từ chuẩn bị ảnh có nhãn đến huấn luyện và chạy thử mô hình trên AWS.

### Tài liệu học tập từ AWS

- [What is Computer Vision?](https://aws.amazon.com/what-is/computer-vision/)
