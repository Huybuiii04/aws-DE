# Amazon API Gateway

## Note ôn thi DEA-C01

- **Chọn API Gateway** để nhận dữ liệu qua API HTTP đồng bộ rồi chuyển đến Lambda, HTTP backend hoặc AWS service integration hỗ trợ. WebSocket dùng cho giao tiếp hai chiều. Khi cần hấp thụ burst, gửi xuống SQS/Kinesis thay vì bắt request chờ ETL.
- **Bảo vệ và vận hành**: dùng IAM, JWT/Cognito hoặc authorizer tùy loại API. API key REST phục vụ nhận diện consumer và usage plan, cần cơ chế xác thực riêng. Dùng throttling và CloudWatch metrics/logs; caching/canary phụ thuộc loại API.
- **Tự kiểm tra.** Đối tác gửi event qua HTTP, backend xử lý chậm và tải tăng đột ngột? Nhận qua API Gateway, xác thực và đệm qua queue/stream phù hợp.

[Amazon API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html)

---

Amazon API Gateway là dịch vụ được quản lý hoàn toàn giúp nhà phát triển dễ dàng tạo, xuất bản, duy trì, giám sát và bảo mật API ở mọi quy mô. API hoạt động như "cửa trước" để các ứng dụng truy cập dữ liệu, logic nghiệp vụ hoặc chức năng từ các dịch vụ phụ trợ. API Gateway cho phép bạn tạo các API **RESTful** và ** WebSocket API** cho các ứng dụng giao tiếp hai chiều, thời gian thực.

API Gateway hỗ trợ cả workload **containerized** và ** serverless**, khiến nó trở thành lựa chọn linh hoạt cho nhiều ứng dụng. Với API Gateway, bạn có thể nhanh chóng xây dựng và quản lý các API bảo mật và có thể mở rộng mà không tốn nhiều công sức.

## Quản lý và định tuyến API

- **Data Ingestion**: API Gateway đóng vai trò là điểm truy cập để định tuyến dữ liệu đến tới các dịch vụ phụ trợ như ** AWS Lambda**, ** Amazon Kinesis** hoặc các dịch vụ AWS khác.
- **RESTful & API WebSocket**: Bạn có thể tạo cả API ** RESTful** cho giao tiếp dựa trên HTTP truyền thống và API ** WebSocket** cho các ứng dụng thời gian thực yêu cầu giao tiếp hai chiều.
- **workload serverless và được chứa trong bộ chứa**: API Gateway tích hợp liền mạch với các công nghệ serverless như AWS Lambda, cũng như với workload được đóng gói trong vùng chứa, giúp nó linh hoạt cho nhiều kiến trúc khác nhau.

## Bảo mật và xác thực

- **Xác thực & ủy quyền**: API Gateway cung cấp hỗ trợ tích hợp để quản lý xác thực và ủy quyền. Bạn có thể tích hợp nó với ** AWS IAM**, ** Cognito Nhóm người dùng** và ** Lambda Authorizers** để bảo mật API của bạn.
- Khóa **API**: API Gateway cho phép bạn tạo và quản lý các khóa API để kiểm soát quyền truy cập vào API của bạn.
- **Giới hạn tốc độ**: API Gateway cung cấp khả năng điều tiết các yêu cầu để ngăn chặn phần phụ trợ của bạn bị quá tải. Nó sử dụng thuật toán bucket ** token** để giới hạn cả tốc độ yêu cầu ở trạng thái ổn định và yêu cầu tăng vọt.

## Bộ nhớ đệm và tối ưu hóa hiệu suất

- **API Caching**: Bạn có thể kích hoạt ** caching** trong Amazon API Gateway để lưu trữ phản hồi từ các endpoint API của bạn. Điều này làm giảm số lượng yêu cầu được gửi đến phần phụ trợ, cải thiện ** latency** của lệnh gọi API và hiệu suất tổng thể.
  - **Thời gian tồn tại (TTL)**: Bạn có thể đặt ** TTL** cho các phản hồi được lưu vào bộ nhớ đệm, với mặc định là **300 giây**. TTL tối đa là **3600 giây** và việc đặt TTL thành **0** sẽ vô hiệu hóa bộ nhớ đệm.
  - **Cache Efficiency**: Bằng cách lưu các phản hồi vào bộ đệm, bạn giảm tải cho phần phụ trợ, cải thiện thời gian phản hồi và giảm chi phí vận hành.

