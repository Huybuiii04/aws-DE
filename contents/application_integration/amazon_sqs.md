# Amazon Simple Queue Service (SQS)

## Note ôn thi DEA-C01

- **Standard** ưu tiên scale, giao ít nhất một lần và thứ tự best effort. **FIFO** giữ thứ tự trong `MessageGroupId` và chống gửi trùng trong cửa sổ deduplication. Consumer vẫn cần idempotent vì message chưa xóa có thể xuất hiện lại.
- **Visibility timeout** tạm ẩn message đang xử lý. Xóa sau khi ghi đích thành công; dùng DLQ và `maxReceiveCount` để cô lập lỗi lặp lại. Long polling giảm lượt nhận rỗng, còn delay queue trì hoãn lúc message xuất hiện lần đầu.
- **Tự kiểm tra.** Worker xử lý 2 phút, cùng message xuất hiện sau 30 giây? Kiểm tra visibility timeout trước. Với Lambda, cấu hình timeout queue theo hướng dẫn event source mapping.

[Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) · [Lambda với SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)

---

Amazon Simple Queue Service (SQS) là dịch vụ xếp hàng tin nhắn được quản lý hoàn toàn cho phép bạn tách rời và mở rộng quy mô các dịch vụ vi mô, hệ thống phân tán và ứng dụng serverless. SQS cung cấp hai loại hàng đợi tin nhắn. Hàng đợi tiêu chuẩn cung cấp thông lượng tối đa, thứ tự giao theo best effort và giao thông điệp ít nhất một lần. Hàng đợi FIFO SQS được thiết kế để đảm bảo rằng các tin nhắn được xử lý chính xác một lần, theo đúng thứ tự chúng được gửi.

## Các loại hàng đợi

### Hàng đợi Standard

- các **hàng đợi tiêu chuẩn** là sản phẩm ban đầu của Amazon SQS và được thiết kế cho các ứng dụng yêu cầu thông lượng cao.
- **Tính năng**:
  - Tự động chia tỷ lệ, hỗ trợ lên tới **15.000 tin nhắn mỗi giây**.
  - Đảm bảo **gửi ít nhất một lần**, nghĩa là tin nhắn có thể được gửi nhiều lần.
  - Tin nhắn có thể đến **không theo thứ tự** (đặt hàng nỗ lực tối đa).
  - Kích thước tin nhắn tối đa: **256 KB**.
  - Khoảng thời gian lưu giữ mặc định là **4 ngày**, có thể kéo dài lên tới **14 ngày**.

### Hàng đợi FIFO

- các **Hàng đợi nhập trước xuất trước (FIFO)** được thiết kế cho các ứng dụng yêu cầu đặt hàng nghiêm ngặt và gửi tin nhắn chính xác một lần.
- **Tính năng**:
  - Đảm bảo tin nhắn được gửi theo đúng thứ tự chúng được gửi.
  - Đảm bảo mỗi tin nhắn được xử lý chính xác một lần.
  - Hỗ trợ lên tới **3.000 tin nhắn mỗi giây** với tính năng phân nhóm hoặc **300 tin nhắn mỗi giây** không phân nhóm.
  - Hàng đợi FIFO phải có tên kết thúc bằng hậu tố `.fifo`. Hậu tố được tính vào
giới hạn tên hàng đợi 80 ký tự. Để xác định xem hàng đợi có phải là FIFO hay không, bạn có thể kiểm tra
tên hàng đợi có kết thúc bằng hậu tố hay không.
  - **Deduplication**: Các thư có cùng ID chống trùng lặp được gửi trong vòng **5 phút** được coi là trùng lặp và không được xử lý lại.

> Lưu ý: Bạn không thể chuyển đổi hàng đợi tiêu chuẩn hiện có thành hàng đợi FIFO. Để thực hiện di chuyển, bạn phải tạo hàng đợi FIFO mới cho ứng dụng của mình hoặc xóa hàng đợi tiêu chuẩn hiện có và tạo lại hàng đợi đó dưới dạng hàng đợi FIFO.

## Ứng dụng tách rời

SQS đóng vai trò là hàng đợi ảo giữa các thành phần ứng dụng, cho phép mỗi thành phần hoạt động độc lập. Ví dụ:

