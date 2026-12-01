# AWS Lambda

## Note ôn thi DEA-C01

- **Chọn Lambda** cho xử lý event ngắn và ít quản trị. Timeout tối đa 15 phút. Dùng Glue, EMR hoặc Batch nếu cần job dài/compute đặc thù.
- **Concurrency**: reserved concurrency dành riêng và giới hạn concurrency của function, hữu ích để bảo vệ downstream. Provisioned concurrency giữ môi trường khởi tạo sẵn để giảm cold start. Provisioned và reserved giải quyết hai yêu cầu khác nhau.
- **Retry** tùy nguồn. S3 invoke async; SQS và Kinesis dùng event source mapping với cơ chế retry riêng. Dùng định danh event hoặc business key để chống ghi trùng. Execution role cấp quyền function gọi AWS; resource policy cấp quyền gọi function.
- **Tự kiểm tra.** Lambda cần đọc DB private và gọi API internet? Gắn Lambda vào mạng VPC truy cập được DB, cho phép lưu lượng qua security group, và có NAT/đường egress phù hợp cho internet. Đưa Lambda vào public subnet không tự cấp IP công cộng.

[AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) · [Concurrency](https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html)

---

AWS Lambda là một **dịch vụ điện toán serverless** cho phép bạn chạy mã mà không cần cung cấp hoặc quản lý máy chủ. Lambda tự động thay đổi quy mô ứng dụng của bạn bằng cách chạy mã để phản hồi các trình kích hoạt, chẳng hạn như yêu cầu HTTP thông qua Amazon API Gateway, sửa đổi trong bucket Amazon S3, cập nhật trong bảng Amazon DynamoDB, v.v. Bạn chỉ phải trả phí cho thời gian tính toán mà bạn sử dụng và không mất phí khi mã không chạy.

Với AWS Lambda, bạn có thể chạy mã cho hầu hết mọi loại ứng dụng hoặc dịch vụ phụ trợ - tất cả đều không cần quản trị. Chỉ cần tải mã của bạn lên và Lambda sẽ đảm nhiệm mọi việc cần thiết để chạy và mở rộng quy mô mã của bạn với tính sẵn sàng cao. Bạn có thể thiết lập mã của mình để tự động kích hoạt từ các dịch vụ AWS khác (quan trọng là S3, DynamoDB và Kinesis) hoặc gọi trực tiếp từ bất kỳ ứng dụng web hoặc thiết bị di động nào.

## Hỗ trợ nhiều ngôn ngữ lập trình

   AWS Lambda hỗ trợ nhiều ngôn ngữ lập trình, bao gồm:

- **Node.js**
- **Python**
- **Java**
- **Go**
- **Ruby**
- **C#**

   Tính linh hoạt này làm cho Lambda trở thành lựa chọn phù hợp cho các loại ứng dụng và ngôn ngữ khác nhau.

## Tích hợp VPC

   Theo mặc định, các hàm AWS Lambda được liên kết với **AWS thuộc sở hữu của VPC**, cho phép chúng truy cập các API AWS công khai (ví dụ: DynamoDB, S3). Tuy nhiên, khi tương tác với các tài nguyên riêng tư như phiên bản Amazon RDS, bạn có thể định cấu hình hàm Lambda của mình để tương tác với ** private VPC**.

- **VPC-Enabled Lambda Functions**: Khi các chức năng Lambda được định cấu hình để truy cập VPC, lưu lượng truy cập mạng phải tuân theo các quy tắc định tuyến của VPC và mạng con.
- **NAT Gateway**: Để cho phép truy cập vào tài nguyên công cộng từ bên trong VPC, bạn phải định cấu hình cổng ** NAT ** trong mạng con công cộng.
- **DThuê chuyên dụng**: Các chức năng Lambda không thể kết nối trực tiếp với VPC bằng cách thuê phiên bản chuyên dụng. Để truy cập các tài nguyên trong VPC như vậy, bạn phải ngang hàng với VPC thứ hai có ** tenancy** mặc định.

   Khi chức năng của bạn được kích hoạt VPC, tất cả lưu lượng truy cập mạng từ chức năng của bạn phải tuân theo các quy tắc định tuyến của VPC/Mạng con của bạn. Nếu chức năng của bạn cần tương tác với tài nguyên công cộng, bạn sẽ cần một tuyến thông qua cổng NAT trong mạng con công cộng.

