# AWS CodeBuild

## Note ôn thi DEA-C01

- **Chọn CodeBuild** cho bước cài dependency, chạy test, build package/container và ghi artifact. `buildspec.yml` khai báo phases, commands và artifacts; IAM service role giới hạn quyền build.
- **Tự kiểm tra.** Sau khi commit ETL, cần chạy unit test và tạo image đẩy vào ECR? Dùng CodeBuild với buildspec và quyền push ECR, gọi từ CodePipeline nếu cần nhiều stage.

[AWS CodeBuild](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html)

---

AWS **CodeBuild** là dịch vụ xây dựng serverless, được quản lý hoàn toàn, biên dịch mã nguồn, chạy thử nghiệm và tạo ra các gói sẵn sàng triển khai. Nó tích hợp hoàn hảo với các dịch vụ AWS khác, chẳng hạn như CodePipeline và CodeDeploy, khiến nó trở thành một thành phần thiết yếu để xây dựng quy trình CI/CD mạnh mẽ.

## Tính năng chính

- **Được quản lý hoàn toàn và có thể mở rộng**: CodeBuild tự động thay đổi quy mô để đáp ứng yêu cầu xây dựng của bạn mà không cần quản lý cơ sở hạ tầng.
- **Secure và trả tiền theo nhu cầu sử dụng**: Bạn chỉ trả tiền cho thời gian xây dựng mà bạn sử dụng và các bản dựng được cách ly để bảo mật.
- **Buildspec File**: CodeBuild sử dụng tệp `buildspec.yml` để xác định các lệnh xây dựng, biến môi trường và môi trường thời gian chạy cho bản dựng của bạn, cho phép cấu hình bản dựng có khả năng tùy chỉnh cao.
- **Tích hợp với AWS Services**: Hoạt động liền mạch với CodeCommit, CodePipeline, CodeDeploy và các dịch vụ AWS khác để tự động hóa toàn bộ quá trình xây dựng và triển khai.

## Trường hợp sử dụng

- **Quy trình xây dựng tự động**: Tự động biên dịch mã nguồn, chạy thử nghiệm đơn vị và chuẩn bị ứng dụng để triển khai.
- **Môi trường xây dựng có thể tùy chỉnh**: Thông qua `buildspec.yml`, các nhà phát triển có thể định cấu hình môi trường xây dựng cho các yêu cầu tài nguyên khác nhau, chẳng hạn như các tài nguyên điện toán khác nhau cho các bản dựng chuyên sâu.
