# Amazon Neptune

## Note ôn thi DEA-C01

- **Chọn Neptune Database** cho truy vấn quan hệ nhiều bước như phát hiện vòng giao dịch, recommendation hoặc knowledge graph. Mô hình property graph dùng Gremlin/openCypher; RDF dùng SPARQL.
- **Nạp và truy cập**: bulk loader đọc dữ liệu chuẩn bị trong S3. Primary xử lý ghi, read replica tăng năng lực đọc; dùng VPC và quyền truy cập tương ứng.
- **Tự kiểm tra.** Cần tìm tài khoản liên kết nhiều cấp qua chung thiết bị, IP hoặc giao dịch? Mô hình hóa thực thể thành đỉnh và quan hệ thành cạnh trong Neptune.

[Amazon Neptune](https://docs.aws.amazon.com/neptune/latest/userguide/intro.html)

---

Amazon Neptune là dịch vụ cơ sở dữ liệu đồ thị được quản lý hoàn toàn, nhanh chóng và đáng tin cậy do AWS cung cấp, được thiết kế riêng cho các ứng dụng liên quan đến bộ dữ liệu có tính kết nối cao. Được xây dựng dựa trên công cụ cơ sở dữ liệu đồ thị hướng đến mục đích, hiệu suất cao, Neptune được tối ưu hóa để xử lý hàng tỷ mối quan hệ và cho phép truy vấn với độ trễ tính bằng mili giây. Hiệu suất này làm cho nó lý tưởng cho **trường hợp sử dụng dựa trên biểu đồ phức tạp**, bao gồm các công cụ đề xuất, phát hiện gian lận, biểu đồ tri thức, khám phá ma túy và an ninh mạng.

Với Neptune, AWS nhằm mục đích đơn giản hóa việc phát triển và quản lý cơ sở dữ liệu **graph**, cho phép các nhà phát triển tạo và quản lý các ứng dụng đồ thị mà không phải đối mặt với sự phức tạp của quản lý cơ sở dữ liệu truyền thống.

## Tính năng chính của Amazon Neptune

### 1. Hiệu suất và khả năng mở rộng

- **Công cụ đồ thị được xây dựng có mục đích**: Công cụ đồ thị cốt lõi của Neptune được thiết kế đặc biệt để lưu trữ và truy vấn đồ thị, được tối ưu hóa để xử lý khối lượng lớn dữ liệu được kết nối với nhau trong khi vẫn duy trì hiệu suất có độ trễ thấp.
- **Hỗ trợ các tập dữ liệu lớn**: Kiến trúc của Neptune quản lý hiệu quả các tập dữ liệu lớn, giúp nó có khả năng lưu trữ hàng tỷ mối quan hệ và thực hiện các truy vấn phức tạp với phản hồi dưới giây.
- **thông lượng cao cho truy vấn tương tác**: Hỗ trợ thông lượng cao này cho phép các truy vấn biểu đồ tương tác và phản hồi có thể nhanh chóng trả về kết quả cho người dùng, điều cần thiết cho các ứng dụng như mạng xã hội, công cụ đề xuất, v.v.

### 2. Kiến trúc có tính sẵn sàng cao và đáng tin cậy

- **Bản sao đọc**: Neptune hỗ trợ nhiều bản sao đọc, cho phép các ứng dụng phân phối các hoạt động đọc và đạt được cân bằng tải. Bản sao này cũng giúp mở rộng các ứng dụng đọc nhiều.
- **Multi-AZ Replication**: Neptune tự động sao chép dữ liệu trên nhiều Vùng sẵn sàng (AZ), đảm bảo rằng các ứng dụng có thời gian ngừng hoạt động tối thiểu trong trường hợp xảy ra lỗi ở một AZ.
- **Sao lưu liên tục vào Amazon S3**: Sao lưu liên tục vào Amazon S3 cung cấp thêm một lớp bảo vệ dữ liệu và cho phép khôi phục nhanh chóng sau mọi trường hợp mất dữ liệu.
- **Phục hồi theo thời điểm**: Neptune hỗ trợ khôi phục theo thời điểm (PITR), cho phép người dùng quay lại một thời điểm cụ thể để khôi phục dữ liệu, giúp giảm thiểu những thay đổi ngoài ý muốn hoặc mất dữ liệu.

### 3. Bảo mật và bảo vệ dữ liệu

- **Emã hóa khi lưu trữ và khi chuyển tuyến**: Neptune đảm bảo quản lý dữ liệu an toàn bằng mã hóa khi lưu trữ bằng AWS Key Management Service (KMS) và khi chuyển tiếp bằng HTTPS/TLS.
- **Network Isolation**: Với sự hỗ trợ tích hợp Amazon Virtual Private Cloud (VPC), Neptune cho phép người dùng cách ly môi trường mạng của họ một cách an toàn, tăng cường bảo mật dữ liệu.
- **IAM Xác thực**: Thông qua AWS Identity and Access Management (IAM), Neptune cho phép kiểm soát truy cập chi tiết, cho phép các tổ chức quản lý ai có thể truy cập vào các tài nguyên và dữ liệu cụ thể.

## Các trường hợp sử dụng và kịch bản ứng dụng cho Amazon Neptune

### 1. Công cụ đề xuất

- Cơ sở dữ liệu đồ thị của Neptune đặc biệt phù hợp để xây dựng hệ thống đề xuất phân tích và đề xuất các mục, người dùng hoặc dịch vụ có liên quan dựa trên dữ liệu được kết nối với nhau. Bằng cách sử dụng thuật toán biểu đồ, nhà phát triển có thể triển khai các đề xuất được cá nhân hóa với độ trễ tối thiểu, nâng cao mức độ tương tác của người dùng.

### 2. Phát hiện gian lận

- Các ứng dụng phát hiện gian lận thường cần khám phá các mối quan hệ ẩn trong cấu trúc dữ liệu phức tạp để phát hiện các mẫu bất thường. Khả năng truy vấn có độ trễ thấp và khả năng xử lý các mối quan hệ phức tạp của Neptune cho phép phân tích gian lận theo thời gian thực, khiến nó trở nên hữu ích cho các ứng dụng ngân hàng, bảo hiểm và thương mại điện tử.

### 3. Sơ đồ tri thức và Quản lý tri thức doanh nghiệp

- Với khả năng biểu đồ của mình, Neptune có thể cấu trúc lượng lớn dữ liệu thành biểu đồ tri thức thể hiện mối quan hệ phức tạp giữa các thực thể. Biểu đồ tri thức rất hữu ích trong các lĩnh vực như nghiên cứu pháp lý, quản lý tri thức doanh nghiệp và tìm kiếm ngữ nghĩa, trong đó việc khám phá mối quan hệ giữa các mục là rất quan trọng.

### 4. Ứng dụng mạng xã hội

- Neptune cho phép các truy vấn tương tác và thông lượng cao lý tưởng cho các ứng dụng có tính năng xã hội, chẳng hạn như những ứng dụng quản lý tập hợp lớn hồ sơ người dùng và tương tác. Ví dụ: nó cho phép các ứng dụng cung cấp nguồn cấp dữ liệu xã hội bằng cách ưu tiên các cập nhật gần đây từ các kết nối thân thiết của người dùng hoặc bạn bè ở gần đó. Ứng dụng này có khả năng biểu đồ của Neptune có thể nâng cao trải nghiệm người dùng bằng cách cung cấp nội dung phù hợp, kịp thời.