- **Tải lên và xử lý tệp**: Các tệp được tải lên Amazon S3 có thể kích hoạt thông báo được gửi đến hàng đợi SQS. Sau đó, những thông báo này có thể được xử lý bằng chức năng AWS Lambda, tách biệt các hoạt động tải lên khỏi các tác vụ xử lý tiếp theo.
- **Mở rộng quy mô**: Việc tách ứng dụng giúp phân phối workload trên nhiều consumer, cải thiện khả năng chịu lỗi và cho phép mở rộng quy mô theo chiều ngang.

## Thời gian chờ lưu giữ và hiển thị tin nhắn

### Lưu giữ tin nhắn

- Tin nhắn được lưu trữ trong hàng đợi trong khoảng thời gian lưu giữ mặc định là **4 ngày**. Điều này có thể được định cấu hình tối đa **14 ngày**.
- Khả năng lưu giữ đảm bảo rằng các tin nhắn có sẵn để xử lý ngay cả khi ứng dụng tiêu dùng gặp phải thời gian ngừng hoạt động.

### Hết thời gian hiển thị

- **thời gian chờ hiển thị** là khoảng thời gian mà tin nhắn tạm thời bị ẩn khỏi những consumer khác sau khi được nhận.
- Thời gian chờ hiển thị mặc định là **30 giây**, với phạm vi có thể định cấu hình trong khoảng **0 giây** và **12 giờ**.
- Nếu tin nhắn không bị xóa trong khoảng thời gian chờ, nó sẽ có sẵn để những consumer khác xử lý. Điều này ngăn chặn sự trùng lặp tin nhắn và đảm bảo xử lý đáng tin cậy.

## Cơ chế polling

### polling ngắn

- Trả lời ngay lập tức, ngay cả khi không có tin nhắn nào trong hàng đợi.
- Phù hợp nhất cho các ứng dụng yêu cầu phản hồi nhanh nhưng có thể dẫn đến chi phí cao hơn do phản hồi trống.

### polling dài

- Chờ tin nhắn có sẵn hoặc cho đến khi hết thời gian polling.
- Giảm số lượng phản hồi trống, giúp tiết kiệm chi phí hơn cho hàng đợi có lưu lượng truy cập thấp.
- Được định cấu hình bằng tham số `ReceiveMessageWaitTimeSeconds`, với thời gian chờ tối đa là **20 giây**.
- Sử dụng polling dài có thể giảm chi phí sử dụng SQS vì bạn có thể giảm số lượng nhận trống.

## Hàng đợi trễ và bộ hẹn giờ tin nhắn

### Hàng đợi trễ

- Hàng đợi trễ cho phép trì hoãn việc gửi tin nhắn lên tới **15 phút**.
- Hữu ích khi ứng dụng tiêu dùng cần thêm thời gian để chuẩn bị trước khi xử lý tin nhắn.
- Được định cấu hình bằng cài đặt `DelaySeconds` ở cấp độ hàng đợi.

### Bộ hẹn giờ tin nhắn

Bạn có thể sử dụng bộ hẹn giờ tin nhắn để đặt khoảng thời gian tàng hình ban đầu cho tin nhắn được thêm vào
đến một hàng đợi. Vì vậy, nếu bạn gửi tin nhắn có bộ hẹn giờ 60 giây, tin nhắn sẽ không hiển thị với consumer trong 60 giây đầu tiên trong hàng đợi. Độ trễ mặc định (tối thiểu) cho một tin nhắn là 0 giây. Tối đa là 15 phút.

## Chính sách về hàng đợi thư chết (DLQ) và Redrive

- **DHàng đợi thư chết** được sử dụng để tách biệt và xử lý các thư không được xử lý. Tin nhắn được chuyển đến DLQ sau khi vượt quá `MaxReceiveCount` có thể định cấu hình.
- **Lợi ích**:
  - Gỡ lỗi: DLQ giúp xác định các thông báo và sự cố có vấn đề trong quy trình xử lý.
  - Chính sách ổ đĩa lại: Được định cấu hình tại hàng đợi nguồn, chỉ định `MaxReceiveCount` và DLQ để nhắm mục tiêu các tin nhắn bị lỗi. MaxReceiveCount đề cập đến số lần tin nhắn có thể được nhận từ hàng đợi trước khi bị xóa. Khi đạt đến giới hạn, tin nhắn sẽ được gửi đến hàng đợi thư chết. Giá trị tối đa mặc định nhận được là 10.

> Lưu ý: Bạn không thể sử dụng hàng đợi thư chết để trì hoãn việc gửi thư mới đến hàng đợi trong vài giây.
---

