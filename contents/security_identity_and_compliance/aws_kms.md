# AWS Key Management Service (KMS)

## Note ôn thi DEA-C01

- **KMS quản lý khóa**. Envelope encryption dùng data key để mã hóa nội dung và KMS key để bảo vệ data key. AWS managed key do AWS quản lý; customer managed key cho phép thiết lập key policy và vòng đời theo nhu cầu.
- **Quyền**: khi S3 dùng SSE-KMS, role đọc thường cần cả quyền S3 và `kms:Decrypt`; thao tác ghi cần quyền KMS tương ứng như `kms:GenerateDataKey`. Cross-account cần key policy cho account ngoài và IAM permission cho caller, dùng customer managed key phù hợp.
- **Tự kiểm tra.** Một role ở account B cần đọc object SSE-KMS ở account A? Cấp quyền trên bucket/object và KMS key, kiểm tra cả IAM của caller.

[AWS KMS](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html) · [Cross-account key permissions](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying-external-accounts.html)

---

AWS Key Management Service (KMS) là dịch vụ mã hóa được quản lý hoàn toàn cho phép bạn tạo, quản lý và kiểm soát các khóa mật mã được sử dụng để bảo mật dữ liệu của mình. KMS tích hợp liền mạch với nhiều dịch vụ AWS, đảm bảo mã hóa mạnh mẽ khi lưu trữ và truyền tải, đồng thời tuân thủ các yêu cầu tuân thủ như HIPAA.

## Tính năng chính của AWS KMS

- **Quản lý khóa tập trung**: Quản lý khóa mật mã một cách an toàn bằng các biện pháp kiểm soát truy cập chi tiết.
- **Tích hợp với AWS Services**: Hoạt động với các dịch vụ như EBS, S3, RDS, v.v. để mã hóa liền mạch.
- **CloudTrail Integration**: Cho phép kiểm tra các nỗ lực truy cập và sử dụng khóa.
- **API linh hoạt**: Mã hóa, giải mã và quản lý khóa theo chương trình bằng AWS SDK hoặc CLI.
- **Không bao giờ để lộ Khóa văn bản gốc**: Tất cả các hoạt động liên quan đến khóa mật mã đều được xử lý an toàn trong AWS.

## Các loại khóa KMS

1. **Khóa đối xứng**:
   - Khóa AES-256 cho cả mã hóa và giải mã.
   - Được tích hợp với các dịch vụ AWS cho hầu hết các trường hợp sử dụng mã hóa.
   - Chìa khóa không bao giờ có thể truy cập trực tiếp được; hoạt động phải gọi API KMS.
2. **AKhóa đối xứng**:
   - Cặp khóa RSA hoặc ECC để mã hóa/giải mã hoặc xác minh chữ ký số.
   - Khóa công khai có thể tải xuống để sử dụng bên ngoài AWS, nhưng khóa riêng vẫn được bảo mật.
   - Các trường hợp sử dụng bao gồm mã hóa đa nền tảng trong đó các lệnh gọi API KMS là không thực tế.

## Các loại khóa KMS

1. Khóa do **AWS sở hữu**:
   - Được quản lý hoàn toàn bởi AWS và được sử dụng theo mặc định (ví dụ: SSE-S3, SSE-SQS).
   - Miễn phí.
2. **AWS-Khóa được quản lý**:
   - Được AWS tạo tự động cho các dịch vụ cụ thể (ví dụ: `aws/rds`, `aws/ebs`).
   - Miễn phí nhưng giới hạn ở các dịch vụ AWS cụ thể.
   - Tự động luân chuyển hàng năm.
3. **Khóa do khách hàng quản lý**:
   - Hoàn toàn có thể tùy chỉnh và cho phép kiểm soát truy cập chính xác.
   - 1 USD mỗi tháng cho mỗi khóa + phí gọi API.
   - Có thể được cấu hình để xoay tự động hoặc theo yêu cầu.
   - Hỗ trợ các tính năng như truy cập nhiều tài khoản.
