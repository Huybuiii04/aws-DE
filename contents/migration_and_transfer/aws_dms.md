# AWS Database Migration Service (AWS DMS)

## Note ôn thi DEA-C01

- **Chọn DMS** khi cần nạp database ban đầu, sao chép thay đổi liên tục (CDC) hoặc cả hai. CDC đọc log giao dịch, nên bật cơ chế log và retention tương ứng. Với engine khác nhau, đánh giá/chuyển schema bằng DMS Schema Conversion hoặc AWS SCT theo kịch bản.
- **Đích**: có thể ghi vào database hỗ trợ, S3 cho data lake, hoặc Redshift cho DWH. Với S3, dự trù cách nhận biết bản ghi insert/update/delete và áp lại theo business key. Để giảm downtime, đợi CDC bắt kịp trước cutover.
- **Chẩn đoán**: theo dõi `CDCLatencySource` và `CDCLatencyTarget`, kiểm tra log và tốc độ apply. Replication cần kết nối tới hai endpoint theo routing, security group và cơ chế xác thực phù hợp. Không có quy tắc chung phải cùng AZ/VPC với đích.
- **Tự kiểm tra.** Chuyển bảng PostgreSQL sang S3 và tiếp tục đưa thay đổi sau lần nạp đầu? Chọn task full load + CDC, cấu hình log nguồn và xử lý bản ghi tại sink.

[AWS DMS](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html) · [CDC](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Task.CDC.html)

---

AWS Database Migration Service (AWS DMS) là một dịch vụ đám mây mạnh mẽ cho phép di chuyển cơ sở dữ liệu nhanh chóng, an toàn và linh hoạt sang AWS. Với sự hỗ trợ cho cả di chuyển đồng nhất và không đồng nhất, AWS DMS đơn giản hóa quá trình di chuyển cơ sở dữ liệu giữa các môi trường tại chỗ, cơ sở dữ liệu AWS và trên các dịch vụ cơ sở dữ liệu AWS khác nhau.

## Các tính năng và khả năng chính

### **1. Khả năng tương thích cơ sở dữ liệu nguồn và đích**

AWS DMS hỗ trợ nhiều loại cơ sở dữ liệu dưới dạng nguồn và mục tiêu:

#### **Các nguồn được hỗ trợ**

- Cơ sở dữ liệu tại chỗ và các phiên bản Amazon EC2: Oracle, Máy chủ MS SQL, MySQL, MariaDB, PostgreSQL, MongoDB, SAP, DB2.
- Cơ sở dữ liệu AWS: Amazon RDS (bao gồm Aurora), Amazon S3, DocumentDB.
- Microsoft Azure: Cơ sở dữ liệu Azure SQL.

#### **Mục tiêu được hỗ trợ**

- Cơ sở dữ liệu tại chỗ và Phiên bản Amazon EC2: Oracle, Máy chủ MS SQL, MySQL, MariaDB, PostgreSQL, SAP.
- Cơ sở dữ liệu AWS: Amazon RDS, Redshift, DynamoDB, Amazon S3.
- Các dịch vụ của AWS: OpenSearch Service, Kinesis Data Streams, Apache Kafka, Amazon Neptune, Redis và Babelfish.

### **2. Hỗ trợ di chuyển cho nhiều tình huống khác nhau**

AWS DMS được thiết kế để xử lý nhiều tác vụ di chuyển khác nhau:

- **HDi chuyển đồng nhất**: Ví dụ: Oracle sang Oracle.
- **HDi chuyển không đồng nhất**: Ví dụ: Máy chủ Microsoft SQL sang Amazon Aurora.

Dịch vụ này cũng hỗ trợ **sao chép dữ liệu liên tục** bằng cách sử dụng Change Data Capture (CDC), đảm bảo đồng bộ hóa gần như thời gian thực giữa cơ sở dữ liệu nguồn và đích.

Cơ sở dữ liệu nguồn vẫn hoạt động đầy đủ trong quá trình di chuyển, giảm thiểu thời gian ngừng hoạt động đối với các ứng dụng dựa trên cơ sở dữ liệu

### **3. Chuyển đổi lược đồ và di chuyển dữ liệu**

AWS DMS cung cấp các công cụ để chuyển đổi lược đồ và di chuyển dữ liệu liền mạch:

- **Chuyển đổi lược đồ**: Tự động chuyển đổi lược đồ để di chuyển không đồng nhất. Ví dụ:
  - **OLTP** (Máy chủ SQL hoặc Oracle) đến MySQL, PostgreSQL hoặc Aurora.
  - **OLAP** (Teradata hoặc Oracle) tới Amazon Redshift.
- **Chuyển đổi dữ liệu**: AWS DMS tự động xử lý tất cả các chuyển đổi loại dữ liệu cần thiết trong quá trình di chuyển.

Đối với nhu cầu chuyển đổi lược đồ nâng cao, người dùng có thể tận dụng Công cụ chuyển đổi lược đồ **AWS (AWS SCT)** để chuyển đổi cục bộ các lược đồ nguồn trước khi bắt đầu di chuyển.

