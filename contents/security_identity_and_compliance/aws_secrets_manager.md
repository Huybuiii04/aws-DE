# AWS Secrets Manager

## Note ôn thi DEA-C01

- **Chọn Secrets Manager** khi cần lưu DB password, token hoặc API key và xoay vòng thông tin xác thực. Ứng dụng/ETL đọc theo secret ARN bằng IAM role; dùng KMS để mã hóa.
- **Phân biệt**: Parameter Store hợp cấu hình và `SecureString` đơn giản. Secrets Manager có luồng rotation tích hợp cho secret hỗ trợ, version stage và sao chép đa Region khi cần.
- **Tự kiểm tra.** Glue phải kết nối DB private và mật khẩu đổi định kỳ? Lưu thông tin xác thực trong Secrets Manager, cấu hình rotation và quyền truy cập. Kiểm tra đường mạng của cả job và cơ chế rotation.

[AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)

---

AWS Secrets Manager là dịch vụ được quản lý hoàn toàn được thiết kế để lưu trữ, quản lý và luân chuyển thông tin nhạy cảm một cách an toàn như khóa API, mật khẩu và thông tin xác thực cơ sở dữ liệu. Nó đơn giản hóa việc quản lý các bí mật, cho phép các ứng dụng truy xuất chúng mà không cần lưu trữ chúng trong các biến mã hoặc môi trường.

## Tính năng chính

1. **Xoay vòng bí mật**:
   - Secrets Manager cho phép bạn định cấu hình tự động xoay vòng bí mật theo các khoảng thời gian được chỉ định (ví dụ: cứ sau X ngày).
   - Việc xoay vòng được tự động hóa bằng **AWS Lambda**, có thể được tùy chỉnh để xử lý logic cập nhật bí mật và áp dụng các thay đổi bất cứ khi nào cần.

2. **Tích hợp với RDS**:
   - Secrets Manager tích hợp với Amazon RDS (bao gồm MySQL, PostgreSQL và Aurora), giúp dễ dàng lưu trữ và quản lý thông tin xác thực cơ sở dữ liệu.
   - Thông tin xác thực cơ sở dữ liệu được luân chuyển một cách an toàn, đảm bảo rằng các ứng dụng luôn sử dụng thông tin xác thực mới nhất mà không cần can thiệp thủ công.

3. **EMã hóa với KMS**:
   - Các bí mật được lưu trữ trong Secrets Manager được mã hóa tự động bằng **AWS Key Management Service (KMS)**. Điều này đảm bảo rằng dữ liệu nhạy cảm, chẳng hạn như mật khẩu cơ sở dữ liệu và khóa API, được lưu trữ an toàn và chỉ những người dùng và ứng dụng được ủy quyền mới có thể truy cập được.

4. **Hỗ trợ đa khu vực**:
   - Secrets Manager hỗ trợ sao chép bí mật trên nhiều vùng AWS.
   - Nó giữ cho **đọc bản sao** của bí mật chính được đồng bộ hóa giữa các khu vực.
   - Trong trường hợp xảy ra lỗi khu vực hoặc khắc phục thảm họa, bạn có thể quảng bá bản sao chỉ có quyền đọc để trở thành **bí mật độc lập**.
   - Điều này có lợi cho các trường hợp sử dụng như **ứng dụng đa vùng**, ** chiến lược khắc phục thảm họa**và triển khai cơ sở dữ liệu đa vùng.

5. **Tích hợp liền mạch với các ứng dụng**:
   - Các ứng dụng có thể truy cập các bí mật được lưu trữ trong Secrets Manager bằng cách sử dụng các lệnh gọi API hoặc SDK AWS, loại bỏ nhu cầu mã hóa các bí mật vào ứng dụng hoặc lưu trữ chúng trong các biến môi trường.

6. **Bảo mật và tuân thủ**:
   - Secrets Manager được xây dựng với mục đích bảo mật. Nó tích hợp với IAM để quản lý quyền truy cập và kiểm tra việc sử dụng bí mật với **AWS CloudTrail**.
   - Điều này giúp duy trì sự tuân thủ với nhiều tiêu chuẩn bảo mật khác nhau, bao gồm **HIPAA**, ** SOC 2** và ** PCI DSS**.

## So sánh Secrets Manager và Systems Manager Parameter Store

| Tính năng                       | AWS Secrets Manager                | AWS Systems Manager Parameter Store     |
|-------------------------------|------------------------------------|-----------------------------------------|
| **Trường hợp sử dụng chính**           | Quản lý an toàn các bí mật (ví dụ: mật khẩu, khóa API) | Lưu trữ dữ liệu cấu hình, bao gồm các giá trị không nhạy cảm |
| **Xoay bí mật tự động**  | Có (tự động thông qua AWS Lambda)     | Không (xoay thủ công)                   |
| **Mã hóa**                 | Bí mật được mã hóa theo mặc định bằng AWS KMS | Các giá trị tham số có thể được mã hóa bằng AWS KMS hoặc được lưu trữ dưới dạng văn bản gốc |
| **Tích hợp với RDS**       | Tích hợp liền mạch cho thông tin xác thực cơ sở dữ liệu | Không tích hợp riêng với RDS        |
| **Hỗ trợ đa khu vực**       | Có (sao chép và đọc bản sao) | Không (chỉ khu vực)                     |
| **Chi phí**                       | 0,40 USD mỗi bí mật mỗi tháng + phí cuộc gọi API | Miễn phí (tham số cơ bản), phí bổ sung cho tham số được mã hóa KMS |
| **Ví dụ trường hợp sử dụng**          | Quản lý thông tin xác thực cơ sở dữ liệu, khóa API | Dữ liệu cấu hình (ví dụ: cài đặt ứng dụng, cài đặt mạng) |
| Tích hợp **IAM**            | Chính sách IAM chi tiết để truy cập bí mật | Chính sách IAM chi tiết để truy cập tham số |
| **AKiểm tra và ghi nhật ký**          | Được tích hợp với AWS CloudTrail để kiểm tra toàn bộ việc sử dụng bí mật | Được tích hợp với AWS CloudTrail để kiểm tra truy cập tham số |
| **Phương pháp truy cập**             | API, SDK, Lambda, AWS CLI         | API, SDK, Lambda, AWS CLI             |

AWS Secrets Manager được thiết kế đặc biệt để xử lý thông tin nhạy cảm một cách an toàn với khả năng tự động xoay vòng bí mật, tích hợp với Amazon RDS và sao chép bí mật trên nhiều vùng để khắc phục thảm họa. Nó cung cấp các tính năng bảo mật mạnh mẽ, chẳng hạn như mã hóa bằng KMS và kiểm soát truy cập dựa trên IAM.

Ngược lại, **AWS Systems Manager Parameter Store** là dịch vụ có mục đích chung hơn để lưu trữ dữ liệu cấu hình, cũng có thể xử lý các tham số được mã hóa nhưng thiếu các tính năng quản lý bí mật nâng cao (như xoay tự động và sao chép nhiều vùng) do Secrets Manager cung cấp. Parameter Store thường được sử dụng cho các tham số cấu hình hoặc dữ liệu ít nhạy cảm hơn không yêu cầu xoay vòng thường xuyên.
