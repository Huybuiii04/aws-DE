# AWS Identity and Access Management (IAM)

## Note ôn thi DEA-C01

- **Role** cấp thông tin xác thực tạm thời. Trust policy xác định ai được assume role; permissions policy xác định role được làm gì. Với Glue/Lambda/EC2, cấp quyền cho execution role hoặc instance profile theo cơ chế dịch vụ.
- **Đọc policy**: mặc định deny; explicit deny có ưu tiên. SCP và permissions boundary đặt trần quyền, không tự cấp quyền. Cross-account thường phải cấu hình quyền ở cả phía gọi lẫn phía tài nguyên/trust.
- **Tự kiểm tra.** Glue đọc S3 bị AccessDenied dù đã allow `s3:GetObject`? Kiểm tra principal thực tế, đúng ARN/prefix, các lớp deny, bucket/endpoint policy và quyền `kms:Decrypt` nếu dữ liệu dùng SSE-KMS.

[Policy evaluation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html) · [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)

---

AWS Identity and Access Management (IAM) là một dịch vụ nền tảng cung cấp khả năng kiểm soát chi tiết, an toàn đối với quyền truy cập vào các dịch vụ và tài nguyên AWS. Bằng cách xác định các quyền và chính sách, IAM đảm bảo rằng người dùng và ứng dụng chỉ truy cập những gì họ được phép rõ ràng.

## Danh tính IAM

### Người dùng

- Đại diện cho các cá nhân hoặc ứng dụng cần thông tin xác thực dài hạn.
- Thông thường cấu hình với **phím truy cập** để truy cập API hoặc CLI.

### Nhóm

- Đơn giản hóa việc quản lý quyền bằng cách nhóm người dùng và chỉ định chính sách chung.

### Vai trò

- Cung cấp thông tin xác thực bảo mật tạm thời.
- Các trường hợp sử dụng phổ biến:
  - **Service Roles**: Cho phép các dịch vụ AWS thay mặt bạn thực hiện các hành động (ví dụ: Lambda truy cập S3).
  - **Vai trò tài khoản chéo**: Cho phép tương tác an toàn giữa các tài khoản AWS.
  - **Hồ sơ cá thể**: Đính kèm vai trò vào một phiên bản EC2, cấp cho nó quyền truy cập tài nguyên AWS một cách an toàn.

### Vai trò dịch vụ

- Các vai trò IAM được sử dụng bởi các dịch vụ AWS (ví dụ: Lambda, EC2, RDS).
- Giới hạn các hành động trong tài khoản của bạn.
- Phải được lưu trữ trong cấu hình **instance** để sử dụng với Amazon EC2.
- **Note**: Mỗi hồ sơ phiên bản chỉ có thể chứa một vai trò và không thể tăng giới hạn này.

## Cấu trúc chính sách IAM (JSON)

Chính sách IAM là tài liệu JSON chứa các câu lệnh xác định quyền. Các trường chính bao gồm:

1. **Phiên bản**:
   - Chỉ định phiên bản ngôn ngữ chính sách. Mặc định là `"2012-10-17"`.
2. **Tuyên bố**:
   - Chứa một hoặc nhiều quyền riêng lẻ.

### Trường báo cáo

- **Ehiệu ứng**:
  - Chỉ định hành động là `Allow` hay `Deny`.
- **Hành động**:
  - Chỉ định các hoạt động dịch vụ AWS (ví dụ: `s3:PutObject`, `ec2:StartInstances`).
  - Sử dụng `*` làm ký tự đại diện cho mọi hành động.
- **Tài nguyên**:
  - Chỉ định các tài nguyên mà chính sách áp dụng (ví dụ: `arn:aws:s3:::my-bucket/*`).
  - Sử dụng `*` cho tất cả tài nguyên.
- **Condition** (Tùy chọn):
  - Thêm logic có điều kiện (ví dụ: hạn chế dựa trên thời gian, giới hạn địa chỉ IP).
  - Ví dụ: `{ "IpAddress": { "aws:SourceIp": "203.0.113.0/24" } }`