- Những điều cần cân nhắc về **VPC ENI (Giao diện mạng đàn hồi)**
  - **ENI Dung lượng**: Các chức năng Lambda cần có đủ dung lượng ENI trong VPC của bạn để mở rộng quy mô hợp lý. Nếu VPC của bạn không có đủ địa chỉ ** IP** hoặc ENI, các hàm Lambda sẽ không mở rộng như mong đợi, dẫn đến các lỗi như ** EC2ThrottledException**.
  - Điều cần thiết là đảm bảo rằng chức năng của bạn có quyền truy cập vào ít nhất một mạng con trong mỗi **AVùng sẵn sàng** để cải thiện khả năng chịu lỗi. Nếu một Vùng sẵn sàng hết địa chỉ IP hoặc không khả dụng, Lambda có thể tiếp tục thực thi các chức năng ở các vùng khác.

## Đồng thời và điều tiết

- **Concurrency**: AWS Lambda cho phép **1.000 lần thực thi đồng thời trên mỗi tài khoản AWS trên mỗi vùng** theo mặc định. Khi đạt đến giới hạn đồng thời, các yêu cầu đến sẽ được điều chỉnh. Đối với workload nặng, bạn có thể yêu cầu tăng giới hạn đồng thời từ bộ phận hỗ trợ AWS.
  - Tính đồng thời được cung cấp cho phép hàm duy trì một số phiên bản "ấm" được chỉ định luôn sẵn sàng phản hồi ngay lập tức. Điều này giúp loại bỏ việc cold start và mang lại hiệu suất ổn định, đặc biệt đối với các chức năng cần đáp ứng lưu lượng truy cập có độ trễ thấp.

- **Giới hạn tốc độ**: Nếu các lệnh gọi Lambda của bạn vượt quá giới hạn đồng thời hoặc các thông báo Amazon SNS của bạn dẫn đến các lệnh gọi đồng thời quá mức, thì việc điều chỉnh sẽ xảy ra.

> Lưu ý: SnapStart được thiết kế để cải thiện hiệu suất cold start chủ yếu cho các chức năng không được gọi thường xuyên. Tuy nhiên, SnapStart có thể không cung cấp cùng mức độ sẵn sàng và tính nhất quán về hiệu suất như tính năng đồng thời được cung cấp, được thiết kế rõ ràng để giữ cho các chức năng luôn hoạt động và sẵn sàng thực thi.

## Quản lý chi phí

   Bạn chỉ bị tính phí cho thời gian tính toán mà bạn sử dụng, với tùy chọn đặt thời gian chờ thực hiện trong khoảng từ 1 giây đến **15 phút**. Các hàm Lambda có thể được gọi bằng cách sử dụng ** biểu thức tỷ lệ tiêu chuẩn** hoặc ** biểu thức cron** cho các nhiệm vụ như lập lịch công việc lên tới một lần mỗi phút.

## Tự động mở rộng quy mô và thực thi theo sự kiện

   AWS Lambda tự động chạy mã của bạn để phản hồi các sự kiện dịch vụ AWS khác nhau, chẳng hạn như:

- **Amazon S3**: Kích hoạt Lambda khi đối tượng được tạo, sửa đổi hoặc xóa.
- **Amazon DynamoDB**: Kích hoạt Lambda trên các cập nhật bảng như chèn, cập nhật hoặc xóa.
- **Amazon SNS**: Kích hoạt các chức năng Lambda từ các thông báo SNS.
- **API Gateway**: Xử lý các yêu cầu HTTP được gửi qua API Gateway.

   Lambda tự động chia tỷ lệ, xử lý song song các yêu cầu riêng lẻ. Nó chỉ tính phí cho thời gian tính toán đã sử dụng, nghĩa là bạn bị tính phí dựa trên thời lượng thực hiện và bộ nhớ được phân bổ cho hàm.

## CloudWatch Báo động và lập ngân sách

   Các hàm Lambda có thể mở rộng quy mô nhanh chóng, vì vậy, bạn nên thiết lập **Amazon CloudWatch Alarms** để thông báo cho bạn khi các số liệu hàm như ** ConcurrentExecutions** hoặc ** Invocations** vượt quá ngưỡng được xác định trước.

- **AWS Budgets**: Điều quan trọng là tạo AWS Budgets để theo dõi chi phí hàng ngày nhằm tránh các khoản phí không mong muốn.

## Lớp Lambda

   Lớp AWS Lambda cho phép bạn đưa mã, thư viện hoặc môi trường thời gian chạy bổ sung vào các hàm Lambda của mình. Các lớp là kho lưu trữ **ZIP** chứa các phần phụ thuộc hoặc thời gian chạy tùy chỉnh, có thể được chia sẻ trên nhiều chức năng để giảm kích thước gói triển khai và nâng cao hiệu quả.

