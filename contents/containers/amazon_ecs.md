# Amazon Elastic Container Service (Amazon ECS)

## Note ôn thi DEA-C01

- **Task definition** khai báo image, CPU/RAM, mạng và quyền. **Task** là một lần chạy; **service** duy trì số task mong muốn. Chọn Fargate để bỏ quản lý host, EC2 khi cần kiểm soát máy chủ.
- **Execution role** để ECS agent pull image, ghi log hoặc lấy secret gắn trong task definition. **Task role** để mã trong container tự gọi S3, DynamoDB hoặc API AWS khác.
- **Tự kiểm tra.** Container chạy được nhưng mã trong app bị S3 AccessDenied? Kiểm tra task role và policy của bucket/KMS. Nếu không pull được image thì xem execution role, mạng và thông báo stopped task.

[Amazon ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html) · [IAM roles](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security-iam-roles.html)

---

Amazon Elastic Container Service (ECS) là dịch vụ điều phối vùng chứa được quản lý hoàn toàn do AWS cung cấp. Nó cho phép người dùng chạy và mở rộng quy mô các vùng chứa Docker trên một cụm phiên bản EC2 được quản lý hoặc trong mô hình serverless bằng cách sử dụng AWS Fargate. ECS tích hợp hoàn hảo với các dịch vụ AWS khác, cung cấp giải pháp mạnh mẽ để triển khai và quản lý các ứng dụng được đóng gói.

## Cụm ECS

Cụm ECS là một nhóm tài nguyên hợp lý, chẳng hạn như các phiên bản EC2 hoặc các tác vụ Fargate, có thể được sử dụng để chạy các tác vụ và dịch vụ ECS. Mỗi cụm có thể chứa nhiều phiên bản EC2 hoặc tác vụ Fargate và tất cả tài nguyên trong một cụm có thể giao tiếp với nhau một cách an toàn trong cùng một VPC.

- **EC2 Cụm:** Nếu sử dụng loại khởi chạy EC2, các tác vụ ECS sẽ chạy trên các phiên bản EC2 mà bạn cung cấp và quản lý.
- **Fargate Cụm:** Nếu sử dụng loại khởi chạy Fargate, các tác vụ được quản lý hoàn toàn bởi AWS mà không cần phiên bản EC2.

## Định nghĩa nhiệm vụ

Định nghĩa tác vụ là một bản thiết kế mô tả các vùng chứa sẽ được sử dụng trong tác vụ ECS. Nó xác định các cài đặt khác nhau như:

- Hình ảnh vùng chứa (ví dụ: hình ảnh Docker)
- Yêu cầu về CPU và bộ nhớ
- Ánh xạ cổng cho mạng container
- Biến môi trường và bí mật
- Cấu hình nhật ký (ví dụ: gửi nhật ký tới CloudWatch)
- Các tập cần gắn (ví dụ: các tập EFS)

Cần có định nghĩa tác vụ để khởi chạy vùng chứa và bạn có thể tạo nhiều bản sửa đổi của định nghĩa tác vụ để cập nhật cấu hình vùng chứa theo thời gian.

## Nhiệm vụ ECS

Nhiệm vụ ECS là đơn vị công việc cơ bản trong ECS. Một tác vụ đại diện cho một hoặc nhiều vùng chứa Docker chạy trên cụm ECS. Nhiệm vụ được khởi tạo từ định nghĩa nhiệm vụ và chạy trên phiên bản EC2 hoặc Fargate.

- Vòng đời của **ZTask:** Các tác vụ ECS có thể được bắt đầu, dừng và quản lý thông qua dịch vụ ECS. Tác vụ có thể chạy trên phiên bản EC2 hoặc trong môi trường serverless bằng Fargate.
- **Z Vị trí nhiệm vụ:** ECS đặt nhiệm vụ trên các phiên bản dựa trên yêu cầu tài nguyên đã xác định (CPU, bộ nhớ), vùng khả dụng và chiến lược sắp xếp nhiệm vụ (ví dụ: đóng gói, phân bổ, v.v.).

## Amazon ECS – Loại phóng EC2

