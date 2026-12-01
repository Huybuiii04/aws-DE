# Amazon Managed Streaming for Apache Kafka (Amazon MSK)

## Note ôn thi DEA-C01

- **Chọn Amazon MSK** khi hệ thống cần giao thức, API và hệ sinh thái Apache Kafka. Producer ghi vào topic, partition cho phép xử lý song song, consumer group theo dõi offset. Nhiều group có thể đọc cùng topic độc lập.
- **MSK Connect** chạy Kafka Connect connector để đưa dữ liệu vào/ra Kafka. **MSK Serverless** tự quản lý năng lực broker. **Provisioned** phù hợp khi cần kiểm soát cấu hình broker và hạ tầng nhiều hơn.
- **Sự cố**: consumer lag tăng thì kiểm tra tốc độ xử lý và độ lệch giữa partition. Tăng số consumer trong group chỉ tăng song song đến số partition có thể gán. IAM hoặc cơ chế Kafka hỗ trợ khác do loại cluster và cấu hình quyết định.
- **Tự kiểm tra.** Đội đã có Kafka producer và sink connector, cần chuyển lên AWS ít sửa code? Dùng MSK và MSK Connect.

[Amazon MSK](https://docs.aws.amazon.com/msk/latest/developerguide/what-is-msk.html)

---

Amazon Managed Streaming for Apache Kafka (Amazon MSK) là dịch vụ AWS được quản lý hoàn toàn được thiết kế để đơn giản hóa quá trình xây dựng và chạy các ứng dụng tận dụng Apache Kafka để truyền dữ liệu. Apache Kafka là một nền tảng nguồn mở được sử dụng rộng rãi để xây dựng các đường truyền dữ liệu thời gian thực và các ứng dụng phát trực tuyến, có khả năng xử lý dữ liệu thông lượng cao, độ trễ thấp. Với Amazon MSK, người dùng có thể sử dụng API của Kafka để tích hợp liền mạch với các hồ dữ liệu, đồng bộ hóa cơ sở dữ liệu cũng như hỗ trợ các ứng dụng phân tích và học máy—cung cấp giải pháp thay thế cho AWS Kinesis để truyền phát các giải pháp dữ liệu.

Amazon MSK sử dụng các phiên bản Amazon EC2 để lưu trữ các broker Kafka trong một cụm được quản lý. Mỗi broker là một máy chủ chịu trách nhiệm duy trì các chủ đề và phân vùng Kafka, lưu trữ dữ liệu đã xuất bản và cho phép consumer đọc từ các phân vùng này. Bằng cách sử dụng Amazon MSK, khách hàng sẽ có được cụm Kafka được quản lý, tự động triển khai, mở rộng quy mô và bảo trì đồng thời cho phép người dùng làm việc với API gốc của Kafka.

## Các tính năng và khả năng chính

### 1. Tính sẵn sàng và độ bền cao

Amazon MSK được thiết kế để đảm bảo tính khả dụng và độ bền cao:

- **Multi-AZ Sao chép dữ liệu:** Dữ liệu được sao chép tự động trên nhiều vùng sẵn sàng (AZ) trong một khu vực, đảm bảo khả năng phục hồi khi xảy ra lỗi phần cứng và hỗ trợ các hoạt động liên tục.
- **Khả năng mở rộng:** Amazon MSK hỗ trợ cả tỷ lệ dọc và ngang, cho phép thay đổi kích thước cụm mà không gây ra thời gian chết, giúp nó có khả năng thích ứng cao với các nhu cầu xử lý dữ liệu khác nhau.

### 2. Khả năng tương thích hệ sinh thái Kafka

Amazon MSK cung cấp khả năng tương thích hoàn toàn với hệ sinh thái Apache Kafka nguồn mở. Nó cho phép các hoạt động trên mặt phẳng điều khiển (như tạo, cập nhật và xóa các cụm) và hỗ trợ các hoạt động trên mặt phẳng dữ liệu Kafka gốc (chẳng hạn như sản xuất và tiêu thụ dữ liệu). Việc sử dụng các phiên bản Kafka nguồn mở cho phép tích hợp liền mạch với các công cụ, plugin và ứng dụng Kafka hiện có mà không yêu cầu thay đổi mã hiện có.

### 3. Cấu hình kích thước tin nhắn linh hoạt

Theo mặc định, Amazon MSK đặt kích thước tin nhắn tối đa là 1 MB, phù hợp với các cấu hình Kafka phổ biến. Tuy nhiên, người dùng có thể điều chỉnh giới hạn này nếu ứng dụng của họ yêu cầu tin nhắn lớn hơn, giúp nó phù hợp với các trường hợp sử dụng liên quan đến tập dữ liệu lớn trên mỗi tin nhắn.

## Kiểm soát truy cập và bảo mật

Amazon MSK cung cấp mô hình quyền chi tiết bằng cách sử dụng Danh sách kiểm soát truy cập (ACL) của Apache Kafka. Hệ thống này chỉ định ứng dụng nào có thể đọc hoặc ghi vào các chủ đề cụ thể, cung cấp cơ chế an toàn và chính xác để kiểm soát truy cập. Cài đặt kiểm soát truy cập tuân theo định dạng sau:

- **Principal P là [Được phép/Từ chối] Hoạt động O Từ Máy chủ H trên bất kỳ Tài nguyên R nào khớp với ResourcePattern RP**

Theo mặc định, Amazon MSK đặt `allow.everyone.if.no.acl.found` thành `true`, nghĩa là nếu không có ACL nào được đặt trên tài nguyên thì tất cả chủ thể đều có quyền truy cập vào tài nguyên đó. Tuy nhiên, ACL có thể được tùy chỉnh để hạn chế quyền truy cập, đặc biệt hữu ích trong các trường hợp mà chính sách bảo mật hoặc kiến trúc vi dịch vụ yêu cầu sự cách ly nghiêm ngặt giữa các dịch vụ.

Ví dụ: trong trường hợp một vi dịch vụ bắt đầu nhận dữ liệu ngoài ý muốn từ các dịch vụ khác, ACL có thể được định cấu hình để hạn chế quyền truy cập vào từng chủ đề Amazon MSK, ngăn chặn việc truy cập dữ liệu trái phép và đảm bảo luồng dữ liệu an toàn cho từng vi dịch vụ.

## MSK Kết nối

Amazon MSK bao gồm **MSK Connect**, một tiện ích mở rộng giúp đơn giản hóa việc di chuyển dữ liệu vào và ra khỏi cụm Kafka. Được xây dựng trên Kafka Connect (v2.7.1), MSK Connect cho phép người dùng triển khai các trình kết nối được quản lý tích hợp Kafka với cơ sở dữ liệu, hệ thống tệp và chỉ mục tìm kiếm. Các trường hợp sử dụng phổ biến bao gồm:

- **Amazon S3 và Tích hợp OpenSearch:** MSK Connect bao gồm các trình kết nối để di chuyển dữ liệu đến/từ Amazon S3 và Amazon OpenSearch Service.
- **Trình kết nối tùy chỉnh và bên thứ ba:** Hỗ trợ trình kết nối từ các đối tác, chẳng hạn như Debezium, có thể ghi lại nhật ký thay đổi cơ sở dữ liệu để xử lý Kafka.

MSK Connect tự động điều chỉnh quy mô theo workload và cung cấp mô hình định giá theo mức sử dụng, giảm thiểu chi phí vận hành bằng cách chỉ tính phí cho các tài nguyên được sử dụng.

### MSK Serverless

Amazon MSK cung cấp tùy chọn **Serverless** cho người dùng đang tìm kiếm khả năng phát trực tuyến Kafka mà không cần quản lý và mở rộng dung lượng cụm. MSK Serverless tự động cung cấp và chia tỷ lệ các phân vùng Kafka cũng như tính toán tài nguyên, đồng thời hoạt động với mô hình định giá dựa trên thông lượng. Loại cụm này lý tưởng cho các ứng dụng cần công suất linh hoạt và hiệu quả chi phí vì nó mở rộng quy mô dựa trên nhu cầu.

## So sánh Amazon MSK và Kinesis Data Streams

| Tính năng                     | Amazon MSK (Kafka)                                              | Kinesis Data Streams                                          |
|-----------------------------|-----------------------------------------------------------------|---------------------------------------------------------------|
| **Kiến trúc & Quản lý** | Kafka mã nguồn mở với mô hình chủ đề được phân vùng; yêu cầu một số cấu hình thủ công (ví dụ: quản lý phân vùng). | Kiến trúc dựa trên shard độc quyền của AWS; được quản lý bởi AWS với sự can thiệp tối thiểu của người dùng. |
| **Kích thước và thông lượng tin nhắn** | Kích thước tin nhắn có thể tùy chỉnh cho tải trọng lớn hơn. Mở rộng thông lượng linh hoạt dựa trên tài nguyên cụm. | Đã sửa lỗi giới hạn kích thước tin nhắn với thông lượng cao cho các gói dữ liệu nhỏ hơn. |
| **Bảo mật và xác thực** | Cung cấp các tùy chọn bảo mật mở rộng (ví dụ: tích hợp mTLS, SASL/SCRAM, IAM). | Bảo mật mạnh mẽ nhưng ít chi tiết hơn; tích hợp với AWS IAM để kiểm soát truy cập. |
| **Tích hợp và hệ sinh thái** | Thích hợp cho hệ sinh thái Kafka; cho phép tích hợp với các công cụ Kafka bên ngoài. | Lấy AWS làm trung tâm, lý tưởng cho cơ sở hạ tầng đã được tích hợp sâu với AWS. |

## Bảo mật

Amazon MSK cung cấp các biện pháp bảo mật toàn diện để bảo vệ dữ liệu, kiểm soát mạng và quản lý danh tính.

### Mã hóa dữ liệu

- **Mã hóa trong quá trình chuyển tiếp:** Hỗ trợ TLS để di chuyển dữ liệu giữa các broker và liên lạc giữa broker khách hàng, bảo vệ việc trao đổi dữ liệu.
- **Emã hóa ở phần còn lại:** Sử dụng AWS Key Management Service (KMS) để mã hóa dữ liệu được lưu trữ trong các ổ Amazon EBS, đảm bảo dữ liệu vẫn được bảo vệ ở phần còn lại.

### An ninh mạng

- Tích hợp **VPC:** MSK tích hợp với Amazon VPC, cho phép quản trị viên kiểm soát ranh giới mạng.
- **Ủy quyền nhóm bảo mật:** Cho phép người dùng chỉ định các nhóm bảo mật để kiểm soát quyền truy cập mạng vào cụm MSK.

### Kiểm soát truy cập và xác thực

- **Xác thực broker khách hàng:** MSK hỗ trợ các giao thức mTLS và SASL/SCRAM, đảm bảo xác minh khách hàng an toàn.
- **Ủy quyền với ACL:** Kafka ACL cung cấp các quyền chi tiết để kiểm soát quyền truy cập chủ đề.
- **IAM Kiểm soát truy cập:** Người dùng có thể tận dụng các chính sách AWS IAM để xác thực và ủy quyền trong hệ sinh thái AWS.

## Giám sát và quan sát

Giám sát là điều cần thiết để duy trì hiệu suất, tình trạng và độ tin cậy của cụm MSK. AWS cung cấp một số công cụ để quan sát và quản lý cụm MSK.

### Số liệu CloudWatch

Amazon MSK được tích hợp với Amazon CloudWatch, cho phép người dùng truy cập các số liệu chi tiết về tình trạng và hiệu suất của cụm:

- **Giám sát cơ bản:** Theo dõi các số liệu cần thiết về hiệu suất và tình trạng ở cấp cụm.
- **EGiám sát nâng cao:** Cung cấp các số liệu bổ sung cấp broker để có thông tin chi tiết hơn.
- **Giám sát cấp chủ đề:** Cung cấp các số liệu theo chủ đề cụ thể, cho phép giám sát luồng dữ liệu chi tiết.

### Tích hợp Prometheus

MSK hỗ trợ Prometheus, một công cụ giám sát nguồn mở, để thu thập số liệu chi tiết:

- **JMX Trình xuất:** Xuất số liệu Phần mở rộng quản lý Java (JMX), cho phép giám sát chi tiết.
- Trình xuất **Node:** Thu thập các số liệu cấp hệ thống, bao gồm mức sử dụng CPU và ổ đĩa, để giám sát cơ sở hạ tầng cơ bản.

### Tùy chọn ghi log

Amazon MSK hỗ trợ ghi log vào các dịch vụ AWS khác nhau để tăng khả năng quan sát:

- Nhật ký môi giới **CloudWatch Logs:** MSK có thể được gửi đến CloudWatch, cho phép lưu trữ và phân tích nhật ký tập trung.
- **Amazon S3:** Nhật ký broker có thể được lưu trữ lâu dài trong Amazon S3, thích hợp cho việc kiểm tra và phân tích ngoại tuyến.
- **Kinesis Data Streams:** Hỗ trợ truyền nhật ký trực tuyến vào Kinesis Data Streams để xử lý và phân tích theo thời gian thực.
