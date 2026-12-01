# Amazon Simple Notification Service (SNS)

## Note ôn thi DEA-C01

- **SNS là pub/sub**. Publish vào topic, mỗi subscription phù hợp nhận một bản sao. Dùng subscription filter để chuyển event theo thuộc tính hoặc message body.
- **Fan-out**: SNS gửi vào nhiều queue SQS để nhóm xử lý độc lập và có backlog riêng. Dùng FIFO topic với FIFO queue nếu cần thứ tự theo message group và cơ chế deduplication trong đường nhận hỗ trợ.
- **Tự kiểm tra.** File tải lên cần được hai nhóm xử lý độc lập? S3 phát notification tới SNS Standard, rồi SNS fan-out tới hai SQS queue Standard.

[Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)

---

Amazon Simple Notification Service (SNS) là dịch vụ thông báo và nhắn tin **xuất bản/đăng ký (pub/sub)** được quản lý hoàn toàn. Nó cho phép tách rời các vi dịch vụ, hệ thống phân tán và ứng dụng serverless. SNS có khả năng mở rộng cao, cho phép gửi tin nhắn một cách hiệu quả đến nhiều người đăng ký hoặc kích hoạt hành động trên nhiều hệ thống khác nhau.

## Tính năng chính của Amazon SNS

### Mô hình xuất bản/đăng ký

- Tin nhắn được xuất bản lên **topics**, hoạt động như một kênh trung tâm để nhận thông báo.
- Nhiều **người đăng ký** có thể nhận các tin nhắn được xuất bản theo một chủ đề, khiến nó trở thành một giải pháp mạnh mẽ để phát các bản cập nhật hoặc kích hoạt nhiều hành động cùng một lúc.
- Các thuê bao được hỗ trợ bao gồm:
  - Máy chủ web thông qua HTTP/HTTPS.
  - Địa chỉ email để thông báo qua email.
  - Tin nhắn văn bản SMS.
  - Hàng đợi Amazon SQS để xếp hàng tin nhắn.
  - AWS Lambda có chức năng kích hoạt quá trình xử lý serverless.

### Gửi tin nhắn rộng

- **Fan-Out Pattern**: Khi một tin nhắn được xuất bản lên một chủ đề SNS, nó có thể đồng thời kích hoạt nhiều hành động trên hệ thống phân tán của bạn hoặc thông báo cho nhiều người đăng ký, giúp quá trình này trở nên hiệu quả và đơn giản.
- **Versatility**: SNS hỗ trợ nhiều loại endpoint, đảm bảo tích hợp với các hệ thống đa dạng.

### Khả năng lọc

- Lọc dựa trên thuộc tính cho phép người đăng ký **chỉ nhận các tin nhắn có liên quan**.
- Giảm lưu lượng mạng không cần thiết và chi phí xử lý.

## Cách sử dụng và khả năng

### Quản lý chủ đề

1. **Tạo chủ đề**:
   - Một kênh trung tâm mà các nhà xuất bản gửi tin nhắn.
2. **Tạo đăng ký**:
   - Đính kèm người đăng ký (ví dụ: Lambda, email, SMS) vào chủ đề.
3. **Xuất bản tin nhắn**:
   - Gửi tin nhắn đến chủ đề, sau đó phân phối chúng cho tất cả người đăng ký.

### Xuất bản trực tiếp cho ứng dụng dành cho thiết bị di động

- SNS hỗ trợ thông báo đẩy trực tiếp cho các ứng dụng di động thông qua các endpoint của nền tảng.
  - Tương thích với:
    - **Google GCM** (Nhắn tin qua đám mây của Google).
    - **Apple APNS** (Dịch vụ thông báo đẩy của Apple).
    - **Amazon ADM** (Nhắn tin trên thiết bị Amazon).
- Quy trình làm việc:
  1. Tạo một ứng dụng nền tảng.
  2. Đăng ký endpoint nền tảng.
  3. Xuất bản tin nhắn tới các endpoint này để nhận thông báo trên thiết bị di động.

### Thông báo sự kiện S3

- Amazon S3 có thể gửi **thông báo sự kiện** đến các chủ đề SNS (ví dụ: khi một tệp được tải lên).
- Lưu ý: S3 không thể ghi dữ liệu trực tiếp vào SNS; nó phải sử dụng thông báo sự kiện để gửi tin nhắn một cách gián tiếp.

## Tích hợp với Amazon SQS