- **Khởi chạy bộ chứa Docker trên AWS:** Loại khởi chạy EC2 lý tưởng cho người dùng cần chạy các ứng dụng được chứa trong bộ chứa trên một cụm phiên bản Amazon EC2. Bạn chịu trách nhiệm cung cấp và duy trì các phiên bản EC2, cung cấp toàn quyền kiểm soát cơ sở hạ tầng cơ bản.
- Tác nhân **ECS trên EC2 Phiên bản:** Mỗi phiên bản EC2 trong cụm ECS phải chạy Tác nhân ECS. Tác nhân này đăng ký phiên bản với dịch vụ ECS, cho phép ECS lên lịch và quản lý các tác vụ trên phiên bản đó.
- **Auto Scaling ECS Cụm:** ECS tích hợp với các nhóm EC2 Auto Scaling để cho phép cụm ECS mở rộng quy mô linh hoạt dựa trên việc sử dụng tài nguyên như CPU hoặc bộ nhớ. Điều này đảm bảo rằng cụm có thể đáp ứng các workload khác nhau trong khi tối ưu hóa việc phân bổ tài nguyên.
- **Quản lý cơ sở hạ tầng thủ công:** Với loại khởi chạy EC2, bạn có toàn quyền kiểm soát cơ sở hạ tầng và phải quản lý các bản vá bảo mật, bảo trì và mở rộng quy mô cho các phiên bản EC2. Điều này mang lại sự linh hoạt nhưng đòi hỏi nhiều chi phí hoạt động hơn.

## Amazon ECS – Loại phóng Fargate

- **Quản lý vùng chứa không máy chủ:** Kiểu khởi chạy Fargate loại bỏ nhu cầu quản lý hoàn toàn các phiên bản EC2. Với Fargate, bạn chỉ cần xác định định nghĩa tác vụ, bao gồm thông số kỹ thuật của CPU và bộ nhớ, AWS sẽ xử lý phần còn lại. Điều này cho phép vận hành hoàn toàn không cần máy chủ, loại bỏ sự phức tạp trong quản lý cơ sở hạ tầng.
- **ZZ** Fargate cho phép người dùng mở rộng quy mô các ứng dụng được chứa trong bộ chứa bằng cách điều chỉnh số lượng tác vụ đang chạy trong dịch vụ ECS của họ. Nó loại bỏ nhu cầu cung cấp phiên bản thủ công, khiến nó trở nên lý tưởng cho workload động đòi hỏi sự linh hoạt mà không cần can thiệp thủ công.
- **Pay-as-You-Go:** Fargate tính phí dựa trên tài nguyên (CPU và bộ nhớ) mà tác vụ của bạn sử dụng trong quá trình thực thi. Mô hình này cho phép bạn chỉ trả tiền cho các tài nguyên điện toán cần thiết cho vùng chứa của mình, đảm bảo hiệu quả chi phí cho workload có thể thay đổi.

## IAM Vai trò cho ECS

- instance profile **EC2 (Chỉ loại khởi chạy EC2):** Mỗi phiên bản EC2 trong cụm ECS yêu cầu một instance profile EC2 liên kết. Cấu hình này cho phép tác nhân ECS tương tác với các dịch vụ AWS thay mặt cho phiên bản, chẳng hạn như lấy hình ảnh Docker từ Amazon ECR, đẩy nhật ký đến CloudWatch và truy xuất thông tin nhạy cảm từ các dịch vụ như Secrets Manager hoặc SSM Parameter Store.
- **ECS Vai trò nhiệm vụ:** Mỗi nhiệm vụ ECS có thể có một vai trò IAM được gán riêng cho nó, được gọi là vai trò nhiệm vụ ECS. Vai trò này cho phép tác vụ truy cập các tài nguyên AWS như S3, DynamoDB và các dịch vụ khác cần thiết cho hoạt động của nó. Mỗi dịch vụ ECS có thể xác định các vai trò khác nhau cho các tác vụ khác nhau, cung cấp khả năng kiểm soát truy cập chi tiết.

## Amazon ECS – Tích hợp cân bằng tải

