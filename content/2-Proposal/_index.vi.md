---
title: "Bản đề xuất"
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# MarsTriage AI
## Phân vùng địa hình sao Hỏa có xét đến độ bất định trên AWS

![Ảnh minh họa địa hình sao Hỏa](../../images/2-Proposal/mars-triage-terrain.jpg)

*Nguồn ảnh: NASA/JPL-Caltech — Martian Terrain as Viewed in AI4Mars.*

### 1. Tóm tắt điều hành

Nếu chỉ có thời gian kiểm tra 20 trong 100 ảnh do xe tự hành gửi về, **người đánh giá nên xem ảnh nào trước?** MarsTriage AI đề xuất một giao diện phân vùng địa hình, chỉ ra những vùng mô hình còn phân vân và ưu tiên các ảnh có khả năng chứa lỗi. Người đánh giá có thể đối chiếu với ảnh gốc và lưu phần chỉnh sửa mà vẫn giữ nguyên dự đoán ban đầu.

Nhóm đã chạy mô hình trên CPU và thử quy trình hiệu chỉnh tại máy cá nhân. Trong 690 ảnh dùng để đánh giá ở giai đoạn phát triển, quy tắc sàng lọc chọn 145 ảnh, trong đó có 44,53% tổng số ảnh có tỷ lệ lỗi cao. Bước tiếp theo là đo số lỗi mà người đánh giá thực sự sửa được và chi phí cho mỗi tác vụ hoàn tất. **Nhóm vẫn tạm dừng chạy E1 trên AWS.** Kiến trúc dưới đây là phương án đề xuất, chưa phải biên bản nghiệm thu hệ thống.

### 2. Phát biểu vấn đề

#### Vấn đề hiện tại

Mô hình gán một lớp địa hình cho từng điểm ảnh. Chẳng hạn, mô hình có thể nhầm một mảng đá nền với một tảng đá lớn. Đường biên trên ảnh phân vùng có thể trông rất rõ dù mô hình chưa chắc chắn. Ngược lại, mô hình cũng có thể dự đoán sai với độ tin cậy cao. Kiểm tra toàn bộ ảnh tốn thời gian, còn bỏ qua mọi ảnh không bị gắn cờ sẽ khiến một số lỗi lọt qua.

#### Giải pháp

Mô hình dự đoán bốn lớp trong bộ dữ liệu AI4MARS của NASA: đất, đá nền, cát và đá lớn. Giao diện hiển thị mặt nạ phân vùng, ảnh chồng lớp và bản đồ độ bất định. Người đánh giá có thể kiểm tra vùng được đánh dấu, sửa nhãn và xuất bản hiệu chỉnh. Mỗi bản hiệu chỉnh đều liên kết với ảnh đầu vào, dự đoán ban đầu và phiên bản mô hình.

**Câu hỏi nghiên cứu:** với cùng số ảnh cần kiểm tra, việc ưu tiên theo độ bất định giúp người đánh giá sửa thêm bao nhiêu lỗi so với chọn ảnh ngẫu nhiên?

#### Lợi ích và tỷ suất hoàn vốn (ROI)

Nhóm sẽ lập hai danh sách có cùng số ảnh từ tập dữ liệu dành riêng cho đánh giá. Người đánh giá ghi lại thời gian xử lý và số lỗi trước, sau khi sửa. Nhóm sẽ báo cáo số điểm ảnh sửa đúng trên mỗi giờ làm việc và chi phí AWS cho mỗi tác vụ hoàn tất. Để tính tỷ suất hoàn vốn, cần có số giờ thực tế tiết kiệm được, đơn giá nhân công và hóa đơn vận hành. Kết quả hiện có chỉ cho phép đánh giá cách ưu tiên ảnh.

### 3. Kiến trúc giải pháp

Trình duyệt gửi yêu cầu tạo tác vụ qua API rồi tải ảnh trực tiếp lên S3. Nhờ đó, trình duyệt không phải duy trì kết nối HTTP trong suốt quá trình suy luận. Sau khi tải ảnh lên, người dùng có thể đóng trang và quay lại tra cứu bằng mã tác vụ.

