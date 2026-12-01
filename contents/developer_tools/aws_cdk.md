# Bộ công cụ phát triển đám mây AWS (CDK)

## Note ôn thi DEA-C01

- **Chọn CDK** khi muốn viết IaC bằng TypeScript, Python hoặc ngôn ngữ hỗ trợ. Constructs mô tả tài nguyên; `cdk synth` tạo CloudFormation template; `cdk deploy` triển khai stack.
- **Phân biệt**: SAM thuận tiện cho template serverless ngắn. CDK thuận tiện khi cần tái sử dụng cấu trúc hạ tầng qua code, ví dụ một construct cho nhiều pipeline.
- **Tự kiểm tra.** Tạo cùng mẫu Glue, S3 và IAM cho dev/staging/prod với tham số khác nhau? CDK có thể synthesize stack cho từng môi trường.

[AWS CDK](https://docs.aws.amazon.com/cdk/v2/guide/home.html)

---

Bộ công cụ phát triển đám mây **AWS (CDK)** là một khung mạnh mẽ để xác định cơ sở hạ tầng đám mây bằng ngôn ngữ lập trình cấp cao, cho phép các nhà phát triển sử dụng các ngôn ngữ lập trình quen thuộc để lập mô hình và cung cấp tài nguyên AWS. Nó tóm tắt sự phức tạp của việc quản lý cơ sở hạ tầng AWS bằng cách cung cấp các cấu trúc, là các thành phần cấp cao có thể được sử dụng để tạo tài nguyên AWS.

- **Ngôn ngữ lập trình**: AWS CDK hỗ trợ nhiều ngôn ngữ như JavaScript, TypeScript, Python, Java và.NET, giúp các nhà phát triển từ nhiều nền tảng khác nhau có thể truy cập được.
- **Constructs**: Trong CDK, các khối xây dựng cho cơ sở hạ tầng của bạn được gọi là cấu trúc. Đây là các thành phần được định cấu hình sẵn đại diện cho tài nguyên AWS và bạn có thể dễ dàng sử dụng cũng như tùy chỉnh chúng trong mã của mình.
- **CloudFormation Integration**: Mặc dù mã CDK được viết bằng ngôn ngữ cấp cao nhưng nó được “biên dịch” thành mẫu ** CloudFormation cơ bản** (ở định dạng JSON hoặc YAML). Điều này cho phép người dùng tận dụng các tính năng mạnh mẽ của CloudFormation để cung cấp và quản lý tài nguyên AWS.
- **Cùng nhau mã cơ sở hạ tầng và ứng dụng**: Một trong những tính năng nổi bật của CDK là nó cho phép bạn triển khai cả mã thời gian chạy ứng dụng và cơ sở hạ tầng cùng nhau. Điều này khiến nó trở nên lý tưởng cho các chức năng ** Lambda** và ** Docker container** chạy trong các dịch vụ như ** ECS** và ** EKS**.
- **Flexibility**: CDK cực kỳ linh hoạt, hỗ trợ tất cả các dịch vụ AWS, từ phiên bản EC2 đến tài nguyên serverless và cho phép bạn lập mô hình mọi thứ bằng mã.

CDK là một công cụ tuyệt vời dành cho các nhà phát triển đã quen với việc viết mã và muốn quản lý tài nguyên AWS của họ giống như cách họ viết mã ứng dụng. Nó cho phép phát triển, lặp lại và triển khai cơ sở hạ tầng đám mây nhanh chóng với tính linh hoạt và khả năng kiểm soát cao hơn nhiều so với các mẫu khai báo truyền thống.

## So sánh AWS CDK và SAM

| Tính năng                       | **AWS CDK**                                     | ** AWS SAM**                                  |
|-------------------------------|-------------------------------------------------|----------------------------------------------|
| **Tiêu điểm**                      | Triển khai cơ sở hạ tầng đám mây đa năng | Các ứng dụng serverless, đặc biệt là Lambda  |
| **Ngôn ngữ được hỗ trợ**        | JavaScript, TypeScript, Python, Java,.NET      | JSON/YAML (Mẫu khai báo)            |
| **AMức độ trừu tượng**          | Cấu trúc cấp cao, hướng đối tượng          | Khai báo, đơn giản hóa Lambda & API Gateway |
| **Tính linh hoạt**                | Hỗ trợ tất cả các dịch vụ AWS                       | Tập trung vào Lambda, API Gateway, DynamoDB    |
| **Mô hình triển khai**           | Cơ sở hạ tầng và mã ứng dụng cùng nhau    | Khai báo, giới hạn ở các thành phần serverless cụ thể |
| Tích hợp **CloudFormation** | Tạo mẫu CloudFormation              | Tận dụng CloudFormation nguyên bản            |
| **Dễ sử dụng**                | Yêu cầu kỹ năng lập trình để thiết lập           | Bắt đầu dễ dàng hơn, đặc biệt là đối với Lambda  |
| **Trường hợp sử dụng**                   | Cơ sở hạ tầng toàn diện (bao gồm Lambda, ECS, EKS, v.v.) | Lý tưởng để thiết lập Lambda serverless nhanh chóng    |

Tóm lại, **AWS CDK** là một khung linh hoạt có thể được sử dụng cho bất kỳ loại dịch vụ AWS nào, cung cấp cho các nhà phát triển khả năng sử dụng các ngôn ngữ lập trình quen thuộc để quản lý cơ sở hạ tầng, trong khi ** AWS SAM** là một công cụ khai báo, chuyên biệt hơn, tập trung vào việc đơn giản hóa việc triển khai các ứng dụng serverless như các chức năng AWS Lambda.
