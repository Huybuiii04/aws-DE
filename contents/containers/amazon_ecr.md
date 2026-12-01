# Amazon Elastic Container Registry (Amazon ECR)

## Note ôn thi DEA-C01

- **ECR lưu và phân phối image** dùng bởi ECS, EKS hoặc Batch. Pipeline build image, gắn tag hoặc digest, rồi push lên repository. ECS/EKS chịu trách nhiệm chạy container.
- **Vận hành**: cấp quyền IAM cho push/pull, dùng scanning để phát hiện lỗ hổng, lifecycle policy để dọn image cũ và dùng digest/tag bất biến cho triển khai tái lập.
- **Tự kiểm tra.** Job Batch phải chạy đúng image đã kiểm thử dù tag có thể đổi? Tham chiếu image digest trong job definition.

[Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)

---

Amazon Elastic Container Registry (ECR) là sổ đăng ký hình ảnh vùng chứa được quản lý hoàn toàn giúp dễ dàng lưu trữ, quản lý và triển khai hình ảnh vùng chứa Docker trên AWS. ECR tích hợp hoàn hảo với các dịch vụ AWS khác như Amazon ECS và Amazon EKS, đơn giản hóa việc quản lý các ứng dụng trong vùng chứa của bạn.

## Tính năng chính

### Lưu trữ và quản lý hình ảnh Docker trên AWS

  Amazon ECR cung cấp giải pháp an toàn và có thể mở rộng để lưu trữ hình ảnh vùng chứa Docker của bạn. Nó cho phép các nhà phát triển dễ dàng đẩy, kéo và quản lý hình ảnh chỉ bằng vài cú nhấp chuột, giúp làm việc với các ứng dụng được đóng gói trong hệ sinh thái AWS trở nên đơn giản hơn.

### Kho lưu trữ riêng tư và công cộng

  ECR cho phép bạn tạo cả kho lưu trữ riêng tư và công khai. Các kho lưu trữ riêng tư được bảo mật hoàn toàn và chỉ những người dùng AWS được ủy quyền mới có thể truy cập được, trong khi các kho lưu trữ công cộng, chẳng hạn như [Amazon ECR Public Gallery](https://gallery.ecr.aws), cho phép bạn chia sẻ hình ảnh vùng chứa với cộng đồng rộng lớn hơn. Tính linh hoạt này cho phép bạn quản lý cả hình ảnh bên trong và bên ngoài một cách dễ dàng.

### Tích hợp đầy đủ với ECS và EKS

  ECR được tích hợp sâu với Amazon Elastic Container Service (ECS) và Amazon Elastic Kubernetes Service (EKS), cho phép bạn dễ dàng triển khai hình ảnh vùng chứa cho các dịch vụ này mà không cần xử lý thủ công việc lưu trữ hoặc truy cập hình ảnh vùng chứa. ECR hoạt động liền mạch với ECS Định nghĩa tác vụ và EKS Pod để hợp lý hóa việc điều phối vùng chứa.

### Được hỗ trợ bởi Amazon S3

  ECR lưu trữ hình ảnh vùng chứa trong Amazon S3, mang lại độ bền và tính khả dụng cao. Cơ sở hạ tầng cơ bản đảm bảo rằng hình ảnh của bạn có tính khả dụng cao và có khả năng chịu lỗi cao, cung cấp giải pháp lưu trữ an toàn và có thể mở rộng cho các ứng dụng được đóng gói.

### Kiểm soát truy cập thông qua IAM

  Quyền truy cập vào kho lưu trữ Amazon ECR được quản lý thông qua AWS Identity and Access Management (IAM). Bạn có thể xác định các quyền chi tiết để kiểm soát ai có thể đẩy, kéo hoặc quản lý hình ảnh trong kho lưu trữ của bạn. Điều này đảm bảo rằng chỉ những người dùng và dịch vụ phù hợp mới có thể truy cập được hình ảnh vùng chứa nhạy cảm.

### Quét lỗ hổng

  ECR hỗ trợ quét lỗ hổng hình ảnh để giúp xác định các vấn đề bảo mật trong hình ảnh vùng chứa của bạn. Bằng cách quét các lỗ hổng đã biết, nó cho phép bạn cải thiện trạng thái bảo mật của các ứng dụng được chứa trong bộ chứa của mình, đảm bảo rằng mọi rủi ro tiềm ẩn đều được phát hiện sớm trong quá trình phát triển hoặc triển khai.

### Phiên bản hình ảnh và thẻ

  ECR cung cấp hỗ trợ cho việc gắn thẻ và tạo phiên bản hình ảnh. Bạn có thể gắn thẻ các phiên bản khác nhau của cùng một hình ảnh và dễ dàng quản lý cũng như tham khảo các phiên bản này khi triển khai lên ECS hoặc EKS. Điều này cho phép khả năng kiểm soát phiên bản và khôi phục tốt hơn cho các ứng dụng được chứa.

### Chính sách vòng đời hình ảnh

  ECR cung cấp các chính sách vòng đời hình ảnh cho phép bạn tự động quản lý vòng đời của hình ảnh vùng chứa trong kho lưu trữ. Bạn có thể xác định quy tắc để tự động xóa hoặc lưu trữ hình ảnh cũ, không sử dụng dựa trên thẻ, độ tuổi hoặc các tiêu chí khác. Điều này giúp tối ưu hóa chi phí lưu trữ và duy trì kho lưu trữ hình ảnh sạch sẽ, có tổ chức.
