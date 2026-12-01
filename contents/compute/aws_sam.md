# AWS Serverless Application Model (AWS SAM)

## Note ôn thi DEA-C01

- **Chọn AWS SAM** để khai báo Lambda, API và event source bằng template serverless rút gọn. SAM transform mở rộng thành CloudFormation; template cũng dùng được resource CloudFormation thường như S3 bucket.
- **Luồng làm việc**: `sam build` chuẩn bị artifact, `sam local invoke` thử Lambda cục bộ, `sam deploy` triển khai stack. Alias và cấu hình deployment preference hỗ trợ dịch chuyển traffic qua CodeDeploy.
- **Tự kiểm tra.** Muốn version hóa hạ tầng Lambda và S3 trigger rồi triển khai bằng template? Dùng SAM.

[AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html)

---

AWS Serverless Application Model (AWS SAM) là một khung nguồn mở được thiết kế để xây dựng các ứng dụng serverless sử dụng Cơ sở hạ tầng dưới dạng Mã (IaC). Nó đơn giản hóa việc tạo, cấu hình và triển khai các tài nguyên serverless như hàm AWS Lambda, endpoint API Gateway và bảng DynamoDB bằng cách sử dụng cú pháp YAML tốc ký. SAM tóm tắt các tài nguyên AWS CloudFormation phức tạp thành các định nghĩa đơn giản, ngắn gọn, hợp lý hóa vòng đời phát triển serverless.

## Tính năng AWS SAM

- **Shorthand YAML Syntax**: AWS SAM đơn giản hóa quy trình xác định tài nguyên serverless bằng cú pháp tốc ký, cho phép triển khai nhanh hơn và quản lý các ứng dụng serverless dễ dàng hơn.

- **CloudFormation Khả năng tương thích**: Mặc dù SAM đơn giản hóa việc khai báo tài nguyên serverless nhưng nó hoàn toàn tương thích với AWS CloudFormation. Nó hỗ trợ tất cả các tính năng của CloudFormation, bao gồm Đầu ra, Ánh xạ, Tham số và Tài nguyên.

- **Hỗ trợ triển khai Lambda với CodeDeploy**: SAM có thể tích hợp với ** AWS CodeDeploy** để triển khai các chức năng Lambda, cung cấp các chiến lược triển khai và quản lý phiên bản nâng cao, chẳng hạn như triển khai xanh lam/xanh lục.

- **AWS SAM Tăng tốc**: Tính năng này giúp giảm độ trễ trong quá trình triển khai bằng cách tối ưu hóa việc chuyển tài nguyên sang AWS. Nó giúp tăng tốc chu kỳ phát triển bằng cách cung cấp khả năng triển khai nhanh hơn, đặc biệt là trong môi trường phát triển lặp lại.

- **AWS SAM CLI (Giao diện dòng lệnh)**: Một công cụ giúp các nhà phát triển xây dựng, thử nghiệm và triển khai các ứng dụng serverless cục bộ và trên AWS. CLI mô phỏng môi trường thời gian chạy AWS trên máy cục bộ của bạn, cho phép bạn kiểm tra các chức năng Lambda và các lệnh gọi API Gateway mà không cần triển khai chúng trước.

- **AWS SAM Project**: Thư mục ứng dụng được tạo bằng cách chạy `sam init`. Thư mục này chứa mẫu **SAM** (tệp YAML), cấu hình cốt lõi để xác định tài nguyên serverless, cùng với các tệp khác như mã chức năng và cài đặt cấu hình.

## Tích hợp dịch vụ AWS SAM

AWS SAM hoạt động liền mạch với một số dịch vụ AWS để giúp bạn xây dựng, triển khai và quản lý các ứng dụng serverless. Những dịch vụ này bao gồm:

- AWS Lambda, Amazon API Gateway, Amazon DynamoDB, AWS Step Functions, Amazon S3, Amazon SNS, Amazon SQS, Amazon EventBridge, Amazon Kinesis, AWS CloudFormation, AWS CodeDeploy, AWS IAM.

