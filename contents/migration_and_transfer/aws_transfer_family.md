# AWS Transfer Family

## Note ôn thi DEA-C01

- **Chọn Transfer Family** khi đối tác cần tiếp tục gửi/nhận file bằng SFTP, FTPS hoặc FTP, còn AWS lưu qua S3/EFS theo cấu hình hỗ trợ. Dùng IAM để giới hạn thư mục/prefix mỗi user.
- **Phân biệt**: Transfer Family cung cấp endpoint giao thức cho đối tác; DataSync chủ động đồng bộ dữ liệu; DMS sao chép thay đổi database.
- **Tự kiểm tra.** Đối tác chỉ thay được hostname và SSH key, cần nạp CSV mỗi ngày vào S3? Dùng Transfer Family SFTP và gắn IAM scope tới prefix của đối tác.

[AWS Transfer Family](https://docs.aws.amazon.com/transfer/latest/userguide/what-is-aws-transfer-family.html)

---

AWS Transfer Family là một dịch vụ được quản lý hoàn toàn từ Amazon Web Services giúp đơn giản hóa việc truyền tệp **an toàn** vào và ra khỏi các dịch vụ lưu trữ đám mây AWS như Amazon S3 và Amazon EFS. Nó hỗ trợ nhiều giao thức truyền tệp, bao gồm Giao thức truyền tệp an toàn (SFTP), Giao thức truyền tệp qua SSL (FTPS) và Giao thức truyền tệp (FTP), cho phép tích hợp liền mạch với quy trình công việc và hệ thống hiện có.

Dịch vụ này loại bỏ nhu cầu duy trì cơ sở hạ tầng truyền tệp, đảm bảo khả năng mở rộng, độ tin cậy và tính sẵn sàng cao với kiến trúc multi-AZ. AWS Transfer Family đặc biệt phù hợp cho các trường hợp sử dụng như chia sẻ tệp, lưu trữ bộ dữ liệu công khai, tích hợp với hệ thống CRM và ERP, v.v.

## Tính năng chính

1. **Hỗ trợ giao thức**:
   - **SFTP (Giao thức truyền tệp an toàn)**: Đảm bảo truyền tệp an toàn bằng SSH.
   - **FTPS (Giao thức truyền tệp qua SSL)**: Thêm một lớp bảo mật với mã hóa SSL cho FTP.
   - **FTP (Giao thức truyền tệp)**: Cho phép truyền tệp truyền thống, không được mã hóa khi cần.

2. **Tích hợp với AWS Storage**:
   - Trực tiếp chuyển các tập tin vào và ra khỏi **Amazon S3** hoặc ** Amazon EFS**, cho phép truy cập dễ dàng vào các dịch vụ lưu trữ AWS.

3. **Cơ sở hạ tầng được quản lý**:
   - Được quản lý hoàn toàn bởi AWS, loại bỏ chi phí duy trì máy chủ truyền tệp.
   - Có tính sẵn sàng cao với triển khai **multi-AZ** để đảm bảo độ tin cậy và khả năng chịu lỗi.

4. **Tính linh hoạt của xác thực**:
   - Lưu trữ và quản lý thông tin xác thực của người dùng trực tiếp trong dịch vụ AWS Transfer Family.
   - Tích hợp với các hệ thống xác thực hiện có, bao gồm:
     - Thư mục hoạt động của Microsoft.
     - LDAP.
     - Được rồi.
     - Amazon Cognito.
     - Nhà cung cấp danh tính tùy chỉnh.

5. **Khả năng mở rộng và hiệu quả chi phí**:
   - Cân để đáp ứng số lượng lớn người dùng và chuyển giao mà không cần can thiệp thủ công.
   - **Mô hình định giá trả theo nhu cầu sử dụng**: Các khoản phí được tính dựa trên số giờ endpoint được cung cấp và lượng dữ liệu được truyền tính bằng gigabyte.

6. **Giám sát và ghi nhật ký**:
   - Tích hợp với Amazon CloudWatch để theo dõi và tạo số liệu.
   - Hỗ trợ AWS CloudTrail để kiểm tra và theo dõi các hoạt động chuyển giao.

## Các trường hợp sử dụng phổ biến

- **Chia sẻ tệp**: Cho phép truyền tệp an toàn để cộng tác.
- **Bộ dữ liệu công khai**: Đơn giản hóa việc truy cập và phân phối các bộ dữ liệu lớn.
- **CRM và Tích hợp ERP**: Hỗ trợ tích hợp dựa trên tệp với hệ thống doanh nghiệp.
