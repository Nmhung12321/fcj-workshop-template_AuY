---
title: "Tích hợp và kiểm thử hệ thống"
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

![Quy trình xử lý ảnh đề xuất](../../../images/2-Proposal/mars-triage-end-to-end-workflow.webp)

[Xem ảnh gốc](../../../images/2-Proposal/mars-triage-end-to-end-workflow.webp)

*Hàng đợi trong sơ đồ là Amazon SQS. Amazon S3 lưu ảnh đầu vào và kết quả.*

### 1. Kết nối giao diện với API

![Các tuyến API Gateway dùng để tạo tác vụ, tra cứu trạng thái và gửi đánh giá.](../../../images/5-Workshop/api-routes.png)

*Các tuyến API Gateway dùng để tạo tác vụ, tra cứu trạng thái và gửi đánh giá.*

![API Gateway kích hoạt hàm Lambda xử lý đánh giá.](../../../images/5-Workshop/review-api.png)

*API Gateway kích hoạt hàm Lambda xử lý đánh giá.*

![Lần quét bảng DynamoDB trả về năm bản ghi. Mã tác vụ và số lần thử nằm ở hai trường riêng.](../../../images/5-Workshop/job-records.png)

*Lần quét bảng DynamoDB trả về năm bản ghi. Mã tác vụ và số lần thử nằm ở hai trường riêng.*

<!-- Ghi chế độ chạy, ảnh đầu vào, phản hồi dự kiến và mã tác vụ thực tế. Không công khai liên kết có chữ ký. -->

### 2. Kiểm tra kết quả phân vùng và hiệu chỉnh

![Giao diện hiển thị kết quả đã lưu với 13 tệp đã xác minh. Hệ thống AWS đang tạm dừng. Đây không phải lần chạy suy luận mới.](../../../images/5-Workshop/saved-result.png)

*Giao diện hiển thị kết quả đã lưu với 13 tệp đã xác minh. Hệ thống AWS đang tạm dừng. Đây không phải lần chạy suy luận mới.*

![Danh sách trên S3 gồm mặt nạ, ảnh chồng lớp, bản xem trước độ bất định và tệp JSON. Ảnh này không cho biết các tệp có thuộc tác vụ ở trên hay không.](../../../images/5-Workshop/output-files.png)

*Danh sách trên S3 gồm mặt nạ, ảnh chồng lớp, bản xem trước độ bất định và tệp JSON. Ảnh này không cho biết các tệp có thuộc tác vụ ở trên hay không.*

<!-- Đối chiếu mặt nạ, ảnh chồng lớp, bản đồ độ bất định với dự kiến. Bổ sung bản sửa và tệp xuất cho cùng ảnh. -->

### 3. Đối chiếu nhật ký CloudWatch

<!-- Dùng cùng mã thay thế cho một tác vụ trong DynamoDB, S3 và nhật ký. Chỉ kết luận đạt hay không đạt sau lần thử được duyệt. -->
