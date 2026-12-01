# Amazon EMR

## Note ôn thi DEA-C01

- **Chọn EMR** khi cần chạy Spark, Hive hoặc Hadoop và cần kiểm soát framework, cấu hình hoặc tài nguyên. EMR Serverless phù hợp khi muốn gửi job Spark/Hive mà không quản lý cluster. Glue ETL phù hợp với pipeline tích hợp Catalog và crawler.
- **EMR on EC2** có primary điều phối, core chạy tác vụ và giữ HDFS, task tăng compute mà không giữ HDFS. Dùng Spot cho task chịu gián đoạn. Khi chạy cluster tạm, giữ input/output trong S3 và metadata trong Glue Catalog để sống qua lần tắt cluster.
- **Spark job chậm**: xem Spark UI để kiểm tra shuffle, skew, spill, executor OOM. Nếu chỉ vài task chậm bất thường, kiểm tra phân bố khóa trước khi tăng toàn bộ cluster.
- **Tự kiểm tra.** Cần chạy Spark mỗi đêm, dùng thư viện riêng và không giữ cluster cả ngày? Dùng EMR Serverless, hoặc cluster tạm nếu cần tùy biến ở cấp EC2.

[Amazon EMR](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-what-is-emr.html)

---

Amazon EMR (Elastic MapReduce) là một dịch vụ đám mây được quản lý hoàn toàn được thiết kế để đơn giản hóa việc triển khai, cấu hình và vận hành các khung dữ liệu lớn như **Apache Hadoop, Apache Spark,** và các công cụ xử lý dữ liệu nguồn mở khác trên AWS. EMR cho phép các tổ chức xử lý lượng lớn dữ liệu một cách nhanh chóng, tiết kiệm chi phí và ở quy mô lớn bằng cách sử dụng ** Amazon EC2 trường hợp** có thể được điều chỉnh linh hoạt để đáp ứng workload cụ thể.

Một trong những trường hợp sử dụng phổ biến nhất của Amazon EMR là chạy **Apache Spark jobs** để xử lý và phân tích các tập dữ liệu lớn. Sự tích hợp của EMR với ** Apache Spark** cho phép xử lý dữ liệu hiệu quả cho các tác vụ như chuyển đổi dữ liệu **, ETL và đào tạo mô hình học máy**.

Đối với phân tích dựa trên giao dịch, **Delta Lake** có thể được sử dụng cùng với Amazon EMR. Delta Lake cung cấp hỗ trợ giao dịch ACID, xử lý siêu dữ liệu có thể mở rộng và dịch chuyển thời gian (truy vấn hai thời gian), cho phép kiến trúc hồ dữ liệu mạnh mẽ và đáng tin cậy.

## Tính năng chính

- **Khung dữ liệu lớn được quản lý**: EMR giúp dễ dàng chạy các khung điện toán phân tán như ** Apache Hadoop, Apache Spark, Apache Hive, Apache HBase và các khung khác**. Các khung này rất cần thiết để xử lý các tập dữ liệu lớn trên các cụm lớn và EMR quản lý sự phức tạp của việc triển khai và duy trì chúng.

- **Cơ sở hạ tầng có thể mở rộng**: Amazon EMR cho phép bạn thay đổi kích thước các cụm một cách linh hoạt dựa trên workload của bạn. Cho dù bạn đang xử lý một tập dữ liệu nhỏ hay thực hiện phân tích phức tạp trên hàng petabyte dữ liệu, bạn có thể mở rộng quy mô cụm của mình lên hoặc xuống để tối ưu hóa cả hiệu suất và chi phí.

- **Hiệu quả chi phí**: Với EMR, bạn chỉ trả tiền cho những tài nguyên bạn sử dụng trong khi công việc của bạn đang chạy, giúp tiết kiệm chi phí cho nhiều trường hợp sử dụng. Ngoài ra, các phiên bản dựa trên Graviton AWS mang lại lợi thế về hiệu suất về giá, mang lại hiệu suất tốt hơn tới 40% cho một số loại workload nhất định so với các phiên bản x86 truyền thống.

