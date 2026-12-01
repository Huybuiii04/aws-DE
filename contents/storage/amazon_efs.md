# Amazon Elastic File System (EFS)

## Note ôn thi DEA-C01

- **EFS là file system NFS chia sẻ** cho nhiều workload Linux như EC2, ECS/EKS và Lambda hỗ trợ. Dùng Regional khi cần file system đa AZ. Access point giúp chuẩn hóa thư mục gốc và danh tính POSIX cho từng ứng dụng.
- **Hiệu năng và kết nối**: chọn throughput mode theo tải. Mount targets và security group cho TCP 2049, kết hợp POSIX permissions/file system policy nếu áp dụng.
- **Tự kiểm tra.** Nhiều worker cần sửa file theo đường dẫn chung, có quyền POSIX? Dùng EFS. Nếu cần object storage cho data lake, chọn S3.

[Amazon EFS](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html)

---

Amazon Elastic File System (EFS) là dịch vụ lưu trữ tệp gốc trên nền tảng đám mây, serverless và có khả năng mở rộng cao được thiết kế bởi AWS. Nó cho phép bạn tạo một hệ thống tệp dùng chung trên đám mây mà nhiều phiên bản Amazon EC2 và các dịch vụ AWS khác có thể truy cập, cung cấp khả năng tích hợp liền mạch cho các ứng dụng yêu cầu quyền truy cập tệp được chia sẻ. EFS được xây dựng để tự động mở rộng quy mô, với độ sẵn sàng, độ bền cao và khả năng phục hồi đa AZ (Vùng sẵn sàng), khiến nó trở thành giải pháp lý tưởng để phát triển các ứng dụng trên đám mây.

## Tính năng chính

### Khả năng mở rộng linh hoạt và hiệu quả chi phí

EFS tự động tăng hoặc giảm tỷ lệ dựa trên lượng dữ liệu được lưu trữ. Không cần cung cấp trước hoặc điều chỉnh thủ công, điều đó có nghĩa là bạn có thể tránh được chi phí cung cấp quá mức. EFS cung cấp mức giá trả theo mức sử dụng, trong đó bạn chỉ trả tiền cho dung lượng lưu trữ thực tế đã sử dụng, giúp giải pháp này có hiệu quả cao về mặt chi phí đối với workload thay đổi.

### Tính sẵn sàng và độ bền cao

EFS được thiết kế để có khả năng phục hồi đa AZ, nghĩa là nó tự động sao chép dữ liệu trên nhiều Vùng sẵn sàng trong một khu vực. Điều này đảm bảo tính sẵn sàng cao và khả năng chịu lỗi trong trường hợp Vùng sẵn sàng bị lỗi. EFS cung cấp độ bền cao với độ bền 99,999999999% (11 số chín) cho dữ liệu được lưu trữ, khiến nó trở thành giải pháp đáng tin cậy cho các ứng dụng quan trọng.

### Nhiều chế độ thông lượng

EFS cung cấp hai chế độ thông lượng, cho phép bạn chọn mức hiệu suất phù hợp nhất cho ứng dụng của mình:

- **thông lượng tăng vọt**: Chế độ này là cài đặt mặc định cho EFS và tự động điều chỉnh thông lượng khi hệ thống tệp phát triển. thông lượng vượt mức lý tưởng cho các ứng dụng có yêu cầu thông lượng thay đổi và được thiết kế để xử lý workload tăng đột biến, cung cấp thông lượng cao trong thời gian sử dụng cao điểm.

- **thông lượng được cung cấp**: Chế độ này cho phép bạn cung cấp thông lượng cố định (được đo bằng MiB/s) cho hệ thống tệp của bạn, độc lập với lượng dữ liệu được lưu trữ. thông lượng cung cấp được khuyến nghị cho những workload có nhu cầu thông lượng cao so với kích thước lưu trữ dữ liệu của chúng, chẳng hạn như các ứng dụng yêu cầu IOPS cao, độ trễ thấp hoặc thông lượng không đổi để xử lý dữ liệu.

