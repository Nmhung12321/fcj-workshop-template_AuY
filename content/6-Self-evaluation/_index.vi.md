---
title: "Tự đánh giá"
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

# Tự đánh giá theo vai trò Computer Vision

Trong giai đoạn được ghi trong Worklog (13/10/2026 – 31/12/2026), phần việc của Hùng trong **MARSTRIAGE-AI** tập trung vào dữ liệu ảnh AI4MARS, mô hình phân vùng địa hình, đánh giá chất lượng và đầu ra suy luận phục vụ tính độ bất định. Công việc cần phối hợp với Trí về dữ liệu và phương pháp đánh giá, với Long và Khoa về hợp đồng đầu ra và môi trường triển khai.

## Kết quả đạt được

Đã nắm được quy ước bốn lớp Soil, Bedrock, Sand, Big Rock với ID 0–3 và nhãn `255` cần bỏ qua khi tính loss, metric. Phần chuẩn bị dữ liệu chú trọng việc kiểm tra cặp ảnh–mask, giữ đúng manifest train/validation/test và áp dụng phép biến đổi đồng bộ cho ảnh và mask. Đây là nền tảng để kết quả huấn luyện có thể kiểm chứng, thay vì chỉ dựa vào một ảnh mẫu hoặc một chỉ số tổng hợp.

Trên máy cá nhân, đã chạy baseline SmallUNet và DeepLabV3 MobileNetV3, theo dõi loss cùng mIoU, IoU từng lớp và lưu checkpoint tốt nhất theo validation. Worklog ghi best validation mIoU lần lượt **0,4891** trên tập con SmallUNet và **0,7069** cho run DeepLabV3. Hai run dùng manifest khác nhau, nên không xem chênh lệch này là bằng chứng riêng về ưu thế của kiến trúc. Dữ liệu huấn luyện, lịch sử run và trọng số được giữ ngoài Git.

Đã rà soát kết quả nghiên cứu chung của nhóm về E0/E1, gồm mask, xác suất/entropy, hiệu chuẩn và thông tin phiên bản model để chuẩn bị bàn giao cho backend và AWS. Các chỉ số SegFormer-B0 E1 trong tài liệu là **kết quả của nhóm**, không phải phép đo độc lập của cá nhân.

## Mức độ hoàn thành theo vai trò

| Nội dung | Tự đánh giá | Căn cứ |
| --- | --- | --- |
| Hiểu dữ liệu và quy ước nhãn | Tốt | Xác định class mapping, ignore label và kiểm tra ảnh–mask trước khi train. |
| Huấn luyện và theo dõi mô hình | Khá | Có hai run local, checkpoint chọn theo validation; so sánh công bằng trên cùng manifest còn cần hoàn thiện. |
| Đánh giá và diễn giải kết quả | Khá | Theo dõi mIoU, IoU từng lớp và phân biệt kết quả cá nhân với kết quả nhóm, validation với test. |
| Hợp đồng suy luận và phối hợp nhóm | Khá | Đã rà soát đầu ra E0/E1 và yêu cầu bàn giao; chưa xác minh đầy đủ trên môi trường AWS mục tiêu. |
| Mức độ hoàn thành chung | Khá | Hoàn thành phần chuẩn bị và thí nghiệm local, còn các bước kiểm chứng trước triển khai. |

## Hạn chế và hướng cải thiện

Kết quả local chưa đủ để kết luận mô hình nào tốt hơn khi hai run không dùng cùng manifest. Cần chạy so sánh trên cùng split, kiểm tra lỗi điển hình và chú ý lớp Big Rock vốn khó dự đoán hơn. Tập test cần tiếp tục được giữ riêng cho đánh giá cuối cùng, không dùng để chọn hyperparameter.

Phần inference cần được kiểm tra thêm trên ảnh chưa thấy trong train, bao gồm kích thước mask, điểm số từng pixel và khả năng xử lý đầu vào lỗi. Benchmark thời gian, bộ nhớ CPU và tính tương thích với gói E1 trên môi trường triển khai mục tiêu vẫn là việc cần phối hợp với Long/Khoa. Đồng thời cần trao đổi sớm hơn với Trí về split và metric, ghi rõ version, seed, cấu hình và giới hạn của mỗi run để việc bàn giao không phụ thuộc vào giải thích miệng.

## Kết luận

Giai đoạn này giúp hình thành quy trình làm việc có căn cứ cho phần Computer Vision: hiểu dữ liệu trước khi train, chọn checkpoint bằng validation và báo cáo trung thực phạm vi của từng kết quả. Mức tự đánh giá chung là **Khá**. Bước tiếp theo là biến các thí nghiệm local và hợp đồng đầu ra thành kết quả inference, benchmark và tích hợp có thể lặp lại trong môi trường chạy thực tế.

**Tài liệu đối chiếu:** [Worklog](../1-worklog/), [phân công nhóm](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/docs/team.md) và [tổng quan nghiên cứu](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/a2df0815a1fa29bc4d5c0bc010eb24c8bfefb2d3/README.md).