## Sao chép dữ liệu liên tục (CDC)

AWS DMS sử dụng CDC (Thu thập dữ liệu thay đổi) để sao chép liên tục, cho phép đồng bộ hóa gần như thời gian thực giữa các cơ sở dữ liệu. Có hai loại nhiệm vụ sao chép:

1. **Full Load + CDC**: Di chuyển dữ liệu hiện có và tiếp tục đồng bộ hóa các thay đổi tiếp theo.
2. **ZCDC Only**: Đồng bộ hóa các thay đổi đang diễn ra sau lần di chuyển đầu tiên.

CDC thu thập các thay đổi từ nhật ký cơ sở dữ liệu bằng cách sử dụng API gốc của công cụ nguồn, đảm bảo sao chép hiệu quả và chính xác.

## Di chuyển sang Amazon S3 và Amazon Redshift

AWS DMS hỗ trợ di chuyển trực tiếp sang **Amazon S3** và ** Amazon Redshift**:

- **Amazon S3Z**: Dữ liệu được ghi ở định dạng ** CSV** theo mặc định nhưng có thể được lưu trữ ở định dạng ** Apache Parquet** để lưu trữ nhỏ gọn hơn và truy vấn nhanh hơn.
- **Amazon Redshift**:
  - Cụm Amazon Redshift phải nằm trong cùng một tài khoản AWS và cùng Vùng AWS với phiên bản sao chép.
  - Dữ liệu lần đầu tiên được chuyển đến bucket Amazon S3.
  - AWS DMS chuyển dữ liệu sang các bảng thích hợp trong Redshift.

## Kiến trúc triển khai

### **1. Phiên bản sao chép**

AWS DMS sử dụng **trường hợp sao chép**, được triển khai trên phiên bản Amazon EC2 trong đám mây riêng ảo (VPC). Bạn sử dụng phiên bản sao chép này để thực hiện di chuyển cơ sở dữ liệu của mình. Những lợi ích chính bao gồm:

- **Tính sẵn sàng cao**: Khi triển khai Multi-AZ, AWS DMS tự động cung cấp và duy trì bản sao dự phòng đồng bộ của phiên bản sao chép trong Vùng sẵn sàng khác. Phiên bản sao chép chính được sao chép đồng bộ trên các Vùng sẵn sàng thành bản sao dự phòng.
- **Hỗ trợ chuyển đổi dự phòng**: Đảm bảo gián đoạn tối thiểu trong trường hợp xảy ra lỗi.

### **2. Bảo mật**

- **SSL Encryption**: Kết nối an toàn giữa cơ sở dữ liệu nguồn và đích bằng chứng chỉ SSL.
- Triển khai **Multi-AZ**: Nâng cao độ tin cậy với khả năng dự phòng dữ liệu và giảm độ trễ đột biến.

## Các trường hợp sử dụng nâng cao

### **1. Tích hợp liên tục cơ sở dữ liệu**

AWS DMS hỗ trợ sao chép thời gian thực từ cơ sở dữ liệu giao dịch như Amazon Aurora sang các hệ thống phân tích như Amazon Redshift, cho phép tích hợp liền mạch các quy trình phân tích.

### **2. Mục tiêu phát trực tuyến**

AWS DMS có thể di chuyển dữ liệu sang các dịch vụ phát trực tuyến như:

- Amazon Kinesis.
- Amazon Managed Streaming for Apache Kafka (Amazon MSK).

### **3. Di chuyển tự phục hồi và kiên cường**

AWS DMS cung cấp khả năng tự phục hồi mạnh mẽ, đảm bảo quá trình di chuyển có khả năng chịu lỗi và tiếp tục suôn sẻ bất chấp sự gián đoạn.

## Tóm tắt

AWS Database Migration Service là một công cụ thiết yếu cho các tổ chức muốn di chuyển cơ sở dữ liệu sang AWS một cách an toàn và hiệu quả. Tính linh hoạt của nó trong việc hỗ trợ các công cụ cơ sở dữ liệu khác nhau, kết hợp với các tính năng như **schema chuyển đổi**, ** sao chép liên tục** và ** Multi-AZ triển khai**, khiến nó trở thành một giải pháp toàn diện cho việc di chuyển cơ sở dữ liệu.

**Lợi ích chính**:

- Giảm thiểu thời gian chết với việc sao chép liên tục.
- Di chuyển đơn giản hóa workload OLTP và OLAP.
- Khả năng tương thích rộng trên các công cụ cơ sở dữ liệu và dịch vụ AWS.
- Hỗ trợ chuyển đổi dự phòng và tính sẵn sàng cao thông qua triển khai Multi-AZ.

AWS DMS trao quyền cho các doanh nghiệp hiện đại hóa môi trường cơ sở dữ liệu của họ, tận dụng hệ sinh thái mạnh mẽ của AWS để đạt được khả năng mở rộng, tính linh hoạt và tiết kiệm chi phí.