- **Được tích hợp với Hệ sinh thái AWS**: Amazon EMR tích hợp hoàn hảo với các dịch vụ AWS khác như Amazon S3 (để lưu trữ), Amazon RDS (cho cơ sở dữ liệu quan hệ), AWS Glue (để lập danh mục dữ liệu) và Amazon Redshift (để phân tích). Điều này cho phép cung cấp giải pháp toàn diện để xử lý và phân tích dữ liệu lớn trên đám mây.

## Kiến trúc cụm

Cụm Amazon EMR bao gồm các loại nút khác nhau, mỗi loại phục vụ các mục đích cụ thể trong xử lý dữ liệu:

1. **Nút chính**:
   - Nút chính quản lý toàn bộ cụm EMR bằng cách chạy phần mềm cần thiết để điều phối việc phân phối nhiệm vụ và dữ liệu. Nó chịu trách nhiệm phân công nhiệm vụ, khắc phục lỗi và quản lý tình trạng của cụm. **Nó không tham gia lưu trữ hoặc tính toán dữ liệu.**

2. **Các nút lõi**:
   - Các nút lõi lưu trữ dữ liệu và thực hiện các tác vụ tính toán cần thiết để xử lý dữ liệu. Các nút này rất quan trọng đối với cả **storage** và ** computation**, đồng thời chúng đảm bảo rằng dữ liệu được sao chép và sẵn có trong suốt vòng đời của cụm.

3. **Nút tác vụ (Tùy chọn)**:
   - Các nút tác vụ là các nút tùy chọn dùng để tăng cường khả năng xử lý của cụm. Không giống như các nút lõi, các nút nhiệm vụ **không lưu trữ dữ liệu** nhưng được dành riêng để thực hiện các nhiệm vụ được giao bởi nút chính. Các nút tác vụ là lý tưởng cho ** tính toán tỷ lệ** khi workload đòi hỏi nguồn lực bổ sung. Chúng cũng có thể được cung cấp dưới dạng ** trường hợp tại chỗ**, giúp tiết kiệm chi phí hơn nữa.

## Tùy chọn lưu trữ

EMR hỗ trợ một số tùy chọn lưu trữ để lưu trữ dữ liệu đầu vào, dữ liệu đầu ra và nhật ký. Việc chọn hệ thống tệp phù hợp tùy thuộc vào nhu cầu cụ thể của ứng dụng của bạn và tuổi thọ của dữ liệu.

1. **Hadoop Hệ thống tệp phân tán (HDFS)**:
   - HDFS là một hệ thống tệp phân tán, có khả năng mở rộng được thiết kế để lưu trữ các tập dữ liệu lớn một cách đáng tin cậy. Nó chia dữ liệu thành các khối (thường là 128 MB) và sao chép các khối đó qua các phiên bản khác nhau trong cụm, đảm bảo tính dự phòng. Tuy nhiên, một nhược điểm chính của HDFS là nó sử dụng **ephemeral storage**; khi cụm kết thúc, dữ liệu sẽ bị mất. Điều này làm cho HDFS trở nên lý tưởng để lưu trữ tạm thời hoặc trung gian trong các tác vụ xử lý dữ liệu.

2. Hệ thống tệp **EMR (EMRFS)**:
   - EMRFS là một triển khai hệ thống tệp Hadoop cho phép Amazon EMR đọc và ghi dữ liệu trực tiếp vào **Amazon S3**. Điều này cung cấp giải pháp lưu trữ có độ bền cao, tiết kiệm chi phí vì ** Amazon S3** cung cấp ** lưu trữ liên tục** và dữ liệu của bạn vẫn nguyên vẹn ngay cả khi cụm EMR bị chấm dứt. ** EMRFS** cho phép bạn lưu trữ lượng lớn dữ liệu mà không lo mất dữ liệu.

