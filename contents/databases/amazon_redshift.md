# Amazon Redshift

## Note ôn thi DEA-C01

- **Chọn Redshift** cho OLAP SQL/BI trên dữ liệu lớn. MPP chia xử lý giữa compute; columnar storage giảm đọc thừa. Dùng Serverless khi muốn quản lý namespace/workgroup thay cho cluster, hoặc provisioned khi cần kiểm soát capacity theo node.
- **Đưa dữ liệu vào/ra**: dùng `COPY` cho nạp song song từ S3, staging + `MERGE` khi cần upsert, `UNLOAD` để xuất query result ra S3. Spectrum dùng external table để đọc S3. Federated Query đọc nguồn quan hệ hỗ trợ. Data sharing chia sẻ bảng Redshift trực tiếp giữa consumer/producer tương thích.
- **Tối ưu**: distribution style ảnh hưởng skew và lượng dữ liệu di chuyển khi join. Sort key giúp bỏ qua block, encoding giảm dung lượng, `ANALYZE` cập nhật thống kê, `VACUUM` xử lý bố cục hoặc không gian tùy chế độ. Dùng `AUTO` khi chưa có căn cứ tuning thủ công.
- **Chẩn đoán**: dùng `SYS_QUERY_HISTORY` để xem trạng thái, queue và thời gian chạy; xem query plan, skew và scan trước khi tăng compute. Workload management giúp quản lý cạnh tranh tài nguyên. Database audit logging theo dõi truy cập SQL; CloudTrail ghi API quản trị dịch vụ.
- **Tự kiểm tra.** Join fact lớn với dimension lớn và plan báo redistributing? Kiểm tra distribution key của hai bảng, độ lệch dữ liệu và key join. Với dimension nhỏ, cân nhắc `ALL` nếu chi phí lưu bản sao phù hợp.

