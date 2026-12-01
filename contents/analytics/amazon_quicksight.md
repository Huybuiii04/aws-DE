# Amazon QuickSight

## Note ôn thi DEA-C01

- **Chọn QuickSight** cho dashboard BI và chia sẻ báo cáo; đề cương hiện hành dùng tên **Amazon Quick**; AWS hiện gọi phần BI là **AWS Quick Sight**. Nguồn có thể là Athena, Redshift hoặc RDS; công cụ BI trình bày dữ liệu và tương tác theo dataset.
- **SPICE** nhập dữ liệu vào bộ nhớ để tăng tốc dashboard và giảm tải nguồn. Dùng refresh theo lịch nếu chấp nhận độ trễ. **Direct query** đọc nguồn khi dashboard cần dữ liệu cập nhật hơn, nên hiệu năng phụ thuộc nguồn.
- **RLS** giới hạn dòng theo user/group, như mỗi quản lý chỉ xem doanh thu vùng mình. Quyền mở dashboard và quyền thấy dữ liệu là hai lớp riêng. Có thể tạo VPC connection cho nguồn private hỗ trợ.
- **Tự kiểm tra.** Dashboard nhiều người dùng, nguồn chậm và dữ liệu chỉ cần mới mỗi giờ? Dùng SPICE và refresh theo giờ.

