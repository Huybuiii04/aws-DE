# Amazon Athena — Note ôn thi AWS DEA-C01

## Ôn nhanh trước khi thi

| Dấu hiệu trong đề | Điều cần nhớ |
| --- | --- |
| Chạy SQL ad hoc trên log hoặc file đã nằm trong S3 | **Athena chạy SQL, S3 giữ file, Glue Data Catalog giữ metadata.** Crawler có thể dò schema và partition. |
| Giảm chi phí Athena SQL on-demand | **Giảm byte quét.** Dùng Parquet/ORC nén, chỉ `SELECT` cột cần đọc và `WHERE` trên cột partition. `LIMIT` riêng lẻ không bảo đảm giảm scan. |
| Chuyển CSV sang Parquet để truy vấn nhiều lần | Dùng **CTAS** để tạo bảng mới và ghi file từ `SELECT`. Với CTAS kiểu Hive, đặt cột partition cuối danh sách `SELECT`. |
| Thêm partition mới hoặc trả lời vì sao query chậm | **Pruning** bỏ qua partition theo bộ lọc. **Projection** suy ra đường dẫn theo quy luật. **Glue partition index** tăng tốc tra partition đã đăng ký. |
| Partition trên S3 và Catalog lệch nhau | `MSCK REPAIR TABLE` chỉ **thêm** partition kiểu Hive còn thiếu. Biết chính xác đường dẫn thì dùng `ADD PARTITION ... LOCATION`. Xóa metadata cũ bằng `DROP PARTITION`. |
| Chặn truy vấn quá lớn và báo tổng lượng quét | **Per-query limit** hủy query vượt ngưỡng. **Workgroup threshold** theo dõi tổng lượng quét và có thể gửi cảnh báo CloudWatch/SNS. |
| Dashboard chạy lại cùng SQL, chấp nhận kết quả cũ | **Query Result Reuse** dùng lại kết quả đủ điều kiện trong cùng workgroup, trong giới hạn tuổi cấu hình. Dữ liệu nguồn thay đổi vẫn có thể nhận kết quả cũ. |
| Chỉ cho analyst xem một số hàng/cột | Dùng **Lake Formation** cho quyền trên bảng nguồn. Nếu lưu kết quả vào S3 của bạn, kiểm soát riêng quyền đọc prefix kết quả và quyền KMS nếu áp dụng. |
| Join S3 với nguồn ngoài hoặc upsert dữ liệu trên S3 | **Federated Query** dùng connector để đọc nguồn ngoài. **Iceberg** hỗ trợ `MERGE INTO`, `UPDATE`, `DELETE` và time travel. |

## 1. Athena dùng để làm gì?

