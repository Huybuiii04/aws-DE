# AWS CloudTrail

## Note ôn thi DEA-C01

- **CloudTrail trả lời ai đã làm gì, lúc nào và từ đâu** qua audit event API. Management events ghi thao tác điều khiển như sửa bucket policy. S3 `GetObject`, `PutObject` là data events; cấu hình selector khi cần ghi chúng.
- **Lưu và phân tích**: Event history xem management events gần đây theo Region. Dùng trail giao log vào S3 để lưu lâu, có thể dùng Athena truy vấn. CloudTrail Insights nhận diện bất thường về API call/error rate theo cấu hình. CloudTrail Lake đóng đăng ký khách hàng mới từ 31/05/2026.
- **Tự kiểm tra.** Cần xác định role nào đọc object nhạy cảm? Bật CloudTrail S3 data events cho bucket/prefix. CloudWatch phù hợp để cảnh báo theo metric hoặc log.

[AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) · [CloudTrail Lake availability](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake-service-availability-change.html)

---

AWS CloudTrail là dịch vụ cho phép quản trị, tuân thủ, kiểm tra hoạt động và kiểm tra rủi ro cho tài khoản AWS của bạn. Nó cho phép bạn theo dõi hoạt động của người dùng và việc sử dụng API trên cơ sở hạ tầng AWS của bạn. CloudTrail ghi lại hoạt động của tài khoản, bao gồm các lệnh gọi API và hành động được thực hiện thông qua Bảng điều khiển quản lý AWS, SDK, CLI và các dịch vụ AWS khác.

CloudTrail cung cấp lịch sử toàn diện về hoạt động tài khoản AWS, cho phép bạn ghi log, giám sát và lưu giữ dữ liệu sự kiện cho mục đích kiểm tra và bảo mật. Bạn có thể theo dõi hoạt động trên nhiều dịch vụ AWS, mang lại sự minh bạch và trách nhiệm giải trình cho tất cả các hành động được thực hiện trong tài khoản của bạn.

## Các loại sự kiện CloudTrail

- **Sự kiện quản lý**: Đây là các thao tác được thực hiện trên tài nguyên trong tài khoản AWS của bạn, chẳng hạn như tạo, sửa đổi hoặc xóa tài nguyên. Ví dụ bao gồm:
  - Định cấu hình bảo mật (ví dụ: `IAMAttachRolePolicy`)
  - Định cấu hình quy tắc định tuyến dữ liệu (ví dụ: `Amazon EC2CreateSubnet`)
  - Thiết lập ghi log (ví dụ: `AWS CloudTrailCreateTrail`)

  Các sự kiện quản lý được bật theo mặc định trong CloudTrail và chúng có thể được phân loại thêm thành:
  - **Đọc sự kiện**: Các thao tác không sửa đổi tài nguyên, chẳng hạn như liệt kê tài nguyên hoặc xem cấu hình.
  - **Write Events**: Các thao tác sửa đổi tài nguyên, chẳng hạn như tạo, xóa hoặc sửa đổi tài nguyên.

- **Sự kiện dữ liệu**: Những thông tin này cung cấp thông tin chuyên sâu về hoạt động ở cấp tài nguyên, chẳng hạn như tải lên đối tượng S3 hoặc lời gọi hàm Lambda. Theo mặc định, các sự kiện dữ liệu không được ghi lại do khối lượng lớn nhưng có thể được bật cho các tài nguyên được hỗ trợ. Ví dụ:
  - Hoạt động cấp đối tượng Amazon S3 (ví dụ: `GetObject`, `DeleteObject`, `PutObject`)
  - Thực thi hàm AWS Lambda (ví dụ: lệnh gọi API `Invoke`)

## Thông tin chi tiết về CloudTrail

CloudTrail Insights cung cấp một tính năng mạnh mẽ để phát hiện hoạt động bất thường trong tài khoản AWS của bạn. Insights liên tục phân tích các sự kiện quản lý CloudTrail để thiết lập đường cơ sở cho hoạt động bình thường và sau đó gắn cờ mọi sai lệch so với đường cơ sở này, chẳng hạn như:

- Cung cấp tài nguyên không chính xác
- Đạt giới hạn dịch vụ
- Các hành động IAM bùng nổ bất thường
- Khoảng trống trong hoạt động bảo trì định kỳ

