---
title: "Chuẩn bị môi trường và tài nguyên"
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

#### Công cụ và phiên bản

![Amazon ECR liệt kê các phiên bản ảnh container SegFormer theo thẻ.](../../../images/5-Workshop/container-images.png)

*Amazon ECR liệt kê các phiên bản ảnh container SegFormer theo thẻ.*

<!-- Ghi phiên bản mã nguồn, phần mềm cần có, cách cài đặt và thông số có thể công bố. -->

#### Tài nguyên và quyền truy cập AWS

![IAM liệt kê các vai trò riêng cho hàm Lambda và tác vụ ECS.](../../../images/5-Workshop/iam-roles.png)

*IAM liệt kê các vai trò riêng cho hàm Lambda và tác vụ ECS.*

![Nhóm người dùng Cognito có khu vực chính là Châu Á Thái Bình Dương (Sydney).](../../../images/5-Workshop/identity-region.png)

*Nhóm người dùng Cognito có khu vực chính là Châu Á Thái Bình Dương (Sydney).*

![Amazon ECS có ba định nghĩa tác vụ ở trạng thái Active. Trạng thái này không cho biết có tác vụ nào đang chạy.](../../../images/5-Workshop/task-definitions.png)

*Amazon ECS có ba định nghĩa tác vụ ở trạng thái Active. Trạng thái này không cho biết có tác vụ nào đang chạy.*

![Tác vụ xử lý ảnh được cấu hình với 2 vCPU và 4 GiB bộ nhớ.](../../../images/5-Workshop/task-size.png)

*Tác vụ xử lý ảnh được cấu hình với 2 vCPU và 4 GiB bộ nhớ.*

![Các tiền tố trong S3 phân tách ảnh đầu vào, mô hình và kết quả dự đoán.](../../../images/5-Workshop/storage.png)

*Các tiền tố trong S3 phân tách ảnh đầu vào, mô hình và kết quả dự đoán.*

<!-- Xác nhận khu vực, vai trò IAM, mã băm ảnh ECR, quyền gọi API và cơ chế xác thực. -->

#### Kiểm tra môi trường

![Giao diện cục bộ cho phép người dùng chọn ảnh hoặc chạy thử với ảnh mẫu.](../../../images/5-Workshop/local-dashboard.png)

*Giao diện cục bộ cho phép người dùng chọn ảnh hoặc chạy thử với ảnh mẫu.*

<!-- Phân biệt giao diện cục bộ với kết quả đã lưu. Không mô tả ảnh chụp cũ như một lần chạy mới trên AWS. -->