[Amazon Redshift](https://docs.aws.amazon.com/redshift/latest/mgmt/welcome.html) · [Table design](https://docs.aws.amazon.com/redshift/latest/dg/c_designing-tables-best-practices.html) · [SYS_QUERY_HISTORY](https://docs.aws.amazon.com/redshift/latest/dg/SYS_QUERY_HISTORY.html)

---

Amazon Redshift là dịch vụ kho dữ liệu đám mây quy mô petabyte, được quản lý hoàn toàn, được thiết kế để lưu trữ và phân tích nhanh chóng và có thể mở rộng các tập dữ liệu lớn. Nó được xây dựng để thực hiện các truy vấn và phân tích phức tạp trên một lượng lớn dữ liệu có cấu trúc và bán cấu trúc.

Amazon Redshift là hệ thống quản lý cơ sở dữ liệu quan hệ (RDBMS) cung cấp chức năng tương tự như các nền tảng RDBMS thông thường, bao gồm các tính năng xử lý giao dịch trực tuyến (OLTP) như chèn và xóa dữ liệu. Tuy nhiên, Redshift được tối ưu hóa để phân tích và báo cáo dữ liệu hiệu suất cao, đặc biệt đối với các tập dữ liệu lớn.

A Redshift kho dữ liệu bao gồm một cụm tài nguyên máy tính được gọi là **nút**. Các nút này được nhóm lại với nhau thành một ** cụm**và nếu cụm được cung cấp hai nút điện toán trở lên, thì một nút bổ sung ** nút lãnh đạo** được sử dụng để điều phối các nút tính toán và xử lý giao tiếp với các hệ thống bên ngoài.

## Kiến trúc nút và cụm

- **Leader Node**: Nút lãnh đạo chịu trách nhiệm quản lý thông tin liên lạc giữa các ứng dụng khách và các nút điện toán, phân tích cú pháp và phát triển kế hoạch thực hiện cũng như phân phối workload. Nút dẫn đầu xử lý các truy vấn không yêu cầu nút điện toán và phân bổ dữ liệu cho các nút điện toán khi cần thiết.

- **Các nút tính toán**: Các nút này thực hiện công việc xử lý dữ liệu nặng nề. Mỗi nút điện toán có CPU và bộ nhớ chuyên dụng riêng, dựa trên loại nút của nó. Các nút điện toán được phân vùng thành ** slices**, chịu trách nhiệm xử lý một phần workload.

- **Slices**: Mỗi lát được phân bổ một phần bộ nhớ và dung lượng ổ đĩa của nút điện toán, cho phép xử lý song song workload trên các nút. Kiến trúc này giúp tăng tốc độ tải dữ liệu và thực hiện truy vấn.

Khi workload tăng lên, bạn có thể mở rộng quy mô cụm Redshift của mình bằng cách thêm nhiều nút hơn, nâng cấp loại nút hoặc cả hai.

## Phân phối và lưu trữ dữ liệu

- **Khóa phân phối**: Khi tạo bảng, bạn có thể chỉ định một ** khóa phân phối** giúp phân phối dữ liệu trên các lát và nút. Điều này cho phép xử lý song song và thực hiện truy vấn hiệu quả.

- **Phân tách lưu trữ**: Theo truyền thống, trong kho dữ liệu, các tài nguyên lưu trữ và điện toán được kết hợp chặt chẽ với nhau. Redshift tách riêng các tài nguyên này, tận dụng ** Amazon S3** để lưu trữ ở quy mô petabyte, có thể mở rộng. Dữ liệu thường xuyên truy cập (nóng) được lưu trữ trong bộ lưu trữ cục bộ dựa trên ** SSD** để truy cập nhanh. Khi bộ nhớ cục bộ đầy, Redshift sẽ tự động tràn dữ liệu sang Amazon S3 mà không cần can thiệp thủ công. Điều này cung cấp dung lượng lưu trữ hầu như không giới hạn trong khi vẫn duy trì hiệu suất.

## Tải dữ liệu và hiệu suất

- **Xử lý song song**: Redshift sử dụng xử lý song song để xử lý các tập dữ liệu lớn hiệu quả hơn. Bằng cách chia dữ liệu thành các phần nhỏ hơn và xử lý các phần này song song trên các nút điện toán, Redshift tăng tốc cả hiệu suất tải dữ liệu và truy vấn.

- **Compression**: Nén dữ liệu trong Redshift giúp giảm chi phí lưu trữ và tăng tốc độ tải và truy vấn dữ liệu. Bạn có thể chọn từ một số mã hóa nén để phù hợp nhất với dữ liệu của mình.

## Truy vấn liên kết

Amazon Redshift hỗ trợ **truy vấn liên kết**, cho phép bạn truy vấn dữ liệu từ cơ sở dữ liệu bên ngoài (ví dụ: PostgreSQL trên Amazon RDS) trực tiếp từ Redshift. Khả năng này giúp loại bỏ nhu cầu di chuyển hoặc sao chép dữ liệu, cho phép truy vấn cơ sở dữ liệu chéo mà không cần rời khỏi Redshift. Điều này đặc biệt hữu ích khi chạy phân tích trên các tập dữ liệu được lưu trữ ở nhiều vị trí.

Hãy nhớ rằng, Amazon Timestream hiện không được hỗ trợ dưới dạng nguồn vì Timestream là cơ sở dữ liệu chuỗi thời gian chuyên biệt yêu cầu các khả năng truy vấn cụ thể không được giải quyết bởi các tính năng truy vấn liên kết của Redshift.

## Redshift Spectrum

**Redshift SpectrumZ** cho phép bạn chạy các truy vấn SQL trực tiếp đối với dữ liệu được lưu trữ trong ** Amazon S3** mà không cần phải tải nó vào các bảng Redshift. Điều này cho phép bạn truy vấn cả dữ liệu có cấu trúc và bán cấu trúc (ví dụ: JSON, Parquet) mà không cần phải di chuyển dữ liệu, tiết kiệm thời gian và tài nguyên.

Redshift Spectrum tận dụng **Xử lý song song lớn (MPP)**, đảm bảo hiệu suất truy vấn nhanh ngay cả trên các tập dữ liệu lớn. Bằng cách giảm tải phần lớn quá trình xử lý chuyên sâu về điện toán sang lớp Spectrum, nó sẽ giảm gánh nặng cho cụm Redshift của bạn.

Bạn có thể tạo các bảng **Redshift Spectrum** bằng cách đăng ký dữ liệu được lưu trữ trong Amazon S3 và xác định cấu trúc bảng trong danh mục dữ liệu bên ngoài (ví dụ: AWS Glue, Amazon Athena hoặc siêu dữ liệu Apache Hive của riêng bạn). Sau khi đăng ký, bạn có thể truy vấn và nối các bảng bên ngoài này giống như cách bạn truy vấn các bảng Redshift gốc. Tuy nhiên, lưu ý rằng ** Redshift Spectrum không hỗ trợ các hoạt động cập nhật** trên các bảng bên ngoài.

## Chia sẻ dữ liệu

Hỗ trợ Redshift **chia sẻ dữ liệu**, cho phép dữ liệu trực tiếp được chia sẻ liền mạch giữa các cụm Redshift hoặc endpoint Redshift Serverless khác nhau. Điều này giúp loại bỏ nhu cầu sao chép dữ liệu, giảm chi phí lưu trữ và đơn giản hóa việc chia sẻ dữ liệu giữa các đơn vị hoặc tổ chức kinh doanh.

## Redshift Serverless

**Redshift Serverless** tối ưu hóa công suất bằng cách tự động tăng hoặc giảm quy mô tài nguyên điện toán dựa trên mức sử dụng. Nó chỉ tính phí cho các tài nguyên điện toán được sử dụng và không phát sinh phí trong thời gian nhàn rỗi. Điều này lý tưởng cho các môi trường có workload không thể đoán trước hoặc lẻ tẻ. Ví dụ: nếu cụm của bạn chỉ hoạt động trong vài giờ mỗi vài tuần, Redshift Serverless sẽ cung cấp giải pháp tiết kiệm chi phí mà không cần tốn chi phí quản lý cụm.

Khi Redshift cần hoạt động X mọi lúc trong tuần, sử dụng Redshift Serverless là một lựa chọn khôn ngoan để giảm thiểu chi phí điện toán.

## Thông tin chi tiết về hiệu suất

Amazon Redshift cung cấp các công cụ mạnh mẽ để giám sát và tối ưu hóa hiệu suất truy vấn:

- **Thông tin chi tiết về hiệu suất truy vấn**: Công cụ này cung cấp cái nhìn toàn diện về hiệu suất truy vấn, cho phép các kỹ sư dữ liệu nhanh chóng xác định các truy vấn chạy dài hoặc có vấn đề và tối ưu hóa chúng để có hiệu suất tốt hơn.

- **Amazon Redshift Advisor**: Redshift Advisor đưa ra các đề xuất tự động để tối ưu hóa hiệu suất của cụm Redshift, chẳng hạn như thay đổi kiểu phân phối, sắp xếp các bổ sung khóa, v.v.

Cùng với nhau, **Query Performance Insights** và ** Amazon Redshift Advisor** cung cấp một giải pháp hiệu quả để theo dõi và tối ưu hóa hiệu suất truy vấn.

## Bảng hệ thống và dạng xem

Amazon Redshift có nhiều bảng hệ thống và dạng xem chứa thông tin về cách hệ thống hoạt động. Bạn có thể truy vấn các bảng và dạng xem hệ thống này giống như cách bạn truy vấn bất kỳ bảng cơ sở dữ liệu nào khác.

Có một số loại bảng và dạng xem hệ thống:

- Các khung nhìn **SVV** chứa thông tin về các đối tượng cơ sở dữ liệu có tham chiếu đến các bảng STV tạm thời.
- Chế độ xem **SYS** được dùng để giám sát việc sử dụng truy vấn và workload cho các cụm được cung cấp và nhóm làm việc serverless.
- Chế độ xem **STL** được tạo từ nhật ký đã được lưu vào đĩa để cung cấp lịch sử của hệ thống.
- Các bảng **STV** là các bảng hệ thống ảo chứa ảnh snapshot của dữ liệu hệ thống hiện tại. Chúng dựa trên dữ liệu tạm thời trong bộ nhớ và không được lưu vào nhật ký trên đĩa hoặc bảng thông thường.
- Chế độ xem **SVCS** cung cấp thông tin chi tiết về các truy vấn trên cả cụm chia tỷ lệ chính và đồng thời.
- Chế độ xem **SVL** cung cấp thông tin chi tiết về các truy vấn trên các cụm chính.

Các bảng quan trọng cần nhớ:

- **VACUUM SORT ONLY**: Tùy chọn này được sử dụng để tối ưu hóa bố cục vật lý của dữ liệu trong các bảng. Nó đặc biệt hữu ích để cải thiện hiệu suất truy vấn trong trường hợp việc cập nhật và chèn thường xuyên khiến dữ liệu không được sắp xếp. Lệnh này không xóa bất kỳ dữ liệu nào, đảm bảo dữ liệu phù hợp với yêu cầu duy trì bộ dữ liệu đồng thời nâng cao hiệu quả.

- **STL_ALERT_EVENT_LOGZ**: Bảng `STL_ALERT_EVENT_LOG` được điều chỉnh để xác định các truy vấn trong đó trình tối ưu hóa truy vấn đã phát hiện các vấn đề tiềm ẩn về hiệu suất, chẳng hạn như các phép nối không hiệu quả hoặc quét dữ liệu quá mức. Điều này giúp người dùng giải quyết và giải quyết các tắc nghẽn về hiệu suất.

- **STL_WLM_QUERY**: Bảng này chủ yếu ghi lại thông tin về việc thực hiện truy vấn như thời gian CPU, số lượng hàng đã đọc và dung lượng ổ đĩa được sử dụng cho sự cố tràn. Mặc dù hữu ích cho việc điều chỉnh hiệu suất nhưng nó không trực tiếp cung cấp cảnh báo hoặc thông tin sự kiện cho biết các hoạt động cơ sở dữ liệu có vấn đề.

- **STL_USAGE_CONTROL**: Bảng này chỉ ghi lại các thay đổi trong cấu hình WLM và khi các truy vấn bị tạm dừng hoặc hủy do quy tắc WLM. Nó rất hữu ích để hiểu tác động của cấu hình WLM.

- **STL_QUERY_METRICS**: Chế độ xem này cung cấp thông tin chi tiết về việc thực hiện truy vấn, bao gồm văn bản truy vấn, thời gian bắt đầu, thời gian kết thúc và thời lượng thực hiện. Chế độ xem hệ thống này được thiết kế đặc biệt để theo dõi và phân tích hiệu suất truy vấn, khiến nó trở thành tài nguyên vô giá cho các kỹ sư dữ liệu đang tìm cách tối ưu hóa thời gian thực hiện truy vấn và đánh giá hiệu quả của các chiến lược tối ưu hóa khác nhau.

- **STV_BLOCKLIST**: là bảng hệ thống cung cấp thông tin về các khối hiện được đánh dấu để xóa trong cụm. Nó rất hữu ích để hiểu các hoạt động chân không nhưng không hữu ích để phân tích hiệu suất truy vấn.

- **STV_TBL_PERM**: hiển thị dữ liệu ảnh snapshot về trạng thái hiện tại của các bảng cố định, bao gồm thông tin về việc sử dụng dung lượng ổ đĩa. Mặc dù nó có thể giúp đánh giá việc sử dụng bộ nhớ nhưng nó không cung cấp thông tin chi tiết về thời gian thực hiện truy vấn.

## Nhập/Xuất dữ liệu

Amazon Redshift cung cấp các công cụ mạnh mẽ như lệnh COPY và UNLOAD để quản lý hiệu quả việc truyền dữ liệu giữa các cụm Redshift và các giải pháp lưu trữ bên ngoài, chẳng hạn như Amazon S3.

### SAO CHÉP

Lệnh **COPY** tạo điều kiện thuận lợi cho việc nhập dữ liệu vào Amazon Redshift từ các nguồn bao gồm Amazon S3, Amazon EMR, DynamoDB hoặc máy chủ từ xa thông qua SSH. Nó được tối ưu hóa để tải khối lượng lớn dữ liệu một cách nhanh chóng và hiệu quả, khiến nó trở thành lựa chọn ưu tiên để tải dữ liệu số lượng lớn nhờ tốc độ và khả năng xử lý song song.
Lệnh COPY hỗ trợ nhiều định dạng dữ liệu khác nhau, bao gồm JSON, CSV, Avro, Parquet và ORC. Để thực hiện thao tác SAO CHÉP, bạn chỉ cần ba tham số chính: tên bảng, nguồn dữ liệu và quyền truy cập dữ liệu.

    SAO CHÉP bảng_của bạn
    TỪ 's3://your-bucket/data-files/'
    IAM_ROLE 'arn:aws:iam::123456789012:role/MyRedshiftRole'
    ĐỊNH DẠNG NHƯ JSON 'tự động';

Cần có ủy quyền để truy cập dữ liệu trong các tài nguyên AWS khác, chẳng hạn như Amazon S3, Amazon EMR, Amazon DynamoDB và Amazon EC2. Điều này có thể được thực hiện thông qua việc tham chiếu đến vai trò IAM được gắn vào cụm của bạn hoặc cung cấp ID khóa truy cập và khóa truy cập bí mật cho người dùng IAM.

### Dỡ bỏ

Lệnh **UNLOAD** xuất kết quả truy vấn sang một hoặc nhiều tệp văn bản, JSON hoặc Apache Parquet trên Amazon S3, với các tùy chọn mã hóa phía máy chủ Amazon S3 (SSE-S3), mã hóa khóa AWS Key Management Service (SSE-KMS) hoặc mã hóa phía máy khách bằng khóa do khách hàng quản lý. Điều này rất hữu ích để lưu trữ dữ liệu, phân tích dữ liệu từ bên ngoài hoặc truyền dữ liệu sang cơ sở dữ liệu khác.

Việc dỡ bỏ các truy vấn Redshift vào hồ dữ liệu Amazon S3 của bạn ở định dạng Apache Parquet rất hiệu quả cho việc phân tích, vì Parquet tải xuống nhanh hơn và tiết kiệm nhiều bộ nhớ hơn trong Amazon S3 so với các định dạng văn bản. Điều này cho phép bạn giữ lại các chuyển đổi và làm phong phú dữ liệu được thực hiện trong Redshift vào hồ dữ liệu S3 của bạn ở định dạng mở và phân tích thông qua Redshift Spectrum hoặc các dịch vụ AWS khác như Amazon Athena, Amazon EMR và Amazon SageMaker.

Để thực thi lệnh UNLOAD, cần có các đặc quyền SELECT trên dữ liệu cơ sở dữ liệu và quyền ghi vào vị trí Amazon S3.

    UNLOAD ('CHỌN * TỪ your_table')
    ĐẾN 's3://your-bucket/unload/'
    IAM_ROLE 'arn:aws:iam::123456789012:role/MyRedshiftRole'
    TẮT SONG SONG
    ĐỊNH DẠNG NHƯ JSON;

## Tích hợp Amazon Redshift

### Kết nối **ODBC và JDBC**

Amazon Redshift hỗ trợ các kết nối **ODBC** và ** JDBC**, cho phép bạn kết nối với cụm Redshift của mình từ nhiều công cụ và ứng dụng máy khách SQL của bên thứ ba. Bạn có thể thiết lập các kết nối này từ máy khách hoặc phiên bản Amazon EC2 của mình.

Mặc dù các kết nối **ODBC** được hỗ trợ rộng rãi nhưng bạn có thể thích sử dụng ** JDBC** hơn do cấu hình dễ dàng hơn và hỗ trợ tốt hơn cho các ứng dụng dựa trên Java. Nếu công cụ máy khách của bạn hỗ trợ JDBC thì đây thường là tùy chọn ưu tiên để kết nối với Redshift.

### **Sử dụng API dữ liệu**

**Amazon Redshift Data API** lý tưởng để chạy các truy vấn SQL trên cụm Redshift mà không cần quản lý kết nối cơ sở dữ liệu. Điều này đặc biệt có lợi cho các ứng dụng đa dạng, chẳng hạn như kiến trúc vi dịch vụ, nơi việc quản lý kết nối cơ sở dữ liệu có thể là một thách thức.

API dữ liệu thực thi các truy vấn không đồng bộ, cho phép truy xuất kết quả theo cách hiệu quả và có thể mở rộng hơn, đặc biệt đối với các trường hợp sử dụng yêu cầu tích hợp với các ứng dụng và dịch vụ bên ngoài.

## Quản lý nội bộ

### **Triển khai các khóa được sắp xếp**

Các khóa được sắp xếp trong Amazon Redshift có thể cải thiện đáng kể hiệu suất truy vấn bằng cách giảm lượng dữ liệu được quét trong quá trình thực hiện truy vấn.

Khi thiết lập các khóa được sắp xếp, hãy tập trung vào các cột thường được sử dụng trong quá trình lọc, nối hoặc là một phần của mệnh đề `WHERE` (ví dụ: `date`, `product_category`). Điều này giúp Redshift tổ chức dữ liệu hiệu quả và có thể tăng tốc đáng kể hiệu suất truy vấn.

### **Xử lý khóa và câu lệnh DDL**

**Locking** là một cơ chế bảo vệ kiểm soát số lượng phiên có thể truy cập vào một bảng cùng một lúc. Khóa cũng xác định những thao tác nào có thể được thực hiện trong các phiên đó. Hầu hết các cơ sở dữ liệu quan hệ đều sử dụng khóa cấp hàng. Tuy nhiên, Amazon Redshift sử dụng khóa cấp bảng. Bạn có thể gặp phải xung đột khóa nếu bạn thực hiện thường xuyên các câu lệnh DDL trên bảng người dùng hoặc truy vấn DML.

Amazon Redshift có ba chế độ khóa:

- **AccessExclusiveLock**: Có được chủ yếu trong các hoạt động DDL, chẳng hạn như ALTER TABLE, DROP hoặc TRUNCATE. AccessExclusiveLock chặn tất cả các nỗ lực khóa khác.
- **AccessShareLock**: Có được trong các hoạt động UNLOAD, SELECT, UPDATE hoặc DELETE. AccessShareLock chỉ chặn các lần thử AccessExclusiveLock. AccessShareLock không chặn các phiên khác đang cố đọc hoặc ghi trên bảng.
- **ShareRowExclusiveLock**: Có được trong các hoạt động SAO CHÉP, CHÈN, CẬP NHẬT hoặc XÓA. ShareRowExclusiveLock chặn AccessExclusiveLock và các lần thử ShareRowExclusiveLock khác nhưng không chặn các lần thử AccessShareLock.

Khi các câu lệnh DDL như **TRUNCATE** được thực thi, chúng yêu cầu `AccessExclusiveLock` trên bàn. Khóa này có thể xung đột với các truy vấn khác chứa `AccessShareLock`, có khả năng gây chặn hoặc chậm trễ.

Nếu thao tác **TRUNCATE** bị treo do bảng bị khóa, bạn có thể xác định và chấm dứt phiên (PID) đang giữ khóa bằng chức năng `pg_terminate_backend`. Nếu cách này không giải quyết được sự cố, hãy xem xét việc khởi động lại cụm.

#### **Lệnh khóa**

Lệnh Khóa hạn chế quyền truy cập vào bảng cơ sở dữ liệu. Lệnh này cho phép thu được khóa cấp bảng ở chế độ `ACCESS EXCLUSIVE`. Nó chờ đợi, nếu cần thiết, để giải phóng bất kỳ khóa xung đột nào. Việc khóa bảng theo cách này một cách rõ ràng sẽ khiến các giao dịch hoặc phiên khác phải chờ khi cố gắng đọc hoặc ghi vào bảng.

### **Quy trình**

Trong Amazon Redshift, các thủ tục được lưu trữ đóng vai trò như một cơ chế đóng gói logic cho các hoạt động khác nhau, chẳng hạn như chuyển đổi và xác thực dữ liệu, cũng như logic dành riêng cho doanh nghiệp. Việc đóng gói này cho phép quy trình được sắp xếp hợp lý và hiệu quả hơn, đặc biệt khi xử lý nhiều câu lệnh SQL. Bằng cách gộp các câu lệnh này vào một thủ tục lưu trữ duy nhất, số lượng chuyến đi khứ hồi giữa ứng dụng được xây dựng tùy chỉnh và cơ sở dữ liệu có thể giảm đáng kể, từ đó đơn giản hóa hoạt động và nâng cao hiệu quả lưu lượng mạng.

Các thủ tục lưu trữ được lưu trữ trực tiếp trong cơ sở dữ liệu, giúp bất kỳ người dùng nào có đặc quyền thích hợp đều có thể truy cập chúng. Chúng cung cấp mức độ linh hoạt không có trong các hàm do người dùng xác định (UDF), vì chúng có thể kết hợp không chỉ các truy vấn SELECT mà còn cả ngôn ngữ định nghĩa dữ liệu (DDL) và ngôn ngữ thao tác dữ liệu (DML). Không giống như UDF, các thủ tục lưu sẵn không nhất thiết phải trả về một giá trị.

### **Trình soạn thảo truy vấn**

Trình soạn thảo truy vấn v2 trong Amazon Redshift có thể thực thi các lệnh SQL trực tiếp trong bảng điều khiển Redshift, bao gồm các lệnh để làm mới các chế độ xem cụ thể hóa. Các lệnh này có thể được lên lịch để thực thi tự động và có thể được thiết lập trực tiếp trong môi trường Redshift. Điều này cung cấp một phương pháp đơn giản để tự động hóa các cập nhật chế độ xem được cụ thể hóa mà không cần cơ sở hạ tầng hoặc dịch vụ bổ sung, từ đó giảm thiểu chi phí hoạt động.

### **Hiệu suất truy vấn**

Amazon Redshift cung cấp một số tính năng để nâng cao hiệu suất truy vấn, chẳng hạn như bộ nhớ đệm kết quả, chia tỷ lệ đồng thời và **quan điểm cụ thể hóa**.

Các chế độ xem cụ thể hóa trong Redshift cung cấp một cách mạnh mẽ để tối ưu hóa hiệu suất truy vấn cho workload truy vấn lặp lại và có thể dự đoán được. Chúng tính toán trước và lưu trữ kết quả của một truy vấn, giúp cải thiện tốc độ truy xuất dữ liệu đối với các truy vấn phức tạp được chạy thường xuyên. Điều này khiến chúng đặc biệt hữu ích trong các tình huống trong đó dữ liệu từ các bản ghi lịch sử được lưu trữ trong Amazon S3 thường xuyên được truy vấn cùng với dữ liệu mới hơn. Redshift có thể sử dụng các chế độ xem cụ thể hóa để cung cấp kết quả truy vấn từ dữ liệu được tính toán trước, giảm tài nguyên điện toán cần thiết và tăng tốc hiệu suất truy vấn, do đó cho phép phân tích gần thời gian thực trên các tập dữ liệu lớn.

Amazon Redshift Chia tỷ lệ đồng thời cho phép hệ thống xử lý số lượng truy vấn đến khác nhau. Khi tính đồng thời tăng lên, Amazon Redshift sẽ tự động bổ sung sức mạnh xử lý truy vấn trong vài giây để xử lý các truy vấn mà không có bất kỳ sự chậm trễ nào. Sau khi nhu cầu workload giảm xuống, sức mạnh xử lý bổ sung này sẽ tự động bị loại bỏ, do đó bạn chỉ phải trả tiền cho thời gian sử dụng cụm Chia tỷ lệ đồng thời.

### **VACUUM Lệnh**

Trong Amazon Redshift, lệnh **VACUUM** rất quan trọng để tối ưu hóa hiệu suất truy vấn và lấy lại dung lượng ổ đĩa. Nó hợp nhất các khối dữ liệu được đánh dấu để xóa thông qua các bản cập nhật và xóa.

Theo thời gian, việc chèn, cập nhật hoặc xóa các hàng sẽ dẫn đến các hàng được đánh dấu hợp lý để xóa, tiêu tốn dung lượng cho đến khi VACUUM được thực thi.

Các lệnh VACUUM chính là:

- **VACUUM FULL**: Lấy lại dung lượng ổ đĩa, xây dựng lại chỉ mục và sắp xếp lại tất cả các hàng.
- **VACUUM DELETE ONLY**: Lấy lại dung lượng ổ đĩa từ các hàng đã xóa mà không cần sắp xếp lại, nhanh hơn FULL.
- **VACUUM REINDEX**: Phân tích phân phối cột khóa sắp xếp xen kẽ và thực hiện VACUUM đầy đủ với sắp xếp lại.
- **VACUUM SORT ONLY**: Sắp xếp bảng mà không lấy lại dung lượng ổ đĩa, hữu ích khi các hàng chưa được sắp xếp nhưng đủ dung lượng.

> Lưu ý: Redshift tự động chạy CHỈ XÓA VACUUM để lấy lại dung lượng từ các hàng đã xóa.

## Redshift Quản lý workload

Quản lý workload Amazon Redshift (WLM) cho phép ưu tiên quản lý linh hoạt trong workload để các truy vấn ngắn, chạy nhanh không bị kẹt trong hàng đợi phía sau các truy vấn chạy dài. Amazon Redshift tạo hàng đợi truy vấn trong thời gian chạy theo các lớp dịch vụ, xác định các tham số cấu hình cho nhiều loại hàng đợi khác nhau, bao gồm hàng đợi hệ thống nội bộ và hàng đợi mà người dùng có thể truy cập.

Redshift cung cấp tính năng quản lý workload tự động, được gọi là WLM tự động, được điều chỉnh để xử lý các workload khác nhau và là mặc định được đề xuất. Với WLM tự động, Redshift xác định mức sử dụng tài nguyên khi các truy vấn đến và xác định động xem nên chạy chúng trên cụm chính, trên cụm chia tỷ lệ tiền tệ hay gửi từng truy vấn đến hàng đợi. Khi các truy vấn được xếp hàng đợi, WLM tự động sẽ ưu tiên các truy vấn có thời lượng ngắn hơn. WLM tự động tối đa hóa tổng thông lượng và cho phép bạn duy trì tài nguyên kho dữ liệu hiệu quả.

Một số liệu quan trọng để đo lường mức độ thành công của cấu hình quản lý workload là thông lượng hệ thống, nói cách khác là số lượng truy vấn được hoàn thành thành công. thông lượng hệ thống được đo bằng truy vấn mỗi giây.

Mỗi hàng đợi có thể được cấu hình để chạy đồng thời một số lượng truy vấn nhất định. Số lượng tối đa tùy thuộc vào kích thước và cấu hình cụm Redshift của bạn. Các truy vấn có thể được ưu tiên trong hàng đợi dựa trên các tiêu chí như nhóm người dùng hoặc nhóm truy vấn, đảm bảo các báo cáo và bảng thông tin quan trọng có tài nguyên được ưu tiên hơn các công việc ít quan trọng hơn.

## **Amazon Redshift ghi log và kiểm tra**

 Amazon Redshift cung cấp chức năng **kiểm tra cơ sở dữ liệu**, ghi log kết nối, hoạt động của người dùng và chi tiết thực hiện truy vấn. Các nhật ký này được lưu trữ trong Amazon S3 để dễ dàng truy cập và bảo mật.

- **Nhật ký kết nối**: Ghi lại các lần thử xác thực, kết nối và ngắt kết nối.
- **User Log**: Theo dõi các thay đổi đối với định nghĩa người dùng cơ sở dữ liệu.
- **Nhật ký hoạt động của người dùng**: Ghi lại các truy vấn mà người dùng chạy, cung cấp thông tin chi tiết về các mẫu truy vấn và cách sử dụng hệ thống.

Những nhật ký này rất hữu ích cho việc kiểm tra bảo mật, khắc phục sự cố và giám sát hoạt động của cơ sở dữ liệu. Bạn có thể truy vấn các nhật ký này trực tiếp từ Amazon S3.

Mặc dù nhật ký kết nối và người dùng chứa thông tin giống như bảng hệ thống, nhưng tệp nhật ký cung cấp cách truy xuất và xem lại thông tin dễ dàng hơn. Bạn cần có quyền cơ sở dữ liệu để truy vấn các bảng hệ thống, trong khi các tệp nhật ký dựa vào quyền Amazon S3. Xem thông tin trong tệp nhật ký thay vì truy vấn bảng hệ thống cũng giúp giảm tác động của việc tương tác với cơ sở dữ liệu.

### CloudTrail

Tích hợp AWS CloudTrail và Amazon Redshift cung cấp bản ghi chi tiết về các lệnh gọi API Redshift, bao gồm danh tính người gọi API, thời gian, địa chỉ IP nguồn, tham số yêu cầu và các thành phần phản hồi. Việc tích hợp này cung cấp một quy trình kiểm tra toàn diện bao gồm các hành động được thực hiện trong cụm Redshift và các tương tác API ảnh hưởng đến cấu hình hoặc truy vấn dữ liệu của cụm. Tính năng ghi log kiểm tra tích hợp và tích hợp CloudTrail tạo ra một giải pháp giám sát mạnh mẽ giúp bảo mật và kiểm tra môi trường Redshift, đảm bảo đáp ứng các nghĩa vụ tuân thủ và dữ liệu được bảo vệ. Cách tiếp cận kép này giúp đơn giản hóa việc quản lý nhật ký kiểm tra và nâng cao khả năng hiển thị các hoạt động trong và xung quanh cụm Redshift, giúp dễ dàng đưa ra quan điểm chủ động về bảo mật và tuân thủ.

## Truy cập

### **Quản lý quyền truy cập của người dùng với nhóm cơ sở dữ liệu**

- Amazon Redshift cho phép bạn tạo **nhóm cơ sở dữ liệu** để quản lý quyền truy cập của người dùng một cách hiệu quả. Bằng cách chỉ định người dùng vào các nhóm dựa trên vai trò và trách nhiệm của họ, bạn có thể hợp lý hóa việc quản lý quyền.
- Quyền được cấp ở cấp nhóm, cho phép kiểm soát quyền truy cập dễ dàng hơn trên nhiều người dùng. Cách tiếp cận này giúp mở rộng quy mô và quản lý các nhóm lớn bằng cách giảm nhu cầu sửa đổi quyền của từng người dùng.

### **Cấp và thu hồi quyền của người dùng**

- Sử dụng các lệnh **GRANT** và ** REVOKE** để quản lý quyền của người dùng trong Amazon Redshift. Các lệnh này cho phép bạn chỉ định hành động nào mà người dùng hoặc vai trò có thể thực hiện trên các bảng, dạng xem và lược đồ cụ thể, đảm bảo kiểm soát quyền truy cập thích hợp.

### **Bảo mật cấp hàng**

- Thực hiện **bảo mật cấp hàng** để kiểm soát quyền truy cập vào các hàng cụ thể trong bảng dựa trên vai trò của người dùng. Điều này đảm bảo rằng người dùng (chẳng hạn như nhà phân tích) chỉ có quyền truy cập vào dữ liệu liên quan đến nhiệm vụ của họ.
- Với bảo mật cấp hàng, người dùng có thể được cấp quyền truy cập vào toàn bộ bảng nhưng bị giới hạn ở các hàng cụ thể dựa trên các điều kiện được xác định trước, đảm bảo tính tuân thủ và quyền riêng tư của dữ liệu.
- Ngoài ra, việc tích hợp Amazon Cognito cung cấp một cách liền mạch để xác thực người dùng bằng tài khoản Amazon.com của họ, đảm bảo giải pháp an toàn và có thể mở rộng để quản lý danh tính và quyền truy cập của người dùng.

### **Kiểm soát truy cập dựa trên vai trò (RBAC)**

- Amazon Redshift hỗ trợ **ZKiểm soát truy cập dựa trên vai trò (RBAC)**, cho phép bạn xác định vai trò phân cấp và gán quyền cho các vai trò này. Điều này giúp đơn giản hóa việc quản lý quyền vì một vai trò có thể kế thừa các đặc quyền của các vai trò khác.
- Với RBAC, Redshift đảm bảo rằng người dùng chỉ có quyền truy cập vào dữ liệu mà họ được phép xem và tương tác, giúp duy trì tính bảo mật và toàn vẹn dữ liệu.

## Độ tin cậy

- Amazon Redshift đang triển khai các cải tiến về tính khả dụng của kho dữ liệu bằng cách giới thiệu triển khai **Multi-AZ** hỗ trợ chạy đồng thời kho dữ liệu Redshift trong nhiều Vùng sẵn sàng (AZ) AWS để tiếp tục hoạt động trong các tình huống lỗi không lường trước được.

- Tính năng **cluster relocation** di chuyển một cụm sang một AZ khác trong một bước mà không yêu cầu thay đổi ứng dụng. Bạn có thể gọi hàm tái định vị trong trường hợp các hạn chế về tài nguyên trong một AZ nhất định đang làm gián đoạn các hoạt động của cụm, chẳng hạn như khả năng tiếp tục hoặc thay đổi kích thước của cụm. Tính năng này có sẵn để sử dụng trên các cụm tận dụng dòng phiên bản RA3 và được cung cấp miễn phí.

- Ưu đãi Amazon Redshift **ảnh snapshot tự động** và ** điểm phục hồi** cho khách hàng miễn phí. Những ảnh snapshot và điểm khôi phục này có thể được sử dụng để khôi phục toàn bộ cụm hoặc bảng từ thời điểm trước đó nhằm khôi phục sau lỗi. Bạn có thể cấu hình Amazon Redshift để tự động sao chép ảnh snapshot (tự động hoặc thủ công) từ cụm này sang cụm khác AWS Vùng đất. Khi một ảnh snapshot được tạo trong phần chính của cụm AWS Vùng, nó được sao chép sang thứ cấp AWS Vùng đất. Nếu bạn lưu trữ một bản sao ảnh snapshot của mình ở một nơi khác AWS Khu vực, bạn có thể khôi phục cụm của mình từ dữ liệu gần đây nếu có bất kỳ điều gì ảnh hưởng đến cụm chính AWS Vùng đất.

## Chia tỷ lệ

Amazon Redshift cung cấp hai phương pháp chính để mở rộng quy mô, cho phép đáp ứng cả nhu cầu lưu trữ và tính toán: **Elastic Resize** và ** Concurrency Scaling**. Ngoài ra, Redshift hỗ trợ lưu trữ được quản lý để tự động mở rộng dung lượng lưu trữ.

- **Elastic Resize** được sử dụng để thay đổi số lượng nút trong cụm Redshift nhằm điều chỉnh tài nguyên điện toán có sẵn hoặc bằng cách chuyển sang các nút thuộc loại hoặc kích thước khác nhau trong cụm. Phương pháp này lý tưởng cho các tình huống mà bạn cần nhiều hơn (hoặc ít hơn) tài nguyên điện toán do nhu cầu thay đổi, chẳng hạn như báo cáo cuối tháng hoặc lượng phân tích dữ liệu theo mùa tăng lên. Elastic Resize thường hoàn thành trong vòng vài phút, giảm thiểu thời gian ngừng hoạt động. Nó đặc biệt hữu ích khi workload tăng đột biến có thể được dự đoán và lên kế hoạch.

- **Chia rộng đồng thời** cho phép Redshift hỗ trợ hàng nghìn người dùng và truy vấn đồng thời, với hiệu suất truy vấn nhanh nhất quán. Khi bạn bật chia tỷ lệ đồng thời, Amazon Redshift sẽ tự động bổ sung thêm dung lượng cụm để xử lý mức tăng cả truy vấn đọc và ghi. Người dùng xem dữ liệu mới nhất, cho dù các truy vấn chạy trên cụm chính hay cụm mở rộng quy mô đồng thời. Elastic Resize thay đổi kích thước thực tế của cụm; Chia tỷ lệ đồng thời tạm thời tăng cường khả năng xử lý cho các truy vấn mà không làm thay đổi cấu hình vật lý của cụm.

### Nút **RA3 và bộ lưu trữ được quản lý**

Các nút **RA3** sử dụng ** Bộ lưu trữ được quản lý**, tự động giảm tải dữ liệu (lạnh) được truy cập không thường xuyên sang Amazon S3 trong khi vẫn giữ dữ liệu (nóng) được truy cập thường xuyên trên SSD. Điều này giúp mở rộng quy mô lưu trữ một cách hiệu quả về mặt chi phí vì tính toán và lưu trữ có thể được mở rộng quy mô một cách độc lập.

Tính năng này giúp tối ưu hóa cả chi phí lưu trữ và hiệu suất truy vấn bằng cách sử dụng ổ SSD hiệu suất cao cho dữ liệu nóng và tận dụng khả năng mở rộng của Amazon S3 cho dữ liệu lạnh.

## Phân phối

Kiểu phân phối xác định cách phân bổ dữ liệu trên các nút trong một cụm. Việc chọn kiểu phân phối tối ưu là rất quan trọng đối với hiệu suất truy vấn vì nó ảnh hưởng đến cả bộ nhớ và tốc độ thực thi truy vấn của bạn.

- **Auto**: Khi bạn chọn AUTO, Redshift sẽ tự động quản lý việc phân phối dữ liệu dựa trên kích thước của bảng và workload truy vấn. Đối với các bảng lớn, Redshift có thể sử dụng kiểu phân phối ** KEY**, trong khi đối với các bảng nhỏ hơn, nó có thể chọn kiểu phân phối ** ALL**.
- **Even**: Redshift phân bổ đồng đều các hàng của bảng trên tất cả các lát trong cụm. Nó không sử dụng bất kỳ cột cụ thể nào làm khóa phân phối. Thích hợp cho các bảng không có khóa nối tự nhiên hoặc những bảng không được nối thường xuyên. Nó ngăn chặn tình trạng lệch nhưng có thể dẫn đến nhiều lưu lượng truy cập nút chéo hơn trong các truy vấn liên quan đến việc nối bảng.
- **Key**: Bạn chỉ định một cột làm khóa phân phối. Redshift phân phối các hàng của bảng trên các nút dựa trên các giá trị trong cột khóa phân phối. Các hàng có cùng giá trị khóa được lưu trữ trên cùng một lát. Tốt nhất cho các bảng thường xuyên được nối trên cột khóa phân phối. Nó giảm thiểu sự di chuyển dữ liệu giữa các nút trong quá trình nối, dẫn đến việc thực thi truy vấn nhanh hơn. Chọn khóa phân phối dữ liệu đồng đều để tránh dữ liệu bị lệch.
- **All**: Kiểu phân phối ALL sao chép toàn bộ bảng tới mọi nút. Điều này mang lại hiệu suất truy vấn nhanh hơn cho các bảng nhỏ do kết nối cục bộ (không có lưu lượng truy cập mạng) nhưng sử dụng nhiều bộ nhớ hơn.

## Redshift Lambda UDF

Amazon Redshift có thể sử dụng các hàm tùy chỉnh được xác định trong AWS Lambda như một phần của truy vấn SQL. Bạn có thể viết UDF Lambda vô hướng bằng bất kỳ ngôn ngữ lập trình nào được Lambda hỗ trợ, chẳng hạn như Java, Go, PowerShell, Node.js, C#, Python và Ruby. Hoặc bạn có thể sử dụng thời gian chạy tùy chỉnh. Bạn làm như vậy bằng cách tạo CHỨC NĂNG BÊN NGOÀI liên kết với lambda.

Lệnh TẠO CHỨC NĂNG BÊN NGOÀI yêu cầu có quyền để gọi các hàm Lambda trong AWS Lambda. Để bắt đầu ủy quyền, hãy chỉ định vai trò AWS Identity and Access Management (IAM) khi bạn chạy lệnh TẠO CHỨC NĂNG BÊN NGOÀI với đủ quyền.

## Phần bổ sung cho kỳ thi

- Lược đồ hình sao, lý tưởng cho việc lưu trữ dữ liệu với Redshift, bao gồm một bảng dữ kiện trung tâm được liên kết với các bảng thứ nguyên (ví dụ: khách hàng, sản phẩm).
- Redshift Streaming Ingestion cho phép nhập dữ liệu gần như theo thời gian thực từ các luồng dữ liệu Kinesis, xử lý khối lượng lớn với độ trễ thấp.
- Hoạt động **MERGE** nhập dữ liệu một cách hiệu quả bằng cách thực hiện các hoạt động CHÈN và CẬP NHẬT kết hợp dựa trên các điều kiện được chỉ định, giảm thiểu các hoạt động riêng biệt và tác động đến hiệu suất.
