# Amazon CloudWatch

## Note ôn thi DEA-C01

- **Metrics** là số liệu time series. **Alarms** đánh giá metric theo ngưỡng và số datapoint. **Logs** chứa sự kiện/log text. Dùng Logs Insights để lọc/tổng hợp lịch sử; subscription filter chuyển log mới đến consumer hỗ trợ.
- **Ví dụ pipeline**: theo dõi Lambda `Errors`/`Throttles`, tuổi message cũ nhất trong SQS hoặc iterator age của stream. Dò log qua log group/stream; đổi retention nếu cần giữ lâu. RAM/đĩa trong guest OS thường cần CloudWatch Agent.
- **Tự kiểm tra.** Muốn cảnh báo khi SQS backlog bị kẹt và tìm exception của worker? Alarm trên tuổi message, rồi dùng Logs Insights truy vấn worker logs.

[Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)

---

Amazon CloudWatch là một dịch vụ giám sát mạnh mẽ được thiết kế để cung cấp thông tin chi tiết về hiệu suất và tình trạng của tài nguyên AWS của bạn. Nó thu thập dữ liệu trên nhiều dịch vụ AWS khác nhau, cho phép giám sát số liệu, nhật ký và sự kiện.

## Số liệu Amazon CloudWatch

CloudWatch cung cấp nhiều số liệu khác nhau để giám sát các dịch vụ AWS, bao gồm EC2, ECS và các số liệu khác. Các số liệu này cho phép bạn theo dõi hiệu suất của từng tài nguyên và dịch vụ trong thời gian thực.

### Số liệu phiên bản EC2

Một số số liệu EC2 tiêu chuẩn bao gồm:

- **ZCPU Sử dụng**: Cho biết sức mạnh xử lý cần thiết để chạy một ứng dụng trên phiên bản EC2.
- **Sử dụng mạng**: Đo lưu lượng mạng đến và đi đến một phiên bản cụ thể.
- **Disk Số liệu đọc và ghi**: Theo dõi lượng dữ liệu được đọc từ và ghi vào đĩa của phiên bản, điều này có thể cung cấp thông tin chi tiết về hiệu suất ứng dụng.

### Số liệu tùy chỉnh

Mặc dù CloudWatch cung cấp nhiều chỉ số mặc định, nhưng một số chỉ số cấp hệ thống nhất định như **sử dụng bộ nhớ** và ** sử dụng không gian đĩa** không có sẵn ngoài hộp. Bạn có thể tạo ** số liệu tùy chỉnh** để theo dõi các giá trị này bằng cách sử dụng Tập lệnh giám sát CloudWatch hoặc cài đặt ** CloudWatch Agent**.

### Trực quan hóa số liệu

Bạn có thể tạo Bảng điều khiển CloudWatch để trực quan hóa số liệu của mình trong thời gian thực, cho phép bạn theo dõi hiệu suất và tình trạng hoạt động trên cơ sở hạ tầng AWS của mình. Trang tổng quan cung cấp chế độ xem tập trung về tất cả số liệu và cảnh báo của bạn ở một nơi.

## Cảnh báo CloudWatch

Cảnh báo CloudWatch được sử dụng để giám sát tài nguyên AWS bằng cách đặt điều kiện trên các số liệu khác nhau. Sau khi đáp ứng điều kiện cảnh báo, nó có thể kích hoạt các hành động được xác định trước để giúp tự động hóa các tác vụ quản lý. Một số hành động phổ biến bao gồm:

- **Stopping** hoặc ** terminating** phiên bản EC2 để tiết kiệm chi phí khi không còn cần thiết nữa.
- Các phiên bản **Rebooting** EC2 để khắc phục một số khiếm khuyết nhất định của hệ thống.
- **Recovering** EC2 phiên bản trên phần cứng mới trong trường hợp xảy ra lỗi về tình trạng hệ thống.

