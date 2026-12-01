# Amazon OpenSearch Service

## Note ôn thi DEA-C01

- **Chọn OpenSearch** khi cần tìm full-text, lọc log tương tác hoặc dashboard theo dữ liệu đã index. Athena hợp truy vấn SQL ad hoc trực tiếp trên dữ liệu S3.
- **Mô hình dữ liệu**: document vào index, index chia primary shard, replica hỗ trợ sẵn sàng và đọc. Chọn số shard theo volume và tải. Nhiều shard nhỏ gây overhead; mapping sai làm field khó tìm hoặc tổng hợp.
- **Vòng đời log**: hot cho log truy vấn thường xuyên, UltraWarm cho dữ liệu ít truy vấn hơn, cold cho lưu trữ lâu trên managed domain tương thích. Kết hợp VPC, IAM/resource policy và fine-grained access control theo yêu cầu.
- **Tự kiểm tra.** Cần tìm cụm từ trong log sản xuất gần thời gian thực? Đưa log vào OpenSearch và truy vấn index.

[Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html)

---

Amazon OpenSearch Service (trước đây gọi là Amazon Elasticsearch Service) là dịch vụ được quản lý hoàn toàn được thiết kế để giúp người dùng tìm kiếm, phân tích và trực quan hóa dữ liệu trong thời gian thực. Kiến trúc mạnh mẽ và tích hợp rộng rãi với các dịch vụ AWS làm cho nó trở thành một công cụ mạnh mẽ cho cả ứng dụng vận hành và phân tích, hỗ trợ nhiều trường hợp sử dụng bao gồm phân tích nhật ký, giám sát ứng dụng và phân tích bảo mật. Chương này cung cấp tổng quan về các thành phần, ứng dụng, tính năng bảo mật và lưu trữ chính có sẵn trong Amazon OpenSearch Service.

## Ứng dụng của Amazon OpenSearch Service

Amazon OpenSearch Service cho phép khả năng tìm kiếm và phân tích mạnh mẽ, hỗ trợ các ứng dụng đa dạng:

- **Tìm kiếm toàn văn bản**: Nâng cao khả năng tìm kiếm ứng dụng để cung cấp kết quả tìm kiếm nhanh chóng, chính xác và phù hợp cho các truy vấn của người dùng.
- **Log Analytics**: Tổng hợp, giám sát và phân tích các tệp nhật ký để cải thiện thông tin chi tiết về hoạt động và khắc phục sự cố.
- **Giám sát ứng dụng**: Theo dõi hiệu suất ứng dụng và các chỉ số tình trạng trong thời gian thực để chủ động tối ưu hóa.
- **Phân tích bảo mật**: Phân tích dữ liệu bảo mật để phát hiện các mối đe dọa và lỗ hổng, hỗ trợ các chiến lược phòng thủ.
- **Clickstream Analytics**: Kiểm tra dữ liệu lưu lượng truy cập ứng dụng và web để hiểu hành vi người dùng và tối ưu hóa trải nghiệm người dùng.

## Các thành phần của Amazon OpenSearch Service

Amazon OpenSearch Service bao gồm một số thành phần cốt lõi cho phép tạo và quản lý workload tìm kiếm và phân tích:

- **Domains**: Một miền đại diện cho một cụm OpenSearch được quản lý, gói gọn quá trình thiết lập và cấu hình của hoạt động triển khai OpenSearch.
- **Documents**: Đơn vị thông tin cơ bản có thể được lập chỉ mục, cấu trúc dưới dạng đối tượng JSON. Mỗi tài liệu chứa các trường dưới dạng cặp khóa-giá trị.
- **Indices**: Bộ sưu tập tài liệu phục vụ mục đích tương tự. Chỉ mục là một phân vùng hợp lý giúp tổ chức và cung cấp khả năng truy cập nhanh vào dữ liệu.
- **Shards**: Các phân vùng của một chỉ mục, được phân phối trên các nút để lưu trữ và thực hiện hiệu quả. shard có thể là chính (dữ liệu gốc) hoặc bản sao (bản sao để dự phòng).
- **Nodes**: Các phiên bản đơn lẻ trong một cụm lưu trữ dữ liệu và thực hiện lập chỉ mục và tìm kiếm. Một thiết lập điển hình bao gồm ba nút chính để đảm bảo khả năng phục hồi.

> **Tip**: Nếu phát sinh vấn đề về bộ nhớ, hãy cân nhắc giảm số lượng shard bằng cách xóa các chỉ mục cũ.

## Tính năng bảo mật trong Amazon OpenSearch Service

Amazon OpenSearch Service kết hợp một số tính năng bảo mật để bảo vệ dữ liệu và kiểm soát quyền truy cập một cách hiệu quả:

- **Chính sách dựa trên tài nguyên**: Xác định và đính kèm chính sách trực tiếp vào miền OpenSearch để quản lý quyền truy cập ở cấp tài nguyên.
- **ZIdentity-based Policies**: Sử dụng AWS IAM để đặt quyền cho người dùng và vai trò AWS, kiểm soát các hành động trên tài nguyên OpenSearch.
- Chính sách dựa trên **IP**: Hạn chế quyền truy cập tên miền dựa trên địa chỉ IP, chỉ cho phép các mạng đáng tin cậy tương tác với tên miền của bạn.
- **Request Signing**: Sử dụng Chữ ký AWS Phiên bản 4 để xác thực các yêu cầu một cách an toàn mà không làm lộ thông tin xác thực nhạy cảm.
- **VPC Support**: Triển khai các miền OpenSearch trong VPC để cách ly mạng và tận dụng các nhóm bảo mật và ACL để kiểm soát chi tiết.
- **Tích hợp với Amazon Cognito**: Quản lý quyền truy cập của người dùng vào ** OpenSearch bảng thông tin** thông qua Amazon Cognito, cho phép đăng nhập, đăng ký và kiểm soát quyền truy cập.

## Tùy chọn lưu trữ trong Amazon OpenSearch Service

Amazon OpenSearch Service cung cấp nhiều tùy chọn lưu trữ khác nhau để hỗ trợ nhiều nhu cầu hoạt động:

- **Nút dữ liệu tiêu chuẩn (Lưu trữ nóng)**: Sử dụng bộ lưu trữ "nóng" cho workload nhạy cảm với hiệu suất, thông lượng cao. Các nút này sử dụng bộ lưu trữ EBS để truy cập nhanh.
- **UltraWarm Storage**: Tầng lưu trữ tiết kiệm chi phí được tích hợp với Amazon S3, lý tưởng để lưu trữ dữ liệu ít được truy cập hơn, chẳng hạn như các chỉ mục có ít thao tác ghi.
- **Cold Storage**: Tùy chọn tiết kiệm chi phí nhất cho dữ liệu hiếm khi được truy cập, phù hợp với các trường hợp sử dụng như phân tích pháp y hoặc nghiên cứu định kỳ trên các tập dữ liệu cũ hơn, cũng được lưu trữ trong S3.

Amazon OpenSearch Service là một nền tảng mạnh mẽ, linh hoạt để phân tích, tìm kiếm và trực quan hóa dữ liệu theo thời gian thực, với các tùy chọn lưu trữ và bảo mật mở rộng để phù hợp với nhiều yêu cầu ứng dụng.