3. **Hệ thống tệp cục bộ**:
   - Hệ thống tệp cục bộ đề cập đến đĩa cục bộ được gắn vào các phiên bản EC2 được sử dụng trong cụm EMR. Đây là **ephemeral storage**, nghĩa là dữ liệu sẽ bị mất khi phiên bản bị chấm dứt. Nó thường được sử dụng để lưu vào bộ nhớ đệm hoặc lưu trữ dữ liệu tạm thời trong các giai đoạn xử lý công việc.

## Di căn bên ngoài

Theo mặc định, Hive lưu trữ thông tin di động của nó trong cơ sở dữ liệu **MySQL** nằm trên hệ thống tệp của nút chính. Tuy nhiên, khi cụm bị chấm dứt, nút chính và dữ liệu của nó sẽ bị mất, bao gồm cả kho lưu trữ di động. Để đảm bảo tính bền vững của kho lưu trữ của bạn, bạn nên sử dụng ** external metastore** vẫn tồn tại sau khi cụm kết thúc.

Tùy chọn cho một di căn bên ngoài:

1. **AWS Glue Data Catalog**:
   - AWS Glue Data Catalog là kho lưu trữ siêu dữ liệu có thể mở rộng, được quản lý hoàn toàn, cho phép bạn lưu trữ kho lưu trữ Hive của mình bên ngoài cụm EMR. Nó cũng tích hợp với nhiều dịch vụ AWS khác như Amazon Athena và Amazon Redshift, khiến nó trở thành một giải pháp lý tưởng để quản lý siêu dữ liệu trong môi trường gốc đám mây.

2. **Amazon RDS hoặc Amazon Aurora**:
   - Ngoài ra, bạn có thể sử dụng Amazon RDS hoặc Amazon Aurora để lưu trữ kho lưu trữ Hive bên ngoài của mình. Các dịch vụ cơ sở dữ liệu được quản lý này cung cấp tính sẵn sàng, độ bền và khả năng mở rộng cao, những điều này rất quan trọng để lưu trữ khối lượng siêu dữ liệu lớn.

Khi thêm dữ liệu trực tiếp vào hệ thống tệp (như HDFS hoặc S3) mà không cập nhật kho lưu trữ Hive, Hive có thể không nhận ra các phân vùng mới. Trong những trường hợp như vậy, bạn có thể chạy lệnh `MSCK REPAIR TABLE` để đồng bộ hóa siêu dữ liệu với bố cục dữ liệu thực tế trong hệ thống tệp.

- **MSCK REPAIR TABLE**: Lệnh này quét hệ thống tệp để tìm các phân vùng mới được thêm sau khi tạo bảng. Nó so sánh cấu trúc phân vùng của hệ thống tệp với siêu dữ liệu được lưu trữ trong kho lưu trữ Hive. Nếu nó phát hiện các phân vùng mới, nó sẽ thêm chúng vào siêu dữ liệu của bảng.

Điều này đặc biệt quan trọng đối với các môi trường nơi dữ liệu mới thường xuyên được thêm vào bên ngoài hệ thống phân vùng thông thường của Hive (ví dụ: các quy trình hàng loạt thêm tệp trực tiếp vào HDFS hoặc S3).

## Các loại cụm: Tạm thời và chạy dài

Các cụm Amazon EMR có thể được phân loại thành hai loại, dựa trên thời gian hoạt động và trường hợp sử dụng của chúng:

1. **Cụm nhất thời**:
   - Cụm tạm thời là các cụm tạm thời được khởi chạy cho các tác vụ cụ thể, ngắn hạn như xử lý hàng loạt định kỳ, công việc ETL (Trích xuất, Chuyển đổi, Tải) hoặc bất kỳ công việc nào hoàn thành trong một khung thời gian xác định. Khi công việc hoàn thành, cụm sẽ tự động chấm dứt. **Hiệu quả chi phí** là một lợi thế đáng kể vì bạn chỉ trả tiền cho những tài nguyên được sử dụng trong quá trình thực hiện công việc.