**Kiến trúc AWS đề xuất**

![Kiến trúc AWS: API Gateway và Lambda quản lý tác vụ trong DynamoDB. ECS xử lý ảnh từ S3 qua hàng đợi SQS.](../../images/2-Proposal/mars-triage-aws-architecture.webp)

[Xem sơ đồ kiến trúc ở kích thước gốc](../../images/2-Proposal/mars-triage-aws-architecture.webp)

Nhánh trên xử lý yêu cầu và trạng thái tác vụ. Nhánh giữa thể hiện nơi lưu ảnh, hàng đợi và tiến trình suy luận. Nhánh dưới mô tả cách nhóm phát hành ảnh container và theo dõi hệ thống.

#### Quy trình hoạt động end-to-end

![Trình duyệt tạo tác vụ và tải ảnh lên S3. Tiến trình ECS xử lý ảnh, cập nhật DynamoDB và lưu kết quả để người dùng tải về.](../../images/2-Proposal/mars-triage-end-to-end-workflow.webp)

[Xem sơ đồ quy trình ở kích thước gốc](../../images/2-Proposal/mars-triage-end-to-end-workflow.webp)

*Chú thích: ô “Work queue” trong hình ghi Amazon S3 nhưng dịch vụ hàng đợi là Amazon SQS. Hai bucket đầu vào và kết quả dùng Amazon S3.*

1. **Tạo tác vụ.** Người dùng đăng nhập qua Amazon Cognito. API Gateway chuyển yêu cầu đến Lambda. Hàm này lưu chủ sở hữu và mã tác vụ vào DynamoDB rồi trả về liên kết tải lên có chữ ký, hiệu lực ngắn.
2. **Tải ảnh lên.** Trình duyệt ghi ảnh vào đúng vị trí đã cấp trên S3. Theo sơ đồ, sự kiện tạo đối tượng trên S3 gửi thông báo đến SQS. Thông báo chứa thông tin để tìm ảnh, không chứa dữ liệu ảnh.
3. **Xử lý ảnh.** Tiến trình ECS chạy trên AWS Fargate nhận thông báo, kiểm tra mã tác vụ và phiên bản ảnh, nhận quyền xử lý rồi đọc ảnh từ S3. Mô hình phân vùng địa hình và tính điểm để quyết định có cần kiểm tra hay không.
4. **Lưu kết quả.** Tiến trình ghi mặt nạ, ảnh chồng lớp và bản đồ độ bất định vào bucket kết quả. Sau khi lưu đường dẫn, phiên bản mô hình, điểm số và trạng thái vào DynamoDB, tiến trình mới xóa thông báo khỏi hàng đợi.
5. **Xem và hiệu chỉnh.** Giao diện truy vấn trạng thái qua API. Lambda kiểm tra quyền sở hữu trước khi cấp liên kết tải xuống tạm thời. Người đánh giá xem kết quả và lưu bản hiệu chỉnh riêng.

