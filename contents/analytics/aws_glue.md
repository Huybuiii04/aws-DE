# AWS Glue

## Note ôn thi DEA-C01

- **Crawler, Catalog, job**: crawler dò schema và partition, Catalog lưu metadata, ETL job biến đổi bản ghi. Chọn Spark/DynamicFrame cho dữ liệu lớn hoặc schema có nhiều kiểu; dùng `ResolveChoice` để chuẩn hóa kiểu. Python Shell phù hợp tác vụ Python nhẹ. DataBrew phục vụ chuẩn bị dữ liệu trực quan.
- **Incremental batch**: bật job bookmark cho nguồn hỗ trợ, giữ `transformation_ctx` ổn định, gọi `job.init()` và `job.commit()`. Bookmark lưu tiến độ đọc. Reset/rewind không dọn output cũ, nên thiết kế đích chống ghi trùng khi chạy lại. Streaming ETL dùng checkpoint.
- **Giảm thời gian và chi phí**: lọc partition sớm, dùng partition index khi tra metadata chậm, đọc Parquet và chỉ lấy cột cần. Broadcast bảng chiều đủ nhỏ để tránh shuffle lớn; kiểm tra skew, spill và thời gian job trước khi tăng worker.
- **Chất lượng và schema**: Glue Data Quality dùng ruleset DQDL cho null, duplicate, freshness; Schema Registry quản lý phiên bản và tương thích schema streaming. Workflow nối crawler/job với trigger; role của job/crawler cần quyền thực tế tới S3, Catalog và KMS.
- **Tự kiểm tra.** Job đọc cả kho mỗi đêm dù chỉ có file mới? Dùng bookmark cho nguồn hỗ trợ, kết hợp partition pruning và đích idempotent.