### Hành động khởi động lại và khôi phục

các **khởi động lại hành động cảnh báo** đặc biệt hữu ích đối với các lỗi kiểm tra tình trạng của phiên bản EC2. Hành động này thường được ưa chuộng hơn ** khôi phục hành động cảnh báo**, phù hợp hơn với các lỗi kiểm tra tình trạng hệ thống. Để khởi động lại phiên bản EC2, sử dụng mã gốc của CloudWatch ** Hành động cảnh báo khởi động lại** được khuyến nghị sử dụng trình kích hoạt AWS Lambda hoặc EventBridge, điều này có thể kém hiệu quả hơn về mặt sử dụng tài nguyên.

### Trạng thái cảnh báo

Cảnh báo CloudWatch giám sát tài nguyên thông qua nhiều trạng thái khác nhau:

- **OK**: Số liệu được giám sát nằm trong ngưỡng xác định.
- **INSUFFICIENT_DATA**: Không có đủ dữ liệu để đánh giá số liệu.
- **ALARM**: Số liệu nằm ngoài ngưỡng xác định.

### Cấu hình cảnh báo

Cảnh báo CloudWatch có thể được định cấu hình dựa trên số liệu và bao gồm một số tùy chọn để đánh giá:

- **Period**: Khoảng thời gian (tính bằng giây) để đánh giá số liệu.
- **Tùy chọn lấy mẫu**: Điều này có thể bao gồm việc đánh giá số liệu ở các mức độ chi tiết khác nhau (ví dụ: tối đa, tối thiểu, %, v.v.).
- **Số liệu độ phân giải cao**: CloudWatch cho phép các số liệu tùy chỉnh có độ phân giải thấp tới 10 giây hoặc bội số của 60 giây.

### Báo động tổng hợp CloudWatch

Cảnh báo tổng hợp CloudWatch cho phép bạn theo dõi trạng thái của nhiều cảnh báo cùng nhau, kết hợp chúng với các điều kiện **AND** hoặc ** OR**. Điều này giúp giảm tiếng ồn cảnh báo, giúp giám sát các vấn đề quan trọng dễ dàng hơn mà không bị choáng ngợp bởi những biến động nhỏ.

Cảnh báo tổng hợp đặc biệt hữu ích khi bạn cần theo dõi các tình huống phức tạp hơn. Ví dụ: bạn có thể chỉ muốn kích hoạt cảnh báo nếu hai dịch vụ khác nhau đều hiển thị sự cố hoặc nếu hệ thống đang gặp sự cố nhưng chỉ ở một số khu vực nhất định.

## CloudWatch Logs

### Nguồn CloudWatch Logs

CloudWatch Logs có thể được lấy từ nhiều dịch vụ AWS khác nhau và các hệ thống bên ngoài:

- **EC2 Phiên bản**: Nhật ký từ các ứng dụng chạy trên EC2.
- **AWS Lambda**: Nhật ký chức năng.
- **Elastic Beanstalk**: Thu thập nhật ký từ môi trường ứng dụng của bạn.
- **ECS Containers**: ghi log từ các container.
- Nhật ký luồng **VPC**: Thu thập nhật ký liên quan đến lưu lượng truy cập mạng VPC của bạn.
- **CloudTrail**: ghi log lệnh gọi API tới tài nguyên AWS.
- **Route 53**: Ghi lại các truy vấn DNS.

### Đại lý CloudWatch Logs và Đại lý hợp nhất

Để bật tính năng thu thập nhật ký, bạn phải cài đặt và định cấu hình Tác nhân CloudWatch Logs trên các phiên bản EC2 hoặc máy chủ tại chỗ của bạn. Theo mặc định, các phiên bản EC2 không gửi nhật ký tới CloudWatch trừ khi được định cấu hình.