[SPICE](https://docs.aws.amazon.com/quick/latest/userguide/spice.html) · [VPC connection](https://docs.aws.amazon.com/quick/latest/userguide/working-with-aws-vpc.html)

---

Amazon QuickSight là dịch vụ thông minh kinh doanh (BI) gốc trên nền tảng đám mây được quản lý hoàn toàn, giúp người dùng trong tổ chức dễ dàng—từ các nhà phân tích kinh doanh đến nhà phát triển và nhà khoa học dữ liệu—có được thông tin chi tiết từ dữ liệu của họ. QuickSight trao quyền cho các nhóm tạo và xuất bản bảng thông tin tương tác, thực hiện phân tích đặc biệt và nhanh chóng thu được thông tin chi tiết hữu ích về kinh doanh. Là một giải pháp serverless, QuickSight loại bỏ những lo ngại về quản lý cơ sở hạ tầng và mở rộng quy mô một cách liền mạch theo nhu cầu sử dụng, mang lại độ sẵn sàng và độ tin cậy cao.

## Tính năng chính của Amazon QuickSight

### Tích hợp dữ liệu và nguồn

QuickSight hỗ trợ tích hợp với nhiều nguồn dữ liệu khác nhau, cho phép tạo ra môi trường BI linh hoạt và toàn diện:

- **AWS Services**: Tích hợp liền mạch với các dịch vụ dữ liệu AWS như Amazon Redshift, RDS, S3 và Athena.
- **ZNguồn dữ liệu của bên thứ ba**: Kết nối với các cơ sở dữ liệu không phải AWS khác như PostgreSQL, MySQL và Snowflake, cũng như các nguồn tệp phẳng (ví dụ: tệp Excel và CSV).
- **SPICE Engine**: QuickSight được hỗ trợ bởi SPICE (Công cụ tính toán siêu nhanh, song song, trong bộ nhớ), lưu trữ dữ liệu ở định dạng trong bộ nhớ được tối ưu hóa để khám phá và trực quan hóa dữ liệu nhanh chóng. Công cụ này cho phép truy vấn và phân tích nhanh chóng trên các tập dữ liệu lớn mà không cần tăng hiệu năng của các truy vấn cơ sở dữ liệu trực tiếp liên tục.

> **Note**: Amazon QuickSight không hỗ trợ Amazon Kinesis Data Streams làm nguồn dữ liệu và do đó không phù hợp để phân tích dữ liệu truyền trực tuyến theo thời gian thực trực tiếp từ Kinesis.

### Làm mới dữ liệu và thông tin chi tiết theo thời gian thực

Việc sử dụng công cụ SPICE cho phép Amazon QuickSight đạt được sự cân bằng giữa hiệu suất bảng điều khiển và độ mới của dữ liệu:

- **Làm mới dữ liệu theo lịch trình**: Làm mới dữ liệu có thể được lên lịch hàng giờ, cung cấp thông tin chi tiết gần như theo thời gian thực mà không phải trả chi phí tính toán cho các truy vấn trực tiếp thường xuyên tới các nguồn như Amazon Redshift.
- **Truy vấn trực tiếp cho nhu cầu thời gian thực**: Đối với các trường hợp yêu cầu cập nhật theo thời gian thực, người dùng có thể chọn chế độ truy vấn trực tiếp, mặc dù điều này có thể gây ra một số độ trễ hiệu suất so với công cụ SPICE.

### Học máy và phân tích dự đoán

Amazon QuickSight kết hợp khả năng học máy trực tiếp trong nền tảng, mang lại những phân tích nâng cao cho người dùng doanh nghiệp mà không yêu cầu kiến thức chuyên môn về ML chuyên biệt:

- **Auto-narratives**: Sử dụng tính năng tạo ngôn ngữ tự nhiên (NLG) để tự động tạo thông tin chuyên sâu và diễn giải về trực quan hóa dữ liệu, giúp báo cáo dễ hiểu hơn.
- **Phát hiện bất thường**: Tận dụng thuật toán ML để xác định các mẫu bất thường trong dữ liệu, điều này có thể rất quan trọng để phát hiện sớm vấn đề hoặc xác định xu hướng.
- **Forecasting**: Cung cấp các công cụ phân tích dự đoán giúp tạo ra các xu hướng dự báo dựa trên các mẫu dữ liệu lịch sử, cho phép đưa ra quyết định chủ động.

### Trang tổng quan tương tác

Trang tổng quan của QuickSight hỗ trợ nhiều tùy chọn tương tác và tùy chỉnh để nâng cao mức độ tương tác của người dùng:

- **APhân tích đặc biệt**: Cho phép người dùng khám phá dữ liệu một cách tự do, tạo hình ảnh trực quan và thông tin chi tiết tùy chỉnh nếu cần.
- **Enhúng và chia sẻ**: Bảng thông tin có thể được nhúng trong các ứng dụng, cổng thông tin hoặc trang web và được chia sẻ một cách an toàn với các bên liên quan bên trong hoặc bên ngoài.
- **Trực quan hóa có thể tùy chỉnh**: Cung cấp nhiều lựa chọn trực quan hóa, chẳng hạn như biểu đồ thanh, biểu đồ đường, bản đồ nhiệt và bản đồ không gian địa lý, với khả năng tùy chỉnh để phù hợp với nhu cầu kinh doanh cụ thể.
- **Hỗ trợ di động**: Có thể truy cập trên thiết bị di động, cho phép người dùng theo dõi các số liệu và thông tin chi tiết chính khi đang di chuyển.

## Bảo mật cấp hàng (RLS)

Bảo mật cấp hàng (RLS) trong Amazon QuickSight là một tính năng kiểm soát quyền truy cập của người dùng vào dữ liệu ở cấp hàng trong trang tổng quan. RLS có thể được cấu hình để:

- **Giới hạn khả năng hiển thị dữ liệu**: Hạn chế một số hàng dữ liệu nhất định đối với các nhóm người dùng cụ thể hoặc người dùng cá nhân dựa trên quyền.
- **Cải thiện tính bảo mật và tuân thủ**: Đảm bảo dữ liệu nhạy cảm được giữ bí mật và tuân thủ các chính sách truy cập dữ liệu.
- **ZTruy cập dựa trên nhóm và người dùng**: Bằng cách tận dụng RLS, QuickSight cung cấp quyền truy cập phù hợp vào dữ liệu, đảm bảo rằng người dùng chỉ nhìn thấy thông tin liên quan đến họ.

## Trường hợp sử dụng và ứng dụng

Amazon QuickSight có thể được triển khai cho nhiều nhu cầu phân tích khác nhau:

- **Phân tích bán hàng và tiếp thị**: Tạo thông tin chi tiết về hiệu suất bán hàng, hành vi của khách hàng và hiệu quả của chiến dịch tiếp thị.
- **Bảng thông tin hoạt động**: Giám sát các số liệu hoạt động giữa các phòng ban, giúp các nhóm theo dõi hiệu suất, xác định các điểm nghẽn và nâng cao hiệu quả.
- **Báo cáo tài chính**: Tạo điều kiện thuận lợi cho việc báo cáo và dự báo tài chính, cho phép các nhóm tài chính phân tích ngân sách, chi phí và xu hướng doanh thu.
- **Phân tích sản phẩm**: Hiểu xu hướng sử dụng và áp dụng sản phẩm để đưa ra chiến lược phát triển sản phẩm và thành công của khách hàng.

## Quản lý bảo mật và truy cập

QuickSight tích hợp với AWS Identity and Access Management (IAM) và hỗ trợ kiểm soát truy cập đa cấp:

- **Quyền người dùng**: Kiểm soát quyền truy cập của người dùng vào trang tổng quan, nguồn dữ liệu và tính năng dựa trên vai trò hoặc quyền cụ thể.
- **Tích hợp với AWS IAM và Active Directory**: Hỗ trợ tích hợp với AWS IAM và Amazon QuickSight's Enterprise Edition cũng cho phép tích hợp với Active Directory để quản lý người dùng tập trung.
- **Encryption**: Cung cấp mã hóa khi lưu trữ và đang truyền để bảo vệ dữ liệu, phù hợp với các phương pháp bảo mật tốt nhất của AWS.