## AWS SAM hoạt động như thế nào

Quy trình làm việc AWS SAM bao gồm một số bước chính:

- **Write Lambda Code**: Bắt đầu bằng cách viết mã chức năng mà AWS Lambda sẽ thực thi khi gọi. Đây có thể là bất kỳ ngôn ngữ được hỗ trợ nào, chẳng hạn như Python, Node.js hoặc Java.

- **Xác định tài nguyên**: Khai báo tài nguyên của ứng dụng phi máy chủ của bạn, bao gồm các hàm Lambda, API API Gateway, bảng DynamoDB và các dịch vụ AWS khác, trong mẫu ** SAM**. Tệp YAML này cung cấp cú pháp đơn giản hóa để xác định tài nguyên so với AWS CloudFormation.

- **Xây dựng ứng dụng**: Chạy `sam build` trong thư mục dự án của bạn. Lệnh này xử lý mẫu SAM và mã hàm Lambda, đóng gói chúng cùng với mọi phần phụ thuộc vào một gói có thể triển khai.

- **Triển khai ứng dụng**: Sử dụng `sam deploy` để triển khai ứng dụng. SAM CLI tải ứng dụng của bạn lên **S3**, tạo ** CloudFormation Thay đổi Set** và áp dụng nó để tạo hoặc cập nhật ngăn xếp cần thiết dựa trên các tài nguyên được chỉ định trong mẫu SAM của bạn.

## Lợi ích chính của AWS SAM

- **Thử nghiệm cục bộ**: SAM cho phép các nhà phát triển thử nghiệm cục bộ các chức năng Lambda của họ trước khi triển khai. Với lệnh `sam local invoke`, SAM CLI tạo vùng chứa Docker mô phỏng môi trường thực thi AWS Lambda, đảm bảo chức năng của bạn hoạt động như mong đợi trước khi triển khai.

- Kiểm tra **Local API Gateway**: Bạn có thể kiểm tra cục bộ các endpoint API Gateway bằng lệnh `sam local start-api`. Lệnh này chạy phiên bản cục bộ của API Gateway, cho phép bạn tương tác với các chức năng Lambda của mình như thể chúng đã được triển khai.

- **Phát triển nhanh hơn với `sam sync`**: Tính năng **`sam sync`** mới của SAM giúp tăng tốc quá trình phát triển bằng cách đồng bộ hóa các thay đổi mã cục bộ với môi trường đám mây mà không cần kích hoạt chu kỳ triển khai đầy đủ. Không giống như các công cụ khác, **`sam sync`** cập nhật trực tiếp các chức năng Lambda của bạn, bỏ qua CloudFormation và chỉ đồng bộ hóa các thay đổi mã, giúp giảm độ trễ và tăng tốc độ lặp lại.

## Công cụ gỡ lỗi và phát triển

- **SAM CLI Gỡ lỗi**: AWS SAM CLI cung cấp các công cụ để gỡ lỗi cục bộ các chức năng Lambda. Bằng cách mô phỏng môi trường thời gian chạy Lambda trên máy cục bộ của bạn, nó cho phép các nhà phát triển khắc phục sự cố trước khi triển khai.

- **Gỡ lỗi từng bước**: Sử dụng ** AWS Bộ công cụ** (có sẵn cho các IDE như ** Visual Studio Code, PyCharm, IntelliJ,** và ** AWS Cloud9**), các nhà phát triển có thể thực hiện các bước của họ mã trong khi thực thi, đặt điểm ngắt và kiểm tra các biến, giúp việc gỡ lỗi trở nên dễ dàng hơn.