**Thành phần nào khởi động quy trình xử lý?** Sơ đồ thể hiện thông báo từ S3. Trong [thiết kế của kho mã nguồn](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/138f6c4eb5f924b21b18bf706b643e0023e37bc3/README.md#system-architecture), hàm điều phối đọc trạng thái tác vụ rồi gửi thông báo đến SQS. Trước khi cho phép chạy mô hình, nhóm triển khai cần chọn và kiểm thử một nơi gửi thông báo cho mỗi lượt tải lên. Nếu bật cả hai mà không có cơ chế phối hợp, một tác vụ có thể được đưa vào hàng đợi hai lần.

Sơ đồ tách riêng hai bucket đầu vào và kết quả. Ảnh chụp S3 cho thấy hai thư mục `inputs/` và `predictions/` trong cùng một bucket. Nếu dùng chung bucket, chỉ nhận thông báo tạo đối tượng thuộc tiền tố `inputs/` để việc ghi kết quả không khởi động tác vụ mới.

#### Các dịch vụ AWS sử dụng

| Thành phần | Chức năng |
|---|---|
| Cognito, API Gateway và Lambda | Xác thực người dùng, kiểm tra quyền sở hữu và cấp liên kết có chữ ký. |
| DynamoDB | Lưu trạng thái, phiên bản ảnh, vị trí tệp kết quả và lịch sử đánh giá theo mã tác vụ. |
| Amazon S3 | Lưu riêng ảnh đầu vào và kết quả trong các bucket không công khai. Tách bản hiệu chỉnh khỏi dự đoán gốc. |
| Amazon SQS | Giữ thông báo chờ xử lý và chuyển thông báo lỗi nhiều lần sang hàng đợi riêng. |
| Amazon ECS, Fargate và VPC | Chạy container suy luận trong mạng con riêng, có đường kết nối đến các dịch vụ cần thiết. |
| GitHub Actions và Amazon ECR | Kiểm thử mã nguồn, tạo ảnh container và xác định bản đã duyệt theo mã băm. |
| CloudWatch | Tra cứu nhật ký theo mã tác vụ, theo dõi thời gian chờ, lỗi và thời gian xử lý. |

#### Thiết kế thành phần theo AWS Well-Architected

- **Phân quyền:** chặn truy cập công khai vào hai bucket. Chỉ cấp cho tiến trình xử lý quyền cần thiết trên tệp, hàng đợi và bản ghi tác vụ. Thử dùng tài khoản thứ hai để xác nhận không thể tải kết quả của người khác.
- **Khôi phục:** dùng cập nhật có điều kiện trong DynamoDB để nhận tác vụ. Nếu tiến trình dừng giữa chừng, tiến trình khác có thể tiếp nhận sau khi quyền xử lý hết hạn. Thông báo trùng không được ghi đè kết quả đã hoàn tất.
- **Vận hành:** lưu mã băm ảnh container và phiên bản mô hình cho từng lần chạy. Cảnh báo khi tác vụ chờ quá lâu, kiểm tra nguyên nhân trước khi xử lý lại và giữ phiên bản trước để có thể khôi phục.

### 4. Triển khai kỹ thuật

#### Các giai đoạn triển khai

1. **Chuẩn bị dữ liệu.** Chia dữ liệu theo địa điểm và chặng di chuyển của xe tự hành. Kiểm tra ảnh trùng giữa các tập và bỏ qua điểm ảnh không có nhãn khi chấm điểm.
2. **Chọn mô hình.** So sánh các mô hình trên tập xác thực. Tính mIoU bằng cách lấy trung bình tỷ lệ diện tích giao trên diện tích hợp giữa vùng dự đoán và vùng tham chiếu của từng lớp. Báo cáo riêng kết quả của lớp đá lớn.
3. **Đặt quy tắc sàng lọc.** Lấy trung bình 10% giá trị entropy chuẩn hóa cao nhất trên toàn bộ đầu ra trước khi hiệu chỉnh, kể cả vùng đệm. Gắn cờ nếu điểm đạt từ `0.5229944672944172` trở lên. Giữ nguyên quy tắc này khi đánh giá, tách biệt với độ tin cậy đã hiệu chỉnh theo nhiệt độ.
4. **Kiểm tra tại máy cá nhân.** Chạy mô hình trên CPU, so sánh mặt nạ, ảnh chồng lớp và bản đồ độ bất định với kết quả tham chiếu. Lưu bản hiệu chỉnh và xác nhận dự đoán gốc không thay đổi.
5. **Kiểm tra trên AWS sau khi được duyệt.** Theo dõi một ảnh từ lúc tải lên đến khi tải kết quả. Đối chiếu mã tác vụ giữa giao diện, DynamoDB, S3 và CloudWatch. Kiểm thử thêm tệp sai định dạng, thông báo trùng và tiến trình bị ngắt.

#### Yêu cầu kỹ thuật

Mô hình được chọn là **SegFormer-B0 E1**, với đầu vào 256 × 256 điểm ảnh. Nhóm dự kiến đóng gói mô hình và thư viện trong container ARM64 có phiên bản, dùng Terraform để rà soát các thay đổi hạ tầng tại Sydney (`ap-southeast-2`). Không đưa tệp mô hình riêng hoặc thông tin xác thực vào Git. Trước khi nghiệm thu, cần kiểm tra kết nối từ tiến trình suy luận đến hàng đợi, kho lưu trữ, kho ảnh container và hệ thống ghi nhật ký.

**Phạm vi bằng chứng:** giao diện trong tài liệu hiển thị kết quả đã lưu từ Sydney. Ảnh chụp cấu hình AWS cho thấy một hàm Lambda có giới hạn chạy đồng thời bằng 0. Các ảnh này chưa chứng minh E1 vừa chạy thành công trên AWS. [Ghi chú về điều kiện triển khai](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/138f6c4eb5f924b21b18bf706b643e0023e37bc3/README.md#deployment-readiness) nêu các kiểm tra còn lại về quyền dùng khóa mã hóa, thao tác ghi bị trễ và khả năng khôi phục.

### 5. Lộ trình và cột mốc

Mỗi mốc trong kế hoạch ban đầu có một đầu ra cụ thể. Các ngày dưới đây không phải ngày nghiệm thu thực tế.

| Thời gian dự kiến năm 2026 | Hạng mục | Bằng chứng cần có |
|---|---|---|
| 06–12/11 | Dữ liệu và thiết kế | Cách chia dữ liệu, phạm vi và sơ đồ kiến trúc |
| 13–22/11 | Mô hình và quy tắc sàng lọc | Kết quả xác thực và ngưỡng đã chốt |
| 23/11–02/12 | Tích hợp AWS | Dấu vết của một tác vụ từ lúc tải ảnh đến khi lưu kết quả |
| 03–09/12 | Giao diện và kiểm thử | Bản hiệu chỉnh đã xuất, kết quả thử lại và thời gian xử lý |
| 10–15/12 | Trình diễn và bàn giao | Bản chạy thử có thể tái hiện, bảng chi phí và biên bản dọn dẹp |

Nhóm học máy phụ trách mô hình và đánh giá. Người triển khai AWS xác nhận cấu hình và thu thập bằng chứng vận hành. Nhóm giao diện kiểm tra thao tác trên trình duyệt. Trưởng nhóm rà soát kết quả trước khi cho phép thử nghiệm trên AWS.

### 6. Ước tính ngân sách

[Mô phỏng chi phí của dự án](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/138f6c4eb5f924b21b18bf706b643e0023e37bc3/README.md#local-performance-and-cost) giả định **1.000 tác vụ mỗi ngày trong 30 ngày**, lưu dữ liệu trong 30 ngày và chạy một tác vụ Fargate cho mỗi ảnh với 2 vCPU và 4 GiB bộ nhớ. Mô phỏng dùng đơn giá minh họa cho khu vực Sydney. Thời gian khởi động, xử lý và kết thúc tác vụ ảnh hưởng trực tiếp đến chi phí.

| Thời gian tồn tại của tác vụ | Tổng số giờ tác vụ mỗi tháng | Chi phí ước tính một phần (USD/tháng) |
|---|---:|---:|
| 60 giây | 500 | 54,10 |
| 120 giây | 1.000 | 103,10 |
| 300 giây | 2.500 | 250,10 |

Ở mức 120 giây, 30.000 lượt xử lý tương ứng với 1.000 giờ tác vụ. Mô phỏng tính chi phí xử lý cùng một số khoản lưu trữ, yêu cầu, hàng đợi, API, cơ sở dữ liệu, thực thi hàm và tiếp nhận nhật ký. Các khoản chưa tính gồm hạ tầng mạng, truyền dữ liệu, lưu ảnh container, xác thực, truy vấn hàng đợi khi không có việc và lưu nhật ký dài hạn. Đây là số liệu mô phỏng, chưa phải hóa đơn hay báo giá đã xác minh theo khu vực.

Trước khi chạy thử, nhóm cần kiểm tra đơn giá trên [AWS Pricing Calculator](https://calculator.aws/), xác nhận người nhận cảnh báo ngân sách và giới hạn số ảnh thử nghiệm. Sau đó, dùng thời gian chạy và hóa đơn thực tế để tính chi phí cho mỗi tác vụ thành công, kể cả các lần thử lại.

### 7. Đánh giá rủi ro

| Rủi ro | Cách phát hiện và xử lý |
|---|---|
| Mô hình dự đoán sai với độ tin cậy cao | Kiểm tra ngẫu nhiên các ảnh không bị gắn cờ và thống kê lỗi theo từng lớp địa hình. |
| Kết quả bị trùng hoặc thiếu | Gửi lại thông báo và ngắt tiến trình thử nghiệm. Đối chiếu để mỗi phiên bản ảnh chỉ có một bộ kết quả hoàn chỉnh. |
| Người khác xem được kết quả | Thử bằng tài khoản thứ hai. Từ chối yêu cầu trái phép trước khi cấp liên kết. |
| Kết quả trên AWS khác kết quả tại máy cá nhân | So sánh cùng ảnh đầu vào, mã băm mô hình và các tệp đầu ra. Làm rõ sai khác trước khi nghiệm thu. |
| Tài nguyên tiếp tục phát sinh phí | Kiểm tra tác vụ đang chạy, các phiên bản tệp, nhật ký và tài nguyên mạng. Đối chiếu chi phí sau khi dọn dẹp. |

Nếu chưa được duyệt chạy trên AWS, nhóm có thể trình diễn tại máy cá nhân và ghi rõ đâu là kết quả đám mây đã lưu. Bản trình diễn cục bộ không thay thế được phép thử trên AWS.

### 8. Kết quả kỳ vọng

#### Cải tiến kỹ thuật

**Mốc so sánh mô hình.** E1 đạt mIoU 83,11% trên tập xác thực, nhỉnh hơn E0 ở mức 83,04%. Trên tập kiểm thử chính (`test_min3`), E1 đạt 76,97%, còn DeepLabV3+ đạt 83,35%. Riêng lớp đá lớn, IoU của E1 là 22,88%. Nhóm giữ E1 cho thí nghiệm sàng lọc theo quy tắc chọn mô hình trên tập xác thực và báo cáo cả kết quả tốt hơn của DeepLabV3+ trên tập kiểm thử.

**Khối lượng đánh giá.** Quy tắc sàng lọc chọn 145 trong 690 ảnh (21,01%). Nhóm ảnh này chứa 44,53% số ảnh có từ 5% điểm ảnh hợp lệ bị dự đoán sai và 80,92% tổng số điểm ảnh bị gán nhầm thành đá lớn. Hơn một nửa số ảnh có tỷ lệ lỗi cao vẫn nằm ngoài danh sách. Các tỷ lệ này cho biết người đánh giá có thể nhìn thấy những lỗi nào, chưa cho biết họ đã sửa được bao nhiêu lỗi.

**Điều kiện nghiệm thu trên AWS.** Nhóm phải đối chiếu được một lượt tải ảnh hợp lệ với bản ghi tác vụ, nhật ký xử lý, tệp kết quả tải xuống và bản hiệu chỉnh lưu riêng. Biên bản cần ghi cả kết quả kiểm thử lỗi, thời gian xử lý, chi phí và tài nguyên còn lại.

#### Giá trị dài hạn

Việc giữ riêng dự đoán, bản hiệu chỉnh và nhãn tham chiếu cho phép nhóm đo mức cải thiện khi dành cùng thời lượng kiểm tra. Nhóm có thể thử ngưỡng khác hoặc thay mô hình mà vẫn giữ được lịch sử đánh giá. Nguyên mẫu phục vụ nghiên cứu ảnh xe tự hành, không dùng để điều khiển xe tự động.

**Nguồn:** [Dự án và kết quả đánh giá](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/138f6c4eb5f924b21b18bf706b643e0023e37bc3/README.md#research-results) · [Thông báo sự kiện S3 và đích nhận](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-how-to-event-types-and-destinations.html) · [Thông tin mô hình](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/138f6c4eb5f924b21b18bf706b643e0023e37bc3/services/research_v1/inference/bundle/MODEL_CARD.md) · [NASA AI4MARS](https://data.nasa.gov/dataset/ai4mars-a-dataset-for-terrain-aware-autonomous-driving-on-mars).
