---
title: "Từ Coding Agent đến Software Factory"
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Từ Coding Agent đến Software Factory

- **Tên sự kiện:** From Coding Agents towards the Software Factory
- **Thời gian:** 19/12/2026
- **Địa điểm:** AWS Việt Nam thành phố Hồ Chí Minh
- **Diễn giả:** Mr. Anurag (Anu), CEO DurrowJones; Mr. Nguyễn Hoài Nhân, AI Engineering Lead.
- **Vai trò:** Người tham dự.

## Nội dung sự kiện

Workshop đặt ra câu hỏi về vai trò của kỹ sư khi coding agent có thể viết phần lớn mã nguồn. Nội dung đầu tiên cho thấy tốc độ sinh code đã vượt quá khả năng kiểm tra thủ công, khiến nút thắt chuyển sang **độ tin cậy, kiểm chứng và quản trị**. Thay vì chỉ viết prompt, kỹ sư cần thiết kế môi trường làm việc cho agent: cung cấp đúng ngữ cảnh, quy định rõ mục tiêu và xây dựng vòng lặp *Goal – Act – Observe – Adjust – Stop*. Các thành phần như `CLAUDE.md`, Skills, MCP, Hooks và quy tắc quản trị được giới thiệu như một phần của lớp điều phối bên ngoài agent.

Buổi chia sẻ nêu năm sự đánh đổi khi áp dụng AI vào phát triển phần mềm: tốc độ và chất lượng, tự chủ và kiểm soát, sinh code và kiểm chứng, sức mạnh và an toàn, năng suất và cơ hội học hỏi. Không có mức cân bằng phù hợp cho mọi dự án. Đáng chú ý, nếu chấp nhận kết quả của AI mà ngừng đặt câu hỏi, nhóm có thể tích lũy nợ hiểu biết về hệ thống và bỏ sót sai lệch so với ý định ban đầu.

Ở phần **software factory**, quy trình được mô tả từ tiếp nhận yêu cầu, phân loại, lập kế hoạch, viết test, xây dựng, review, UAT đến phát hành và vận hành. Agent làm việc trong môi trường cô lập; bước kiểm chứng diễn ra trước khi con người duyệt ở các cổng quan trọng. Recap nêu StrongDM như một ví dụ đặt con người ở vai trò viết đặc tả và kịch bản kiểm tra, còn DurrowJones bổ sung yêu cầu phía nghiệp vụ phê duyệt. Trong mô hình được trình bày, năm cổng duyệt thuộc về product owner, architect, developer, product owner ở bước UAT và release manager. Mức tự chủ của agent cần phụ thuộc vào rủi ro và đặc thù sản phẩm, đồng thời chỉ nên tăng khi kết quả đã đủ đáng tin cậy.

Phần cuối nhấn mạnh ba năng lực của kỹ sư: **tư duy hệ thống, phán đoán kỹ thuật và làm chủ hệ thống**. Ví dụ về hoàn tiền một phần đơn hàng cho thấy 12 test chạy xanh vẫn chưa chứng minh đủ bốn tiêu chí chấp nhận; riêng khoản giảm giá có thể làm số tiền hoàn khác với phép tính ban đầu. Quyết định thiết kế, kết quả kiểm tra và hướng dẫn vận hành cần được ghi lại bằng ADR, decision log hoặc runbook để nhóm khác có thể hiểu và tiếp quản hệ thống.

## Bài học áp dụng cho MarsTriage AI

Đối với phần Computer Vision của **MarsTriage AI**, coding agent có thể hỗ trợ viết loader, vòng huấn luyện hoặc mã suy luận, nhưng kết quả vẫn cần được đối chiếu với hợp đồng dữ liệu và bài toán phân vùng địa hình. Việc kiểm tra nhãn, tách train/validation/test, đo mIoU và IoU từng lớp, kiểm thử đầu ra inference trên ảnh chưa thấy, cũng như ghi lại phiên bản checkpoint là các bước giúp kết quả có thể kiểm chứng. Test set cần được giữ cho đánh giá cuối cùng, không dùng để chọn hyperparameter.

Workshop cũng củng cố nhu cầu bàn giao rõ ràng cho nhóm backend và AWS: schema đầu ra, cấu hình model, cách chạy, giới hạn đã biết và tài liệu xử lý lỗi. Giá trị của kỹ sư không chỉ nằm ở số dòng code được viết, mà ở khả năng xác định đúng mục tiêu, phát hiện điểm chưa được chứng minh và chịu trách nhiệm với kết quả triển khai.

## Hình ảnh sự kiện

<figure style="max-width:800px;margin:1.5rem auto;text-align:center">
  <img src="../../../images/event3-software-factory.png" alt="Ảnh nhóm tại workshop “From Coding Agents towards the Software Factory” ở AWS" width="2560" height="1920" loading="lazy" style="display:block;width:100%;height:auto;margin:0 auto">
  <figcaption>Ảnh nhóm tại workshop “From Coding Agents towards the Software Factory” ở AWS</figcaption>
</figure>
