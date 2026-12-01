# Amazon Keyspaces (dành cho Apache Cassandra)

## Note ôn thi DEA-C01

- **Chọn Keyspaces** khi cần workload wide-column tương thích Apache Cassandra và dùng driver/CQL hiện có. AWS quản lý hạ tầng. Kiểm tra tương thích tính năng và truy vấn trước khi migrate.
- **Thiết kế truy cập**: partition key phân phối dữ liệu, clustering column sắp trong partition; chọn on-demand hoặc provisioned theo tải. Dùng IAM và TLS theo cấu hình kết nối.
- **Tự kiểm tra.** Pipeline đang ghi bằng CQL và không muốn vận hành Cassandra cluster? Đánh giá Keyspaces. Với ứng dụng mới dùng SDK/API AWS và key-value access, so sánh DynamoDB.

[Amazon Keyspaces](https://docs.aws.amazon.com/keyspaces/latest/devguide/what-is-keyspaces.html)

---

Amazon Keyspaces (vì Apache Cassandra) là một **Dịch vụ cơ sở dữ liệu có khả năng mở rộng, tính sẵn sàng cao và được quản lý đầy đủ** đó là tương thích với Apache Cassandra. Với Amazon Keyspaces, bạn có thể chạy workload Cassandra trên AWS trong khi tiếp tục sử dụng mã ứng dụng Cassandra và các công cụ dành cho nhà phát triển hiện có của bạn. Dịch vụ này loại bỏ sự cần thiết phải ** cung cấp, vá lỗi hoặc quản lý máy chủ** và loại bỏ sự cần thiết ** cài đặt, bảo trì hoặc vận hành phần mềm**—các nhiệm vụ thường gắn liền với việc quản lý môi trường Cassandra.

## Tính năng chính

### Kiến trúc serverless

Amazon Keyspaces hoạt động trên kiến trúc **serverless**, nghĩa là nó tự động tăng hoặc giảm quy mô bảng để đáp ứng lưu lượng truy cập mà ứng dụng của bạn tạo ra. Tính linh hoạt này cho phép các ứng dụng xử lý hàng nghìn yêu cầu mỗi giây với ** thông lượng và lưu trữ hầu như không giới hạn**.

Vì Amazon Keyspaces serverless nên **bạn chỉ trả tiền cho những tài nguyên bạn sử dụng**, mang lại hiệu quả về chi phí mà không làm giảm hiệu suất. Điều này đặc biệt có giá trị trong môi trường workload luôn biến động, nơi lưu lượng truy cập có thể thay đổi theo thời gian.

### Bảo mật dữ liệu

Dữ liệu trong Amazon Keyspaces là **Z được mã hóa theo mặc định**, giúp đảm bảo quyền riêng tư của dữ liệu và tuân thủ các tiêu chuẩn bảo mật. Dịch vụ này cũng hỗ trợ ** sao lưu liên tục với tính năng khôi phục tại thời điểm** (PITR), cho phép người dùng khôi phục dữ liệu về bất kỳ thời điểm nào trong vòng 35 ngày qua. Tính năng này rất cần thiết cho các ứng dụng quan trọng trong đó tính toàn vẹn và sẵn có của dữ liệu là ưu tiên hàng đầu.

### Hiệu suất và độ đàn hồi

Amazon Keyspaces cung cấp các tính năng **hiệu suất, độ đàn hồi và cấp doanh nghiệp** cần thiết để chạy workload Cassandra quan trọng trong kinh doanh trên quy mô lớn. Được thiết kế để đáp ứng nhu cầu cao của các ứng dụng doanh nghiệp, Amazon Keyspaces có thể thích ứng với cả yêu cầu lưu trữ và thông lượng cao mà không cần can thiệp thủ công. Tính co giãn này cho phép có sự linh hoạt đáng kể trong việc xử lý workload tăng đột biến ngoài dự kiến.

## Tích hợp liền mạch với các dịch vụ AWS

Amazon Keyspaces tích hợp với nhiều dịch vụ AWS khác, tạo điều kiện cho các giải pháp **Zend-to-end để quản lý, phân tích và bảo mật dữ liệu**. Các tính năng tích hợp chính bao gồm:

- **Xác thực và ủy quyền**: Tích hợp với ** AWS Identity and Access Management (IAM)** cho phép bạn quản lý quyền truy cập và quyền một cách hiệu quả, tận dụng mô hình bảo mật dựa trên vai trò của AWS.
- **Monitoring**: Với ** Amazon CloudWatch**, bạn có thể theo dõi hiệu suất và tình trạng của các bảng Keyspaces, đặt cảnh báo và tạo số liệu tùy chỉnh để duy trì hiệu suất tối ưu.
- **Serverless Computing**: ** AWS Lambda** cho phép bạn thực thi các chức năng serverless tùy chỉnh để phản hồi các sự kiện trên bảng Amazon Keyspaces của bạn, điều này có thể hữu ích cho việc xử lý dữ liệu, phân tích và các tác vụ tự động hóa khác.

Những tích hợp này làm cho Amazon Keyspaces trở thành một công cụ mạnh mẽ để tạo ra các giải pháp dữ liệu mạnh mẽ, an toàn và có thể mở rộng trong hệ sinh thái AWS.

## Mô hình định giá

Amazon Keyspaces cung cấp mô hình định giá **thanh toán theo mức sử dụng**, cho phép bạn tránh chi phí trả trước hoặc cam kết dài hạn. Các khoản phí được tính dựa trên dung lượng **, thông lượng đọc và ghi cũng như mức tiêu thụ dung lượng lưu trữ**. Cơ cấu giá linh hoạt này đặc biệt có lợi cho workload năng động, nơi nhu cầu về thông lượng và lưu trữ có thể thay đổi thường xuyên.