4. **Khóa đã nhập**:
   - Mang chìa khóa của riêng bạn đến AWS để tích hợp.
   - $1 mỗi tháng cho mỗi khóa; việc xoay vòng phải được thực hiện thủ công bằng cách sử dụng bí danh.

## Chính sách chính của KMS

Các chính sách chính trong KMS xác định các biện pháp kiểm soát quyền truy cập đối với khóa KMS và bắt buộc phải cấp quyền. Chúng hoạt động tương tự như chính sách bucket S3 nhưng là bắt buộc.

### Các loại chính sách chính

1. **Chính sách khóa mặc định**:
   - Thích hợp cho các tình huống đơn giản khi chỉ chủ sở hữu tài khoản hoặc quản trị viên mới cần quyền truy cập vào khóa và không yêu cầu chia sẻ nhiều tài khoản hoặc hạn chế truy cập chi tiết
2. **Chính sách khóa tùy chỉnh**:
   - Cho phép kiểm soát chi tiết về quyền truy cập và quản trị.
   - Cần thiết để kích hoạt **truy cập nhiều tài khoản** hoặc hạn chế các hoạt động cụ thể.

> KMS không chia sẻ khóa vật lý giữa các tài khoản. Thay vào đó, quyền truy cập vào việc sử dụng khóa được cấp thông qua các chính sách.

## Truy cập nhiều tài khoản với KMS

Để chia sẻ dữ liệu được mã hóa một cách an toàn giữa các tài khoản AWS:

1. **Tạo một ảnh chụp nhanh** được mã hóa bằng khóa do khách hàng của bạn quản lý.
2. **Đính kèm Chính sách chính** để cho phép truy cập vào tài khoản mục tiêu.
3. **Chia sẻ Ảnh chụp nhanh** với tài khoản mục tiêu.
4. Trong tài khoản đích, **sao chép Snapshot**, mã hóa lại nó bằng khóa trong tài khoản đó.
5. **Tạo một Volume** từ ảnh snapshot đã sao chép để sử dụng.

Quá trình này đảm bảo rằng khóa mã hóa vẫn nằm trong tài khoản gốc đồng thời cho phép chia sẻ dữ liệu an toàn. Khóa chia sẻ được sử dụng để giải mã khi sao chép ảnh snapshot.

## Bảo mật và tuân thủ

AWS KMS cung cấp các biện pháp bảo mật mạnh mẽ để quản lý khóa:

- **HIPAA Tuân thủ**: Phù hợp với các yêu cầu mã hóa.
- **EBí mật được mã hóa**: Không bao giờ lưu trữ dữ liệu nhạy cảm, chẳng hạn như mật khẩu, ở dạng văn bản gốc.
- **Auditing**: Sử dụng CloudTrail để theo dõi và giám sát việc sử dụng khóa.

## Trường hợp sử dụng

1. **Emã hóa trong AWS Services**: KMS mã hóa dữ liệu cho các dịch vụ như S3, EBS và RDS.
2. **Hoạt động API an toàn**: Sử dụng API KMS để mã hóa và giải mã dữ liệu theo chương trình.
3. **Chia sẻ tài khoản chéo**: Cho phép cộng tác an toàn trong khi vẫn giữ các khóa mã hóa trong tài khoản nguồn của họ.
4. **EMã hóa bên ngoài**: Sử dụng khóa bất đối xứng cho các hệ thống bên ngoài không thể truy cập trực tiếp vào API KMS.

## Thực tiễn tốt nhất

1. **EEnable Key Rotation**: Tự động xoay các khóa do khách hàng quản lý để bảo mật tốt hơn.
2. **Sử dụng IAM và các chính sách chính**: Kết hợp các vai trò và chính sách chính của IAM để kiểm soát truy cập theo lớp.
3. **Audit Thường xuyên**: Xem lại nhật ký CloudTrail để phát hiện truy cập trái phép.
4. **EBí mật mã hóa**: Luôn mã hóa thông tin nhạy cảm và không bao giờ lưu trữ bí mật văn bản gốc.
