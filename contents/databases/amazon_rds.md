# Amazon RDS (Relational Database Service)

## Note ôn thi DEA-C01

- **Chọn RDS** cho OLTP quan hệ với giao dịch, join, chuẩn dữ liệu và SQL engine quen thuộc. Chọn Redshift cho kho dữ liệu phân tích quy mô lớn.
- **HA và scale đọc**: Multi-AZ DB instance dùng standby cho failover; standby dạng này không phục vụ đọc. Read replica phục vụ đọc và thường sao chép bất đồng bộ. Multi-AZ DB cluster là mô hình khác, có reader instance phục vụ đọc.
- **Backup**: automated backup + log cho PITR trong retention. Manual snapshot tồn tại tới khi xóa. Restore tạo DB mới. Storage autoscaling tăng dung lượng khi gần đầy, không tự giảm dung lượng.
- **Tự kiểm tra.** Yêu cầu giảm downtime do lỗi AZ và tăng năng lực đọc báo cáo? Chọn hình thức Multi-AZ phù hợp và dùng reader/replica đáp ứng tải đọc. Chấp nhận replication lag nếu dùng read replica.

[Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) · [Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)

---

Amazon RDS (Relational Database Service) là dịch vụ cơ sở dữ liệu được quản lý hoàn toàn giúp đơn giản hóa quá trình thiết lập, vận hành và mở rộng cơ sở dữ liệu quan hệ trên đám mây. AWS cung cấp sáu công cụ cơ sở dữ liệu quen thuộc cho RDS, bao gồm:

- **Amazon Aurora**
- **PostgreSQL**
- **MySQL**
- **MariaDB**
- **Cơ sở dữ liệu Oracle**
- Máy chủ **SQL**

RDS xử lý các tác vụ cơ sở dữ liệu thông thường như cung cấp phần cứng, thiết lập cơ sở dữ liệu, vá lỗi, sao lưu và mở rộng quy mô, cho phép người dùng tập trung vào ứng dụng của họ thay vì quản lý cơ sở dữ liệu. Amazon RDS được thiết kế cho các ứng dụng có nhu cầu cơ sở dữ liệu quan hệ truyền thống nhưng **không dành cho các kịch bản Big Data**.

## Tính sẵn sàng và độ bền cao

Amazon RDS cung cấp một số tính năng để đảm bảo tính khả dụng và độ bền cho việc triển khai cơ sở dữ liệu của bạn.

### Triển khai Multi-AZ

Triển khai RDS Multi-AZ nâng cao tính khả dụng và độ bền bằng cách tự động sao chép dữ liệu trên các Vùng sẵn sàng (AZ) khác nhau. Khi bạn bật Multi-AZ, Amazon RDS sẽ tạo một phiên bản DB chính và sao chép đồng bộ dữ liệu sang một phiên bản dự phòng trong một AZ khác. Mỗi AZ hoạt động trên cơ sở hạ tầng độc lập, riêng biệt để đảm bảo độ tin cậy cao.

- Trong trường hợp xảy ra lỗi, RDS sẽ tự động chuyển sang phiên bản DB dự phòng ở một AZ khác.
- Thời gian chuyển đổi dự phòng thường dao động từ **60 đến 120 giây**.
- Chế độ chờ sẽ tiếp quản tên DNS của chính.
- Bản sao dự phòng, mặc dù có tính sẵn sàng cao nhưng không thể được sử dụng để đọc hoặc ghi trong các hoạt động bình thường; nó chỉ hoạt động khi chuyển đổi dự phòng.
- **Multi-AZ triển khai trên nhiều khu vực không được hỗ trợ**, nhưng bạn có thể định cấu hình ** Bản sao đọc chéo khu vực** để khắc phục thảm họa.

### Sao lưu tự động xuyên khu vực

RDS hỗ trợ **Sao lưu tự động trên nhiều khu vực**, ** Ảnh snapshot thủ công** và ** Read Replicas** trên các khu vực, cho phép các giải pháp khắc phục thảm họa nâng cao và tính sẵn sàng cao. Các bản sao lưu tự động có thể được sao chép sang một khu vực khác, giúp bảo vệ khỏi các lỗi khu vực.

Bản sao chỉ có quyền đọc cho phép bạn giảm tải lưu lượng đọc từ phiên bản cơ sở dữ liệu chính của mình. Các bản sao này có thể được sao chép không đồng bộ từ phiên bản nguồn và thậm chí được thăng cấp thành nguồn độc lập trong trường hợp bị lỗi. Tính năng này có giá trị đối với **khả năng phục hồi sau thảm họa (DR)** và có thể được triển khai trên nhiều vùng AWS để tăng cường khả năng phục hồi.

