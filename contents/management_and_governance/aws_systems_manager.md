# AWS Systems Manager

## Note ôn thi DEA-C01

- **Parameter Store** lưu cấu hình phân cấp như `/prod/pipeline/bucket`; dùng `SecureString` với KMS cho giá trị nhạy cảm. Cấp quyền IAM cho đúng path và quyền KMS khi cần. Dùng Secrets Manager khi bài yêu cầu rotation tích hợp.
- **Vận hành fleet**: Patch Manager lập lịch/quản lý bản vá; Run Command chạy lệnh trên managed nodes; Session Manager tạo phiên kết nối được quản lý; Automation thực hiện runbook.
- **Tự kiểm tra.** Glue jobs cần lấy tên bucket khác nhau theo môi trường? Lưu theo path trong Parameter Store và chỉ cấp execution role đọc path tương ứng.

[AWS Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html) · [Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)

---

**AWS Systems Manager** là một bộ dịch vụ toàn diện giúp đơn giản hóa việc quản lý các tài nguyên và ứng dụng AWS của bạn. Nó giúp tự động hóa các tác vụ phổ biến như quản lý bản vá, quản lý tài nguyên và xử lý sự cố vận hành. Với AWS Systems Manager, bạn có thể giám sát, duy trì và bảo mật cơ sở hạ tầng của mình một cách hợp lý.

Một trong những tính năng quan trọng nhất của AWS Systems Manager là **Parameter Store**, đây là giải pháp lưu trữ an toàn và có thể mở rộng để quản lý dữ liệu cấu hình, bí mật và thông số ứng dụng. Parameter Store được sử dụng rộng rãi để lưu trữ dữ liệu nhạy cảm như thông tin xác thực cơ sở dữ liệu, khóa API và các cấu hình khác cần được quản lý an toàn.

## Trình quản lý bản vá

Trình quản lý bản vá là một tính năng của AWS Systems Manager giúp bạn tự động hóa quy trình vá lỗi và duy trì sự tuân thủ bảo mật của các phiên bản EC2 của bạn. Nó đơn giản hóa việc quản lý bản vá trên cơ sở hạ tầng của bạn bằng cách tự động áp dụng các bản vá cho phiên bản của bạn dựa trên lịch trình được xác định trước hoặc yêu cầu theo yêu cầu.

## Tính năng chính của Parameter Store

1. **Lưu trữ an toàn cho cấu hình và bí mật:**
   - Parameter Store cung cấp một nơi tập trung để lưu trữ và quản lý cấu hình ứng dụng, bí mật và biến môi trường một cách an toàn.
   - Dữ liệu nhạy cảm như thông tin xác thực cơ sở dữ liệu, khóa API và mật khẩu có thể được lưu trữ bằng mã hóa tích hợp để đảm bảo tính bảo mật dữ liệu.

2. **EMã hóa với AWS Key Management Service (KMS):**
   - Parameter Store cho phép bạn mã hóa các tham số nhạy cảm bằng AWS KMS (Key Management Service). Điều này bổ sung thêm một lớp bảo mật cho cấu hình và bí mật của bạn.
   - Bạn có thể sử dụng khóa KMS AWS mặc định hoặc tạo và quản lý khóa mã hóa của riêng mình.

3. **Theo dõi phiên bản:**
   - Parameter Store hỗ trợ phiên bản các tham số. Điều này cho phép bạn theo dõi các thay đổi đối với dữ liệu cấu hình của mình và truy xuất các phiên bản tham số cũ hơn nếu cần.

4. **IAM (Identity and Access Management) Bảo mật:**
   - Bạn có thể kiểm soát quyền truy cập vào các tham số được lưu trữ bằng chính sách AWS IAM. Điều này đảm bảo rằng chỉ những người dùng hoặc dịch vụ được ủy quyền mới có thể truy xuất hoặc sửa đổi các tham số, cung cấp khả năng kiểm soát chi tiết đối với quyền truy cập.
   - Quyền có thể được đặt để hạn chế người có thể xem hoặc sửa đổi các tham số cụ thể.