- **Elastic Troughput**: Tự động thay đổi quy mô thông lượng dựa trên nhu cầu workload, tối đa 3 GiB/s cho lần đọc và 1 GiB/s cho ghi; lý tưởng cho workload không thể đoán trước

Trong **thông lượng được cung cấp**, bạn có thể sửa đổi thông lượng bất cứ lúc nào, trong khi ở ** Bursting Throughput**, thông lượng tự động thay đổi khi kích thước lưu trữ tăng lên.

### Các lớp lưu trữ để tối ưu hóa chi phí

EFS cung cấp hai lớp lưu trữ, mỗi lớp được tối ưu hóa cho các kiểu truy cập khác nhau:

- **EFS Standard**: Đây là lớp lưu trữ mặc định, được tối ưu hóa để truy cập thường xuyên vào các tệp được lưu trữ. Nó phù hợp cho các ứng dụng yêu cầu truy cập dữ liệu có độ trễ thấp và thông lượng cao.

- **EFS Truy cập không thường xuyên (IA)**: Lớp lưu trữ này được thiết kế cho các tệp không được truy cập thường xuyên, cung cấp chi phí lưu trữ thấp hơn tới 92% so với lớp lưu trữ tiêu chuẩn. Các tệp ở cấp IA có chi phí lưu trữ rẻ hơn nhưng việc truy xuất có thể phải chịu thêm phí. Để chuyển dữ liệu sang cấp IA, bạn phải bật ** EFS Lifecycle Management**, tính năng này tự động di chuyển các tệp sang IA dựa trên các chính sách được xác định trước (ví dụ: nếu các tệp chưa được truy cập trong 30 ngày).

- **Archive**: tùy chọn lưu trữ được thiết kế cho dữ liệu hiếm khi được truy cập nhưng phải được giữ lại trong thời gian dài, chẳng hạn như dữ liệu sao lưu, tệp được truy cập không thường xuyên hoặc kho lưu trữ lạnh.

### Hạn chế về khả năng tương thích và nền tảng

- **Hỗ trợ chỉ dành cho Linux**: EFS chỉ tương thích với các phiên bản dựa trên Linux và sử dụng giao thức NFS để chia sẻ tệp. Điều này làm cho nó trở thành sự lựa chọn tuyệt vời cho các ứng dụng chạy trên Linux và các hệ thống dựa trên Unix khác.
- **Windows Không tương thích**: EFS không được hỗ trợ cho các phiên bản Windows, vì vậy workload Windows phải khám phá các tùy chọn lưu trữ khác, chẳng hạn như Amazon FSx cho Máy chủ tệp Windows hoặc Amazon EBS.

### Kiểm soát an ninh và truy cập

EFS tích hợp với một số tính năng quản lý truy cập và bảo mật AWS để đảm bảo quyền truy cập an toàn và quyền truy cập tệp thích hợp:

- **Kiểm soát truy cập mạng**: Bạn có thể kiểm soát quyền truy cập vào hệ thống tệp EFS của mình bằng cách sử dụng các nhóm bảo mật ** VPC** để điều chỉnh lưu lượng mạng giữa các phiên bản EC2 và hệ thống tệp EFS. Ngoài ra, bạn có thể định cấu hình chính sách ** IAM** để kiểm soát phiên bản EC2 nào và người dùng có thể gắn kết và truy cập hệ thống tệp.

- Quyền **POSIX**: EFS hỗ trợ các quyền của nhóm và người dùng tuân thủ POSIX, cung cấp khả năng kiểm soát truy cập chi tiết. Khi gắn hệ thống tệp, ID người dùng (UID) và ID nhóm (GID) do máy khách NFS chỉ định sẽ được sử dụng để thực thi quyền truy cập. Điều này đảm bảo rằng chỉ những người dùng hoặc ứng dụng được ủy quyền mới có thể đọc/ghi vào các tệp hoặc thư mục cụ thể trong hệ thống tệp.