- Số lượng bản sao đọc tối đa tùy thuộc vào công cụ cơ sở dữ liệu nhưng thường hỗ trợ tối đa **5 bản sao**.
- Bản sao đã đọc có thể ở cùng một khu vực hoặc ở một khu vực khác.

## Bảo mật

RDS cung cấp nhiều lớp bảo mật khác nhau để bảo vệ dữ liệu của bạn.

### Mã hóa dữ liệu

RDS hỗ trợ **encryption khi lưu trữ** bằng cách sử dụng ** AWS Key Management Service (KMS)**, cũng như ** encryption khi chuyển tiếp** với ** SSL/TLS**. Bạn có thể mã hóa các kết nối cơ sở dữ liệu của mình, đảm bảo rằng dữ liệu nhạy cảm được truyền an toàn giữa các ứng dụng và cơ sở dữ liệu của bạn.

- Chứng chỉ **SSL** được tạo và cài đặt tự động khi bạn cung cấp phiên bản RDS.
- Đối với **MySQL**, bạn khởi chạy ứng dụng khách MySQL bằng cách sử dụng tham số `–ssl` để tham chiếu khóa chung nhằm mã hóa các kết nối.
- Đối với **PostgreSQL**, bạn có thể buộc tất cả các kết nối đến phiên bản DB PostgreSQL của mình sử dụng SSL.

Amazon RDS không hỗ trợ kích hoạt mã hóa trực tiếp cho phiên bản cơ sở dữ liệu hiện có. Để mã hóa cơ sở dữ liệu RDS hiện không được mã hóa, phương pháp được đề xuất là chụp ảnh nhanh cơ sở dữ liệu không được mã hóa, sao chép ảnh snapshot bằng mã hóa, sau đó khôi phục phiên bản RDS từ ảnh snapshot được mã hóa này.

### Kiểm soát truy cập và kết nối mạng

RDS hỗ trợ cấu hình Virtual Private Cloud (VPC), cho phép bạn cách ly các phiên bản cơ sở dữ liệu trong môi trường mạng của riêng bạn. **VPC Nhóm bảo mật** và ** IAM vai trò** được sử dụng để kiểm soát quyền truy cập vào các phiên bản RDS của bạn.

## Sao lưu và phục hồi

RDS cung cấp tính năng sao lưu tự động, khôi phục tại thời điểm và ảnh snapshot thủ công, giúp bảo vệ dữ liệu của bạn và đảm bảo tính liên tục của hoạt động kinh doanh.

### Sao lưu tự động

Amazon RDS cho phép bạn định cấu hình sao lưu tự động để đảm bảo rằng bạn có thể khôi phục cơ sở dữ liệu của mình vào bất kỳ thời điểm nào trong thời gian lưu giữ. Các bản sao lưu được lưu trữ trong **Amazon S3** và bạn có thể khôi phục cơ sở dữ liệu của mình về bất kỳ giây nào trong thời gian lưu giữ bản sao lưu.

- Sao lưu tự động được bật theo mặc định và cung cấp khả năng khôi phục tại thời điểm.
- Bạn có thể chỉ định cửa sổ sao lưu cho RDS để giảm thiểu sự gián đoạn trong quá trình sao lưu.

### Ảnh snapshot thủ công

Bạn có thể chụp ảnh nhanh thủ công các phiên bản DB của mình bất kỳ lúc nào. Những ảnh snapshot này được lưu trữ trong **Amazon S3** và có thể được khôi phục dưới dạng phiên bản DB mới. Không giống như sao lưu tự động, ảnh snapshot thủ công được giữ lại cho đến khi bạn xóa chúng.

- Ảnh snapshot có thể được chia sẻ trên các tài khoản AWS.
- Ảnh snapshot thủ công là giải pháp lý tưởng để giữ lại các bản sao lưu nhất quán cho cơ sở dữ liệu của bạn.

## Bộ nhớ đệm với ElastiCache

Amazon ElastiCache là một ứng dụng ngoại vi lý tưởng cho các kho dữ liệu như Amazon RDS, cung cấp tầng giữa hiệu suất cao cho các ứng dụng có tỷ lệ yêu cầu cực cao và/hoặc yêu cầu độ trễ thấp. Phần tốt nhất của bộ nhớ đệm là nó ít xâm lấn khi triển khai và bằng cách đó, hiệu suất ứng dụng của bạn cả về quy mô và tốc độ sẽ được cải thiện đáng kể.