- **Layer Management**: Các lớp giảm kích thước của gói triển khai chức năng và ** cho phép chia sẻ mã chung trên nhiều chức năng Lambda**. Chức năng Lambda có thể sử dụng đồng thời tối đa **5 lớp**.
- **Quyền của lớp**: Các lớp có thể có chính sách dựa trên tài nguyên, cấp quyền truy cập cho các tài khoản AWS cụ thể, Tổ chức AWS hoặc tất cả các tài khoản AWS.
- **Giới hạn kích thước**: Kích thước đã giải nén của hàm Lambda và tất cả các lớp phải là ** nhỏ hơn 250 MB**.

Khi hàm được gọi, các lớp sẽ được cài đặt trong /opt theo thứ tự bạn đã cung cấp. Thứ tự rất quan trọng vì tất cả các lớp đều được trích xuất theo cùng một đường dẫn, vì vậy mỗi lớp có thể ghi đè lên lớp trước đó. Cách tiếp cận này có thể được sử dụng để tùy chỉnh môi trường. Ví dụ: lớp đầu tiên có thể là thời gian chạy và lớp thứ hai có thể thêm các phiên bản cụ thể của thư viện mà bạn cần.

   Các lớp có thể được phiên bản để quản lý các bản cập nhật, mỗi phiên bản là không thay đổi. Khi một phiên bản bị xóa hoặc quyền sử dụng phiên bản đó bị thu hồi, các chức năng đã sử dụng phiên bản đó trước đây sẽ tiếp tục hoạt động nhưng bạn sẽ không thể tạo phiên bản mới.

## Quản lý bộ nhớ và thời gian chờ

- **Phân bổ bộ nhớ**: Lambda phân bổ sức mạnh tính toán tương ứng với bộ nhớ bạn phân bổ cho chức năng của mình. Việc cung cấp quá nhiều bộ nhớ có thể dẫn đến việc thực thi nhanh hơn nhưng chi phí cao hơn. AWS khuyên bạn nên đặt giá trị bộ nhớ hợp lý dựa trên yêu cầu chức năng của bạn.
- **Cài đặt thời gian chờ**: Các chức năng có thể được định cấu hình để chạy tối đa **15 phút** mỗi lần thực hiện và điều cần thiết là phải điều chỉnh thời gian chờ dựa trên thời lượng thực hiện dự kiến để tránh các khoản phí không cần thiết.

   > **Hết thời gian chờ cung cấp quá mức**: Điều quan trọng là tránh cung cấp quá mức thời gian chờ của hàm, vì điều này có thể khiến các hàm chạy lâu hơn mức cần thiết và dẫn đến chi phí không mong muốn.

## Bảo mật & Quyền

- **IAM Roles**: Các hàm Lambda được gán các vai trò IAM để cấp cho chúng các quyền cần thiết để tương tác với các dịch vụ AWS khác (ví dụ: DynamoDB, S3, SNS). Điều quan trọng là phải tuân theo nguyên tắc đặc quyền tối thiểu khi xác định vai trò IAM cho các hàm Lambda.
- **Private Subnets**: Khi các hàm Lambda cần tương tác với các tài nguyên riêng tư (ví dụ: phiên bản Amazon RDS), chúng phải được định cấu hình với các mạng con riêng tư trong VPC của bạn.

## Xử lý lỗi và thử lại

- **Thử lại tự động**: Lambda tự động thử lại các lệnh gọi không thành công đối với một số nguồn sự kiện nhất định, chẳng hạn như Kinesis và DynamoDB Streams. Điều này đảm bảo rằng các bản ghi được xử lý thành công nhưng cũng có nghĩa là bạn cần đảm bảo các hàm Lambda của mình là bình thường để tránh xử lý trùng lặp.
- **Xử lý thời gian chờ**: Nếu hàm Lambda hết thời gian chờ, nguồn sự kiện thường sẽ thử lại lệnh gọi dựa trên các chính sách thử lại được xác định trước.

## Tích hợp với EFS (Elastic File System)

Các chức năng AWS Lambda có thể được tích hợp với **Amazon EFS**, cho phép họ truy cập hệ thống tệp dùng chung để lưu trữ liên tục. Điều này đặc biệt hữu ích khi xử lý dữ liệu cần được giữ lại qua nhiều lệnh gọi Lambda.

- **Mounting EFS**: Để sử dụng EFS với Lambda, chức năng Lambda của bạn phải được triển khai trong VPC và được định cấu hình để truy cập hệ thống tệp EFS.
- **Các cân nhắc về độ trễ**: Mặc dù EFS có khả năng mở rộng cao nhưng nó có thể gây ra độ trễ bổ sung khi cold start, vì vậy cần phải xem xét cẩn thận đối với các ứng dụng nhạy cảm với thời gian.
