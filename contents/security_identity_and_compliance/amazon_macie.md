# Amazon Macie

## Note ôn thi DEA-C01

- **Chọn Macie** để phát hiện và báo cáo dữ liệu nhạy cảm như PII trong S3. Sensitive data discovery jobs hoặc automated discovery phân tích object hỗ trợ; findings chỉ ra vị trí và loại dữ liệu phát hiện.
- **Phân biệt**: Macie phát hiện dữ liệu, Lake Formation giới hạn quyền truy vấn, KMS quản lý khóa mã hóa. Chọn hành động remediation riêng nếu cần cách ly hoặc phân loại.
- **Tự kiểm tra.** Có nhiều bucket chưa biết bucket nào chứa số định danh cá nhân? Chạy discovery bằng Macie, dùng findings để triage và xử lý.

[Amazon Macie](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html)

---

Amazon Macie là dịch vụ bảo mật và quyền riêng tư dữ liệu được quản lý hoàn toàn được thiết kế để bảo vệ dữ liệu nhạy cảm trong AWS. Sử dụng **machine learning** và ** khớp mẫu**, Macie phát hiện và phân loại dữ liệu nhạy cảm được lưu trữ trong Amazon S3, bao gồm ** thông tin nhận dạng cá nhân (PII)** chẳng hạn như tên, địa chỉ và số thẻ tín dụng.

## Tính năng chính

- **Tự động phát hiện**: Xác định nhiều loại dữ liệu nhạy cảm trên các bucket S3 của bạn.
- **Khả năng hiển thị liên tục**: Cung cấp khả năng giám sát liên tục dữ liệu S3 của bạn để phát hiện các rủi ro về quyền riêng tư và bảo mật.
- **Alerts**: Thông báo cho bạn về các lỗ hổng tiềm ẩn hoặc vi phạm chính sách, cho phép khắc phục nhanh chóng.
- **Công việc khám phá dữ liệu**: Tùy chỉnh quét để xác định các loại dữ liệu nhạy cảm cụ thể trong các bucket S3 đã chọn.
- **Tích hợp với Trung tâm bảo mật AWS**: Hợp nhất các phát hiện để quản lý bảo mật tập trung.

## Trường hợp sử dụng

1. **Tuân thủ quy định**: Giúp đáp ứng các quy định về quyền riêng tư dữ liệu như GDPR, HIPAA hoặc PCI DSS.
2. **Giảm thiểu rủi ro**: Chủ động xác định các rủi ro tiếp xúc với dữ liệu, chẳng hạn như các bucket S3 bị định cấu hình sai.
3. **AKiểm toán và Báo cáo**: Cung cấp các phát hiện chi tiết cho hoạt động kiểm toán hoặc báo cáo tuân thủ.