## Hiệu suất và mở rộng quy mô

Amazon RDS được thiết kế để dễ dàng mở rộng quy mô với ứng dụng của bạn. Có thể đạt được quy mô theo cả chiều dọc (bằng cách thay đổi loại phiên bản) và chiều ngang (thông qua bản sao chỉ có quyền đọc).

### Chia tỷ lệ dọc

Bạn có thể mở rộng quy mô cơ sở dữ liệu theo chiều dọc bằng cách sửa đổi loại phiên bản của phiên bản DB. Điều này cho phép bạn tăng CPU, RAM và dung lượng lưu trữ để xử lý nhiều tải hơn hoặc bộ dữ liệu lớn hơn. Tuy nhiên, việc chia tỷ lệ theo chiều dọc có thể kéo theo một số thời gian ngừng hoạt động.

### Chia tỷ lệ theo chiều ngang

**Read Replicas** cho phép mở rộng theo chiều ngang bằng cách giảm tải lưu lượng đọc từ phiên bản DB chính. Điều này làm tăng thông lượng đọc và cung cấp tính khả dụng cao hơn cho các ứng dụng yêu cầu workload đọc nhiều. Bản sao đã đọc có thể được sử dụng để:

- Phân phối lưu lượng đọc.
- Hoạt động như một cơ chế khắc phục thảm họa bằng cách thúc đẩy bản sao đọc cho phiên bản DB chính trong trường hợp xảy ra lỗi.

### Aurora so với RDS

Trong khi Amazon RDS hỗ trợ nhiều công cụ, **Amazon Aurora** được tối ưu hóa đặc biệt để có hiệu suất cao và khả năng mở rộng. Aurora cung cấp ** thông lượng gấp năm lần MySQL** và ** gấp ba lần thông lượng PostgreSQL**.

- Aurora sao chép dữ liệu **sáu lần** trên ba Vùng sẵn sàng, mang lại độ bền cao hơn RDS truyền thống.
- Chuyển đổi dự phòng trong Aurora diễn ra tự động thông qua **read replicas**, trong khi ở RDS Multi-AZ, chuyển đổi dự phòng thường là bản sao dự phòng.
- Aurora mở rộng quy mô nhanh chóng khi tách **compute** và ** storage**, cho phép tự động mở rộng quy mô lưu trữ mà không có thời gian ngừng hoạt động.

## Nâng cấp và bảo trì

### Nâng cấp phiên bản động cơ

Việc nâng cấp lên cấp công cụ cơ sở dữ liệu yêu cầu thời gian ngừng hoạt động. Ngay cả khi phiên bản DB Amazon RDS của bạn sử dụng triển khai Multi-AZ thì cả phiên bản DB chính và phiên bản dự phòng đều được nâng cấp cùng lúc. Điều này gây ra thời gian ngừng hoạt động cho đến khi quá trình nâng cấp hoàn tất và thời gian ngừng hoạt động thay đổi tùy theo kích thước phiên bản cơ sở dữ liệu của bạn.

- Để giảm thiểu thời gian ngừng hoạt động, RDS áp dụng các bản cập nhật hệ điều hành theo quy trình theo từng giai đoạn:
  1. Thực hiện bảo trì ở chế độ chờ.
  2. Nâng cấp chế độ chờ lên chính.
  3. Thực hiện bảo trì trên thiết bị chính cũ, thiết bị này sẽ trở thành thiết bị dự phòng mới.

### Chế độ chờ ấm áp

Thuật ngữ **warm dự phòng** được sử dụng để mô tả kịch bản ** khả năng phục hồi sau thảm họa (DR)** trong đó phiên bản thu nhỏ của môi trường đầy đủ chức năng luôn chạy trên đám mây. Giải pháp dự phòng ấm mở rộng khái niệm ** pilot light** và đảm bảo rằng các dịch vụ thiết yếu luôn hoạt động, giúp giảm thời gian phục hồi.

- Giải pháp dự phòng ấm bao gồm việc sao chép các hệ thống quan trọng trong kinh doanh trong AWS, đảm bảo chúng luôn sẵn sàng để phục hồi nhanh chóng.

### Đèn hoa tiêu