- **EFS Điểm truy cập**: Những điểm này cung cấp cách xác định và quản lý quyền truy cập ở cấp độ chi tiết hơn. Bạn có thể sử dụng các điểm truy cập để thực thi ID nhóm và người dùng cụ thể cho các ứng dụng hoặc workload khác nhau truy cập vào hệ thống tệp, giúp quản lý kiểm soát truy cập ở cấp ứng dụng.

### Kết nối đồng thời và hiệu suất

EFS hỗ trợ hàng nghìn kết nối NFS đồng thời, giúp nó phù hợp với các ứng dụng phân tán quy mô lớn yêu cầu quyền truy cập tệp được chia sẻ trên nhiều phiên bản hoặc dịch vụ. Giải pháp này lý tưởng cho các workload như phục vụ web, quản lý nội dung, môi trường phát triển và ứng dụng dữ liệu lớn, nơi nhiều tài nguyên điện toán cần truy cập đồng thời vào cùng một tệp.

### Quản lý vòng đời tệp

EFS hỗ trợ quản lý vòng đời tệp thông qua **Quản lý vòng đời EFS**, tự động chuyển đổi các tệp được truy cập không thường xuyên sang ** Infrequent Access (IA)** lớp lưu trữ. Bạn có thể định cấu hình các chính sách vòng đời để xác định thời điểm nên chuyển tệp sang cấp IA dựa trên các mẫu truy cập. Điều này rất hữu ích để tối ưu hóa chi phí lưu trữ bằng cách đảm bảo rằng dữ liệu được truy cập không thường xuyên được lưu trữ ở mức giá thấp hơn mà không cần can thiệp thủ công.

Lưu ý: **EFS Quản lý vòng đời** không xóa dữ liệu mà chỉ di chuyển các tệp giữa các tầng Tiêu chuẩn và IA.

### Kiểm soát quyền truy cập và quyền với IAM và Nhóm bảo mật

Bạn có thể quản lý quyền truy cập vào hệ thống tệp EFS thông qua sự kết hợp giữa các nhóm bảo mật VPC và chính sách IAM. Những điều này cho phép bạn:

- Sử dụng nhóm bảo mật **VPC** để kiểm soát lưu lượng mạng đến và đi từ hệ thống tệp.
- Sử dụng chính sách **IAM** để kiểm soát phiên bản EC2 nào và người dùng có thể gắn kết hệ thống tệp cũng như những quyền mà họ có.
- Điểm truy cập **EFS** cung cấp khả năng kiểm soát chi tiết hơn đối với quyền truy cập hệ thống tệp, cho phép ghi đè ID người dùng và ID nhóm cụ thể cho từng ứng dụng hoặc dịch vụ.

## Trường hợp sử dụng và ứng dụng

EFS phù hợp cho nhiều ứng dụng, bao gồm:

- **Quản lý nội dung và cung cấp web**: EFS có thể xử lý bộ nhớ dùng chung cho nội dung web động, hình ảnh, video và nội dung do người dùng tạo. Khả năng mở rộng của nó đảm bảo rằng khi ứng dụng của bạn phát triển, hệ thống tệp của bạn có thể phát triển cùng với nó mà không cần can thiệp thủ công.

- **Dữ liệu lớn và phân tích**: Đối với các ứng dụng dữ liệu lớn yêu cầu thông lượng cao và quyền truy cập chung vào các tập dữ liệu lớn, EFS cung cấp hiệu suất và khả năng mở rộng cần thiết để xử lý workload đó một cách hiệu quả.

- **Công cụ và môi trường phát triển**: EFS phục vụ như một nền tảng lưu trữ tệp dùng chung cho môi trường phát triển phần mềm nơi nhiều nhà phát triển hoặc đường dẫn CI/CD cần truy cập vào cùng một kho mã hoặc môi trường xây dựng.

- **Truyền thông và Giải trí**: EFS lý tưởng cho các quy trình làm việc yêu cầu cộng tác trên các tệp phương tiện lớn, chẳng hạn như chỉnh sửa video, kết xuất và các tác vụ hậu kỳ. Nó cung cấp khả năng truy cập nhanh, độ trễ thấp vào các tệp phương tiện trong một nhóm phân tán.

## So sánh giữa Amazon EBS và Amazon EFS

