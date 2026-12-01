# Amazon Managed Grafana

## Note ôn thi DEA-C01

- **Chọn Managed Grafana** cho dashboard vận hành kết hợp metric/log từ CloudWatch, Prometheus, OpenSearch và nguồn được hỗ trợ. Workspace là môi trường Grafana, data source cung cấp dữ liệu phía sau.
- **Phân biệt**: CloudWatch thu metric và log AWS. Grafana truy vấn, trực quan hóa và cảnh báo trên nguồn đã kết nối. AWS Quick Sight phù hợp dashboard BI cho người dùng nghiệp vụ.
- **Tự kiểm tra.** Đội vận hành cần đặt metric Prometheus và CloudWatch của pipeline trên cùng dashboard? Kết nối cả hai vào Managed Grafana và cấp quyền đọc datasource.

[Amazon Managed Grafana](https://docs.aws.amazon.com/grafana/latest/userguide/what-is-Amazon-Managed-Service-Grafana.html)

---

Amazon Managed Grafana là dịch vụ được quản lý hoàn toàn, cung cấp nền tảng mạnh mẽ để trực quan hóa và phân tích các số liệu cũng như nhật ký từ nhiều nguồn dữ liệu AWS khác nhau. Grafana là một công cụ nguồn mở được sử dụng rộng rãi để giám sát và trực quan hóa dữ liệu chuỗi thời gian và Amazon Managed Grafana mang lại những khả năng tương tự với những lợi ích bổ sung của dịch vụ an toàn, có thể mở rộng và được quản lý hoàn toàn. Dịch vụ này cho phép bạn dễ dàng tạo bảng thông tin, đặt cấu hình cảnh báo và phân tích dữ liệu từ nhiều nguồn, đồng thời đơn giản hóa chi phí quản lý.

## Tính năng chính của Amazon Managed Grafana

- **Tích hợp Grafana nguồn mở**: Amazon Managed Grafana sử dụng nền tảng Grafana phổ biến, một công cụ nguồn mở cho phép trang tổng quan có thể tùy chỉnh và khả năng trực quan hóa dữ liệu nâng cao. Nó hỗ trợ nhiều nguồn dữ liệu, giúp các nhóm tạo ra các chế độ xem thống nhất về ứng dụng, cơ sở hạ tầng và số liệu dịch vụ của họ.

- **Quản lý người dùng**: Được tích hợp với Trung tâm nhận dạng IAM (trước đây là AWS SSO) và/hoặc SAML để xác thực người dùng, giúp quản lý quyền truy cập giữa người dùng và nhóm dễ dàng hơn. Việc tích hợp này giúp đảm bảo quản lý người dùng tập trung và an toàn cho môi trường AWS.

- **Scalability**: Amazon Managed Grafana được quản lý hoàn toàn và tự động thay đổi quy mô để đáp ứng nhu cầu của bạn, cho dù bạn đang giám sát một vài hệ thống hay xử lý dữ liệu từ cơ sở hạ tầng lớn, phức tạp.

- **Security**: Dịch vụ được mã hóa cả khi truyền và khi lưu trữ, đảm bảo rằng tất cả dữ liệu giám sát của bạn vẫn được bảo mật. Bạn cũng có thể tích hợp AWS Key Management Service (KMS) để quản lý khóa mã hóa, cung cấp khả năng kiểm soát nâng cao đối với bảo mật dữ liệu.

- **AWS Tích hợp nguồn dữ liệu**: Dịch vụ tích hợp liền mạch với nhiều dịch vụ AWS khác nhau, cho phép bạn lấy dữ liệu trực tiếp từ các nguồn phổ biến như:
  - **CloudWatch**: Để giám sát các tài nguyên và ứng dụng AWS.
  - **OpenSearch**: Để trực quan hóa nhật ký và dữ liệu tìm kiếm.
  - **Timestream**: Dành cho dữ liệu chuỗi thời gian, lý tưởng cho IoT và các ứng dụng vận hành.
  - **Athena**: Để truy vấn dữ liệu S3 bằng SQL.
  - **Redshift**: Để phân tích các tập dữ liệu lớn được lưu trữ trong Amazon Redshift.
  - **X-Ray**: Để theo dõi phân tán các ứng dụng và vi dịch vụ.

- **ADịch vụ được quản lý của Mazon dành cho Prometheus (AMP)**: Grafana tích hợp trực tiếp với AMP để trực quan hóa các chỉ số Prometheus, giúp giám sát các ứng dụng trong vùng chứa dễ dàng hơn, đặc biệt là trong môi trường Kubernetes.

- **ETích hợp bên ngoài mở rộng**: Ngoài các nguồn dữ liệu gốc AWS, Amazon Managed Grafana còn hỗ trợ tích hợp với nhiều nguồn dữ liệu bên ngoài khác nhau như:
  - **GitHub**, ** Google**, ** Azure**: Để giám sát trên nền tảng đám mây.
  - **MySQL**, ** Redis**, ** JSON**: Dành cho cơ sở dữ liệu và số liệu dành riêng cho ứng dụng.
  - **OpenTelemetry**: Để thu thập và trực quan hóa dấu vết cũng như số liệu từ các vi dịch vụ.

- **ACảnh báo và thông báo**: Amazon Managed Grafana hỗ trợ cảnh báo dựa trên các truy vấn tùy chỉnh của bạn, giúp các nhóm luôn được thông báo về các vấn đề khi chúng xảy ra. Nó tích hợp với nhiều kênh thông báo khác nhau, bao gồm Amazon SNS, email và các hệ thống cảnh báo khác.

## Trường hợp sử dụng

- **Giám sát cơ sở hạ tầng**: Theo dõi tình trạng và hiệu suất của các tài nguyên và ứng dụng AWS của bạn bằng cách trực quan hóa các số liệu và nhật ký.
- **Giám sát bảo mật**: Kết hợp dữ liệu từ AWS CloudTrail, GuardDuty và các dịch vụ khác để giám sát các sự kiện bảo mật trong thời gian thực.
- **Giám sát ứng dụng**: Trực quan hóa dữ liệu từ Amazon X-Ray và các công cụ giám sát khác để đảm bảo hiệu suất ứng dụng và phát hiện các điểm bất thường.
- **Phân tích nhật ký**: Sử dụng bảng thông tin Grafana để phân tích nhật ký từ Amazon OpenSearch và CloudWatch Logs, cho phép giám sát và khắc phục sự cố nhật ký theo thời gian thực.

### Định giá

Giá của Amazon Managed Grafana dựa trên số lượng người dùng đang hoạt động, lượng dữ liệu được nhập và số lượng trang tổng quan được tạo. Giá cả có thể thay đổi dựa trên các yếu tố như:

- Số lượng nguồn dữ liệu được tích hợp.
- Quy mô của môi trường AWS đang được theo dõi.
- Khối lượng số liệu và nhật ký được nhập để trực quan hóa và cảnh báo.