## Chiến lược triển khai

- **Canary phát hành**: Amazon API Gateway cho phép bạn thực hiện ** chiến lược triển khai phát hành canary**. Với phương pháp này, trước tiên bạn sẽ triển khai phiên bản API mới cho một nhóm nhỏ người dùng. Nếu phiên bản mới hoạt động tốt, bạn sẽ dần dần triển khai nó cho những người dùng còn lại. Điều này giảm thiểu rủi ro tác động đến toàn bộ cơ sở người dùng của bạn với các lỗi tiềm ẩn hoặc vấn đề về hiệu suất.
- **Triển khai xanh lam-xanh**: Mặc dù phương pháp triển khai xanh lam-xanh lục (chạy hai môi trường: xanh lam cho phiên bản cũ và xanh lục cho phiên bản mới) được hỗ trợ, nhưng nó có thể làm tăng thêm độ phức tạp và chi phí cho quá trình triển khai. Việc phát hành Canary thường là cách tiếp cận đơn giản hơn và tiết kiệm chi phí hơn.

## Phiên bản API

- **Version Control**: API Gateway hỗ trợ lập phiên bản, cho phép bạn quản lý các phiên bản API khác nhau của mình (ví dụ: v1, v2). Điều này rất cần thiết để duy trì khả năng tương thích ngược trong khi giới thiệu các tính năng hoặc thay đổi mới.

## Các tính năng nâng cao và tùy chọn tích hợp

### 1. Tích hợp chức năng **Lambda**

- **Gọi các hàm Lambda**: API Gateway cung cấp một cách dễ dàng để gọi các hàm ** AWS Lambda** thông qua các yêu cầu HTTP. Sự tích hợp này lý tưởng cho các ứng dụng serverless nơi bạn có thể hiển thị ** REST API** được hỗ trợ bởi ** AWS Lambda**.
- **Nhập dữ liệu serverless**: Đây là giải pháp hoàn hảo cho kiến trúc serverless, nơi bạn không cần quản lý cơ sở hạ tầng.

### 2. **Cung cấp endpoint HTTP**

- **API HTTP phụ trợ**: API Gateway cho phép bạn phơi bày ** endpoint HTTP** ở phần phụ trợ. Ví dụ: bạn có thể hiển thị API HTTP nội bộ được lưu trữ tại chỗ hoặc đằng sau ** Application Load Balancer**.
- **Use Cases**: Bạn có thể cần thêm các tính năng bổ sung như ** giới hạn tốc độ**, ** caching**, ** xác thực người dùng** và khóa ** API** vào các API HTTP này.

### 3. **Expose Bất kỳ Dịch vụ AWS nào**

- **Service Integration**: API Gateway có thể hiển thị các dịch vụ ** AWS** thông qua API. Ví dụ: bạn có thể bắt đầu quy trình làm việc ** AWS Step Functions** hoặc đăng thông báo lên ** Amazon SQS** bằng API Gateway.
- **Tại sao?**: Điều này giúp thêm ** xác thực**, kiểm soát ** giới hạn tỷ lệ**và triển khai các dịch vụ công khai hoặc riêng tư.

## Xác thực người dùng

API Gateway cung cấp nhiều tùy chọn khác nhau để xác thực người dùng:

- **IAM Roles**: Thích hợp cho các ứng dụng nội bộ yêu cầu quyền cấp AWS.
- **Amazon Cognito**: Lý tưởng cho người dùng bên ngoài (ví dụ: người dùng ứng dụng di động) yêu cầu quản lý và xác thực danh tính.
- **Custom Authorizer**: Bạn có thể triển khai logic tùy chỉnh của riêng mình để ủy quyền bằng cách sử dụng các hàm Lambda.

## Tên miền tùy chỉnh

- **HTTPS Security**: API Gateway cho phép bạn thiết lập tên miền ** tùy chỉnh** với bảo mật HTTPS thông qua tích hợp với ** AWS Trình quản lý chứng chỉ (ACM)**.
  - Nếu sử dụng endpoint **Edge-Optimized**, chứng chỉ phải nằm trong ** us-east-1**.
  - Đối với các endpoint **Regional**, chứng chỉ phải nằm trong vùng API Gateway.
  - Bạn cũng phải định cấu hình bản ghi **CNAME** hoặc ** A-alias** trong ** Route 53**.

