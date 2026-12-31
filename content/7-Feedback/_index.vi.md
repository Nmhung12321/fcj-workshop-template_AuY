---
title: "Chia sẻ, đóng góp ý kiến"
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

## Trải nghiệm với dự án MarsTriage AI

Khi mới phụ trách phần Computer Vision, tôi từng thắc mắc liệu có cần tự gán nhãn cho từng ảnh sao Hỏa hay không. Mở vài cặp ảnh và mặt nạ của AI4MARS mới thấy dữ liệu đã có nhãn. Việc cần làm là kiểm tra từng ảnh có khớp với mặt nạ tương ứng và loại các vùng chưa có nhãn, được đánh dấu bằng giá trị `255`, khỏi phép tính khi đánh giá mô hình.

Phần hữu ích nhất là đối chiếu chỉ số với ảnh dự đoán. Trong [bốn ví dụ ở tuần 8](../1-worklog/1.8-week8/), TinyUNet bỏ sót toàn bộ pixel đá lớn. Khi xem ma trận trên cả tập xác thực, có thể thấy 76,2% pixel Big Rock bị nhận nhầm thành Bedrock. Từ đó, việc xem lại ảnh có mục tiêu cụ thể hơn, chẳng hạn kiểm tra ranh giới giữa tảng đá và nền đá xung quanh.

## Khó khăn trong quá trình thực hành

Có lần tôi chạy được các bài kiểm thử trong Terminal của VS Code trên MacBook Air M1, nhưng ngay ô đầu tiên của notebook lại báo thiếu PyTorch. Trải nghiệm này cho thấy vì sao cần kiểm tra môi trường Python mà Terminal và notebook đang dùng trước khi cài thêm thư viện.

Một khó khăn khác là theo dõi quá trình huấn luyện. Ban đầu, màn hình liên tục in loss và phần trăm tiến độ nhưng chưa có mIoU. Thanh tiến độ tính cho cả lượt huấn luyện, còn mIoU trên tập xác thực chỉ có sau khi mô hình chạy xong phần đánh giá của từng epoch. Khi hiểu được thời điểm xuất hiện của từng chỉ số, việc đọc lịch sử huấn luyện và chọn checkpoint dễ hơn nhiều.

## Chia sẻ và đóng góp ý kiến cho chương trình First Cloud AI Journey

Từ trải nghiệm với MarsTriage AI, tôi đề xuất dành một phần buổi thực hành đầu tiên để mỗi nhóm chạy thử mô hình với vài cặp ảnh và mặt nạ. Chỉ cần chạy một epoch, đọc kết quả rồi nạp lại checkpoint vừa lưu. Bài tập ngắn này giúp người mới phát hiện sớm các lỗi môi trường trước khi huấn luyện trên toàn bộ dữ liệu.

**Cùng phân tích một dự đoán.** Nhóm có thể chọn một ảnh mà mô hình nhầm đá lớn với nền đá. Người phụ trách dữ liệu giải thích vùng nào đã có nhãn, người làm mô hình chỉ ra vị trí dự đoán sai, còn người làm giao diện đề xuất cách hiển thị. Qua đó, cả nhóm có thể thống nhất cách phân biệt vùng chưa có nhãn với vùng mô hình dự đoán sai.

**So sánh kết quả trên máy cá nhân và AWS.** Một buổi thực hành dùng cùng ảnh và checkpoint ở cả hai môi trường sẽ giúp người học kiểm tra xem hai mặt nạ dự đoán có khớp nhau hay không. Khi đo hiệu năng, nên ghi riêng thời gian nạp mô hình, thời gian suy luận và mức sử dụng bộ nhớ để dễ xác định bước nào cần cải thiện.
