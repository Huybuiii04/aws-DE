# Amazon AppFlow

## Note ôn thi DEA-C01

- **Chọn AppFlow** để chuyển dữ liệu giữa SaaS tương thích, ví dụ Salesforce, và AWS như S3 hay Redshift theo cấu hình connector.
- **Trigger**: chạy thủ công, theo lịch hoặc theo event của nguồn được hỗ trợ. Scheduled flow có thể lấy phần thay đổi theo trường timestamp nếu connector hỗ trợ. Mapping, filtering và validation xử lý thao tác cơ bản.
- **Tự kiểm tra.** Nạp bản ghi Salesforce mới mỗi đêm sang S3 với ít code? Dùng scheduled AppFlow, cấu hình incremental transfer và quyền mã hóa KMS nếu cần.

[Amazon AppFlow](https://docs.aws.amazon.com/appflow/latest/userguide/what-is-appflow.html)

---

Amazon AppFlow là dịch vụ tích hợp được quản lý hoàn toàn cho phép bạn **truyền dữ liệu một cách an toàn giữa các dịch vụ Phần mềm dưới dạng dịch vụ (SaaS)** và AWS. Nó cung cấp một cách liền mạch để nhập, chuyển đổi và truyền dữ liệu mà không cần xây dựng và duy trì trình kết nối API tùy chỉnh, tiết kiệm thời gian và giảm sự phụ thuộc vào tài nguyên của nhà phát triển lành nghề.

## Các tính năng và khả năng chính

### Tích hợp dữ liệu

- **Nguồn**:
  - Các ứng dụng SaaS phổ biến, bao gồm:
    - **Lực lượng bán hàng**
    - **SAP**
    - **Zendesk**
    - **Slack**
    - **Dịch vụNow**
- **DCác điểm đến**:
  - Các dịch vụ AWS như:
    - **Amazon S3**
    - **Amazon Redshift**
  - Các điểm đến không phải của AWS như **Snowflake** và ** Salesforce**.

### Trình kích hoạt cho luồng

Amazon AppFlow hỗ trợ ba loại trình kích hoạt để chạy luồng dữ liệu:

1. **Chạy theo yêu cầu**:
   - Kích hoạt luồng theo cách thủ công khi cần thiết.
2. **Chạy trên Sự kiện**:
   - Tự động thực thi luồng để phản hồi các sự kiện từ ứng dụng SaaS.
3. **Chạy theo lịch trình**:
   - Thực hiện các luồng theo các khoảng thời gian định kỳ, chẳng hạn như hàng ngày hoặc hàng tuần.

### Bảo mật và mã hóa dữ liệu

- **ETùy chọn mã hóa**:
  - AWS cung cấp **khóa được quản lý** và tùy chọn sử dụng ** khóa do khách hàng quản lý**.
  - Đối với khóa do khách hàng quản lý:
    - Cung cấp toàn quyền kiểm soát mã hóa.
    - Amazon AppFlow gắn chính sách tài nguyên vào khóa **KMS**, cấp quyền truy cập cho các hoạt động.
- **Chuyển tiền an toàn**:
  - Truyền dữ liệu **Được mã hóa qua internet công cộng** hoặc ** riêng tư thông qua AWS PrivateLink**, đảm bảo an ninh.

### Truyền dữ liệu gia tăng

- Hỗ trợ **Truyền dữ liệu gia tăng**, chỉ truyền:
  - Các bản ghi được thêm hoặc thay đổi kể từ lần chạy luồng thành công cuối cùng.
  - Dựa trên một **trường dấu thời gian nguồn**, chẳng hạn như `CreatedDate`.
  - Ví dụ:
    - Chỉ chuyển các bản ghi mới được tạo trong khi loại trừ dữ liệu đã được chuyển trước đó hoặc không thay đổi.

### Chuyển đổi dữ liệu

- Khả năng chuyển đổi **tích hợp** cho phép bạn:
  - **Lọc dữ liệu** dựa trên tiêu chí đã chỉ định.
  - **Xác thực dữ liệu** để đảm bảo chất lượng và tính nhất quán trước khi truyền.

## Lợi ích

1. **Tiết kiệm thời gian và chi phí**:
   - Loại bỏ nhu cầu viết và duy trì tích hợp tùy chỉnh, giải phóng tài nguyên CNTT.
   - Tận dụng các API hiện có để triển khai ngay lập tức.
2. **Etrao quyền cho những người không phải là nhà phát triển**:
   - **Quản trị viên hệ thống** và ** nhà phân tích kinh doanh** có thể nhanh chóng triển khai tích hợp mà không yêu cầu chuyên môn kỹ thuật.
3. **Tích hợp có thể mở rộng**:
   - Hỗ trợ luồng dữ liệu quy mô lớn giữa các ứng dụng SaaS và dịch vụ AWS, đảm bảo khả năng mở rộng liền mạch.
4. **Truyền dữ liệu linh hoạt**:
   - Các luồng có thể được kích hoạt theo yêu cầu, theo sự kiện hoặc theo lịch trình đã đặt, thích ứng với các trường hợp sử dụng khác nhau.
5. **An toàn và tuân thủ**:
   - Cung cấp mã hóa với sự kiểm soát của khách hàng và tùy chọn truyền dữ liệu riêng tư bằng AWS PrivateLink.

## Các trường hợp sử dụng mẫu

1. **Tích hợp dữ liệu khách hàng**:
   - Kéo bản ghi liên hệ từ Salesforce vào Amazon Redshift để phân tích.
2. **Quản lý hỗ trợ**:
   - Chuyển phiếu hỗ trợ từ Zendesk sang bucket Amazon S3 để phân tích thêm.
3. **Truyền dữ liệu hàng loạt**:
   - Lên lịch đồng bộ hóa dữ liệu định kỳ từ Slack hoặc SAP sang Snowflake để có các bản cập nhật nhất quán.
4. **EQuy trình làm việc theo hướng sự kiện**:
   - Các luồng kích hoạt dựa trên các sự kiện trong thời gian thực, chẳng hạn như lượt đăng ký của khách hàng mới trong Salesforce.

## Bảng tóm tắt tính năng

| **Tính năng**                  | ** Mô tả**                                                                                             |
|-------------------------------|-------------------------------------------------------------------------------------------------------------|
| **Ứng dụng nguồn**       | Salesforce, SAP, Zendesk, Slack, ServiceNow và các ứng dụng SaaS khác.                                  |
| **DTùy chọn đích**       | Amazon S3, Amazon Redshift, Bông tuyết, v.v.                                                           |
| **Kích hoạt**                  | Chạy theo yêu cầu, theo lịch trình hoặc theo sự kiện.                                                                   |
| **Chuyển đổi dữ liệu**       | Khả năng lọc và xác thực để tinh chỉnh dữ liệu trước khi truyền.                                   |
| **Chuyển tiền gia tăng**     | Chỉ chuyển các bản ghi mới hoặc đã thay đổi kể từ lần chạy luồng thành công cuối cùng.                                  |
| **ETùy chọn mã hóa**        | Khóa KMS do khách hàng quản lý hoặc quản lý AWS để mã hóa dữ liệu trong quá trình truyền và khi lưu trữ.                  |
| **Kết nối an toàn**       | Truyền dữ liệu qua internet công cộng (được mã hóa) hoặc riêng tư qua AWS PrivateLink.                      |
| **Dễ sử dụng**               | Cho phép quản trị viên và nhà phân tích xây dựng tích hợp mà không cần mã hóa.                                 |