5. **Thông báo với Amazon EventBridge:**
   - Bạn có thể thiết lập thông báo về những thay đổi đối với các tham số thông qua Amazon EventBridge. Điều này cho phép bạn kích hoạt các hành động hoặc quy trình công việc cụ thể khi một tham số được cập nhật hoặc sửa đổi.
   - Tích hợp EventBridge giúp bạn tự động hóa các tác vụ để đáp ứng với các thay đổi về cấu hình, chẳng hạn như kích hoạt các chức năng Lambda hoặc thông báo cho quản trị viên về những thay đổi đối với các tham số quan trọng.

6. **Tích hợp với AWS CloudFormation:**
   - Parameter Store tích hợp với AWS CloudFormation, cho phép bạn sử dụng các tham số làm đầu vào cho ngăn xếp CloudFormation. Điều này cho phép bạn quản lý các tham số như một phần của cơ sở hạ tầng dưới dạng quy trình làm việc mã (IaC).

### Chính sách tham số: Tính năng nâng cao

AWS Systems Manager Parameter Store cung cấp Chính sách **Parameter**, cung cấp các khả năng nâng cao để quản lý tham số:

1. **Thời gian tồn tại (TTL) cho Thông số:**
   - Chính sách tham số cho phép bạn đặt TTL (ngày hết hạn) trên các tham số, tự động xóa hoặc yêu cầu cập nhật dữ liệu nhạy cảm sau một khoảng thời gian được chỉ định.
   - Điều này đặc biệt hữu ích trong các tình huống trong đó mật khẩu hoặc khóa API sẽ hết hạn sau một thời gian nhất định để cải thiện tính bảo mật và giảm nguy cơ truy cập trái phép.

2. **Nhiều chính sách dành cho tham số:**
   - Bạn có thể gán nhiều chính sách cho một tham số. Ví dụ: bạn có thể đặt chính sách TTL cùng với các chính sách mã hóa hoặc lập phiên bản, cho phép kiểm soát phức tạp hơn vòng đời của các tham số.

3. **Tự động cập nhật hoặc xóa:**
   - Khi TTL cho một tham số hết hạn, chính sách có thể tự động kích hoạt một hành động, chẳng hạn như xóa tham số hoặc buộc cập nhật.
   - Điều này giúp đảm bảo rằng thông tin nhạy cảm như thông tin xác thực được cập nhật hoặc xóa khỏi hệ thống thường xuyên khi cần, nâng cao các biện pháp bảo mật.

### Các trường hợp sử dụng phổ biến cho Parameter Store

- **Lưu trữ thông tin nhạy cảm:** Sử dụng Parameter Store để lưu trữ mật khẩu cơ sở dữ liệu, khóa API và các bí mật khác một cách an toàn. Với mã hóa tùy chọn bằng KMS, bạn có thể đảm bảo rằng dữ liệu nhạy cảm được bảo vệ cả khi lưu trữ và truyền tải.

- **Quản lý cấu hình:** Lưu trữ dữ liệu cấu hình cho các ứng dụng của bạn và truy xuất dữ liệu theo chương trình, giúp quản lý các cài đặt dành riêng cho môi trường (ví dụ: nhà phát triển, dàn dựng, sản xuất) trên các tài nguyên AWS khác nhau dễ dàng hơn.

- **Tích hợp với các dịch vụ tự động hóa:** Tận dụng Parameter Store để lưu trữ các tham số đầu vào cho quy trình làm việc tự động, chẳng hạn như các tham số được sử dụng trong AWS Lambda, AWS CodePipeline hoặc AWS CloudFormation.

- **Cài đặt ứng dụng an toàn:** Đảm bảo rằng chỉ những dịch vụ và người dùng được ủy quyền mới có thể truy cập các tham số cụ thể, tận dụng các vai trò và chính sách của IAM để kiểm soát quyền truy cập. Bạn cũng có thể theo dõi các thay đổi đối với các tham số bằng cách sử dụng các tính năng kiểm tra và lập phiên bản.