## Tính năng bảo mật

### Mã hóa

- **In-Transit**: Tin nhắn được mã hóa bằng endpoint HTTPS.
- **At Rest**: Bật ** Mã hóa phía máy chủ (SSE)** với AWS Key Management Service (KMS) để mã hóa nội dung thư.
- SSE chỉ mã hóa nội dung thư chứ không mã hóa siêu dữ liệu (ví dụ: ID thư, dấu thời gian, thuộc tính).

### Kiểm soát truy cập

- Được quản lý bằng chính sách **IAM** và ** chính sách truy cập hàng đợi**, cho phép kiểm soát chi tiết những ai có thể tương tác với hàng đợi.
- **Private Access**: Khách hàng của AWS có thể truy cập Amazon Simple Queue Service (Amazon SQS) từ Amazon Virtual Private Cloud (Amazon VPC) của họ bằng cách sử dụng endpoint VPC mà không cần sử dụng IP công cộng và không cần truy cập Internet công cộng. endpoint VPC dành cho Amazon SQS được cung cấp bởi AWS PrivateLink, một công nghệ có tính sẵn sàng cao, có thể mở rộng cho phép bạn kết nối riêng VPC của mình với các dịch vụ AWS được hỗ trợ.

## Số liệu tồn đọng cho Auto Scaling

Nếu bạn sử dụng chính sách mở rộng theo dõi mục tiêu trong một Auto Scaling Nhóm của EC2 trường hợp dựa trên một tùy chỉnh Amazon SQS số liệu hàng đợi, bạn có thể sử dụng số liệu hiện có CloudWatch Amazon SQS số liệu như `ApproximateNumberOfMessagesVisible` để theo dõi mục tiêu nhưng bạn vẫn có thể gặp phải sự cố khiến số lượng thư trong hàng đợi có thể không thay đổi tỷ lệ thuận với kích thước của Auto Scaling nhóm xử lý tin nhắn từ hàng đợi. Giải pháp là sử dụng số liệu tồn đọng trên mỗi phiên bản với giá trị mục tiêu là lượng tồn đọng có thể chấp nhận được trên mỗi phiên bản để duy trì. Để tính toán lượng tồn đọng của bạn cho mỗi phiên bản, hãy chia thuộc tính hàng đợi Xấp xỉNumberOfMessages cho số phiên bản ở trạng thái Đang dịch vụ cho Auto Scaling nhóm. Sau đó, đặt giá trị mục tiêu cho số tồn đọng được chấp nhận trên mỗi phiên bản.

- Ví dụ:
  - Nếu một nhóm Auto Scaling có 10 phiên bản EC2 và một hàng đợi có 1.500 tin nhắn thì mỗi phiên bản sẽ xử lý 150 tin nhắn.
  - Nếu mỗi phiên bản mất 0,1 giây cho mỗi tin nhắn thì việc xử lý 150 tin nhắn sẽ mất **15 giây**.
  - Để giảm thời gian xử lý xuống **10 giây**, hãy tăng số lượng phiên bản lên **15**.

## Trường hợp sử dụng

1. **Ứng dụng tách rời**: Ví dụ: xử lý không đồng bộ quá trình xử lý thanh toán trong hệ thống thương mại điện tử.
2. **Bộ đệm ghi vào cơ sở dữ liệu**: Quản lý mức tăng đột biến của dữ liệu đến, chẳng hạn như trong hệ thống bỏ phiếu.
3. **Mở rộng workload**: Tích hợp SQS với Auto Scaling và CloudWatch để thay đổi quy mô tài nguyên một cách linh hoạt dựa trên kích thước hàng đợi.
4. **Prioritization**: Sử dụng các hàng đợi riêng biệt cho các tác vụ có mức độ ưu tiên khác nhau, chẳng hạn như người dùng chuyên nghiệp và người dùng cơ bản trong các ứng dụng xử lý ảnh.

## Tính năng nâng cao

### Hàng đợi tạm thời

- **Hàng đợi tạm thời** được thiết kế cho các trường hợp sử dụng như mẫu tin nhắn phản hồi yêu cầu. Chúng được quản lý bằng ứng dụng và tiết kiệm chi phí.

### Tin nhắn hàng loạt

- Hàng đợi FIFO hỗ trợ phân nhóm, giúp tăng thông lượng lên **3.000 tin nhắn mỗi giây**. Nếu không phân đợt, thông lượng bị giới hạn ở **300 tin nhắn mỗi giây**.

