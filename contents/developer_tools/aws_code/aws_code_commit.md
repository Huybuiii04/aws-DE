# AWS CodeCommit

## Note ôn thi DEA-C01

- **CodeCommit là Git repository được AWS quản lý**. Dùng làm source stage và phân quyền repository qua IAM. CodeBuild chạy build/test, CodePipeline điều phối các bước CI/CD.
- **Cập nhật**: ghi chú gốc về việc thu hẹp dịch vụ đã lỗi thời. AWS mở lại CodeCommit cho khách hàng mới từ tháng 11/2025.
- **Tự kiểm tra.** Cần nơi lưu lịch sử commit và pull request cho mã Glue? Chọn Git repository như CodeCommit. Job Glue vẫn do Glue thực thi.

[AWS CodeCommit](https://docs.aws.amazon.com/codecommit/latest/userguide/welcome.html) · [Lịch sử cập nhật](https://docs.aws.amazon.com/codecommit/latest/userguide/history.html)

---

AWS **CodeCommit** là dịch vụ kiểm soát nguồn được quản lý hoàn toàn, lưu trữ các kho Git. Mặc dù AWS CodeCommit vẫn có sẵn nhưng nó đang dần bị loại bỏ, do đó khách hàng mới không thể đăng ký dịch vụ sau ngày 25 tháng 7 năm 2024. AWS khuyên bạn nên chuyển sang giải pháp Git của bên thứ ba, chẳng hạn như GitHub.

## Tính năng chính

- **ZKho lưu trữ dựa trên Git**: Cung cấp kho lưu trữ Git an toàn và có thể mở rộng để lưu trữ và tạo phiên bản cho mã nguồn của bạn.
- **Được tích hợp với Dịch vụ AWS**: Tích hợp liền mạch với các công cụ AWS như CodeBuild, CodeDeploy và CodePipeline, giúp dễ dàng xây dựng một quy trình CI/CD hoàn chỉnh.
- **Secure và Private**: CodeCommit đảm bảo rằng các kho lưu trữ được an toàn, riêng tư và được tích hợp với IAM để kiểm soát truy cập chi tiết.
- **Có thể mở rộng và có tính sẵn sàng cao**: Là một dịch vụ được quản lý hoàn toàn, CodeCommit tự động điều chỉnh quy mô theo mức sử dụng của bạn và đảm bảo tính sẵn sàng cao.

## Trường hợp sử dụng

- **Version Control**: Được sử dụng chủ yếu để lưu trữ và lập phiên bản mã trong kho lưu trữ riêng tư và an toàn.
- **Tích hợp với CI/CD**: Hoạt động tốt với các công cụ CI/CD AWS như CodePipeline, CodeBuild và CodeDeploy để tự động hóa quy trình phân phối.
