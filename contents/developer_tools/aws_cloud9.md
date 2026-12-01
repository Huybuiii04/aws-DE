# AWS Cloud9

## Note ôn thi DEA-C01

- **Cloud9 là IDE trên trình duyệt** với terminal và công cụ phát triển AWS. Nhận diện theo từ khóa browser IDE, sửa code chung và kết nối môi trường thực thi.
- **Phạm vi**: IDE hỗ trợ viết/debug code. Hạ tầng chạy job thực tế có thể là Lambda, Glue hoặc Batch. AWS đã đóng đăng ký Cloud9 cho khách hàng mới.
- **Tự kiểm tra.** Cần dịch vụ tự động build và test sau khi push? Dùng CodeBuild hoặc hệ thống CI phù hợp. Cloud9 phục vụ môi trường làm việc của lập trình viên.

[AWS Cloud9](https://docs.aws.amazon.com/cloud9/latest/user-guide/welcome.html)

---

**AWS Cloud9** là môi trường phát triển tích hợp (IDE) dựa trên đám mây cho phép các nhà phát triển viết, chạy và gỡ lỗi mã trực tiếp từ trình duyệt web. Nó cung cấp một bộ tính năng phong phú, bao gồm trình soạn thảo mã, thiết bị đầu cuối và các công cụ gỡ lỗi, tất cả được tích hợp vào một môi trường duy nhất. Cloud9 đặc biệt hữu ích cho các nhà phát triển cần một môi trường có thể dễ dàng truy cập từ mọi nơi mà không cần thiết lập cục bộ phức tạp.

Các tính năng chính:

- **IDE** dựa trên trình duyệt: Truy cập môi trường phát triển của bạn từ bất kỳ thiết bị nào có kết nối internet.
- **Được định cấu hình sẵn bằng AWS Tools**: AWS Cloud9 được cấu hình sẵn với SDK AWS và các công cụ dòng lệnh, giúp dễ dàng phát triển các ứng dụng tương tác với các dịch vụ AWS.
- **Phát triển hợp tác**: Bạn có thể mời các thành viên trong nhóm làm việc trên cùng một mã trong thời gian thực, giúp đơn giản hóa việc cộng tác trong các dự án.
- **Hỗ trợ nhiều ngôn ngữ**: AWS Cloud9 hỗ trợ nhiều ngôn ngữ lập trình như Python, JavaScript, PHP, Ruby, v.v.
- **Thiết bị đầu cuối tích hợp**: Được tích hợp với thiết bị đầu cuối cho phép bạn chạy các lệnh AWS CLI trực tiếp từ IDE.
- **Công cụ gỡ lỗi**: Cung cấp các công cụ gỡ lỗi mạnh mẽ, bao gồm các điểm dừng, dấu vết ngăn xếp và kiểm tra biến.

**Trường hợp sử dụng**:
AWS Cloud9 đặc biệt hữu ích cho việc phát triển dựa trên đám mây, các nhóm từ xa hoặc bất kỳ ai cần truy cập vào môi trường phát triển mà không quản lý tài nguyên cục bộ. Nó cũng thuận tiện cho việc phát triển ứng dụng serverless vì nó tích hợp dễ dàng với các dịch vụ AWS khác như AWS Lambda.
