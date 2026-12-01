# Amazon DocumentDB

## Note ôn thi DEA-C01

- **Chọn DocumentDB** khi mô hình dữ liệu là document JSON/BSON và workload cần tương thích API MongoDB. Kiểm tra operator/API được hỗ trợ trước khi di chuyển.
- Với cluster instance-based, **cluster endpoint** kết nối tới primary để ghi; **reader endpoint** phân phối kết nối tới replica. Dùng TTL index để dọn document hết hạn, và snapshot/PITR để phục hồi theo retention.
- **Tự kiểm tra.** Ứng dụng có document với trường lồng nhau và schema thay đổi, đã dùng MongoDB API? Đánh giá DocumentDB. Nếu truy cập theo khóa rõ ràng với tải rất lớn, cân nhắc DynamoDB.

[Amazon DocumentDB](https://docs.aws.amazon.com/documentdb/latest/devguide/what-is.html)

---

**Amazon DocumentDB** (có khả năng tương thích MongoDB) là dịch vụ cơ sở dữ liệu được quản lý hoàn toàn, nhanh chóng và đáng tin cậy, cho phép dễ dàng thiết lập, vận hành và mở rộng quy mô cơ sở dữ liệu tương thích MongoDB trên đám mây. Với Amazon DocumentDB, bạn có thể sử dụng cùng mã ứng dụng, trình điều khiển và công cụ thường được sử dụng với MongoDB, mang đến sự chuyển đổi liền mạch sang dịch vụ gốc đám mây được quản lý.

## Các thành phần của Amazon DocumentDB

### trường hợp

Phiên bản Amazon DocumentDB đại diện cho một môi trường cơ sở dữ liệu biệt lập trong đám mây, có khả năng lưu trữ nhiều cơ sở dữ liệu do người dùng xác định. Có thể quản lý các phiên bản thông qua Bảng điều khiển quản lý AWS hoặc AWS CLI, mang lại sự linh hoạt và khả năng kiểm soát trong quản trị cơ sở dữ liệu.

### Cụm

Các cụm DocumentDB có thể chứa tối đa 16 phiên bản trong cùng một vùng AWS. Trước khi tạo phiên bản Amazon DocumentDB, bạn phải thiết lập một cụm để chứa và sắp xếp chúng. Trong một cụm:

- **Primary Instance**: Xử lý tất cả các thao tác đọc-ghi.
- **Bản sao đọc**: Bạn có thể cung cấp tối đa 15 phiên bản bản sao chỉ đọc cho các hoạt động chỉ đọc, nâng cao cả khả năng đọc và hỗ trợ chuyển đổi dự phòng.

### Lớp phiên bản

Bộ nhớ và khả năng điện toán của mỗi phiên bản được xác định bởi lớp **Zinstance** của nó, cho phép người dùng chọn lớp phù hợp nhất với workload của họ. Khi yêu cầu phát triển, lớp phiên bản có thể được sửa đổi để điều chỉnh tài nguyên cho phù hợp. Tuy nhiên, không phải tất cả các lớp phiên bản đều có sẵn ở mọi khu vực.

> **Note**: Amazon DocumentDB hoạt động như một dịch vụ khu vực.

### Kiến trúc lưu trữ và tính toán

Amazon DocumentDB được xây dựng trên nền tảng Aurora tùy chỉnh của AWS, nền tảng này **tách riêng bộ lưu trữ và điện toán** để tối ưu hóa tính linh hoạt và khả năng mở rộng. Lớp lưu trữ, được gọi là ** cluster Volume**, đảm bảo độ bền của dữ liệu bằng cách sao chép dữ liệu sáu lần trên ba Vùng sẵn sàng AWS. Khả năng dự phòng đa vùng này giúp giảm rủi ro mất dữ liệu và giảm thiểu thời gian ngừng hoạt động trong trường hợp có sự gián đoạn ở bất kỳ vùng nào.

### Endpoint

Mỗi cụm DocumentDB có các endpoint duy nhất:

- **Cluster Endpoint**: Hướng lưu lượng đọc-ghi đến phiên bản chính.
- **Reader Endpoint**: Cung cấp kết nối cân bằng tải cho các hoạt động đọc trên các phiên bản bản sao trong cụm.

## Tính năng của Amazon DocumentDB

Amazon DocumentDB cung cấp nhiều tính năng giúp nó trở thành giải pháp mạnh mẽ để quản lý cơ sở dữ liệu tương thích với MongoDB:

### Tính sẵn sàng cao và chuyển đổi dự phòng tự động

Trong trường hợp phiên bản bị lỗi, DocumentDB sẽ tự động hóa quy trình chuyển đổi dự phòng:

- Nếu một phiên bản bị lỗi, DocumentDB sẽ tự động chuyển sang một trong tối đa 15 bản sao trong các Vùng sẵn sàng khác.
- Nếu không có bản sao nào, DocumentDB sẽ cố gắng tạo một phiên bản mới để duy trì tính khả dụng và hiệu suất của cụm.

### Chia tỷ lệ liền mạch

DocumentDB tự động chia tỷ lệ lưu trữ khi yêu cầu lưu trữ dữ liệu tăng lên:

- Thang lưu trữ theo mức tăng **10 GB**, lên tới tối đa 128 TiB mà không cần can thiệp thủ công.
- Người dùng cũng có thể điều chỉnh tài nguyên điện toán và bộ nhớ khi cần, với các thao tác mở rộng quy mô thường hoàn thành trong vòng vài phút.

### Tính năng bảo mật

Amazon DocumentDB cung cấp các tính năng bảo mật nhiều lớp, mạnh mẽ để bảo vệ dữ liệu của bạn:

- **Network Isolation**: Sử dụng Amazon VPC để cách ly mạng an toàn.
- **Encryption**: Hỗ trợ mã hóa ở trạng thái nghỉ (do AWS Key Management Service quản lý) và đang truyền (sử dụng mã hóa giao thức dây MongoDB).
- **Backup và Snapshots**: Các bản sao lưu, ảnh snapshot và bản sao tự động được mã hóa trong cùng một cụm, cung cấp giải pháp sao lưu và dự phòng dữ liệu an toàn.

### Sao lưu liên tục và phục hồi tại thời điểm

DocumentDB liên tục sao lưu dữ liệu cụm vào **Amazon S3**:

- Khôi phục theo thời điểm cho phép khôi phục vào bất kỳ giây nào trong khoảng thời gian lưu giữ đã định cấu hình, tối đa năm phút cuối cùng.
- Khoảng thời gian lưu giữ bản sao lưu có thể được định cấu hình lên tới **35 ngày**.

### Thời gian để sống (TTL)

Tính năng Thời gian tồn tại (TTL) cho phép người dùng chỉ định thời gian hết hạn cho các mục dữ liệu, dựa trên giá trị của thuộc tính:

- TTL được biểu thị bằng giây kể từ kỷ nguyên Unix.
- Các mục hết hạn có thể được xóa tự động mà không phát sinh chi phí ghi, giữ cho cơ sở dữ liệu gọn gàng và hiệu quả bằng cách xóa dữ liệu lỗi thời.