Chiến lược **pilot light** DR gần giống với phương pháp sao lưu và khôi phục. Phiên bản tối thiểu của hệ thống quan trọng luôn chạy trong AWS và khả năng khôi phục toàn diện được kích hoạt sau khi phát hiện thấy lỗi. Điều này có lợi cho việc duy trì các phần tử ** core** của hệ thống của bạn trong AWS.

- Phương pháp tiếp cận ánh sáng thí điểm cho phép mở rộng quy mô môi trường một cách nhanh chóng khi thảm họa xảy ra.

### Nhiều trang web

A **nhiều trang web** giải pháp hoạt động trên cả AWS và cơ sở hạ tầng tại chỗ của bạn trong một ** cấu hình hoạt động tích cực**. Các phương pháp sao chép dữ liệu sẽ phụ thuộc vào mục tiêu điểm khôi phục (RPO) mà bạn xác định cho môi trường của mình.

## RDS Lưu trữ Auto Scaling

Amazon RDS cung cấp khả năng tự động mở rộng quy mô **storage** để tự động điều chỉnh dung lượng lưu trữ của bạn nhằm đáp ứng workload cơ sở dữ liệu ngày càng tăng. Với tính năng tự động thay đổi quy mô lưu trữ, không có thời gian ngừng hoạt động, khiến đây trở thành một cách hiệu quả và liền mạch để xử lý nhu cầu lưu trữ ngày càng tăng.

- Khi cơ sở dữ liệu của bạn gần đạt dung lượng lưu trữ, RDS sẽ tự động tăng kích thước lưu trữ được phân bổ để chứa dữ liệu bổ sung.

## Thực tiễn tốt nhất

Dưới đây là một số phương pháp hay nhất để quản lý Amazon RDS:

- **Monitor System Metrics**: Sử dụng ** Amazon CloudWatch** để giám sát bộ nhớ, mức sử dụng CPU, độ trễ của bản sao và bộ lưu trữ. Thiết lập cảnh báo để thông báo cho bạn khi các số liệu này vượt quá ngưỡng nhằm đảm bảo hiệu suất và tính khả dụng của hệ thống.

- **Điều chỉnh quy mô lưu trữ khi cần**: Thay đổi quy mô phiên bản DB của bạn khi bạn sắp đạt đến giới hạn dung lượng lưu trữ. Luôn duy trì một số vùng đệm trong bộ lưu trữ và bộ nhớ để xử lý các nhu cầu tăng đột biến không lường trước được.

- **Tự động sao lưu**: Cho phép sao lưu tự động và lên lịch sao lưu trong khoảng thời gian cơ sở dữ liệu ít hoạt động để giảm thiểu gián đoạn. Đặt khoảng thời gian sao lưu của bạn diễn ra trong thời gian IOPS ghi thấp hàng ngày.

- **Bộ nhớ đệm DNS**: Nếu ứng dụng của bạn đang lưu vào bộ nhớ đệm ** Hệ thống tên miền (DNS)** dữ liệu của các phiên bản DB của bạn, hãy đặt ** thời gian tồn tại (TTL)** giá trị dưới 30 giây để đảm bảo khách hàng luôn nhận được thông tin mới nhất về phiên bản DB của bạn.

- **EGiám sát nâng cao**: Bật ** EGiám sát nâng cao** để nhận số liệu thời gian thực cho hệ điều hành phiên bản DB của bạn, cung cấp thông tin chuyên sâu hơn về hiệu suất của phiên bản đó.

- **Tối ưu hóa các bảng MySQL và MariaDB**: Tránh các bảng phát triển quá lớn. Nếu kích thước bảng của bạn đạt đến giới hạn 16 TiB cho MySQL hoặc MariaDB, hãy phân vùng các bảng lớn. Đảm bảo có ít hơn 10.000 bảng trên tất cả cơ sở dữ liệu trong phiên bản của bạn.

- **Autovacuum dành cho PostgreSQL**: Sử dụng ** autovacuum** để duy trì tình trạng của phiên bản DB PostgreSQL của bạn. Autovacuum tự động thực thi các lệnh ** VACUUM** và ** ANALYZE**, giúp lấy lại bộ nhớ bị chiếm bởi các bộ dữ liệu chết và đảm bảo rằng số liệu thống kê cơ sở dữ liệu được cập nhật.

> **Lưu ý:** Điều quan trọng cần biết về PostgreSQL, bạn có thể sử dụng rõ ràng lệnh LOCK trong mã ứng dụng của mình để kiểm soát cấp độ. Các phần mở rộng PostGIS để xử lý dữ liệu không gian và địa lý.