## Thực tiễn tốt nhất

1. **Xóa tin nhắn**: Luôn nhớ rằng các tin nhắn trong hàng đợi SQS sẽ tiếp tục tồn tại ngay cả sau khi phiên bản EC2 đã xử lý nó, cho đến khi bạn xóa tin nhắn đó. Bạn phải đảm bảo rằng bạn xóa tin nhắn sau khi xử lý để ngăn việc nhận và xử lý lại tin nhắn sau khi hết thời gian hiển thị.
2. **Tách hàng đợi**: Sử dụng các hàng đợi khác nhau cho các nhiệm vụ có mức độ ưu tiên hoặc yêu cầu khác nhau.
3. **Ethăm dò hiệu quả**: Chọn tham gia polling dài để giảm thiểu chi phí và tránh phản hồi trống quá mức.
4. **Security**: Triển khai mã hóa và kiểm soát truy cập chi tiết để bảo vệ dữ liệu nhạy cảm.

## So sánh SQS và Kinesis Data Streams

| Tính năng                        | Amazon SQS                                  | Luồng Amazon Kinesis                     |
|--------------------------------|---------------------------------------------|--------------------------------------------|
| **Trường hợp sử dụng**                   | Tách rời và mở rộng quy mô các dịch vụ vi mô, hệ thống phân tán hoặc ứng dụng serverless. | Truyền phát và phân tích dữ liệu theo thời gian thực. |
| **Sắp xếp tin nhắn**           | Hàng đợi FIFO đảm bảo việc đặt hàng; Hàng đợi tiêu chuẩn thì không. | Duy trì trật tự nghiêm ngặt của hồ sơ.         |
| **Gửi tin nhắn**           | Ít nhất một lần (Tiêu chuẩn), chính xác một lần (FIFO). | giao thông điệp chính xác một lần cho các ứng dụng tiêu dùng. |
| **Thời gian lưu giữ**           | 4 ngày (mặc định), có thể cấu hình lên tới 14 ngày. | 24 giờ (mặc định), có thể định cấu hình lên tới 365 ngày. |
| **Kích thước tin nhắn tối đa**           | 256 KB mỗi tin nhắn.                         | Tối đa 1 MB cho mỗi bản ghi.                     |
| **Xử lý tin nhắn**         | Dựa trên polling; consumer truy xuất tin nhắn. | Truyền phát thời gian thực qua shard.            |
| **Đồng thời**                | Quy mô theo chiều ngang của consumer; xử lý hàng ngàn tin nhắn mỗi giây. | Mỗi shard hỗ trợ đầu vào 1 MB/s và đầu ra 2 MB/s. |
| **Sử dụng hàng đợi thư chết**  | Hỗ trợ hàng đợi thư chết cho các tin nhắn không thành công. | Không hỗ trợ trực tiếp cho DLQ; lỗi được xử lý trong logic ứng dụng. |
| **Độ trễ**                    | Độ trễ thấp (<10 ms đối với Tiêu chuẩn).          | Độ trễ mili giây cho dữ liệu thời gian thực.    |
| **Tính bền bỉ của dữ liệu**           | Giới hạn trong thời gian lưu giữ.                | dữ liệu streaming được lưu trữ để phát lại trong thời gian lưu giữ. |
| **Khả năng mở rộng**                | Được quản lý hoàn toàn, tự động chia tỷ lệ.        | Yêu cầu quản lý shard thủ công để mở rộng quy mô. |
| **Tích hợp với các dịch vụ AWS** | Dễ dàng tích hợp với Lambda, EC2, Auto Scaling và S3. | Được tích hợp với Lambda, các công cụ phân tích (ví dụ: Kinesis Data Analytics) và S3. |
| **Bảo mật**                   | Hỗ trợ HTTPS khi chuyển tiếp và mã hóa KMS cho nội dung thư. | Hỗ trợ HTTPS khi truyền, mã hóa KMS và các chính sách IAM chi tiết. |
| **Mô hình chi phí**                 | Trả tiền cho mỗi yêu cầu và truyền dữ liệu.          | Trả tiền theo giờ shard và thông lượng dữ liệu.    |
| **Các trường hợp sử dụng phổ biến**           | Hàng đợi công việc, xử lý không đồng bộ, tách các thành phần ứng dụng. | Truyền trực tuyến nhật ký, số liệu, dữ liệu IoT và phân tích trong thời gian thực. |