- **Bộ cân bằng tải ứng dụng (ALB):** ALB là bộ cân bằng tải được sử dụng phổ biến nhất với ECS. Nó hỗ trợ các tính năng định tuyến nâng cao như định tuyến dựa trên máy chủ, định tuyến dựa trên đường dẫn và hỗ trợ WebSocket, khiến nó trở thành lựa chọn linh hoạt cho hầu hết các workload ECS. ALB tự động phân phối lưu lượng truy cập đến trên các tác vụ trong dịch vụ ECS của bạn, cải thiện khả năng chịu lỗi và khả năng mở rộng.
- **Network Load Balancer (NLB):** NLB được sử dụng cho các ứng dụng có thông lượng cao, độ trễ thấp yêu cầu hiệu năng ở lớp mạng. Đó là lý tưởng cho các trường hợp sử dụng yêu cầu workload hiệu suất cao, bao gồm cả những trường hợp xử lý hàng triệu yêu cầu mỗi giây. NLB có thể được ghép nối với AWS PrivateLink để truy cập an toàn các dịch vụ ECS từ bên trong VPC.
- **Cân bằng tải cổ điển (CLB):** Mặc dù Cân bằng tải cổ điển vẫn được hỗ trợ nhưng nó không được khuyến nghị cho các trường hợp sử dụng hiện đại. CLB thiếu nhiều tính năng nâng cao do ALB và NLB cung cấp, chẳng hạn như khả năng xử lý các ứng dụng được đóng gói chạy trên Fargate.

## Amazon ECS – Khối dữ liệu (Tích hợp Amazon EFS)

- **Mounting Hệ thống tệp EFS:** Amazon ECS cho phép bạn gắn hệ thống tệp Amazon EFS vào các tác vụ ECS, cung cấp bộ lưu trữ liên tục được chia sẻ trên nhiều vùng sẵn sàng (AZ). Sự tích hợp này hoạt động cho cả hai loại khởi chạy EC2 và Fargate, cho phép lưu trữ tệp phân tán, có thể mở rộng cho các ứng dụng được đóng gói.
- **Fargate + EFS = Lưu trữ serverless:** Kết hợp Fargate với EFS cung cấp giải pháp hoàn toàn serverless cho các ứng dụng được đóng gói yêu cầu lưu trữ liên tục. Điều này cho phép các tác vụ ECS tương tác với hệ thống tệp được chia sẻ, trong khi tính chất serverless của Fargate đảm bảo khả năng mở rộng và giảm chi phí hoạt động.
- **Các trường hợp sử dụng cho EFS trong ECS:** EFS đặc biệt hữu ích cho các ứng dụng yêu cầu bộ lưu trữ chia sẻ nhiều AZ, chẳng hạn như hệ thống quản lý nội dung, quy trình xử lý phương tiện và quy trình phân tích dữ liệu. Nó hỗ trợ các ứng dụng yêu cầu khóa tệp và tương tác trực tiếp với hệ thống tệp.
- **Lưu ý quan trọng:** Mặc dù Amazon EFS cung cấp bộ lưu trữ liên tục cho workload được đóng gói, Amazon S3 không thể được gắn dưới dạng hệ thống tệp trong các tác vụ ECS. S3 là một dịch vụ lưu trữ đối tượng và mặc dù nó rất tuyệt vời để lưu trữ lượng lớn dữ liệu phi cấu trúc nhưng nó không cung cấp các khả năng của hệ thống tệp mà một số ứng dụng yêu cầu.

## Tự động mở rộng (Auto Scaling)

Việc triển khai cụm ECS với các nhóm Auto Scaling và tạo chính sách mở rộng quy mô dựa trên việc sử dụng tài nguyên (như số liệu dự trữ CPU và bộ nhớ) sẽ đảm bảo rằng ứng dụng có thể mở rộng quy mô linh hoạt để đáp ứng với việc thay đổi workload, duy trì thông lượng và hiệu suất cao.

## Thông tin chi tiết về vùng chứa Amazon CloudWatch

