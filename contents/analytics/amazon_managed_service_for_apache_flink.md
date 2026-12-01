# Amazon Managed Service for Apache Flink

## Note ôn thi DEA-C01

- **Chọn Managed Service for Apache Flink** cho streaming có trạng thái, chẳng hạn tính tổng theo cửa sổ thời gian, join hai luồng hoặc phát hiện bất thường. Kinesis/MSK vận chuyển và lưu event; Flink thực hiện phép tính.
- **Window**: tumbling tạo khoảng liền nhau, sliding chồng lấn, session đóng sau khoảng không hoạt động. Event time lấy từ record. Watermark giúp quyết định khi nào đóng cửa sổ và cách xử lý event đến trễ.
- **Khôi phục**: checkpoint lưu tiến độ và trạng thái để job phục hồi. Tính đúng một lần từ nguồn đến đích còn phụ thuộc connector, sink và cơ chế commit hoặc idempotency.
- **Tự kiểm tra.** Tính doanh thu 15 phút gần nhất mỗi phút, kể cả event đến trễ? Dùng sliding window theo event time với watermark phù hợp.

[Managed Service for Apache Flink](https://docs.aws.amazon.com/managed-flink/latest/java/what-is.html)

---

## _Trước Amazon Kinesis Phân tích dữ liệu_

Amazon Managed Service for Apache Flink là dịch vụ AWS được quản lý hoàn toàn, tạo điều kiện thuận lợi cho việc triển khai, mở rộng quy mô và quản lý các ứng dụng Apache Flink. Apache Flink là một khung mã nguồn mở mạnh mẽ để xử lý luồng thời gian thực, có khả năng xử lý workload có thông lượng cao, độ trễ thấp. Nó cho phép xử lý các luồng dữ liệu liên tục, lý tưởng cho các ứng dụng yêu cầu phân tích thời gian thực, khả năng chịu lỗi và các tác vụ tổng hợp đa dạng theo các khoảng thời gian.

Với Amazon Managed Service for Apache Flink, các tổ chức có thể sử dụng các tính năng lập trình cấp cao của Apache Flink mà không gặp phải sự phức tạp trong việc quản lý cơ sở hạ tầng. Dịch vụ được quản lý này xử lý việc cung cấp tài nguyên điện toán, khả năng chịu lỗi, tự động thay đổi quy mô, sao lưu ứng dụng và tích hợp với các dịch vụ AWS khác, đồng thời cho phép các nhà phát triển tập trung vào việc xây dựng các ứng dụng xử lý dữ liệu.

## Khả năng chính

### 1. Quản lý cơ sở hạ tầng

Amazon Managed Service for Apache Flink cung cấp và quản lý cơ sở hạ tầng cần thiết để chạy các ứng dụng Flink, bao gồm:

- **Cung cấp tài nguyên tính toán:** Tự động phân bổ các tài nguyên điện toán cần thiết để chạy các công việc Flink, tối ưu hóa việc sử dụng tài nguyên dựa trên nhu cầu của ứng dụng.
- **Khả năng phục hồi trên các vùng sẵn sàng (AZ):** Đảm bảo tính sẵn sàng cao bằng cách triển khai tài nguyên trên nhiều vùng sẵn sàng, cung cấp khả năng phục hồi trước các lỗi tiềm ẩn.
- **Tự động chia tỷ lệ:** Điều chỉnh tài nguyên điện toán một cách linh hoạt để xử lý các biến thể của workload, đảm bảo hiệu suất tiết kiệm chi phí cho các luồng dữ liệu biến động.
- **Sao lưu ứng dụng và quản lý trạng thái:** Cung cấp khả năng kiểm tra điểm kiểm tra và snapshot, những tính năng này rất cần thiết để duy trì trạng thái ứng dụng trong trường hợp xảy ra lỗi. Các điểm kiểm tra này cho phép xử lý dữ liệu có khả năng chịu lỗi bằng cách lưu trữ các trạng thái trung gian, cho phép các ứng dụng tiếp tục hoạt động liền mạch nếu chúng bị gián đoạn.

### 2. Hỗ trợ các tính năng Apache Flink

Amazon Managed Service for Apache Flink hỗ trợ tất cả các tính năng cốt lõi của Apache Flink, bao gồm toán tử, hàm, nguồn và phần chìm. Nhà phát triển có thể sử dụng cấu trúc lập trình Flink quen thuộc, cho phép:

- **Xử lý luồng trạng thái:** Xử lý hiệu quả các luồng dữ liệu có trạng thái, điều này rất cần thiết cho các phân tích phức tạp và phát hiện mẫu theo thời gian thực.
- **Hoạt động cửa sổ:** Cung cấp hỗ trợ mạnh mẽ cho nhiều loại hoạt động cửa sổ khác nhau, cho phép người dùng tổng hợp dữ liệu theo các khoảng thời gian cụ thể.

### 3. Tập hợp cửa sổ

Cửa sổ rất quan trọng đối với việc tổng hợp dựa trên thời gian trong xử lý luồng và Amazon Managed Service for Apache Flink hỗ trợ các loại cửa sổ sau:

- **Sliding Windows:** Cho phép các khoảng thời gian liên tục, chồng chéo, lý tưởng để theo dõi thời gian thực trong khoảng thời gian ngắn (ví dụ: giờ trước). Cửa sổ trượt phù hợp cho các ứng dụng yêu cầu phân tích cập nhật từng phút.

- **Tumbled Windows:** Xác định các khoảng thời gian cố định, không chồng chéo để xử lý dữ liệu, trong đó mỗi sự kiện dữ liệu được liên kết với một cửa sổ. Cách tiếp cận này có lợi cho các phân tích định kỳ, chẳng hạn như đếm số lượng sự kiện trong khoảng thời gian một phút, trong đó mỗi khoảng thời gian được xử lý độc lập.

### 4. Tích hợp với Hệ sinh thái AWS

Amazon Managed Service for Apache Flink tích hợp với nhiều dịch vụ AWS, cho phép nhập, lưu trữ và phân tích dữ liệu liền mạch. Tích hợp chính bao gồm:

- **Amazon S3:** Để lưu trữ dữ liệu và trạng thái ứng dụng có thể mở rộng và bền bỉ.
- **Amazon DynamoDB:** Cho phép các ứng dụng Flink đọc và ghi dữ liệu trực tiếp từ DynamoDB.
- **Amazon Kinesis Data Streams:** Cung cấp dịch vụ nhập luồng gốc mà Flink có thể sử dụng để xử lý dữ liệu trong thời gian thực.
- **AWS Lambda:** Hỗ trợ xử lý theo sự kiện với các chức năng Lambda serverless, cho phép các tác vụ Flink kích hoạt các hành động dựa trên dữ liệu luồng.
- **Amazon CloudWatch:** Cho phép giám sát và ghi log toàn diện các ứng dụng Flink, cung cấp cho người dùng thông tin chi tiết về hiệu suất, thời gian thực thi, lỗi và mức sử dụng tài nguyên.

Hệ sinh thái tích hợp này hỗ trợ nhiều trường hợp sử dụng, từ phân tích đến học máy, bằng cách đơn giản hóa việc xử lý và xử lý dữ liệu trong thời gian thực.

## Trường hợp sử dụng và ứng dụng

Amazon Managed Service for Apache Flink đặc biệt hiệu quả trong các ứng dụng yêu cầu xử lý dữ liệu thời gian thực, thông lượng cao với nhu cầu tổng hợp phức tạp. Các trường hợp sử dụng phổ biến bao gồm:

- **Bảo trì dự đoán:** Phân tích luồng dữ liệu IoT để phát hiện các điểm bất thường và dự đoán lỗi thiết bị trước khi chúng xảy ra.
- **Xử lý sự kiện phức tạp (CEP):** Xác định xu hướng, mô hình và mối tương quan trong luồng dữ liệu, chẳng hạn như giám sát các giao dịch tài chính để phát hiện gian lận hoặc theo dõi tương tác của người dùng trên trang web trong thời gian thực.
- **Số liệu và bảng thông tin theo thời gian thực:** Hỗ trợ xử lý dữ liệu liên tục và tổng hợp theo thời gian thực, cung cấp bảng thông tin trực tiếp và các ứng dụng yêu cầu thông tin chi tiết ngay lập tức.
- **Phân tích chuỗi thời gian:** Thực hiện phân tích chuỗi thời gian trên dữ liệu tốc độ cao, hữu ích trong các ngành như tài chính, chăm sóc sức khỏe và viễn thông.

## Ưu điểm của Amazon Managed Service for Apache Flink

### Quản lý đơn giản hóa

Amazon Managed Service for Apache Flink xử lý chi phí hoạt động trong việc quản lý cụm Apache Flink, bao gồm tài nguyên điện toán, thay đổi quy mô và cấu hình chuyển đổi dự phòng. Cách tiếp cận rảnh tay này cho phép các kỹ sư dữ liệu tập trung vào phát triển logic nghiệp vụ và quy trình xử lý dữ liệu thay vì quản lý cơ sở hạ tầng.

### Tính sẵn sàng cao và khả năng chịu lỗi

Thông qua tính năng kiểm tra tự động và hỗ trợ cho nhiều vùng khả dụng, Amazon Managed Service for Apache Flink đảm bảo rằng các ứng dụng vẫn có khả năng phục hồi ngay cả khi bị gián đoạn không mong muốn. Điểm kiểm tra duy trì trạng thái ứng dụng, cho phép ứng dụng phục hồi liền mạch và giảm thiểu mất dữ liệu.

### Tính linh hoạt và khả năng mở rộng

Amazon Managed Service for Apache Flink cho phép mở rộng quy mô linh hoạt, điều chỉnh tài nguyên theo nhu cầu workload. Điều này đảm bảo rằng các ứng dụng có thể xử lý các biến động về khối lượng dữ liệu một cách hiệu quả, tối ưu hóa chi phí và duy trì hiệu suất.

### Xử lý luồng theo mã

Người dùng có thể phát triển và triển khai logic xử lý tùy chỉnh bằng Java, Scala, Python hoặc SQL, tận dụng các khả năng nâng cao của Flink để xử lý dữ liệu có độ trễ thấp. Dịch vụ được quản lý cũng hỗ trợ các truy vấn SQL liên tục trên các nguồn phát trực tuyến, cho phép phân tích chuỗi thời gian, tạo số liệu theo thời gian thực và bảng điều khiển dữ liệu trực tiếp với mã tối thiểu.