[AWS Glue](https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html) · [Job bookmarks](https://docs.aws.amazon.com/glue/latest/dg/monitor-continuations.html) · [Streaming ETL](https://docs.aws.amazon.com/glue/latest/dg/add-job-streaming.html)

---

AWS Glue là dịch vụ ETL (Trích xuất, Chuyển đổi và Tải) được quản lý hoàn toàn giúp đơn giản hóa việc chuẩn bị dữ liệu cho phân tích. Khi các tổ chức ngày càng dựa vào các bộ dữ liệu lớn để có được thông tin chi tiết thì các quy trình ETL hiệu quả và có thể mở rộng là rất quan trọng. AWS Glue giúp quá trình này dễ tiếp cận hơn bằng cách tự động hóa các khía cạnh chính, từ viết tập lệnh ETL đến lập kế hoạch công việc và mở rộng quy mô tài nguyên, cho phép người dùng tập trung nhiều hơn vào chính dữ liệu thay vì cơ sở hạ tầng cơ bản. Trong chương này, chúng ta sẽ khám phá các tính năng cốt lõi của AWS Glue và vai trò của nó trong quy trình xử lý dữ liệu hiện đại.

## Tính năng cốt lõi

AWS Glue hoạt động như một dịch vụ ETL serverless được xây dựng dựa trên Apache Spark, một công cụ điện toán phân tán được sử dụng rộng rãi, nổi tiếng với khả năng xử lý dữ liệu quy mô lớn mạnh mẽ. Các tính năng nâng cao của Spark được tích hợp vào AWS Glue, cho phép bạn thực hiện các chuyển đổi dữ liệu phức tạp trên quy mô lớn.

Chức năng cốt lõi của AWS Glue là tự động hóa và đơn giản hóa quá trình trích xuất, chuyển đổi và tải dữ liệu. AWS Glue loại bỏ nhu cầu quản lý cơ sở hạ tầng, giúp các nhà phát triển và kỹ sư dữ liệu dễ dàng xây dựng, duy trì và thực thi các công việc ETL mà không phải lo lắng về việc cung cấp hoặc quản lý máy chủ.

Các khả năng chính của AWS Glue bao gồm:

- **Tạo tập lệnh ETL tự động**: AWS Glue tự động tạo mã ETL dựa trên nguồn dữ liệu và nhu cầu chuyển đổi của bạn. Điều này có thể làm giảm đáng kể thời gian phát triển.
- **Mã ETL có thể tùy chỉnh**: Nhà phát triển có thể viết tập lệnh ETL của riêng họ bằng Python (sử dụng PySpark) hoặc Scala, giúp họ linh hoạt xử lý các phép biến đổi phức tạp hoặc các trường hợp sử dụng đặc biệt.
- **Scalability**: AWS Glue cung cấp môi trường tự động mở rộng quy mô để điều chỉnh phân bổ tài nguyên dựa trên kích thước và độ phức tạp của dữ liệu đang được xử lý.
- **Scheduling**: Dịch vụ này cũng bao gồm tính năng lập lịch công việc, cho phép các tác vụ ETL được tự động hóa và kích hoạt theo lịch trình xác định trước hoặc để phản hồi các sự kiện cụ thể, chẳng hạn như sự xuất hiện của dữ liệu mới.

Các tính năng này cho phép AWS Glue xử lý vòng đời ETL hoàn chỉnh—từ trích xuất và chuyển đổi dữ liệu đến tải dữ liệu vào kho lưu trữ dữ liệu như Amazon S3, Amazon Redshift hoặc Amazon RDS.

## Tài nguyên

Trong AWS Glue, công suất tính toán cần thiết để thực hiện các công việc ETL được đo bằng Đơn vị xử lý dữ liệu (DPU). Mỗi DPU cung cấp sự kết hợp giữa CPU, bộ nhớ và dung lượng mạng để xử lý các tác vụ như chuyển đổi dữ liệu, di chuyển và thực thi các tập lệnh tùy chỉnh. Một DPU bằng 4 vCPUs và 16 GB bộ nhớ.

Khi chạy các tác vụ ETL, bạn sẽ bị tính phí dựa trên số lượng DPU đã sử dụng và thời gian cần thiết để xử lý dữ liệu. AWS Glue tự động quản lý việc phân bổ và mở rộng tài nguyên, điều chỉnh số lượng DPU cần thiết để xử lý dữ liệu của bạn một cách hiệu quả. Tuy nhiên, người dùng cũng có thể chỉ định số lượng DPU sẽ sử dụng theo cách thủ công, cung cấp khả năng kiểm soát việc thực hiện công việc và mức tiêu thụ tài nguyên.

Bạn có thể sử dụng phần Giám sát chạy **ZJob** trong bảng điều khiển AWS Glue để xác định dung lượng DPU thích hợp cần thiết. Phần giám sát công việc của bảng điều khiển AWS Glue sử dụng kết quả của các lần chạy công việc trước đó để chỉ định dung lượng DPU thích hợp.

## Khung động

Một tính năng chính của AWS Glue là hỗ trợ DynamicFrames, giúp mở rộng khả năng của API DataFrame của Spark. Không giống như các DataFrame truyền thống yêu cầu lược đồ được xác định trước, DynamicFrames được thiết kế để xử lý các định dạng dữ liệu phức tạp và bán cấu trúc như JSON, XML và CSV—phổ biến trong các hồ dữ liệu.

DynamicFrames tự động quản lý các thay đổi của lược đồ, bao gồm các cấu trúc và mảng lồng nhau, thường khó xử lý bằng DataFrames tiêu chuẩn. Tính linh hoạt này làm cho DynamicFrames trở nên lý tưởng cho các quy trình ETL trong đó lược đồ dữ liệu đầu vào không được biết trước hoặc thay đổi thường xuyên. Chúng cho phép các kỹ sư dữ liệu tập trung vào việc chuyển đổi dữ liệu mà không cần phải làm phẳng các cấu trúc phức tạp hoặc điều chỉnh lược đồ theo cách thủ công.

## Dấu trang công việc

AWS Glue giới thiệu một tính năng có tên là Dấu trang công việc, theo dõi trạng thái công việc ETL giữa các lần thực thi. Tính năng này đặc biệt hữu ích để quản lý tải tăng dần—đảm bảo rằng chỉ dữ liệu mới hoặc đã thay đổi mới được xử lý mà không cần xử lý lại dữ liệu đã được xử lý. Bằng cách theo dõi dữ liệu đã xử lý, dấu trang công việc cho phép quy trình làm việc hiệu quả hơn và giảm chi phí tính toán, đặc biệt là khi xử lý các tập dữ liệu lớn.

## Chất lượng dữ liệu

AWS Glue Data Quality là một tính năng được thiết kế để đảm bảo tính toàn vẹn và sạch sẽ của dữ liệu được xử lý trong các công việc ETL. Bằng cách tích hợp kiểm tra chất lượng dữ liệu trực tiếp vào quy trình làm việc ETL, Glue cho phép tự động phát hiện và sửa các vấn đề dữ liệu phổ biến như thiếu giá trị, trùng lặp hoặc không nhất quán.

Với Glue Data Quality, bạn có thể xác định các quy tắc tùy chỉnh để xác thực dữ liệu và sử dụng các số liệu, cảnh báo và hình ảnh hóa tích hợp để theo dõi tình trạng của đường dẫn dữ liệu của bạn. Điều này đảm bảo rằng dữ liệu được cung cấp vào nền tảng phân tích của bạn là chính xác, đáng tin cậy và đáng tin cậy, điều này rất cần thiết cho hoạt động thông tin kinh doanh và ra quyết định.

## Truyền dữ liệu

AWS Glue cũng hỗ trợ truyền phát các công việc ETL, cho phép bạn xử lý dữ liệu trong thời gian thực khi nó đến. Bằng cách tích hợp với các nguồn dữ liệu phát trực tuyến như Amazon Kinesis, Apache Kafka và Amazon MSK (Managed Streaming for Apache Kafka), AWS Glue có thể dọn dẹp, chuyển đổi và tải dữ liệu streaming vào Amazon S3 hoặc các kho lưu trữ dữ liệu khác.

Ví dụ: phát trực tuyến các công việc ETL có thể được sử dụng để xử lý nhật ký máy chủ web và chuyển đổi dữ liệu để phân tích trong vòng một phút sau khi đến. Khả năng xử lý theo thời gian thực này rất quan trọng đối với các phân tích nhạy cảm với thời gian, chẳng hạn như giám sát hiệu suất ứng dụng hoặc theo dõi hoạt động của người dùng.

## Bảo mật và bảo vệ dữ liệu

Bảo mật là yếu tố quan trọng được cân nhắc trong AWS Glue. Nó cung cấp mã hóa cả ở trạng thái nghỉ và khi chuyển tiếp. AWS Glue Data Catalog, nơi lưu trữ siêu dữ liệu liên quan đến công việc ETL, sử dụng AWS Key Management Service (KMS) để quản lý khóa mã hóa. Ngoài ra, dữ liệu đầu ra của các công việc ETL—dù được lưu trữ trong Amazon S3, Amazon Redshift hay Amazon RDS—được mã hóa theo cơ chế bảo mật của dịch vụ đích. Ví dụ: Amazon S3 hỗ trợ các tùy chọn mã hóa phía máy chủ như khóa do S3 quản lý (SSE-S3), khóa do KMS quản lý (SSE-KMS) và khóa do khách hàng cung cấp (SSE-C).

AWS Glue cũng có thể được triển khai trong Amazon Virtual Private Cloud (VPC) để tăng cường bảo mật. Bằng cách hoạt động trong VPC, tài nguyên AWS Glue có thể truy cập dữ liệu và dịch vụ một cách riêng tư mà không yêu cầu truy cập internet công cộng.

Các khả năng tích hợp của AWS Glue để kết nối với nhiều nguồn dữ liệu khác nhau thông qua JDBC/ODBC với tính năng quản lý thông tin xác thực an toàn bằng AWS Secrets Manager. Cách tiếp cận này đảm bảo cả hiệu quả trong kết nối và bảo mật trong quản lý thông tin xác thực.

## Trình thu thập thông tin AWS Glue

Trình thu thập thông tin AWS Glue là một phần không thể thiếu của dịch vụ, cung cấp tính năng khám phá lược đồ và lập danh mục siêu dữ liệu tự động. Trình thu thập thông tin quét dữ liệu được lưu trữ trong Amazon S3 (hoặc các nguồn dữ liệu khác), suy ra lược đồ và tạo hoặc cập nhật các bảng trong Glue Data Catalog. Trình thu thập thông tin có thể xử lý nhiều định dạng tệp khác nhau, bao gồm CSV, JSON, Parquet, v.v., đồng thời có thể phát hiện các phân vùng, giúp cải thiện hiệu suất truy vấn.

Việc lập kế hoạch để trình thu thập thông tin chạy đều đặn đảm bảo rằng Glue Data Catalog được cập nhật với những thay đổi dữ liệu mới nhất. Trình thu thập thông tin cũng có khả năng phát hiện các thay đổi trong lược đồ, điều này rất cần thiết để quản lý các bộ dữ liệu đang phát triển.
Với chính sách tài nguyên Danh mục AWS Glue, bạn có thể xác định quyền truy cập chi tiết vào danh mục dữ liệu AWS Glue bằng cách sử dụng các quyền cấp tài nguyên trong chính sách IAM. Các chính sách này có thể hạn chế quyền truy cập vào các phần khác nhau của danh mục dựa trên người dùng, vai trò hoặc được áp dụng ở cấp tài nguyên. Điều này cho phép bạn cung cấp quyền kiểm soát chi tiết về việc người dùng có thể truy cập vào các định nghĩa siêu dữ liệu khác nhau trong kho dữ liệu của bạn.

Ngoài ra, điều quan trọng cần lưu ý là các chính sách AWS Glue Data Catalog xác định quyền truy cập vào siêu dữ liệu và chính sách S3 xác định quyền truy cập vào chính nội dung đó. Bạn có thể hạn chế những thao tác siêu dữ liệu nào có thể được thực hiện, chẳng hạn như e `GetDatabases`, `GetTables`, `CreateTable`, v.v., bằng cách sử dụng các chính sách dựa trên danh tính (IAM). Bạn cũng có thể hạn chế các đối tượng danh mục dữ liệu mà các thao tác đó được thực hiện.

Glue Data Catalog lưu trữ các bảng siêu dữ liệu có thể được sử dụng để duy trì dòng dữ liệu, cung cấp thông tin chi tiết về nguồn dữ liệu, chuyển đổi và mục tiêu.

## Các tính năng và chức năng nâng cao

### 1. Quy trình làm việc AWS Glue

AWS Glue Workflows là một dịch vụ điều phối để quản lý các quy trình ETL phức tạp. Quy trình công việc cho phép người dùng xác định và quản lý trực quan chuỗi công việc ETL, trình thu thập thông tin và trình kích hoạt. Bạn có thể chỉ định sự phụ thuộc giữa các tác vụ để đảm bảo công việc được thực hiện theo đúng thứ tự.

Quy trình làm việc lý tưởng cho các tình huống cần thực hiện nhiều nhiệm vụ ETL theo trình tự hoặc dựa trên các điều kiện cụ thể. Tính năng này giúp đơn giản hóa việc quản lý các đường dẫn dữ liệu phức tạp, cung cấp cả giao diện lập trình và trực quan. Quy trình làm việc được tích hợp sâu với AWS Glue Data Catalog.

### 2. Quản lý lược đồ với AWS Glue Schema Registry

Để truyền dữ liệu trực tuyến, AWS Glue cung cấp Sổ đăng ký lược đồ, đảm bảo rằng dữ liệu truyền qua các luồng (ví dụ: Amazon Kinesis hoặc Apache Kafka) tuân thủ một lược đồ đã xác định. Cơ quan đăng ký lược đồ cho phép kiểm soát phiên bản của các định nghĩa lược đồ, đảm bảo các định dạng dữ liệu nhất quán ngay cả khi dữ liệu phát triển. Nó cũng giúp duy trì chất lượng dữ liệu bằng cách xác thực các bản ghi đến dựa trên lược đồ và cho phép người tạo và consumer dữ liệu thống nhất về cấu trúc dữ liệu.

Để sử dụng sổ đăng ký lược đồ, trước tiên bạn phải xác định lược đồ cho dữ liệu của mình. Sau khi xác định lược đồ, bạn có thể định cấu hình người tạo và consumer của mình để xác thực các bản ghi theo định nghĩa lược đồ bằng cách sử dụng API AWS Glue Schema Registry hoặc thông qua thư viện Kinesis Producer Library (KPL) và Kinesis Client Library (KCL). Điều này có nghĩa là bất cứ khi nào một bản ghi mới được thêm vào luồng dữ liệu, nó sẽ được kiểm tra dựa trên lược đồ để đảm bảo nó tuân thủ định dạng và cấu trúc đã xác định. Nếu bản ghi không đáp ứng các yêu cầu về lược đồ thì nó có thể bị từ chối hoặc chuyển đổi để phù hợp với lược đồ trước khi được thêm vào luồng dữ liệu.

Khả năng này rất quan trọng để duy trì các định dạng dữ liệu nhất quán khi cấu trúc dữ liệu phát triển. Tính nhất quán như vậy là rất quan trọng để tránh lỗi hoặc hỏng trong quá trình xử lý dữ liệu, đảm bảo tính toàn vẹn của dữ liệu truyền trực tuyến vẫn còn nguyên vẹn.

### 3. AWS Glue dành cho các phiên Ray và Tương tác

AWS Glue cũng hỗ trợ Ray, một khung điện toán phân tán nguồn mở, cho phép nhân rộng các công việc ETL dựa trên Python trong môi trường song song cao. Điều này đặc biệt hữu ích cho workload máy học và AI đòi hỏi sức mạnh tính toán đáng kể. Bạn có thể sử dụng AWS Glue cho Ray với Glue Studio Notebook, SageMaker Studio Notebook hoặc sổ ghi chép cục bộ hoặc IDE mà bạn chọn. Điều này làm cho nó trở thành một công cụ linh hoạt và mạnh mẽ để mở rộng workload Python.

Khi chạy một công việc Ray, AWS Glue cung cấp cụm Ray cho bạn và chạy các công việc Python phân tán này trên cơ sở hạ tầng tự động mở rộng quy mô serverless. Điều này có nghĩa là bạn không phải lo lắng về việc quản lý cơ sở hạ tầng cơ bản và bạn có thể tập trung vào việc viết và chạy workload Python của mình.

AWS Glue dành cho Ray giúp các kỹ sư dữ liệu xử lý các tập dữ liệu lớn bằng Python và các thư viện Python phổ biến. AWS Glue dành cho Ray sử dụng Ray.io, một khung tính toán thống nhất nguồn mở giúp mở rộng quy mô workload Python từ một nút đơn thành hàng trăm nút. AWS Glue dành cho Ray serverless nên không cần quản lý cơ sở hạ tầng.

Ngoài ra, Phiên tương tác AWS Glue cho phép các nhà phát triển thử nghiệm và kiểm tra các tập lệnh ETL của họ trong thời gian thực, sử dụng môi trường Spark tương tác. Tính năng này tăng tốc quá trình phát triển bằng cách cung cấp cụm Spark theo yêu cầu, nơi các nhà phát triển có thể xây dựng, chạy và gỡ lỗi các chuyển đổi ETL.

### 4. Lựa chọn giải quyết

AWS Glue cung cấp nhiều chức năng chuyển đổi tích hợp khác nhau để tùy chỉnh và tối ưu hóa các công việc ETL của bạn. Ví dụ: phép chuyển đổi ResolveChoice cho phép bạn quản lý các loại dữ liệu không rõ ràng hoặc không nhất quán có thể phát sinh khi xử lý các nguồn dữ liệu bán cấu trúc. Điều này đặc biệt hữu ích khi xử lý dữ liệu trong đó loại giá trị có thể thay đổi từ bản ghi này sang bản ghi khác (ví dụ: một cột có thể chứa cả loại chuỗi và số nguyên). Với `ResolveChoice`, bạn có thể:

- Truyền giá trị cho một loại dữ liệu cụ thể
- Tạo các cột riêng biệt cho từng loại
- Đóng gói các giá trị đa dạng vào một định dạng có cấu trúc hoặc chọn một loại duy nhất

Những chuyển đổi này đơn giản hóa việc xử lý các vấn đề dữ liệu phức tạp và giảm bớt sự can thiệp thủ công trong quá trình xử lý ETL.

### 5. Biến đổi AWS Glue FindMatches ML

Biến đổi AWS Glue FindMatches ML là một công cụ hỗ trợ máy học trong dịch vụ AWS Glue, có khả năng xác định và liên kết các bản ghi đề cập đến cùng một thực thể, ngay cả khi không có mã định danh duy nhất chung. Điều này có thể đặc biệt hữu ích trong các trường hợp có các biến thể trong dữ liệu (ví dụ: lỗi chính tả, khác biệt về định dạng dữ liệu hoặc bản ghi không đầy đủ) và không có khóa trực tiếp nào tồn tại để nối chúng.

Quá trình này hoạt động thông qua phương pháp "dạy", trong đó người dùng gắn nhãn thủ công các ví dụ về bản ghi trùng khớp và không khớp. Sau đó, các ví dụ được gắn nhãn này sẽ được mô hình học máy của AWS Glue sử dụng để hiểu các mẫu và mối quan hệ trong dữ liệu. Sau đó, mô hình sẽ áp dụng các mẫu này để tự động phát hiện các kết quả trùng khớp trong tập dữ liệu còn lại.

### 6. Vỏ Python AWS Glue

AWS Glue Python Shell là một tùy chọn trong AWS Glue, rất phù hợp cho các tác vụ chuyển đổi dữ liệu từ nhẹ đến trung bình không yêu cầu khả năng tính toán phân tán đầy đủ của Spark hoặc Ray. Nó cung cấp một cách tiếp cận đơn giản hơn, dựa trên tập lệnh để chạy các công việc ETL bằng Python, khiến nó trở nên lý tưởng cho các tác vụ như làm sạch dữ liệu, chuyển đổi đơn giản và tích hợp với các dịch vụ AWS khác.

Các công việc Python Shell nhẹ hơn các công việc Spark hoặc Ray và chúng có thể được chạy mà không cần quản lý cụm Spark hoặc môi trường Ray. Điều này làm cho Python Shell trở thành sự lựa chọn hiệu quả và tiết kiệm chi phí cho các công việc ít sử dụng nhiều tài nguyên hơn.

### 7. Phát hiện dữ liệu nhạy cảm

AWS Glue Phát hiện dữ liệu nhạy cảm là một tính năng tích hợp được thiết kế để giúp xác định và quản lý thông tin nhạy cảm, chẳng hạn như thông tin nhận dạng cá nhân (PII). Tính năng này sử dụng thuật toán khớp mẫu và học máy để phát hiện dữ liệu nhạy cảm trong tập dữ liệu, giúp đảm bảo tuân thủ các quy định như GDPR hoặc HIPAA.

AWS Glue cung cấp hai cách để quét dữ liệu nhạy cảm:

1. **Phát hiện PII trong mỗi hàng**: Quét từng hàng để tìm các mẫu khớp với định dạng PII được xác định trước (ví dụ: SSN, số thẻ tín dụng).
2. **Phát hiện PII trong mỗi cột**: Quét toàn bộ các cột để xác định dữ liệu nhạy cảm.

Ngoài ra, bạn có thể chỉ định các thực thể PII mà bạn muốn phát hiện và có thể chọn từ các mẫu được xác định trước (chẳng hạn như tất cả các mẫu PII có sẵn) hoặc xác định các thực thể tùy chỉnh. Bạn cũng có thể điều chỉnh tỷ lệ phần trăm hàng cần lấy mẫu trong quá trình quét, cân bằng giữa hiệu suất và độ chính xác.

Sau khi xác định được dữ liệu nhạy cảm, AWS Glue cung cấp khả năng che giấu, xóa hoặc thay thế dữ liệu PII, cho phép các tổ chức giảm thiểu rủi ro liên quan đến thông tin nhạy cảm trong khi vẫn duy trì sự tuân thủ.

### 8. Tích hợp Git

AWS Glue hỗ trợ tích hợp Git trong AWS Glue Studio, cho phép kiểm soát phiên bản cho các công việc ETL. Tích hợp Git cho phép bạn:

- Đồng bộ hóa các công việc AWS Glue với kho lưu trữ trên các nền tảng như GitHub, GitLab hoặc Bitbucket
- Đẩy và kéo công việc sang AWS Glue Studio, hỗ trợ cộng tác và kiểm soát phiên bản
- Tham số hóa các nguồn và mục tiêu trong công việc, đơn giản hóa việc triển khai trên các môi trường

Sự tích hợp này hợp lý hóa vòng đời phát triển cho các công việc AWS Glue bằng cách cho phép quản lý mã tốt hơn và tạo điều kiện thuận lợi cho các quy trình CI/CD (Tích hợp liên tục/Triển khai liên tục). Các nhà phát triển cũng có thể kiểm tra công việc của mình bằng cách lấy từ các nhánh cụ thể hoặc đẩy các thay đổi đến các nhánh cụ thể trong kho Git của họ.

## Thực tiễn tốt nhất và tối ưu hóa

### 1. Tối ưu hóa phân vùng dữ liệu

Một trong những chiến lược chính để tối ưu hóa công việc ETL trong AWS Glue là phân vùng dữ liệu hiệu quả. Khi làm việc với các tập dữ liệu lớn, việc sắp xếp dữ liệu thành các phân vùng (ví dụ: theo ngày hoặc khu vực) có thể giảm đáng kể thời gian truy vấn. AWS Glue hỗ trợ chiếu phân vùng, giúp tăng tốc các truy vấn trong Amazon Athena bằng cách tính toán các giá trị phân vùng trực tiếp từ thuộc tính bảng, thay vì thực hiện tra cứu siêu dữ liệu tốn thời gian.

Hiệu suất của Apache Spark có thể giảm đáng kể khi xử lý một số lượng lớn tệp nhỏ. Mỗi tệp trong S3 là một đối tượng riêng biệt và khi Spark cố gắng đọc nhiều tệp nhỏ, nó sẽ phát sinh rất nhiều chi phí về hoạt động mạng và siêu dữ liệu.

### 2. Chuyển đổi và lọc dữ liệu hiệu quả

AWS Glue hỗ trợ lọc phía máy chủ với các biến vị ngữ phân vùng trong quá trình tạo DynamicFrames, cho phép bạn lọc dữ liệu ở cấp phân vùng trước khi tải dữ liệu vào bộ nhớ. Điều này làm giảm lượng dữ liệu được xử lý và cải thiện hiệu suất công việc.

Ngoài ra, phép chuyển đổi Pivot trong AWS Glue đặc biệt hữu ích để định hình lại dữ liệu, chẳng hạn như chuyển đổi hàng thành cột để có các truy vấn phân tích hiệu quả hơn.

### 3. Giám sát và tối ưu hóa hiệu suất

AWS Glue tích hợp với Amazon CloudWatch để theo dõi hiệu suất của các công việc ETL. CloudWatch cung cấp thông tin chi tiết về các số liệu thực hiện công việc, giúp các kỹ sư dữ liệu xác định các tắc nghẽn, lỗi hoặc số lần thử lại về hiệu suất trong quy trình ETL. Bằng cách phân tích nhật ký và số liệu CloudWatch, các kỹ sư có thể tinh chỉnh công việc của mình và đảm bảo hiệu suất tối ưu.

Việc phân tích số liệu và nhật ký AWS CloudWatch có thể cung cấp thông tin chi tiết về phần nào của công việc mất nhiều thời gian nhất, liệu có bất kỳ lỗi hoặc lần thử lại nào xảy ra hay không và liệu có các giai đoạn cụ thể trong công việc (như một số chuyển đổi nhất định hoặc đọc/ghi dữ liệu) đang gây ra tắc nghẽn hay không. Thông tin này rất quan trọng để xác định nguyên nhân gốc rễ của vấn đề hiệu suất.

Khi bạn chạy một công việc, AWS Glue cung cấp các số liệu như tổng số người thực thi đang chạy tích cực, số giai đoạn đã hoàn thành và số lượng người thực thi cần thiết tối đa. Những số liệu này có thể cung cấp cho bạn thông tin chi tiết về việc công việc của bạn đang được cung cấp dưới mức hay được cung cấp quá mức. Ví dụ: nếu số lượng người thực thi cần thiết tối đa cao hơn đáng kể so với số lượng người thực thi đang hoạt động, điều đó cho thấy rằng công việc đang được cung cấp dưới mức. Trong trường hợp như vậy, bạn có thể tăng tham số công suất tối đa, điều này làm tăng hiệu quả số lượng DPU được phân bổ cho công việc.

### 4. Tham gia phát sóng

Khi thực hiện chuyển đổi dữ liệu, đặc biệt là các phép nối, trong các môi trường phân tán như Apache Spark (cung cấp năng lượng cho AWS Glue), điều quan trọng là giảm thiểu lượng dữ liệu xáo trộn giữa các nút. Xáo trộn xảy ra khi Spark di chuyển dữ liệu trên mạng để thực hiện các hoạt động như nối và nó có thể trở thành nút cổ chai hiệu suất đáng kể khi làm việc với các bộ dữ liệu lớn.

Một kỹ thuật hiệu quả để giảm thiểu vấn đề này là các phép nối phát sóng, một tính năng mà Spark cung cấp để tối ưu hóa các phép nối giữa tập dữ liệu lớn và tập dữ liệu nhỏ hơn.

Tham gia phát sóng là một loại tham gia trong Spark trong đó DataFrame (hoặc tập dữ liệu) nhỏ hơn được phát tới tất cả các nút công nhân. Điều này có nghĩa là toàn bộ DataFrame nhỏ hơn được tải vào bộ nhớ trên mỗi nút đang tham gia công việc.

### 5. Chỉ mục phân vùng

Các chỉ mục phân vùng AWS Glue rất quan trọng để tối ưu hóa việc truy xuất dữ liệu và giảm thời gian xử lý truy vấn. Khi truy vấn các tập dữ liệu lớn trong AWS Glue, đặc biệt là các tập dữ liệu được lưu trữ trong Amazon S3 và được liệt kê trong AWS Glue Data Catalog, việc phân vùng giúp sắp xếp dữ liệu thành các phần nhỏ hơn, có thể quản lý được. Nếu không có chỉ mục phân vùng, việc truy vấn các bảng lớn sẽ trở nên chậm vì API `GetPartitions` sẽ tải tất cả các phân vùng rồi lọc chúng dựa trên biểu thức truy vấn, việc này có thể tốn thời gian.

Các chỉ mục phân vùng tăng tốc quá trình này bằng cách cho phép API `GetPartitions` chỉ truy xuất trực tiếp các phân vùng khớp với biểu thức của truy vấn. Điều này làm giảm lượng dữ liệu được truyền và tăng tốc độ truy vấn, khiến nó trở thành một giải pháp tối ưu hóa thiết yếu để xử lý các tập dữ liệu được phân vùng cao.

# AWS Glue DataBrew

AWS Glue DataBrew là một công cụ chuẩn bị dữ liệu được thiết kế để đơn giản hóa các tác vụ thường phức tạp như lập hồ sơ, làm sạch và chuẩn hóa dữ liệu. Theo truyền thống, những nhiệm vụ này sẽ đòi hỏi kiến thức mã hóa và hiểu biết sâu sắc về các khung xử lý dữ liệu. Tuy nhiên, với DataBrew, tất cả những điều đó được xử lý thông qua giao diện trực quan cho phép người dùng thực hiện các tác vụ như xác định điểm bất thường của dữ liệu, xử lý các giá trị bị thiếu và chuyển đổi dữ liệu để phân tích hoặc học máy.

DataBrew tích hợp hoàn hảo với các dịch vụ AWS khác, nghĩa là bạn có thể dễ dàng làm việc với dữ liệu được lưu trữ trong Amazon S3, Amazon Redshift, Amazon RDS và nhiều nguồn dữ liệu khác. Vì nó serverless nên bạn không cần phải lo lắng về việc cung cấp hoặc quản lý cơ sở hạ tầng. AWS tự động xử lý việc mở rộng quy mô, đảm bảo rằng tài nguyên được phân bổ dựa trên kích thước và độ phức tạp của dữ liệu của bạn.

## Tính năng chính

- **Chuẩn bị dữ liệu không cần mã**: Giao diện trực quan của DataBrew cho phép làm sạch, chuyển đổi và xác thực dữ liệu thông qua các hành động kéo và thả đơn giản. Với hơn 250 phép biến đổi được tạo sẵn, người dùng có thể chuẩn bị dữ liệu mà không cần viết mã, khiến DataBrew đặc biệt hữu ích cho các nhà phân tích dữ liệu muốn tập trung vào hiểu biết kinh doanh thay vì lập trình hoặc kỹ thuật dữ liệu.

- **Data Profiling**: DataBrew cung cấp tính năng lập hồ sơ dữ liệu tự động, phân tích các tập dữ liệu và cung cấp số liệu thống kê tóm tắt cho từng cột. Điều này bao gồm phân phối giá trị, phát hiện các giá trị bị thiếu hoặc rỗng và xác định các giá trị trùng lặp hoặc ngoại lệ, giúp người dùng hiểu dữ liệu của họ trước khi làm sạch hoặc chuyển đổi dữ liệu.

- **Quy tắc chất lượng dữ liệu tùy chỉnh**: DataBrew cho phép người dùng tạo quy tắc chất lượng dữ liệu tùy chỉnh để đảm bảo tập dữ liệu đáp ứng các yêu cầu kinh doanh cụ thể. Ví dụ bao gồm các quy tắc để kiểm tra sự trùng lặp, xác thực các giá trị cột trong một phạm vi nhất định hoặc đảm bảo tính duy nhất trên nhiều cột. Các quy tắc này có thể được nhóm thành các bộ quy tắc và áp dụng trong quá trình lập hồ sơ dữ liệu, với các vi phạm được gắn cờ để xác định nhanh các vấn đề về chất lượng dữ liệu.

- **Ẩn danh và che giấu PII**: DataBrew giúp bảo vệ thông tin nhận dạng cá nhân (PII) thông qua các công cụ nhận dạng, che giấu và ẩn danh dữ liệu nhạy cảm. Sử dụng công nghệ máy học và nhận dạng mẫu, DataBrew có thể phát hiện PII như tên, số điện thoại và địa chỉ email trong bộ dữ liệu. Sau đó, người dùng có thể áp dụng các phép biến đổi tích hợp để che dấu hoặc ẩn danh dữ liệu này nhằm bảo vệ quyền riêng tư.