- **Giám sát và khả năng quan sát:** CloudWatch Thông tin chi tiết về vùng chứa là một tính năng của Amazon CloudWatch cung cấp khả năng giám sát và khắc phục sự cố theo thời gian thực cho các ứng dụng được chứa trong vùng chứa chạy trên các cụm ECS, EKS và Kubernetes. Nó thu thập số liệu, nhật ký và dấu vết từ các tác vụ và cụm ECS, cung cấp khả năng hiển thị toàn diện trong các môi trường được chứa trong vùng chứa.
- **Bảng thông tin tự động:** Container Insights tự động tạo các bảng thông tin được định cấu hình sẵn hiển thị các số liệu quan trọng như mức sử dụng CPU, mức sử dụng bộ nhớ và trạng thái tác vụ. Những bảng thông tin này có thể được tùy chỉnh để giám sát các chỉ số hiệu suất chính (KPI) khác có liên quan đến workload của bạn.
- **Thu thập và phân tích nhật ký:** ECS tích hợp với CloudWatch Logs, cho phép bạn ghi lại nhật ký từ vùng chứa, tác vụ ECS và dịch vụ ECS. Việc tích hợp này giúp đơn giản hóa việc quản lý nhật ký, cho phép bạn xem nhật ký ở một vị trí tập trung và khắc phục sự cố một cách nhanh chóng.
- **ACảnh báo và thông báo:** CloudWatch Container Insights hỗ trợ tạo cảnh báo tùy chỉnh dựa trên số liệu ECS. Bạn có thể thiết lập cảnh báo để thông báo cho bạn khi vùng chứa hết bộ nhớ hoặc khi tác vụ không thành công, đảm bảo bạn có thể phản hồi nhanh chóng với các sự cố tiềm ẩn trước khi chúng ảnh hưởng đến workload sản xuất.

## Khắc phục sự cố các tác vụ và nhóm ECS

- **DChẩn đoán lỗi tác vụ:** Khi tác vụ hoặc vùng chứa không chạy như mong đợi, Chỉ số CloudWatch Logs và CloudWatch có thể cung cấp thông tin chuyên sâu có giá trị về vấn đề này. Bạn có thể sử dụng nhật ký để gỡ lỗi hành vi của vùng chứa và Số liệu CloudWatch có thể cho biết liệu lỗi có phải do cạn kiệt tài nguyên hay không (ví dụ: giới hạn CPU hoặc bộ nhớ).
- **Xem lại nhật ký:** Xem lại nhật ký từ các tác vụ ECS và Tác nhân ECS là rất quan trọng để hiểu lý do tại sao một tác vụ không thành công. Những nhật ký này có thể cung cấp thông báo lỗi, dấu vết ngăn xếp và thông tin chi tiết về việc cung cấp tài nguyên, có thể giúp giải quyết các sự cố cấu hình hoặc lỗi ứng dụng.
- **Các vấn đề về nút và cơ sở hạ tầng:** Trong trường hợp các tác vụ không thành công trên một phiên bản hoặc nút EC2 cụ thể, việc xem xét nhật ký và số liệu của nút có thể phát hiện ra các vấn đề liên quan đến cơ sở hạ tầng. Các hạn chế về tài nguyên như không đủ bộ nhớ, CPU hoặc dung lượng ổ đĩa trên phiên bản EC2 cũng có thể gây ra lỗi tác vụ. Việc đảm bảo rằng các phiên bản EC2 của bạn có kích thước chính xác cho workload là điều cần thiết để duy trì việc thực thi tác vụ ổn định.

## Tích hợp ECS với các dịch vụ AWS khác

- Tích hợp **AWS Step Functions:** ECS có thể được tích hợp với AWS Step Functions để điều phối quy trình làm việc nhiều bước và kiến trúc ứng dụng phức tạp. Step Functions cho phép bạn xác định một máy trạng thái có thể kích hoạt các tác vụ ECS ở các giai đoạn khác nhau của quy trình làm việc, giúp bạn xây dựng tính năng tự động hóa từ đầu đến cuối để xử lý hàng loạt, đường dẫn dữ liệu và ứng dụng vi dịch vụ.
- **Amazon S3 cho dữ liệu đầu vào và đầu ra:** ECS có thể tương tác với Amazon S3 để lưu trữ dữ liệu. Ví dụ: tác vụ ECS có thể đọc dữ liệu đầu vào từ S3, xử lý dữ liệu đó và sau đó ghi kết quả trở lại S3. Đây là mẫu phổ biến cho các ứng dụng xử lý và phân tích dữ liệu.
- **Amazon RDS và DynamoDB để truy cập cơ sở dữ liệu:** ECS tích hợp với cơ sở dữ liệu quan hệ như cơ sở dữ liệu Amazon RDS và NoSQL như DynamoDB, cho phép các ứng dụng được chứa trong bộ chứa đọc và ghi vào cơ sở dữ liệu. Điều này rất cần thiết cho các ứng dụng có trạng thái yêu cầu lưu trữ dữ liệu liên tục.