## Trường hợp sử dụng

1. **Nhập dữ liệu serverless**: API Gateway thường được sử dụng trong kiến trúc serverless cho các endpoint ** nhập dữ liệu**. Kết hợp với AWS Lambda, bạn có thể nhanh chóng thiết lập đường ống dữ liệu mà không cần quản lý cơ sở hạ tầng.
2. **Giao tiếp thời gian thực**: Với ** API WebSocket**, bạn có thể xây dựng các ứng dụng thời gian thực như ** ứng dụng trò chuyện**, ** thông báo trực tiếp**và ** dịch vụ phát trực tuyến**.
3. **Kiến trúc microservices**: API Gateway lý tưởng cho ** dịch vụ vi mô** cần một điểm vào thống nhất để định tuyến lưu lượng giữa các dịch vụ. Nó hoạt động như một ** proxy ngược** dành cho các dịch vụ phụ trợ khác nhau, đơn giản hóa việc liên lạc dịch vụ và quản lý quyền truy cập.
4. **Ứng dụng web và di động**: API Gateway có thể được sử dụng để xử lý các yêu cầu từ ** mobile** và ** ứng dụng web**, cung cấp một cách an toàn và có thể mở rộng để hiển thị các dịch vụ phụ trợ cho người dùng.

## Lợi ích

- **Được quản lý hoàn toàn**: API Gateway được quản lý hoàn toàn nên bạn không cần phải lo lắng về việc cung cấp, mở rộng quy mô hoặc bảo trì cơ sở hạ tầng.
- **Scalable**: API Gateway có thể tự động mở rộng quy mô để xử lý mọi lưu lượng truy cập, giúp nó phù hợp với các ứng dụng thuộc mọi quy mô.
- **Hiệu quả về chi phí**: Với các tính năng như bộ nhớ đệm, API Gateway giúp giảm tải phụ trợ, dẫn đến chi phí vận hành thấp hơn. Bạn chỉ trả tiền cho những yêu cầu bạn thực hiện và việc truyền dữ liệu.
- **Tích hợp với các dịch vụ AWS**: API Gateway tích hợp dễ dàng với các dịch vụ AWS khác như Lambda, S3, DynamoDB, v.v., cho phép bạn xây dựng các kiến trúc serverless mạnh mẽ và phức tạp.
- **Độ trễ thấp**: Bằng cách bật bộ nhớ đệm và điều tiết, API Gateway giúp đảm bảo phản hồi có độ trễ thấp ngay cả khi lưu lượng truy cập cao.

## Bảng tóm tắt

| **Tính năng**                      | ** Mô tả**                                                              |
|-----------------------------------|------------------------------------------------------------------------------|
| **Được quản lý hoàn toàn**                 | API Gateway được quản lý hoàn toàn, không yêu cầu quản lý cơ sở hạ tầng.        |
| **Các loại API**                     | Hỗ trợ cả API RESTful và WebSocket.                                     |
| **Bảo mật**                      | Hỗ trợ xác thực thông qua ** IAM**, ** Cognito** và ** Lambda Authorizers**.|
| **Khóa API**                      | Có thể tạo và quản lý khóa API để kiểm soát quyền truy cập vào API.               |
| **Giới hạn tốc độ**                    | Yêu cầu điều tiết bằng cách sử dụng thuật toán bucket ** token** để tránh quá tải.    |
| Bộ nhớ đệm **API**                   | Lưu trữ phản hồi API để cải thiện hiệu suất và giảm tải phụ trợ.         |
| **Phiên bản**                    | Hỗ trợ lập phiên bản API (ví dụ: v1, v2) để quản lý các bản cập nhật.                 |
| **Chiến lược triển khai**         | Hỗ trợ ** Canary phát hành** và ** Triển khai Blue-Green**.                  |
| **Hỗ trợ Swagger/OpenAPI**       | Nhập thông số kỹ thuật ** Swagger** hoặc ** OpenAPI** để xác định API nhanh chóng.     |
| **Giám sát**                    | Tích hợp với ** Amazon CloudWatch** để đo số liệu và ghi log.               |
