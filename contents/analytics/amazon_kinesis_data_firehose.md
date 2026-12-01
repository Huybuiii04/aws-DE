# Amazon Kinesis Data Firehose

## Note ôn thi DEA-C01

- **Amazon Data Firehose** là tên hiện tại của Kinesis Data Firehose. Chọn khi cần giao dữ liệu streaming vào S3, Redshift hoặc OpenSearch với ít mã. Với đích Redshift, Firehose ghi vào S3 trước rồi dùng `COPY`.
- **Biến đổi**: dùng Lambda khi cần logic riêng. Với S3, có thể đổi JSON sang Parquet/ORC dựa trên schema Glue và dùng dynamic partitioning để chia prefix theo trường trong record.
- **Buffer** cân bằng độ trễ và kích thước file. Tăng buffer có thể giảm small files nhưng tăng độ trễ. Dynamic partitioning buffer riêng theo prefix, nên chọn khóa quá nhiều giá trị có thể sinh nhiều file nhỏ.
- **Tự kiểm tra.** Cần hai consumer độc lập đọc lại cùng dữ liệu? Chọn Kinesis Data Streams làm nguồn; Firehose có thể là một đường giao dữ liệu từ stream xuống S3.

[Amazon Data Firehose](https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html) · [Dynamic partitioning](https://docs.aws.amazon.com/firehose/latest/dev/dynamic-partitioning.html)

---

Amazon Kinesis Data Firehose đơn giản hóa quá trình tải dữ liệu truyền trực tuyến vào kho lưu trữ dữ liệu và nền tảng phân tích, cung cấp giải pháp được quản lý hoàn toàn và có thể mở rộng để truyền dữ liệu nhập. Firehose hỗ trợ phân phối dữ liệu vào **Amazon S3, Amazon Redshift, Amazon Elasticsearch Service và Splunk**, biến nó thành một công cụ linh hoạt để phân tích gần như thời gian thực được tích hợp với các công cụ và bảng thông tin kinh doanh thông minh.

## Tính năng chính

### Đang tải dữ liệu

Kinesis Data Firehose là một dịch vụ được quản lý hoàn toàn giúp loại bỏ nhu cầu mở rộng quy mô thủ công và các tác vụ quản trị liên tục. Dịch vụ tự động điều chỉnh để phù hợp với thông lượng dữ liệu đến, quản lý hiệu quả khối lượng lớn dữ liệu phát trực tuyến mà không cần sự can thiệp của người dùng. Khả năng mở rộng này đảm bảo rằng dữ liệu được phân phối một cách đáng tin cậy, ngay cả khi workload thay đổi.

### Chuyển đổi dữ liệu

Kinesis Data Firehose không chỉ nhập dữ liệu mà còn cung cấp khả năng chuyển đổi, cho phép thao tác dữ liệu trước khi đến đích. Ngoài ra, Firehose có thể nén dữ liệu, giảm dung lượng lưu trữ và áp dụng mã hóa để xử lý dữ liệu an toàn. Những tính năng này có giá trị trong việc giảm thiểu chi phí lưu trữ và đáp ứng các tiêu chuẩn bảo mật và tuân thủ đối với dữ liệu nhạy cảm.

### Đang đệm

Firehose cho phép người dùng định cấu hình kích thước bộ đệm (tính bằng MB) và khoảng thời gian bộ đệm (tính bằng giây) để kiểm soát cách dữ liệu được phân nhóm trước khi phân phối. Kích thước bộ đệm xác định khối lượng dữ liệu mà Firehose tích lũy trước khi gửi, trong khi khoảng thời gian bộ đệm chỉ định thời gian chờ trước khi bắt đầu gửi. Tính linh hoạt này cho phép điều chỉnh cài đặt phân phối dựa trên yêu cầu về workload và tùy chọn đích đến.

Để tối ưu hóa việc phân phối dữ liệu và hiệu quả, đặc biệt là khi phân phối dữ liệu tới Amazon S3, hãy cân nhắc việc định cấu hình các khoảng và kích thước bộ đệm lớn hơn. Cách tiếp cận này tổng hợp nhiều dữ liệu hơn vào các tệp lớn hơn, có thể cải thiện đáng kể hiệu quả xử lý xuôi dòng, đặc biệt là trong môi trường Apache Spark. Các tác vụ Spark có thể xử lý ít tệp lớn hơn, hiệu quả hơn nhiều tệp nhỏ, giúp giảm chi phí hoạt động và cải thiện thời gian xử lý.

## Cân nhắc và hạn chế

### Điểm đến duy nhất để phân phối dữ liệu

Không giống như Amazon Kinesis Data Streams hỗ trợ nhiều consumer, Kinesis Data Firehose được thiết kế để cung cấp dữ liệu đến một đích duy nhất. Các ứng dụng và công cụ phân tích không thể trực tiếp sử dụng dữ liệu từ Firehose; thay vào đó, vai trò của Firehose là quản lý việc phân phối vào kho lưu trữ dữ liệu cụ thể, chẳng hạn như Amazon S3 hoặc Redshift. Đối với các trường hợp sử dụng yêu cầu nhiều consumer hoặc xử lý dữ liệu sâu hơn, Amazon Kinesis Data Streams là lựa chọn phù hợp hơn.

### Chức năng Lambda

Không thể đặt AWS Lambda làm đích cho Kinesis Data Firehose vì mục đích của Firehose tập trung vào việc truyền dữ liệu trực tuyến đến các dịch vụ phân tích hoặc lưu trữ dữ liệu cụ thể thay vì gọi các chức năng xử lý bổ sung. Để xử lý dựa trên Lambda, thay vào đó, người dùng sẽ tận dụng Kinesis Data Streams, trong đó Lambda có thể hoạt động như một consumer.

## So sánh Kinesis Data Streams và Firehose

| Tính năng                       | Kinesis Data Streams                                 | Kinesis Data Firehose                                      |
|-------------------------------|-----------------------------------------------------|------------------------------------------------------------|
| **Trường hợp sử dụng**                  | Xử lý dữ liệu theo thời gian thực và phân tích phát trực tuyến   | Cung cấp dữ liệu đến các dịch vụ lưu trữ và phân tích            |
| **Nhập dữ liệu**            | Truyền dữ liệu theo thời gian thực                           | Bộ đệm dữ liệu trước khi giao dữ liệu                               |
| **Xử lý dữ liệu**           | Hỗ trợ xử lý thời gian thực với Kinesis Analytics, Lambda và consumer tùy chỉnh  | Xử lý hạn chế; hỗ trợ chuyển đổi thông qua Lambda      |
| **Mục tiêu phân phối dữ liệu**     | Kinesis Data Analytics, Lambda, ứng dụng tùy chỉnh | Amazon S3, Redshift, OpenSearch, endpoint HTTP, dịch vụ tùy chỉnh |
| **Độ trễ**                   | Độ trễ mili giây để xử lý thời gian thực        | Độ trễ cao hơn do đệm dữ liệu (từ 60 giây đến 15 phút) |
| **Lưu giữ dữ liệu**            | Lên đến 365 ngày, có thể cấu hình                        | Bộ đệm tạm thời; không được thiết kế để lưu giữ lâu dài     |
| **Chuyển đổi dữ liệu**       | Yêu cầu mã tùy chỉnh hoặc xử lý Lambda           | Chuyển đổi tích hợp với tích hợp Lambda            |
| **Mô hình công suất**            | Dựa trên shard; yêu cầu mở rộng quy mô thủ công               | Tự động chia tỷ lệ dựa trên khối lượng dữ liệu đến         |
| **Phát lại dữ liệu**               | Hỗ trợ phát lại trong thời gian lưu giữ            | Không phát lại dữ liệu; cung cấp dữ liệu đến bộ lưu trữ dưới dạng đường ống một chiều |
| **Mô hình chi phí**                | Trả tiền cho mỗi shard; dựa trên đơn vị đọc/ghi            | Trả tiền cho dữ liệu được nhập và xử lý; bao gồm chi phí đệm |
| **workload lý tưởng**           | Phân tích thời gian thực liên tục, ML thời gian thực, ứng dụng phát trực tuyến tùy chỉnh | ETL, phân tích nhật ký, lưu trữ dữ liệu, phân phối dữ liệu hàng loạt |
