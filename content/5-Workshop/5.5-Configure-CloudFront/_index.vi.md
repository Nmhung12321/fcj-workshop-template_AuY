---
title: "Cấu hình Amazon CloudFront"
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

![API Gateway hiển thị JWT Auth trên các tuyến tạo tác vụ, xem trạng thái và gửi đánh giá.](../../../images/5-Workshop/api-authorization.png)

*Nhãn JWT Auth cho biết tuyến API nào yêu cầu xác thực. Ảnh này chưa cho biết giao diện có sử dụng CloudFront hay không.*

#### Hướng dẫn cho người triển khai

1. Nếu dùng CloudFront, hãy chụp phần cấu hình nguồn (Origin) và quy tắc phân phối (Behavior) của giao diện. Ghi rõ mẫu đường dẫn (Path pattern) và chính sách bộ nhớ đệm (Cache policy).
2. Chụp giao diện khi truy cập qua CloudFront. Nếu không dùng CloudFront, hãy mô tả cách trình duyệt truy cập giao diện và gọi API.
