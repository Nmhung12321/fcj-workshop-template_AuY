---
title: "Chia sẻ, đóng góp ý kiến"
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

## Trải nghiệm với dự án MarsTriage AI

Khi bắt đầu phụ trách phần Computer Vision, một trong những thắc mắc đầu tiên là có cần tự gán nhãn lại ảnh sao Hỏa hay không. Đến khi mở từng cặp ảnh và mask của AI4MARS, vấn đề trở nên cụ thể hơn. Dữ liệu đã có nhãn, nhưng vẫn cần kiểm tra ảnh có khớp với mask hay không và hiểu vì sao một số vùng mang giá trị 255. Nếu tính cả những vùng chưa được gán nhãn này, kết quả đánh giá sẽ thiếu chính xác.

Phần hữu ích nhất là đối chiếu chỉ số với ảnh dự đoán. Trong [bốn ví dụ ở tuần 8](../1-worklog/1.8-week8/), TinyUNet bỏ sót toàn bộ pixel đá lớn. Khi xem ma trận trên cả tập xác thực, có thể thấy 76,2% pixel Big Rock bị nhận nhầm thành Bedrock. Từ đó, việc xem lại ảnh có mục tiêu cụ thể hơn, chẳng hạn kiểm tra ranh giới giữa tảng đá và nền đá xung quanh.

## Khó khăn trong quá trình thực hành

Khi chạy trên MacBook Air M1 bằng VS Code, có lúc các bài kiểm thử trong Terminal đã chạy được nhưng notebook lại báo thiếu PyTorch ngay ở bước đầu tiên. Việc kiểm tra môi trường Python mà từng cửa sổ đang sử dụng là một bước nhỏ nhưng rất dễ bỏ qua khi mới bắt đầu.

Một khó khăn khác là theo dõi quá trình huấn luyện. Ban đầu, màn hình liên tục in loss và phần trăm tiến độ nhưng chưa có mIoU. Thanh tiến độ tính cho cả lượt huấn luyện, còn mIoU trên tập xác thực chỉ có sau khi mô hình chạy xong phần đánh giá của từng epoch. Khi hiểu được thời điểm xuất hiện của từng chỉ số, việc đọc lịch sử huấn luyện và chọn checkpoint dễ hơn nhiều.

## Góp ý cho chương trình First Cloud AI Journey

- **Có một bài thực hành ngắn trước khi chạy trên toàn bộ dữ liệu.** Chỉ cần vài cặp ảnh và mask để kiểm tra môi trường, chạy một epoch, mở tệp kết quả và thử lại với checkpoint vừa lưu. Cách này giúp người mới phát hiện lỗi sớm trên máy cá nhân.
- **Dành thời gian để các thành viên cùng đọc một kết quả.** Với MarsTriage AI, có thể dùng chung một ảnh để đối chiếu nhãn gốc, mask dự đoán và vùng có độ bất định cao. Qua đó, người phụ trách dữ liệu, mô hình và giao diện có thể thống nhất cách hiển thị những vùng chưa có nhãn.
- **Bổ sung một buổi thực hành đưa mô hình từ máy cá nhân lên AWS.** Nội dung mong muốn là dùng cùng một ảnh và checkpoint, đối chiếu kết quả ở hai môi trường rồi đo thời gian suy luận và bộ nhớ CPU. Đây cũng là phần còn cần kiểm chứng trong phạm vi công việc cá nhân.
