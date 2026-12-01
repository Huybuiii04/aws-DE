# AWS CodeDeploy

## Note ôn thi DEA-C01

- **CodeDeploy triển khai phiên bản ứng dụng** tới nền tảng hỗ trợ như EC2/on-premises, Lambda và ECS. AppSpec khai báo mục tiêu và lifecycle hooks. Dùng canary, linear hoặc all-at-once tùy nền tảng.
- **Tự kiểm tra.** Cần chuyển một phần traffic sang Lambda version mới trước khi rollout toàn bộ? Dùng alias và CodeDeploy canary, có thể khai báo qua SAM.

[AWS CodeDeploy](https://docs.aws.amazon.com/codedeploy/latest/userguide/welcome.html)

---

AWS **ZCodeDeploy** là dịch vụ triển khai được quản lý hoàn toàn, tự động hóa việc triển khai ứng dụng cho nhiều dịch vụ điện toán khác nhau, chẳng hạn như phiên bản Amazon EC2, chức năng Lambda và thậm chí cả máy chủ tại chỗ. CodeDeploy hỗ trợ cập nhật liên tục, triển khai xanh lam và có thể được tích hợp với các dịch vụ AWS khác như AWS CodePipeline để phân phối ứng dụng tự động, liền mạch.

## Tính năng chính

- **Hỗ trợ EC2 & Triển khai tại chỗ**: CodeDeploy có thể quản lý việc triển khai tới các phiên bản EC2 cũng như máy chủ tại chỗ, biến nó thành một giải pháp linh hoạt cho môi trường đám mây lai.
- **Chiến lược triển khai**: CodeDeploy hỗ trợ nhiều chiến lược triển khai, bao gồm:
  - **Triển khai luân phiên**: Triển khai dần dần các phiên bản ứng dụng mới cho phiên bản EC2.
  - **Triển khai Xanh lam/Xanh lục**: Chuyển đổi lưu lượng giữa hai môi trường (xanh dương và xanh lục) để đảm bảo thời gian ngừng hoạt động tối thiểu và khả năng khôi phục nhanh chóng.
- **Được tích hợp với Dịch vụ AWS**: Dễ dàng tích hợp với các dịch vụ như CodePipeline cho CI/CD và Lambda để triển khai serverless.
- **Triển khai có thể tùy chỉnh**: CodeDeploy cho phép bạn tùy chỉnh các tập lệnh triển khai (như hook) để chạy các hành động cụ thể ở các giai đoạn khác nhau của quá trình triển khai.

## Trường hợp sử dụng

- **Triển khai ứng dụng tự động**: Lý tưởng để tự động triển khai các bản cập nhật cho ứng dụng trên phiên bản EC2, Lambda hoặc hệ thống tại chỗ.
- **Zero-Triển khai thời gian ngừng hoạt động**: Triển khai Xanh lam/Xanh lục giúp đảm bảo rằng ứng dụng của bạn không có thời gian ngừng hoạt động trong quá trình cập nhật.
