# AWS CodePipeline

## Note ôn thi DEA-C01

- **CodePipeline điều phối CI/CD** qua các stage như source, build, test, approval và deploy. CodeBuild thực thi build/test. CodeDeploy hoặc CloudFormation thực thi bước triển khai phù hợp.
- **Tự kiểm tra.** Mỗi commit phải chạy test, chờ phê duyệt rồi cập nhật hạ tầng pipeline? Dùng CodePipeline với CodeBuild, manual approval và deployment action.

[AWS CodePipeline](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html)

---

AWS **CodePipeline** là một dịch vụ được quản lý hoàn toàn, tự động hóa các quy trình xây dựng, thử nghiệm và triển khai trong quy trình tích hợp liên tục và phân phối liên tục (CI/CD). CodePipeline điều phối toàn bộ quy trình CI/CD, tích hợp các dịch vụ như CodeCommit để kiểm soát nguồn, CodeBuild để xây dựng và thử nghiệm cũng như CodeDeploy để triển khai.

## Tính năng chính

- **ETự động hóa từ đầu đến cuối**: CodePipeline cho phép bạn tự động hóa toàn bộ quy trình phân phối phần mềm, từ kiểm soát nguồn đến triển khai.
- **Tích hợp liền mạch**: Dễ dàng tích hợp với các dịch vụ AWS khác như CodeCommit, CodeBuild, CodeDeploy, Elastic Beanstalk, CloudFormation và thậm chí cả các dịch vụ của bên thứ ba như GitHub.
- **Thực thi có điều kiện**: Hỗ trợ thực thi hành động có điều kiện, cho phép bạn tùy chỉnh quy trình công việc dựa trên các tiêu chí được xác định trước.
- **Giao hàng nhanh và cập nhật nhanh**: CodePipeline cho phép cập nhật ứng dụng nhanh chóng và thời gian tiếp thị nhanh hơn bằng cách tự động hóa quy trình làm việc.

## Trường hợp sử dụng

- **Tự động hóa đường ống CI/CD**: Tự động hóa toàn bộ quy trình đường ống, bao gồm xây dựng, thử nghiệm và triển khai các ứng dụng.
- **Tích hợp và phân phối liên tục**: Đảm bảo các thay đổi mã của bạn được xây dựng, thử nghiệm và triển khai liên tục để cập nhật và phát hành nhanh hơn.
