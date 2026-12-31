---
title: "Tự đánh giá"
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong kỳ thực tập từ 13/10 đến 31/12/2026, tôi phụ trách phần Computer Vision của dự án **MarsTriage AI**. Công việc gồm chuẩn bị dữ liệu AI4MARS, huấn luyện và đánh giá mô hình phân vùng địa hình, sau đó xem xét cách dùng kết quả dự đoán để ước lượng độ bất định. Phần việc này cần sự phối hợp với Trí về dữ liệu và phương pháp đánh giá, với Long và Khoa về định dạng đầu ra và môi trường triển khai.

## Kết quả đạt được

Bốn lớp Soil, Bedrock, Sand và Big Rock lần lượt có mã từ 0 đến 3. Các pixel mang nhãn `255` được bỏ qua khi tính hàm mất mát và các chỉ số đánh giá. Ba bước quan trọng khi chuẩn bị dữ liệu là ghép đúng ảnh với mặt nạ, giữ nguyên cách chia tập huấn luyện, xác thực và kiểm thử, đồng thời áp dụng cùng phép biến đổi hình học cho ảnh và mặt nạ.

Phần theo dõi huấn luyện tập trung vào cách chọn checkpoint theo mIoU trên tập xác thực. Trong kết quả của nhóm, [TinyUNet](../1-worklog/1.5-week5/) đạt 63,68% ở epoch 8 và [DeepLabV3+](../1-worklog/1.7-week7/) đạt 80,56% ở epoch 9. Việc đối chiếu đường học và ma trận nhầm lẫn giúp giải thích vì sao cần xem thêm kết quả của từng lớp, đặc biệt là Big Rock.

Đã rà soát kết quả nghiên cứu chung của nhóm về E0/E1, gồm mask, xác suất/entropy, hiệu chuẩn và thông tin phiên bản model để chuẩn bị bàn giao cho backend và AWS. Các chỉ số SegFormer-B0 E1 trong tài liệu là **kết quả của nhóm**, không phải phép đo độc lập của cá nhân.

## Mức độ hoàn thành theo vai trò

| Nội dung | Tự đánh giá | Căn cứ |
| --- | --- | --- |
| Hiểu dữ liệu và quy ước nhãn | Tốt | Xác định mã lớp, nhãn cần bỏ qua và kiểm tra cặp ảnh–mặt nạ trước khi huấn luyện. |
| Huấn luyện và theo dõi mô hình | Khá | Đối chiếu loss và mIoU theo epoch, giải thích tiêu chí chọn checkpoint. |
| Đánh giá và diễn giải kết quả | Khá | Theo dõi mIoU, IoU từng lớp và phân biệt kết quả cá nhân với kết quả nhóm, tập xác thực với tập kiểm thử. |
| Đầu ra suy luận và phối hợp nhóm | Khá | Rà soát mặt nạ, bản đồ độ bất định và kết quả kiểm tra 13 tệp của nhóm. |
| Mức độ hoàn thành chung | Khá | Đã tổng hợp kết quả phân vùng và các giới hạn còn cần kiểm tra trên AWS. |

## Hạn chế và hướng cải thiện

Trên `test_min3`, IoU Big Rock của SegFormer-B0 E1 đạt 22,88%, thấp hơn mức 47,22% của DeepLabV3+. Hướng cải thiện là phân loại các trường hợp bỏ sót đá lớn và nhầm đá lớn với nền đá trên tập xác thực. Tập kiểm thử tiếp tục được giữ riêng cho đánh giá cuối cùng.

Lần chạy E1.73 của nhóm đã xác nhận tính toàn vẹn của 13 tệp đầu ra. Bước tiếp theo cần phối hợp với Long và Khoa để đo thời gian xử lý trên AWS và kiểm tra cách giao diện hiển thị vùng có độ bất định cao.

## Kết luận

Tôi tự đánh giá kết quả thực tập ở mức **Khá**. Bài học quan trọng nhất là xác định rõ câu hỏi mà mỗi phép đo trả lời. mIoU phản ánh mức độ trùng khớp với nhãn, còn kiểm tra mã băm xác nhận các tệp nhận được đúng với bản kê khai.

**Tài liệu đối chiếu** — [Worklog](../1-worklog/), [GitHub · MarsTriage AI](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/223d8c50004d4fdb76756ee4eecc410f853a0e3f/README.md), [Workshop 5.7](../5-workshop/5.7-system-integration-and-testing/).
