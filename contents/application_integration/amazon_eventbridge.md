# Amazon EventBridge

## Note ôn thi DEA-C01

- **Event bus** nhận event AWS, SaaS hoặc ứng dụng, khớp JSON event pattern rồi chuyển đến target. **Scheduler** chạy theo lịch một lần, cron hoặc rate. **Pipes** kết nối nguồn với đích, có thể lọc và làm giàu event.
- **Vận hành**: cấu hình retry/DLQ cho lỗi giao đến target. Archive/replay dùng để đưa event cũ về event bus; consumer cần idempotent nếu phát lại. Cross-account cần quyền trên bus đích.
- **Tự kiểm tra.** Khi S3 tạo object ở một prefix, muốn chạy workflow theo rule? Dùng EventBridge event pattern và target Step Functions. Nếu yêu cầu chạy mỗi ngày lúc 01:00, dùng Scheduler.

[Amazon EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)

---

Amazon EventBridge là một **dịch vụ event bus serverless** được thiết kế để giúp các ứng dụng phản ứng với các sự kiện từ ** Dịch vụ AWS**, ** ứng dụng tùy chỉnh**hoặc ** Ứng dụng SaaS**. Nó cho phép ** kiến trúc hướng sự kiện** bằng cách đơn giản hóa việc nhập, lọc và định tuyến các sự kiện đến các mục tiêu thích hợp, tạo điều kiện thuận lợi cho việc tích hợp hệ thống và các vi dịch vụ tách rời.

## Các tính năng và khả năng chính

### Nguồn sự kiện

1. Dịch vụ **AWS**:
   - Tích hợp nguyên bản với hơn **90 AWS dịch vụ**.
   - Nhà phát triển không cần định cấu hình tài nguyên bổ sung để nhập.
2. Ứng dụng **SaaS**:
   - Tích hợp trực tiếp với **nhà cung cấp SaaS bên thứ ba**, khiến nó trở nên độc nhất trong số các dịch vụ hướng sự kiện của AWS.
3. **Ứng dụng tùy chỉnh**:
   - Hỗ trợ **các sự kiện tùy chỉnh** từ các ứng dụng của người dùng sử dụng SDK AWS.

### Nhắm mục tiêu và định tuyến sự kiện

- Cấu trúc sự kiện dựa trên **JSON**:
  - Các sự kiện tuân theo cấu trúc JSON được xác định.
  - Các quy tắc có thể được tạo để lọc các sự kiện dựa trên các thuộc tính trong nội dung sự kiện.
- **Mục tiêu**:
  - Hỗ trợ trên các dịch vụ **15 AWS** làm mục tiêu sự kiện, bao gồm:
    - **AWS Lambda**
    - **Amazon SQS**
    - **Amazon SNS**
    - **Amazon Kinesis Data Streams**
    - **Amazon Kinesis Data Firehose**
- **Quy tắc sự kiện linh hoạt**:
  - **EMẫu sự kiện**:
    - Xác định các quy tắc phản hồi các sự kiện cụ thể (ví dụ: "trạng thái thay đổi phiên bản EC2").
  - **Sự kiện đã lên lịch**:
    - Xác định lịch trình giống như cron cho các sự kiện lặp lại, chẳng hạn như gọi hàm Lambda mỗi giờ.

## Khả năng nâng cao

1. **EXe buýt sự kiện**:
   - **ECác loại event bus**:
     - **Bus sự kiện mặc định**: Dành cho các sự kiện dịch vụ AWS.
     - **event bus tùy chỉnh**: Dành cho các ứng dụng tùy chỉnh.
     - event bus **SaaS**: Dành cho các ứng dụng SaaS của bên thứ ba.
   - **Truy cập tài khoản chéo**:
     - Cho phép các tài khoản AWS khác truy cập EventBus của bạn bằng cách sử dụng **các chính sách dựa trên tài nguyên**.
   - **Trường hợp sử dụng**:
     - Tổng hợp tất cả các sự kiện từ nhiều tài khoản AWS vào một tài khoản hoặc khu vực để quản lý tập trung.

2. **ELưu trữ và phát lại sự kiện**:
   - Lưu trữ các sự kiện (tất cả hoặc đã lọc) được gửi tới bus sự kiện cho:
     - **Lưu trữ vô thời hạn** hoặc cho một ** thời gian lưu giữ được chỉ định**.
   - **Sự kiện phát lại**:
     - Xử lý lại các sự kiện đã lưu trữ, hữu ích cho việc khắc phục sự cố hoặc thử nghiệm quy trình công việc mới.