2. **Cụm chạy dài**:
   - Các cụm chạy dài được thiết kế để duy trì hoạt động trong thời gian dài. Các cụm này thường được sử dụng cho **phân tích dữ liệu tương tác**, các ứng dụng yêu cầu quyền truy cập liên tục vào dữ liệu đã xử lý hoặc các dịch vụ phải luôn sẵn có. Trong khi các cụm này cung cấp ** truy cập liên tục** đối với dữ liệu và công cụ phân tích của bạn, chúng sẽ phải chịu chi phí liên tục miễn là cụm vẫn hoạt động.

## Amazon EC2 Graviton

các AWS Bộ xử lý Graviton2 là bộ xử lý dựa trên Arm được thiết kế tùy chỉnh mang lại lợi thế đáng kể về hiệu suất và giá cả cho workload trong Amazon EC2. Khi sử dụng với Amazon EMR, phiên bản Graviton2 cung cấp tối đa **Hiệu suất giá tốt hơn 40%** so với dựa trên x86 tương đương EC2 trường hợp. Những bộ xử lý này đặc biệt hiệu quả đối với workload sử dụng nhiều dữ liệu và dựa trên nền tảng đám mây, chẳng hạn như những workload thường thấy trong các tác vụ xử lý dữ liệu lớn với Apache Spark và Hadoop.

Đối với các tổ chức đang tìm cách giảm chi phí trong khi vẫn duy trì hiệu suất cao trong cụm EMR của họ, việc sử dụng các phiên bản được hỗ trợ bởi Graviton có thể là một giải pháp thay thế hấp dẫn cho các phiên bản dựa trên x86 truyền thống.

## Chi phí bộ nhớ Spark

Khi chạy các công việc Apache Spark, cho dù trên Amazon EMR hay môi trường khác, điều quan trọng cần lưu ý là Spark bổ sung thêm chi phí phân bổ bộ nhớ cho cả trình điều khiển và trình thực thi. Chi phí này thường vào khoảng **10%** của bộ nhớ được yêu cầu.

- **Tại sao lại có chi phí chung?** Spark cần bộ nhớ bổ sung cho các hoạt động nội bộ, chẳng hạn như xử lý các hoạt động ngẫu nhiên, quản lý việc thực thi tác vụ và các hoạt động nội bộ khác ngoài các tác vụ xử lý dữ liệu. Chi phí hoạt động này đảm bảo có đủ bộ nhớ để hỗ trợ khung xử lý phân tán của Spark một cách hiệu quả.

Điều quan trọng là phải tính đến chi phí này khi định cấu hình công việc Spark để tránh lỗi hết bộ nhớ và đảm bảo đủ bộ nhớ cho các hoạt động của Spark.

## Amazon EMR Serverless

Amazon EMR Serverless cung cấp tùy chọn serverless để chạy các ứng dụng Spark và Hive, cho phép bạn tập trung hoàn toàn vào workload của mình mà không cần quản lý cụm. Với EMR Serverless, bạn không cần cung cấp, tối ưu hóa hoặc mở rộng quy mô cụm theo cách thủ công—AWS xử lý cơ sở hạ tầng cho bạn. Điều này giúp đơn giản hóa hoạt động của các ứng dụng phân tích bằng cách sử dụng các khung nguồn mở như Apache Spark và Apache Hive.

## Khắc phục sự cố

**Spark UI** là một công cụ vô giá để khắc phục sự cố và tối ưu hóa các công việc Spark. Nó cung cấp thông tin chi tiết về việc thực hiện từng công việc, bao gồm các số liệu về thực thi tác vụ, mức sử dụng bộ nhớ và hiệu suất của người thực thi. Bằng cách phân tích thông tin này, người dùng có thể xác định các điểm nghẽn về hiệu suất, xác định độ trễ và tinh chỉnh việc thực hiện công việc để cải thiện hiệu quả tổng thể.
