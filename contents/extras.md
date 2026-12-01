# Ghi chú tổng hợp các chủ đề

## Note ôn thi DEA-C01

Đọc sáu cụm dưới đây theo tình huống. Mỗi file dịch vụ có phần ôn thi tiếng Việt ngay dưới tiêu đề. Phần bên dưới là bản dịch ghi chú gốc từ năm 2024, nên ưu tiên phần ôn thi và tài liệu AWS khi gặp khác biệt về tên, quota hay phạm vi hỗ trợ.

| Đề bài cần | Chọn và nhớ |
| --- | --- |
| Nhiều consumer và replay, giao dữ liệu, hoặc tính toán streaming | [Kinesis Data Streams](analytics/amazon_kinesis_data_streams.md) giữ và phát luồng. [Firehose](analytics/amazon_kinesis_data_firehose.md) giao vào đích theo buffer. [Flink](analytics/amazon_managed_service_for_apache_flink.md) tính toán có trạng thái và window. |
| Chuyển database với ít downtime, sao chép file hoặc nhận file từ đối tác | [DMS](migration_and_transfer/aws_dms.md) full load + CDC; [DataSync](migration_and_transfer/aws_datasync.md) đồng bộ file/object; [Transfer Family](migration_and_transfer/aws_transfer_family.md) cung cấp endpoint SFTP/FTPS/FTP phù hợp. |
| Chuẩn hóa dữ liệu, truy vấn lake hoặc phục vụ SQL warehouse | [Glue](analytics/aws_glue.md) quản lý metadata và ETL; [Athena](analytics/amazon_athena.md) truy vấn ad hoc trên S3; [Redshift](databases/amazon_redshift.md) nạp bằng `COPY`, upsert bằng staging + `MERGE`, xuất bằng `UNLOAD`. |
| Kích hoạt và điều phối các bước | [EventBridge](application_integration/amazon_eventbridge.md) định tuyến event/lập lịch; [Step Functions](application_integration/aws_step_functions.md) điều phối state machine; [MWAA](application_integration/amazon_mwaa.md) chạy DAG Airflow và backfill. |
| Bảo vệ, phân quyền và kiểm toán | [IAM](security_identity_and_compliance/aws_iam.md) quản lý quyền AWS; [KMS](security_identity_and_compliance/aws_kms.md) quản lý khóa; [Lake Formation](analytics/aws_lake_formation.md) cấp quyền bảng/hàng/cột; [Macie](security_identity_and_compliance/amazon_macie.md) tìm PII; [CloudTrail](management_and_governance/aws_cloudtrail.md) ghi audit API. |
| Phát hiện lỗi vận hành hoặc lệch cấu hình | [CloudWatch](management_and_governance/amazon_cloudwatch.md) theo dõi metric/log và đặt alarm; [AWS Config](management_and_governance/aws_config.md) ghi lịch sử cấu hình, đánh giá compliance và kích remediation đã cấu hình. |

**Các dòng dễ học nhầm trong phần cũ**

- **DMS** cần kết nối mạng và quyền đến cả hai endpoint. Cùng AZ/VPC có thể là lựa chọn triển khai tùy kiến trúc. Chuyển dữ liệu RDS một lần sang S3 có thể dùng RDS snapshot export cho nguồn hỗ trợ; cần luồng thay đổi liên tục thì xem DMS CDC.
- **Athena**: projection tính partition location từ quy luật; Glue partition index tăng tốc tra partition đã đăng ký. Chọn theo nguồn metadata. Bucketing hữu ích với một số truy vấn theo khóa nhiều giá trị; partition theo trường lọc phổ biến và cân nhắc số prefix/file.
- **QuickSight** có VPC connection cho datasource private hỗ trợ. **Redshift streaming ingestion** có thể đọc trực tiếp từ Kinesis Data Streams hoặc MSK qua cấu hình hỗ trợ; Firehose là lựa chọn delivery được quản lý.
- **SQS FIFO**: quota phụ thuộc Region, batching và chế độ high throughput. **S3 Select** đã đóng cho khách hàng mới; byte-range GET đọc khoảng byte, còn Athena đọc theo schema/điều kiện SQL trên file phù hợp.
- **KCL** dùng DynamoDB để điều phối và checkpoint; số bảng metadata phụ thuộc phiên bản KCL. **Glue job bookmark** theo dõi tiến độ nguồn batch hỗ trợ. Khi replay, xử lý trùng ở đích vì bookmark không dọn output cũ.

