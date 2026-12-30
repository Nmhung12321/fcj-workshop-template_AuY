---
title: "Lưu trữ frontend trên Amazon S3"
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

![Danh sách đối tượng trong Amazon S3 có một tệp đầu vào tên image.png.](../../../images/5-Workshop/s3-input-object.png)

*Tệp trên S3 là ảnh đầu vào của một tác vụ. Ảnh chụp này chưa cho biết giao diện web được lưu trữ ở đâu.*

#### Hướng dẫn cho người triển khai

1. Ghi lệnh build, thư mục đầu ra và dịch vụ lưu trữ giao diện. Nếu dùng S3, hãy chụp vị trí tải các tệp của website lên, bao gồm `index.html`.
2. Mở URL đã triển khai và chụp giao diện sau khi tải xong. Nếu chỉ chạy trên máy cá nhân, hãy ghi rõ điều đó.