Khi CloudTrail phát hiện các mẫu bất thường, nó sẽ tạo **Insights Events** và gửi chúng đến bucket Amazon S3 được chỉ định của bạn. Ngoài ra, sự kiện ** EventBridge ** có thể được tạo để tự động hóa các hành động khắc phục. Thông tin chi tiết giúp phát hiện và cảnh báo sự bất thường theo thời gian thực.

## AWS CloudTrail Lake

AWS CloudTrail Lake là hồ dữ liệu được quản lý được thiết kế để tập trung việc thu thập, lưu trữ và phân tích dữ liệu sự kiện CloudTrail. Nó cung cấp giải pháp tập trung và tối ưu hóa để lưu trữ và phân tích nhật ký CloudTrail, cho phép lưu giữ nhật ký lên đến bảy năm, hỗ trợ các yêu cầu tuân thủ và phân tích dữ liệu dài hạn.

Các tính năng chính của CloudTrail Lake:

- **Lưu trữ và truy vấn tích hợp**: CloudTrail Lake tích hợp việc thu thập, lưu trữ, chuẩn bị và tối ưu hóa dữ liệu sự kiện để phân tích và truy vấn. Dữ liệu được chuyển đổi sang định dạng ** ORC** để truy vấn hiệu quả.
- **Giao diện truy vấn dựa trên SQL**: CloudTrail Lake cung cấp giao diện dựa trên SQL để truy vấn nhật ký của bạn, giao diện này đặc biệt hữu ích cho việc kiểm tra, điều tra bảo mật và khắc phục sự cố vận hành.
- **Event Retention**: Nhật ký được lưu giữ lên đến ** bảy năm**, cung cấp bản ghi dài hạn về hoạt động tài khoản.
- **Truy vấn dữ liệu**: CloudTrail Lake cho phép người dùng tạo truy vấn SQL tùy chỉnh hoặc sử dụng truy vấn mẫu để bắt đầu. Các truy vấn có thể bị hạn chế bởi tham số `eventTime` để giúp kiểm soát chi phí.
- **EKênh sự kiện**: Bạn có thể tạo các kênh để tích hợp các sự kiện CloudTrail với các dịch vụ và hệ thống bên ngoài, bao gồm tích hợp tích hợp với các đối tác như ** Okta**, ** LaunchDarkly** và ** Clumio**.

## ghi log và tích hợp CloudTrail với các dịch vụ AWS khác

CloudTrail hỗ trợ tích hợp với cả **Amazon S3** và ** Amazon CloudWatch Logs** để lưu trữ và xử lý dữ liệu nhật ký. Việc tích hợp với ** CloudWatch Logs** cho phép giám sát các mối đe dọa bảo mật và cung cấp khuôn khổ để đặt cảnh báo và phân tích nhật ký CloudTrail thông qua các công cụ như ** Logs Insights**, ** Contributor Insights** và ** CloudWatch Báo động**.

Bạn có thể tạo một **con đường đa vùng** trong tài khoản AWS của bạn, đảm bảo rằng nhật ký được ghi lại từ tất cả các vùng AWS và được lưu trữ trong bucket S3 tập trung nhằm mục đích bảo mật và tuân thủ. Ngoài ra, CloudTrail hỗ trợ ** con đường tổ chức**, cho phép bạn tạo dấu vết áp dụng cho tất cả tài khoản AWS trong một tổ chức.

## Các phương pháp thực hành tốt nhất để ghi log và phân tích CloudTrail

- Bật tính năng ghi log **CloudTrail** cho tất cả các vùng để đảm bảo giám sát toàn diện mọi hoạt động trên các tài nguyên AWS của bạn.
- Hãy cân nhắc sử dụng **CloudTrail Insights** để phát hiện và phản hồi các mẫu hoạt động bất thường, đặc biệt là các mẫu hoạt động liên quan đến lệnh gọi API ghi.
- Ghi trực tiếp CloudTrail vào Amazon S3 và CloudWatch Logs để hỗ trợ việc lưu trữ, giám sát và phân tích lâu dài.
- Thường xuyên xem lại nhật ký CloudTrail để đảm bảo rằng mọi thao tác xóa hoặc thay đổi tài nguyên đều được theo dõi và kiểm tra đúng cách.
- Sử dụng **CloudTrail Lake** để truy vấn nhật ký dựa trên SQL được tối ưu hóa và quản lý sự kiện tập trung trên môi trường AWS của bạn.