3. **Schema Discovery và Đăng ký**:
   - **Khám phá lược đồ**:
     - Tự động suy ra cấu trúc các sự kiện trên event bus của bạn.
   - **Schema Đăng ký**:
     - Cho phép các nhà phát triển:
       - Lưu trữ và quản lý các lược đồ sự kiện.
       - Tạo liên kết mã để ứng dụng hoạt động liền mạch với dữ liệu sự kiện.
     - Các lược đồ có thể là **versioned** để hỗ trợ các cấu trúc sự kiện đang phát triển.

4. **Quản lý quyền**:
   - Quản lý **quyền event bus** với các điều khiển chi tiết.
   - Ví dụ:
     - Cho phép/từ chối các sự kiện từ tài khoản hoặc khu vực AWS khác.
   - Trường hợp sử dụng:
     - Các sự kiện tổng hợp trên một Tổ chức **AWS** trong một tài khoản hoặc khu vực AWS trung tâm.

## Hiệu suất và giới hạn

- **Độ trễ**:
  - Độ trễ thông thường là khoảng **0,5 giây**.
- **thông lượng**:
  - Bị giới hạn theo mặc định nhưng có thể tăng lên theo yêu cầu.
- **Giới hạn dịch vụ**:
  - Các giới hạn được xác định trước cho các bus sự kiện, quy tắc và mục tiêu, có thể điều chỉnh thông qua hỗ trợ AWS.

## Bảo mật

- Chính sách của **IAM**:
  - Kiểm soát những người dùng và dịch vụ nào có thể xuất bản hoặc đăng ký event bus.
- **Truy cập tài khoản chéo**:
  - Các chính sách dựa trên tài nguyên cho phép chia sẻ an toàn các event bus giữa các tài khoản.
- **Emã hóa**:
  - Các sự kiện được mã hóa trong quá trình vận chuyển bằng HTTPS.

## Các trường hợp sử dụng mẫu

1. **EỨng dụng hướng sự kiện**:
   - Phản ứng với các thay đổi trạng thái phiên bản **EC2** bằng cách kích hoạt quy trình làm việc tự động bằng AWS Lambda.
2. **Tập hợp sự kiện tập trung**:
   - Tổng hợp các sự kiện từ tất cả các tài khoản trong Tổ chức **AWS** vào một tài khoản giám sát duy nhất để xử lý sự kiện thống nhất.
3. Tích hợp **SaaS**:
   - Tự động hóa quy trình công việc dựa trên các sự kiện từ các công cụ của bên thứ ba như **Zendesk** hoặc ** Stripe**.
4. **Giám sát hoạt động**:
   - Chuyển tiếp các sự kiện AWS CloudTrail tới **Amazon Kinesis Data Streams** để phân tích nhật ký thời gian thực.
5. **Sự kiện đã lên lịch**:
   - Sử dụng lập lịch giống như cron để kích hoạt các tác vụ định kỳ, chẳng hạn như chạy các tập lệnh bảo trì.

## Bảng tóm tắt

| **Tính năng**                  | ** Mô tả**                                                                                             |
|-------------------------------|-------------------------------------------------------------------------------------------------------------|
| **ENguồn sự kiện**             | Dịch vụ AWS, ứng dụng SaaS và ứng dụng tùy chỉnh.                                                  |
| **EMục tiêu sự kiện**             | Hỗ trợ hơn 15 dịch vụ AWS, bao gồm Lambda, SQS, SNS và Kinesis.                                    |
| **ECấu trúc sự kiện**           | Các sự kiện dựa trên JSON có quy tắc lọc dựa trên thuộc tính.                                                |
| **EXe buýt sự kiện**               | event bus mặc định, tùy chỉnh và SaaS. Có thể được chia sẻ giữa các tài khoản và khu vực.                          |
| **Lưu trữ và phát lại**      | Lưu trữ các sự kiện vô thời hạn hoặc trong một khoảng thời gian xác định. Phát lại các sự kiện để kiểm tra và gỡ lỗi.              |
| **Đăng ký lược đồ**           | Tự động khám phá, phiên bản và lưu trữ các lược đồ. Tạo các ràng buộc mã để tích hợp ứng dụng.    |
| **Lập kế hoạch**                | Chức năng giống như Cron cho các tác vụ định kỳ.                                                                |
| **Độ trễ**                   | ~0,5 giây.                                                                                             |
| **thông lượng**                | Bị giới hạn theo mặc định, có thể điều chỉnh thông qua hỗ trợ AWS.                                                            |
| **Truy cập tài khoản chéo**      | Quản lý quyền chia sẻ event bus trên các tài khoản hoặc khu vực AWS.                                    |
| **Bảo mật**                  | Các chính sách và mã hóa IAM đảm bảo xuất bản và phân phối sự kiện một cách an toàn.                                   |