| Tính năng                          | **Amazon EBS**                                          | ** Amazon EFS**                                            |
|-----------------------------------|---------------------------------------------------------|----------------------------------------------------------|
| **Loại dịch vụ**               | Khối lưu trữ                                          | Lưu trữ tập tin                                              |
| **Trường hợp sử dụng**                      | Thích hợp cho việc lưu trữ phiên bản EC2, cơ sở dữ liệu và khối lượng khởi động | Thích hợp để lưu trữ tệp được chia sẻ trên nhiều phiên bản và dịch vụ EC2 |
| **Truy cập**                         | Được đính kèm với một phiên bản EC2 tại một thời điểm            | Quyền truy cập được chia sẻ trên nhiều phiên bản và dịch vụ EC2 |
| **Chế độ hiệu suất**              | Mục đích chung (gp3), IOPS được cung cấp (io2), dựa trên HDD (st1, sc1) | thông lượng bùng nổ, thông lượng cung cấp, thông lượng đàn hồi |
| **Lớp lưu trữ**                 | Ổ cứng tiêu chuẩn, tối ưu hóa thông lượng, nguội               | EFS Tiêu chuẩn, EFS Truy cập không thường xuyên (IA)                 |
| **Tỷ lệ**                          | Cân lên tới 16 TiB mỗi tập                        | Chia tỷ lệ thành kích thước petabyte mà không cần cung cấp trước          |
| **Độ bền dữ liệu**               | Được sao chép trong Vùng sẵn sàng                | Bản sao Multi-AZ cho độ bền và tính khả dụng cao |
| **Mở rộng thông lượng**            | Phụ thuộc vào loại volume (lên tới 256.000 IOPS)         | Quy mô thông lượng bùng nổ với kích thước dữ liệu; Provisioned Throughput cho phép khả năng mở rộng quy mô độc lập; thông lượng đàn hồi tự động điều chỉnh theo workload |
| **Nền tảng được hỗ trợ**           | Phiên bản Linux và Windows                           | Phiên bản dựa trên Linux (Windows không được hỗ trợ)            |
| **Chi phí**                          | Dung lượng lưu trữ trả cho mỗi GB + IOPS và chi phí thông lượng         | Dung lượng lưu trữ trả theo GB, kèm theo chi phí bổ sung cho dung lượng lưu trữ thông lượng cung cấp và Truy cập không thường xuyên |
| **Mã hóa**                    | Hỗ trợ mã hóa khi nghỉ ngơi và chuyển tiếp             | Hỗ trợ mã hóa khi nghỉ ngơi và chuyển tiếp               |
| **Sao lưu**                        | Ảnh snapshot để sao lưu                                   | Hỗ trợ sao lưu tự động với Quản lý vòng đời cho cấp IA |
| **Kết nối mạng**          | Được đính kèm trực tiếp vào phiên bản EC2 trong cùng AZ       | Được gắn qua giao thức NFS, có thể truy cập được trên nhiều phiên bản EC2 ở các AZ khác nhau |
| **Lưu giữ dữ liệu**                | Dữ liệu được giữ lại miễn là ổ đĩa được gắn vào một phiên bản | Dữ liệu vẫn tồn tại ngay cả sau khi chấm dứt phiên bản EC2       |
| **Có sẵn**                  | Có sẵn trong một AZ duy nhất (đa AZ yêu cầu thiết lập sao chép) | Tính sẵn có của Multi-AZ cho khả năng phục hồi và khả năng chịu lỗi cao |
| **Kiểm soát truy cập**                | Được đính kèm qua phiên bản EC2, được kiểm soát bằng IAM và Nhóm bảo mật | Được quản lý bằng các nhóm bảo mật VPC, chính sách IAM và Điểm truy cập EFS |
| **Lý tưởng cho**                     | Cơ sở dữ liệu, khối lượng khởi động, workload giao dịch và các ứng dụng phiên bản đơn | Bộ nhớ dùng chung, quản lý nội dung, lưu trữ web, dữ liệu lớn và các ứng dụng yêu cầu quyền truy cập chung |