- **CloudWatch Logs Agent** có thể gửi nhật ký đến CloudWatch Logs nhưng không thu thập số liệu hệ thống.
- **CloudWatch Unified Agent** thu thập cả nhật ký và số liệu cấp hệ thống, chẳng hạn như mức sử dụng CPU, bộ nhớ và ổ đĩa.

### Nhóm nhật ký và luồng

CloudWatch Logs được tổ chức thành các nhóm **Log** và ** Log Streams**:

- **Nhóm nhật ký**: Thể hiện một nhóm dữ liệu nhật ký logic, thường được liên kết với một ứng dụng hoặc dịch vụ cụ thể.
- **Log Streams**: Chứa các nhật ký riêng lẻ, chẳng hạn như nhật ký từ các phiên bản, vùng chứa hoặc máy chủ EC2 cụ thể.

### Lưu giữ nhật ký và hết hạn

Bạn có thể đặt chính sách lưu giữ cho nhật ký, cho phép bạn xác định thời điểm nhật ký sẽ hết hạn (trong khoảng từ 1 ngày đến 10 năm). CloudWatch Logs cũng hỗ trợ mã hóa theo mặc định, với tùy chọn sử dụng mã hóa dựa trên **KMS** để tăng cường bảo mật.

### Bộ lọc đăng ký đăng nhập

CloudWatch Logs cho phép bạn truyền dữ liệu nhật ký theo thời gian thực tới các điểm đến như:

- **Kinesis Data Streams**
- **Kinesis Data Firehose**
- **AWS Lambda**
- **OpenSearch Service**

Điều này cho phép bạn thực hiện phân tích nâng cao hoặc chuyển tiếp nhật ký sang các hệ thống khác để xử lý thêm.

## CloudWatch Logs Insights

CloudWatch Logs Insights cung cấp ngôn ngữ truy vấn mạnh mẽ để phân tích dữ liệu nhật ký được lưu trữ trong CloudWatch Logs. Bạn có thể thực hiện tìm kiếm chi tiết để tìm các sự kiện nhật ký cụ thể, đếm số lần xuất hiện lỗi cụ thể và tính toán số liệu thống kê tổng hợp.

### Các tính năng của Thông tin chi tiết về nhật ký

- **Truy vấn nhiều nhóm nhật ký**: Bạn có thể truy vấn nhật ký trên nhiều tài khoản và nhóm nhật ký AWS.
- **Tính linh hoạt trong tìm kiếm**: Thông tin chi tiết về nhật ký cho phép bạn lọc nhật ký, sắp xếp sự kiện và tổng hợp dữ liệu.
- **DBảng điều khiển**: Bạn có thể lưu truy vấn của mình và hiển thị kết quả trong Bảng điều khiển CloudWatch tùy chỉnh.

### Dữ liệu lịch sử và thời gian thực

Lưu ý rằng CloudWatch Logs Insights được thiết kế cho **phân tích nhật ký** và ** dữ liệu lịch sử**. Nó không dành cho xử lý nhật ký theo thời gian thực, phù hợp hơn với các giải pháp như ** Kinesis** hoặc ** Lambda**.

## Tích hợp CloudWatch với Dịch vụ AWS

### Tích hợp CloudTrail và CloudWatch

AWS **ZCloudTrail** cung cấp nhật ký chi tiết về tất cả các lệnh gọi API được thực hiện trong môi trường AWS của bạn, nhật ký này có thể được đưa vào CloudWatch để theo dõi và phân tích. Bằng cách phân tích nhật ký CloudTrail trong CloudWatch, bạn có thể xác định các mối đe dọa bảo mật tiềm ẩn, theo dõi hoạt động tài khoản và tạo báo cáo tuân thủ.

Dữ liệu nhật ký CloudTrail có thể được chuyển đổi thành số liệu CloudWatch bằng cách sử dụng bộ lọc **Zmetric**, cho phép bạn tạo cảnh báo dựa trên các lệnh gọi hoặc sự kiện API cụ thể.