- **SNS và SQS** được tích hợp chặt chẽ, cung cấp kiến trúc tách rời:
  - SNS có thể xuất bản tin nhắn lên nhiều hàng đợi **SQS**.
  - Mỗi thuê bao hàng đợi SQS có thể xử lý tin nhắn một cách độc lập.
  - Thiết lập này đảm bảo:
    - **Dữ trì dữ liệu**: Tin nhắn vẫn ở trong hàng đợi SQS cho đến khi được xử lý.
    - **Retries**: SQS xử lý các lần thử lại khi xử lý tin nhắn không thành công.
    - **DXử lý bị trì hoãn**: Khả năng trì hoãn việc gửi tin nhắn khi cần thiết.
  - Người đăng ký SQS có thể được thêm hoặc xóa linh hoạt theo thời gian.
- **Chính sách truy cập**:
  - Đảm bảo của bạn SQS hàng đợi **chính sách truy cập** cho phép SNS để gửi tin nhắn.

## thông lượng và khả năng mở rộng cao

- **Đăng ký và chủ đề**:
  - Hỗ trợ lên tới **12.500.000 lượt đăng ký cho mỗi chủ đề**.
  - Cho phép **100.000 chủ đề trên mỗi tài khoản**.
- **thông lượng tin nhắn**:
  - Các chủ đề SNS cung cấp thông lượng cao, có khả năng xử lý hàng triệu tin nhắn mỗi giây.
  - SNS có thể hỗ trợ cả hàng đợi SQS Standard và FIFO với tư cách là người đăng ký.

## Tính năng FIFO trong SNS

- SNS hỗ trợ các chủ đề **FIFO (Vào trước ra trước)**, cho phép:
  - **Sắp xếp tin nhắn**:
    - Các tin nhắn có cùng **Z Nhóm tin nhắn ID** được gửi theo thứ tự.
  - **Dedupplication**:
    - Tránh gửi tin nhắn trùng lặp bằng cách sử dụng:
      - **DID trùng lặp**.
      - **Chống trùng lặp dựa trên nội dung**.
- **Giới hạn**:
  - thông lượng thấp hơn so với các chủ đề SNS tiêu chuẩn.
  - thông lượng tương tự như SQS FIFO:
    - 300 tin nhắn mỗi giây (không theo đợt).
    - Lên tới 3.000 tin nhắn mỗi giây (có tính theo đợt).

## Tính năng bảo mật

- **Emã hóa**:
  - Hỗ trợ mã hóa tin nhắn khi chuyển tiếp bằng HTTPS.
  - Tích hợp với AWS Key Management Service (KMS) để mã hóa ở phần còn lại.
- **Kiểm soát truy cập**:
  - Sử dụng các chính sách **IAM** và ** chính sách truy cập theo chủ đề** để kiểm soát quyền truy cập chi tiết hơn.
  - Các chính sách có thể hạn chế quyền truy cập dựa trên:
    - **IP nguồn**.
    - **Thời gian yêu cầu**.
- **Truy cập tài khoản chéo**:
  - Các chủ đề SNS có thể được truy cập trên các tài khoản AWS với cấu hình chính sách IAM thích hợp.

## Các trường hợp sử dụng phổ biến

- **Thông báo phát sóng**:
  - Gửi thông báo tới nhiều hệ thống (ví dụ: email, SMS, trình kích hoạt Lambda).
- **Kiến trúc dành cho người hâm mộ**:
  - Phân phối hiệu quả tin nhắn tới nhiều hàng đợi SQS hoặc các chức năng Lambda để xử lý song song.
- **Tách ứng dụng**:
  - Tách biệt logic của người tạo sự kiện và consumer sự kiện.
- **Cập nhật theo thời gian thực**:
  - Thông báo đẩy cho ứng dụng di động hoặc cập nhật trên toàn hệ thống.
- **Trình kích hoạt có thể mở rộng**:
  - Kích hoạt nhiều quy trình công việc xuôi dòng cùng một lúc.

## Ưu điểm của SNS

- **Độ trễ thấp**:
  - Thông báo được gửi gần thời gian thực.
- **Khả năng mở rộng**:
  - Tự động chia tỷ lệ để xử lý khối lượng tin nhắn cao.
- **Tính linh hoạt**:
  - Hỗ trợ một loạt các endpoint và trường hợp sử dụng.
- **Độ tin cậy**:
  - Đảm bảo gửi tin nhắn bằng tính năng thử lại tích hợp cho các endpoint không thành công.
- **DDecoupling**:
  - Giảm sự phụ thuộc giữa người sản xuất và consumer.