### Chính sách mẫu

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::example-bucket",
      "Condition": {
        "StringEquals": {
          "aws:RequestTag/Environment": "Production"
        }
      }
    }
  ]
}
```

## Kiểm soát truy cập thông qua chính sách

Chính sách xác định những hành động nào được phép hoặc từ chối đối với danh tính IAM hoặc tài nguyên AWS. AWS đánh giá các chính sách này khi chủ thể (người dùng, vai trò hoặc dịch vụ) đưa ra yêu cầu.

### Các loại chính sách

1. **ZChính sách dựa trên danh tính**:
   - Đính kèm với người dùng, nhóm hoặc vai trò.
   - Cho phép cấp quyền cho nhiều tài nguyên và dịch vụ.
2. **Chính sách dựa trên tài nguyên**:
   - Đính kèm trực tiếp vào các tài nguyên như bucket S3.
   - Cho phép truy cập nhiều tài khoản.
3. **Ranh giới quyền**:
   - Xác định mức cấp phép tối đa cho người dùng và vai trò IAM (không phải nhóm).
   - Các quyền có hiệu lực là sự giao thoa giữa ranh giới quyền và các chính sách kèm theo.
4. **Chính sách kiểm soát dịch vụ (SCP)**:
   - Áp dụng ở cấp tổ chức hoặc đơn vị tổ chức (OU).
   - Hạn chế hành động đối với tất cả các tài khoản trong một tổ chức.
   - SCP ghi đè ngay cả quyền của người dùng root trong tài khoản thành viên nhưng không ảnh hưởng đến vai trò liên kết dịch vụ.
   - Ví dụ: Ngăn chặn việc tạo hoặc khôi phục bản sao lưu ở các Khu vực AWS không tuân thủ để thực thi tuân thủ về mặt địa lý.
5. **Danh sách kiểm soát truy cập (ACL)**:
   - Cung cấp quyền ở lớp mạng cho các tài nguyên như S3 và VPC.
6. **Chính sách phiên**:
   - Chính sách tạm thời áp dụng cho các phiên cụ thể.

## Xác thực cơ sở dữ liệu IAM

- Được hỗ trợ cho **MySQL** và ** PostgreSQL** trên RDS.
- Xác thực bằng mã thông báo do IAM tạo thay vì mật khẩu tĩnh.
- Mã thông báo:
  - Được tạo bằng **AWS Phiên bản chữ ký 4**.
  - Có hiệu lực trong 15 phút, loại bỏ nhu cầu lưu trữ thông tin xác thực dài hạn.
- Được quản lý bên ngoài, đảm bảo không có thông tin xác thực người dùng nào được lưu trữ trong cơ sở dữ liệu.

## Trình phân tích truy cập và báo cáo thông tin xác thực IAM

### Báo cáo thông tin xác thực

- Cung cấp cái nhìn tổng quan đầy đủ về tất cả người dùng IAM trong tài khoản của bạn.
- Bao gồm:
  - Trạng thái mật khẩu.
  - Tuổi khóa truy cập.
  - Cách sử dụng Xác thực đa yếu tố (MFA).

### Trình phân tích quyền truy cập

- Giúp xác định quyền truy cập ngoài ý muốn vào tài nguyên của bạn.
- Quét các chính sách tài nguyên để tìm lỗ hổng hoặc cấu hình sai.
- Hỗ trợ tích hợp với các tổ chức AWS để phân tích tập trung.

## Hạn chế và yêu cầu duy nhất

### Nhiệm vụ chỉ dành cho người dùng gốc

Một số hoạt động quan trọng yêu cầu quyền truy cập tài khoản root:

- Sửa đổi tên tài khoản AWS, mật khẩu gốc hoặc địa chỉ email.
- Thay đổi gói hỗ trợ AWS.
- Bật tính năng xóa MFA trên bucket S3.
- Tạo cặp khóa CloudFront.
- Đăng ký AWS GovCloud.

### ID vùng sẵn sàng (AZ)

- ID AZ đảm bảo tính nhất quán giữa các tài khoản:
  - Ví dụ: `use2-az1` là mã định danh nhất quán trên toàn cầu cho Vùng sẵn sàng.
- Hữu ích cho việc phối hợp nhiều tài khoản trong đó các tên như `us-west-2a` có thể khác nhau.

## Trường hợp sử dụng và thực tiễn tốt nhất

### Trường hợp sử dụng

1. **Truy cập tạm thời qua Roles**:
   - Gắn các vai trò vào các phiên bản EC2 để có quyền truy cập tạm thời, an toàn vào các tài nguyên như S3 hoặc DynamoDB.
2. **Truy cập cơ sở dữ liệu**:
   - Sử dụng xác thực IAM để quản lý quyền truy cập vào các phiên bản RDS mà không cần mật khẩu.
3. **EThực thi tuân thủ**:
   - Tận dụng SCP để đảm bảo tất cả các tài khoản tuân thủ chính sách bảo mật của tổ chức.

### Di chuyển tài khoản giữa các tổ chức

- Để di chuyển tài khoản:
  1. Xóa tài khoản thành viên khỏi tổ chức cũ.
  2. Gửi lời mời đến tài khoản thành viên từ tổ chức mới.
  3. Chấp nhận lời mời đến tổ chức mới.

### Thực tiễn tốt nhất

1. **Tuân theo Nguyên tắc đặc quyền tối thiểu**:
   - Chỉ cấp các quyền cần thiết để thực hiện các tác vụ cụ thể.
2. **EKích hoạt xác thực đa yếu tố (MFA)**:
   - Bắt buộc đối với người dùng có đặc quyền, đặc biệt là người dùng root.
3. **Xoay khóa truy cập thường xuyên**:
   - Giảm thiểu rủi ro về thông tin xác thực bị xâm phạm.
4. **Tập trung hóa quản trị với các tổ chức AWS**:
   - Sử dụng SCP để thực thi chính sách trên tất cả các tài khoản.
5. **AKiểm tra thường xuyên**:
   - Tạo Báo cáo thông tin xác thực IAM và sử dụng Trình phân tích truy cập để xác định và giảm thiểu rủi ro.
