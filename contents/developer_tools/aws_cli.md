# AWS CLI

## Note ôn thi DEA-C01

- **Chọn AWS CLI** cho lệnh shell và tự động hóa gọi API AWS, chẳng hạn `aws s3 sync` hoặc `aws glue start-job-run`. Kiểm tra profile, Region và danh tính bằng `aws sts get-caller-identity` trước khi chạy khác môi trường.
- **Chú ý**: `sync` sao chép file thay đổi theo tiêu chí của CLI; `--delete` xóa file đích không còn ở nguồn. Dùng `--dryrun` để xem thao tác dự kiến.
- **Tự kiểm tra.** Script chạy đúng trên máy cá nhân nhưng lỗi quyền ở EC2? Kiểm tra EC2 instance profile và credential provider thực tế thay vì chép access key vào instance.

[AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html)

---

Giao diện dòng lệnh **AWS (CLI)** là một công cụ cho phép bạn tương tác với các dịch vụ AWS bằng cách sử dụng các lệnh trực tiếp trong shell dòng lệnh của bạn. Nó cung cấp quyền truy cập trực tiếp vào các API công khai của dịch vụ AWS, khiến nó trở thành một công cụ mạnh mẽ để quản lý và tự động hóa các tài nguyên AWS. AWS CLI thường được sử dụng để viết kịch bản và tự động hóa các tác vụ lặp đi lặp lại cũng như để quản lý tài nguyên trên quy mô lớn.

- **Nguồn mở**: AWS CLI là nguồn mở và có thể tìm thấy trên [GitHub](https://github.com/aws/aws-cli).
- **Direct API Access**: Nó tương tác trực tiếp với API công khai của dịch vụ AWS, cho phép bạn thực hiện các hành động như tạo, quản lý và xóa tài nguyên.
- **Giải pháp thay thế dòng lệnh**: AWS CLI là giải pháp thay thế thuận tiện cho Bảng điều khiển quản lý AWS, đặc biệt dành cho những người thích giao diện dòng lệnh hoặc cần tự động hóa.
- **Automation & Scripting**: Bạn có thể phát triển các tập lệnh để tự động hóa các tác vụ như khởi chạy phiên bản EC2, quản lý bucket S3 hoặc định cấu hình vai trò IAM.
- **SSH Access**: AWS CLI cũng hỗ trợ chức năng SSH để truy cập từ xa an toàn vào các phiên bản EC2 của bạn. Nó cho phép bạn kết nối và quản lý các phiên bản trực tiếp từ dòng lệnh, điều này đặc biệt hữu ích cho việc quản lý hoặc khắc phục sự cố phiên bản.

Nhìn chung, AWS CLI là một công cụ mạnh mẽ để quản lý, tự động hóa và giám sát tài nguyên AWS trong các môi trường mà GUI có thể không lý tưởng.