- **IDE được hỗ trợ**: Bộ công cụ AWS dành cho ** Visual Studio Code**, ** JetBrains**, ** PyCharm** và ** IntelliJ** cho phép xây dựng, thử nghiệm, gỡ lỗi, triển khai và gọi các hàm Lambda trực tiếp trong IDE của bạn. Những tích hợp này giúp việc phát triển ứng dụng serverless trở nên hiệu quả hơn và dễ quản lý hơn.

## So sánh

| Tính năng                        | AWS SAM                                      | AWS CDK                                      | AWS CloudFormation                              |
|--------------------------------|----------------------------------------------|----------------------------------------------|------------------------------------------------|
| **AMức độ trừu tượng**          | Tính trừu tượng cấp cao cho các ứng dụng serverless.  | Mô hình lập trình cấp cao sử dụng ngôn ngữ | Cơ sở hạ tầng cấp thấp dưới dạng mã (IaC)        |
| **Khu vực tập trung**                 | Các ứng dụng serverless (Lambda, API Gateway, v.v.) | Cơ sở hạ tầng đa năng, hỗ trợ tất cả các dịch vụ AWS | Cơ sở hạ tầng đa năng, hỗ trợ tất cả các dịch vụ AWS |
| **Cú pháp/Ngôn ngữ**            | YAML (CloudFormation đơn giản hóa)             | Ngôn ngữ lập trình (TypeScript, Python, Java, v.v.) | YAML hoặc JSON (mẫu CloudFormation)         |
| **Quy trình triển khai**         | `sam build` để xử lý mã và chuẩn bị triển khai, `sam deploy` để triển khai | `cdk synth` tạo CloudFormation, `cdk deploy` để triển khai | Viết và triển khai các mẫu YAML/JSON theo cách thủ công |
| **Phát triển & thử nghiệm cục bộ**| `sam local invoke` để thử nghiệm Lambda cục bộ trong vùng chứa Docker | Không có hỗ trợ thử nghiệm cục bộ tích hợp nhưng tích hợp với các công cụ khác | Không có thử nghiệm cục bộ tích hợp; yêu cầu triển khai tới AWS |
| **Tính linh hoạt**                | Giới hạn ở các trường hợp sử dụng serverless              | Tính linh hoạt cao, hỗ trợ mọi tài nguyên AWS   | Hoàn toàn linh hoạt, hỗ trợ tất cả tài nguyên AWS     |
| **Đường cong học tập**             | Dễ dàng cho các ứng dụng serverless, cú pháp đơn giản hóa  | Dốc hơn, yêu cầu kiến thức lập trình       | Dốc nhất, yêu cầu hiểu biết về YAML/JSON và tất cả tài nguyên AWS |
| **Cấu hình**              | Cấu hình YAML được đơn giản hóa                | Cấu hình dựa trên mã với các tính năng lập trình (vòng lặp, điều kiện) | Cấu hình YAML/JSON chi tiết                |
| **Trường hợp sử dụng**                   | Tốt nhất cho workload serverless (Lambda, API Gateway, DynamoDB) | Tốt nhất cho cơ sở hạ tầng phức tạp, linh hoạt và năng động | Tốt nhất cho mọi cơ sở hạ tầng AWS, bao gồm cả các thiết lập phức tạp |
| **Thử nghiệm cục bộ**              | Có, với `sam local invoke`                 | Hạn chế, yêu cầu các công cụ bên ngoài             | Không có hỗ trợ tích hợp cho thử nghiệm cục bộ          |
| **Phiên bản và cập nhật**     | Hỗ trợ phiên bản tài nguyên serverless  | Cho phép dễ dàng tạo phiên bản và tái sử dụng tài nguyên | Hỗ trợ tạo phiên bản thông qua ngăn xếp CloudFormation |
| **Dễ sử dụng**                | Đơn giản hóa, đặc biệt dành cho các ứng dụng serverless | Linh hoạt hơn, đòi hỏi kỹ năng mã hóa         | Chi tiết nhưng đòi hỏi nhiều nỗ lực và hiểu biết hơn |