**Tự kiểm tra.** CDC từ PostgreSQL cần lưu lịch sử vào S3, cung cấp bảng mới nhất và chỉ cho analyst xem một số cột. Một thiết kế là DMS full load + CDC vào S3 raw, Glue chuẩn hóa rồi upsert vào bảng Iceberg, Lake Formation cấp quyền cột và Athena truy vấn. Nêu thêm khóa upsert, cách xử lý delete và cách theo dõi CDC lag khi giải thích đáp án.

[Đề cương DEA-C01](https://docs.aws.amazon.com/aws-certification/latest/data-engineer-associate-01/data-engineer-associate-01.html) · [Danh sách dịch vụ trong phạm vi thi](https://docs.aws.amazon.com/aws-certification/latest/data-engineer-associate-01/dea-01-in-scope-services.html)

---

- SAM không chỉ dành cho API Gateway và lambda, bạn còn có thể triển khai các bucket S3.
- Lambda cung cấp khả năng hoạt động đồng thời chống lại sự cold start.
- Để chuyển dữ liệu từ RDS sang S3, DMS là lựa chọn phù hợp.
- Nếu bạn muốn phát hiện sự khác biệt giữa các báo cáo Cơ sở dữ liệu khác nhau, hãy truy cập Glue DataBrew.
- Nếu các truy vấn mất quá nhiều thời gian trong Redshift thì đó có thể là do dữ liệu bị sai lệch. Bạn cần phân phối dữ liệu đồng đều.
- CodeDeploy không hoạt động với EMR.
- Bạn có thể định cấu hình các sự kiện thông báo S3 để kích hoạt lambda và chạy trình thu thập thông tin.
- Nếu lambda cần truy cập vào cụm RDS thì lambda cần phải nằm trong cùng VPC và nhóm bảo mật RDS phải cấp quyền truy cập.
- Glue dành cho Ray để mở rộng workload AI và Python.
- Trình thu thập thông tin cần có vai trò AWSGlueServiceRole đính kèm.
- Để phân tích dữ liệu trong thời gian thực, hãy sử dụng Apache Flink. Với cửa sổ trượt bạn có thể kết hợp dữ liệu từ bây giờ và trước đó.
- Nếu EMR đang truy cập dữ liệu trong S3, hãy đảm bảo cả hai đều ở cùng một khu vực, nếu không bạn sẽ có độ trễ cao.
- Athena mất nhiều thời gian vì dữ liệu được chia thành nhiều phân vùng: sử dụng phép chiếu phân vùng Athena và chỉ mục Glue Data Catalog để tối ưu hóa việc truy xuất thông tin.
- Các truy vấn không thành công trong Redshift và bạn muốn kiểm tra lý do -> STL_ALERT_EVENT_LOG.
- Bạn muốn sử dụng Spark trong Athena, bạn cần định cấu hình nó trên các nhóm làm việc Athena.
- Glue Data Catalog sử dụng các chính sách tài nguyên để truy cập.
- Thông báo sự kiện Redshift không phải để thay đổi dữ liệu mà để phát hiện các thay đổi và lỗi của cụm.
- Nếu bạn muốn xử lý dữ liệu trong một tệp nhỏ, hãy sử dụng Python shell và pandas.
- Amazon S3 Batch Operations cho phép bạn thực hiện các hoạt động hàng loạt quy mô lớn trên các đối tượng S3 hiện có.
- MERGE trong Redshift để kết hợp dữ liệu: bạn có thể áp dụng INSERT hoặc UPDATE
- Những số liệu nào từ Glue xuất hiện trong thông tin chi tiết về nhật ký của Cloudwatch? thanh tiến trình công việc, nhật ký công việc, nhật ký trình điều khiển, nhật ký người thực thi.
- Bạn viết đường dẫn S3 trên Data Lake để đăng ký bucket. KHÔNG PHẢI LÀ TÊN.
- Quá trình nhập trực tuyến Redshift được nhập trực tiếp từ Kinesis Data Streams.
- Bạn có thể chuyển đổi trực tiếp JSON thành Parquet bằng Kinesis Data Firehose.
- Nhiều tệp nhỏ đến từ Kinesis Data Firehose, có thể là do tỷ lệ. Khi các tệp quá lớn, nó có thể bị trễ nguồn.
- Phiên bản DMS phải ở cùng AZ và VPC với mục tiêu.
- Quicksight không tích hợp với VPC Connect.
- CTAS bucket trong Athena được sử dụng khi bạn có một cột có lượng số cao (nhiều giá trị duy nhất) và bạn muốn phân phối dữ liệu một cách đồng đều. Phân vùng được sử dụng khi bạn có một cột có lượng số thấp (ít giá trị duy nhất) và muốn sắp xếp dữ liệu thành các phân vùng
- Phân tích dữ liệu Kinesis chỉ hỗ trợ Kinesis Data Streams, Kinesis Data Firehose, S3.
- Bạn đã thêm dấu trang công việc nhưng công việc vẫn xử lý dữ liệu cũ, có thể bạn quên job.commit() hoặc số công việc đồng thời tối đa không phải là 1.
- GIẢI THÍCH PHÂN TÍCH trong Athena hiển thị các kế hoạch thực hiện.
- Bạn phải giám sát quá trình xác thực Redshift, đăng nhập, kết nối -> ghi log kiểm tra cho Amazon Redshift.
- Bạn muốn lưu trữ dữ liệu từ EC2 đến Redshift theo thời gian thực, hãy sử dụng Kinesis Data Firehose chứ không phải Kinesis Data Streams.
- Việc xóa S3 diễn ra trước khi giao dịch. Giao dịch đi trước dấu đã xóa.
- SQS FIFO không thể vượt quá 3000 tin nhắn/s.
- Bạn có các tệp 300 GB trong Glacier Deep Archive và cần truy vấn một phần trong số chúng mỗi năm một lần -> Tải chúng vào S3 Standard và sử dụng S3 Select.
- Cần mã hóa từng tệp trong S3 bằng một khóa khác -> một bucket và Mã hóa phía máy khách
- Xác thực cơ sở dữ liệu IAM dành cho RDS MySQL và RDS PostgreSQL.
- KCL khám phá các shard mới trong Kinesis Data Streams nhờ DynamoDB và cân bằng tải.
- Nếu bạn chỉ muốn đọc một số byte từ đối tượng S3 thì S3 Select ScanRange và Byte Range Fetch là những lựa chọn phù hợp.
- Bạn có thể giới hạn dữ liệu được quét trong Athena bằng các nhóm làm việc.
- S3 Glacier vault để lưu trữ dữ liệu nhạy cảm đã lưu trữ và khóa vault để thực thi việc tuân thủ.
- UNLOAD cũng có tác dụng với Athena.
- ORC và Parquet đều là cột, nhưng Parquet thực sự hỗ trợ nhiều loại dữ liệu phức tạp hơn ORC.
- Cần tải file từ S3 sang Redshift, hãy cân nhắc sử dụng bảng phân tầng và mỗi bảng một COPY duy nhất.
- Bạn muốn loại bỏ các bản sao khỏi S3, hãy nghĩ đến Glue FindMatches.
- Bạn chỉ có thể sử dụng DynamoDB cho các điểm kiểm tra KCL và cần một bảng cho mỗi ứng dụng KCL.
- S3 phù hợp cho các lệnh gọi GET, PUT, LIST.
- DMS không di chuyển các bảng trống.