**Athena là dịch vụ serverless chạy SQL trực tiếp trên dữ liệu**, thường là file trong Amazon S3. Ví dụ, khi cần điều tra CloudTrail logs của hôm qua, có thể chạy SQL trên log trong S3 mà không cần nạp vào data warehouse trước. Các tình huống tương tự gồm phân tích VPC Flow Logs, AWS Cost and Usage Reports và khám phá data lake. Kết quả cũng có thể làm nguồn cho dashboard QuickSight. [Tổng quan Athena](https://docs.aws.amazon.com/athena/latest/ug/what-is.html) · [Đề cương DEA-C01](https://docs.aws.amazon.com/aws-certification/latest/data-engineer-associate-01/data-engineer-associate-01.html)

| Thành phần | Vai trò |
| --- | --- |
| Amazon S3 | Chứa file dữ liệu thật. |
| AWS Glue Data Catalog | Lưu metadata như schema, vị trí S3, định dạng và partition của bảng. Glue crawler có thể dò và đăng ký metadata. Cũng có thể khai báo bảng bằng DDL. |
| Amazon Athena | Dùng metadata để đọc file và chạy SQL. Schema được áp dụng khi đọc (**schema-on-read**). |
| Query results | Có thể lưu trong bucket S3 của bạn hoặc dùng **managed query results** của Athena. Đích kết quả và vị trí dữ liệu nguồn là hai cấu hình riêng. |

[Tạo bảng Athena](https://docs.aws.amazon.com/athena/latest/ug/creating-tables.html) · [Lưu kết quả truy vấn](https://docs.aws.amazon.com/athena/latest/ug/querying.html)

| Đề bài cần | Chọn |
| --- | --- |
| SQL ad hoc trên file đã nằm trong S3, ít quản trị | **Athena** |
| Khám phá schema và đăng ký metadata | **Glue crawler → Glue Data Catalog** |
| Biến đổi dữ liệu định kỳ bằng pipeline ETL được quản lý | **AWS Glue ETL** |
| Data warehouse cho BI với workload SQL lặp lại, cần phục vụ nhiều truy vấn đồng thời | **Amazon Redshift** |
| Truy vấn dữ liệu S3 từ workload đang chạy trên Redshift | **Redshift Spectrum** qua external table |
| Phân quyền chi tiết trên bảng data lake | **Lake Formation** cho quyền đọc ở cấp bảng, cột hoặc hàng |

[Glue](aws_glue.md) · [Redshift](../databases/amazon_redshift.md) · [Lake Formation](aws_lake_formation.md)

## 2. Tối ưu chi phí và hiệu năng

Athena SQL **on-demand** tính phí theo lượng dữ liệu scan. Dùng đơn giá đề cho khi tính chi phí. Với **Capacity Reservations**, chi phí SQL dựa trên năng lực xử lý đã đặt, tính bằng DPU theo thời gian. [Athena pricing](https://aws.amazon.com/athena/pricing/)

| Dấu hiệu trong đề | Cách xử lý | Vì sao |
| --- | --- | --- |
| CSV hoặc JSON lớn, truy vấn thường chỉ cần vài cột | Chuyển sang **Parquet hoặc ORC**, nén file và chỉ chọn cột cần đọc | Định dạng cột giúp bỏ qua cột không dùng. Nén giảm dung lượng đọc. |
| Truy vấn hay lọc theo ngày hoặc vùng | Partition theo khóa thường lọc và đặt điều kiện `WHERE` trực tiếp trên khóa đó | **Partition pruning** bỏ qua các prefix ngoài phạm vi. |
| Hàng nghìn file nhỏ trong một partition | Gộp file nhỏ (compaction) | Giảm chi phí liệt kê và mở nhiều file, kể cả khi tổng số byte tương đương. |
| Dashboard lặp lại cùng SQL và chấp nhận dữ liệu trễ | **Query Result Reuse** với tuổi tối đa phù hợp | Khi truy vấn đủ điều kiện trong cùng workgroup, Athena trả kết quả cũ mà không chạy lại. |
| Đọc file JSON nhưng lỗi parse | Chọn **JSON SerDe** phù hợp với cách file được ghi | SerDe quyết định cách Athena diễn giải file. Hive JSON SerDe và OpenX JSON SerDe thường cần mỗi JSON record nằm trên một dòng. |

[Tối ưu dữ liệu cho Athena](https://docs.aws.amazon.com/athena/latest/ug/performance-tuning-data-optimization-techniques.html) · [JSON SerDe](https://docs.aws.amazon.com/athena/latest/ug/json-serde.html) · [Query Result Reuse](https://docs.aws.amazon.com/athena/latest/ug/reusing-query-results.html)

Ví dụ, bảng `events_parquet` có 30 partition ngày, mỗi ngày 10 GB. Lọc một ngày giúp loại 29 partition, trước khi tính phần tiết kiệm từ việc chỉ đọc hai cột Parquet. `LIMIT` một mình không bảo đảm giảm scan tương đương. [Tối ưu dữ liệu cho Athena](https://docs.aws.amazon.com/athena/latest/ug/performance-tuning-data-optimization-techniques.html)

```sql
SELECT user_id, event_type
FROM events_parquet
WHERE dt = '2026-11-30';
```

**Phân biệt định dạng file với định dạng bảng.** CSV/TSV là dữ liệu phân tách theo dòng. JSON phù hợp với log có trường lồng nhau. Avro là định dạng theo hàng hỗ trợ schema evolution. Parquet và ORC là định dạng cột. Iceberg là **định dạng bảng** quản lý metadata và snapshot cho tập file dữ liệu, có thể dùng Parquet bên dưới. [Định dạng và SerDe](https://docs.aws.amazon.com/athena/latest/ug/supported-serdes.html) · [Athena với Iceberg](https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg.html)

## 3. Partition, Catalog và CTAS

Với bảng Hive có partition `dt`, prefix `s3://example-bucket/events/dt=2026-11-30/` chứa file của một ngày. Khi có file mới trong partition đã đăng ký, Athena có thể truy vấn qua vị trí hiện có. Khi có **partition mới**, bảng dùng metadata Catalog cần đăng ký thêm partition, trừ khi dùng projection. [Partition trong Athena](https://docs.aws.amazon.com/athena/latest/ug/partitions.html)

| Tình huống | Cách xử lý |
| --- | --- |
| Đã có nhiều prefix kiểu Hive `key=value`, cần phát hiện và đăng ký ban đầu | `MSCK REPAIR TABLE events` quét prefix và **chỉ thêm** partition còn thiếu. |
| Pipeline biết chính xác ngày và prefix mới, kể cả đường dẫn kiểu `2026/11/30/` | `ALTER TABLE ADD IF NOT EXISTS PARTITION` kèm `LOCATION`, hoặc đăng ký qua Glue API. |
| Đã xóa partition trên S3 và cần bỏ metadata cũ | `ALTER TABLE DROP PARTITION`. |
| Có nhiều partition với đường dẫn theo quy luật, ví dụ mỗi giờ có thêm log | **Partition projection** để Athena tính giá trị và đường dẫn từ table properties, bỏ bước tra metadata từng partition. Projection kém hiệu quả nếu phần lớn partition dự kiến trống. |
| Cần giữ partition trong Glue Catalog và giảm thời gian tra cứu metadata | **Glue partition index** và bật `partition_filtering.enabled` cho bảng Athena. |

**Pruning** chọn partition cần đọc bằng bộ lọc trong SQL. **Projection** tính danh sách và đường dẫn partition từ quy luật. **Partition index** tăng tốc tra partition đã đăng ký. [MSCK REPAIR TABLE](https://docs.aws.amazon.com/athena/latest/ug/msck-repair-table.html) · [Partition projection](https://docs.aws.amazon.com/athena/latest/ug/partition-projection.html) · [Glue partition indexes](https://docs.aws.amazon.com/glue/latest/dg/partition-indexes.html)

**CTAS** (`CREATE TABLE AS SELECT`) tạo bảng mới và ghi file từ kết quả `SELECT`. Dùng khi cần chuyển CSV sang Parquet, lọc dữ liệu hoặc tạo bảng tổng hợp cho truy vấn sau. Ví dụ giả định `events_raw` có `dt` dạng chuỗi và cột partition nằm cuối `SELECT` theo yêu cầu của CTAS kiểu Hive. [Cú pháp CTAS](https://docs.aws.amazon.com/athena/latest/ug/create-table-as.html)

```sql
CREATE TABLE events_parquet
WITH (
    format = 'PARQUET',
    partitioned_by = ARRAY['dt']
) AS
SELECT user_id, event_type, dt
FROM events_raw;
```

## 4. Workgroup, phân quyền và giám sát

- **Workgroup** tách workload, lịch sử query và cấu hình kết quả theo nhóm. Có thể buộc truy vấn dùng cấu hình của workgroup, như vị trí S3 và mã hóa cho kết quả do bạn quản lý. [Athena workgroups](https://docs.aws.amazon.com/athena/latest/ug/workgroups-create-update-delete.html)
- **Giới hạn mỗi truy vấn** hủy query vượt ngưỡng byte scan. **Ngưỡng tổng theo workgroup** theo dõi lượng scan theo giờ hoặc ngày và có thể gửi cảnh báo qua CloudWatch/SNS. Vượt ngưỡng tổng không tự dừng toàn bộ query. [Data usage controls](https://docs.aws.amazon.com/athena/latest/ug/workgroups-setting-control-limits-cloudwatch.html)
- **IAM và S3** kiểm soát quyền gọi Athena, truy cập Glue Catalog, dữ liệu nguồn và kết quả. Kiểm tra quyền KMS nếu dùng khóa SSE-KMS. Nếu kết quả nằm trong S3 của bạn, quyền `s3:GetObject` trên prefix kết quả có thể cho phép đọc file trực tiếp dù `athena:GetQueryResults` bị từ chối. [IAM cho Athena](https://docs.aws.amazon.com/athena/latest/ug/security-iam-athena.html) · [Quyền đọc query results](https://docs.aws.amazon.com/athena/latest/ug/querying.html)
- **Lake Formation** áp dụng quyền đọc chi tiết cho dữ liệu được quản trị trong data lake. Prefix kết quả truy vấn trong bucket riêng vẫn cần quyền S3 riêng. [Athena với Lake Formation](https://docs.aws.amazon.com/lake-formation/latest/dg/athena-lf.html)

## 5. Các tính năng cần nhận diện

- **Federated Query** dùng data source connector để chạy SQL trên nguồn như RDS, Redshift hoặc DynamoDB, kể cả join với bảng S3. Nhiều connector dùng Lambda. Phù hợp khi cần đọc tại nguồn mà không xây ETL trước. [Athena Federated Query](https://docs.aws.amazon.com/athena/latest/ug/federated-queries.html)
- **Apache Iceberg** hỗ trợ snapshot, time travel (`FOR TIMESTAMP AS OF`, `FOR VERSION AS OF`) và thao tác cấp bản ghi. Trong Athena engine v3, dùng `MERGE INTO` cho upsert theo khóa, `UPDATE` hoặc `DELETE` khi cần sửa/xóa dòng. `OPTIMIZE` gộp file và `VACUUM` hết hạn snapshot, dọn file không còn tham chiếu. Giữ snapshot đủ lâu nếu cần time travel. [Athena với Iceberg](https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg.html) · [Bảo trì Iceberg](https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg-data-optimization.html)
- **UDF** dùng Lambda để chạy hàm tùy chỉnh mà SQL gọi. Connector phục vụ đọc nguồn dữ liệu, còn UDF xử lý giá trị trong truy vấn. [Athena UDF](https://docs.aws.amazon.com/athena/latest/ug/querying-udf.html)
- **Athena for Apache Spark** dùng Spark workgroup và notebook để chạy PySpark tương tác. Nhận diện khi đề yêu cầu notebook hoặc xử lý bằng Spark. [Athena for Apache Spark](https://docs.aws.amazon.com/athena/latest/ug/notebooks-spark.html)

## 6. Tự kiểm tra trước khi thi

1. **Có 365 ngày log CSV. Báo cáo chỉ đọc hai cột của hôm qua. Làm sao giảm scan?** Ghi Parquet nén, partition theo ngày, lọc trực tiếp cột partition và chỉ chọn hai cột cần dùng.
2. **Log mới mỗi giờ theo đường dẫn cố định. Cần truy vấn partition mới ngay, không chạy crawler. Chọn gì?** Partition projection với quy luật thời gian và template S3 tương ứng.
3. **Pipeline biết prefix của từng partition, nhưng prefix không theo dạng `key=value`. Chọn gì?** Dùng `ALTER TABLE ADD PARTITION ... LOCATION` để khai báo mapping.
4. **Hủy query vượt 100 GB và gửi cảnh báo nếu cả nhóm scan quá 1 TB/ngày. Cần gì?** Per-query scan limit 100 GB và ngưỡng workgroup theo ngày, với CloudWatch/SNS.
5. **Dashboard chạy lại cùng câu SQL trong cùng workgroup. Dữ liệu được phép trễ 30 phút. Chọn gì?** Bật Query Result Reuse với tuổi tối đa 30 phút. Athena có thể trả kết quả cũ trong khoảng này ngay cả khi nguồn đã đổi.
6. **Nạp CDC lên S3, cần upsert và xem trạng thái bảng tại snapshot cũ. Chọn gì?** Bảng Iceberg, `MERGE INTO` và time travel.
7. **Analyst chỉ được xem một số cột và hàng. Kiểm tra gì ngoài quyền chạy Athena?** Dùng quyền đọc chi tiết của Lake Formation, đồng thời kiểm soát quyền đọc file kết quả trên S3.
