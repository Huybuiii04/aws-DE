# AWS Budgets

## Note ôn thi DEA-C01

- **Chọn AWS Budgets** khi có giới hạn theo tháng/quý và cần cảnh báo vượt ngưỡng actual hoặc forecast. Có thể lọc theo account, service, tag hoặc cost category.
- **Budget alert** thông báo theo dữ liệu billing đã xử lý. Budget Actions có thể áp dụng hành động riêng nếu cấu hình; cảnh báo mặc định không tự khóa toàn bộ chi tiêu.
- **Tự kiểm tra.** Nhắn khi dự báo chi phí pipeline tháng này vượt 80% ngân sách? Tạo cost budget với forecast threshold.

[AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)

---

AWS Budgets là một công cụ quản lý chi phí cho phép bạn đặt ngân sách tùy chỉnh cho việc sử dụng và chi phí AWS của mình, đồng thời nhận thông báo khi vượt quá các ngân sách đó. Nó cung cấp cho bạn sự linh hoạt để theo dõi và kiểm soát chi tiêu AWS của bạn hiệu quả hơn, đảm bảo rằng chi phí của bạn luôn nằm trong giới hạn chấp nhận được. Cho dù bạn đang quản lý một tài khoản hay nhiều tài khoản, AWS Budgets có thể giúp bạn kiểm soát chi phí đám mây của mình và tránh các khoản phí không mong muốn.

## Tạo ngân sách và cảnh báo

Với AWS Budgets, bạn có thể dễ dàng tạo ngân sách tùy chỉnh cho mức sử dụng, chi phí hoặc phiên bản dự trữ của mình và đặt cảnh báo để cảnh báo bạn khi chi tiêu vượt quá ngưỡng xác định. Những cảnh báo này có thể được gửi qua **Amazon Simple Notification Service (SNS)**, đảm bảo bạn luôn được thông báo khi mức sử dụng hoặc chi phí của bạn đạt đến mức xác định trước. Điều này giúp bạn chủ động quản lý tài nguyên AWS của mình và tránh các khoản phí bất ngờ vào cuối tháng.

## Các loại ngân sách

AWS Budgets cung cấp bốn loại ngân sách chính, mỗi loại được thiết kế để theo dõi các khía cạnh khác nhau của tài nguyên AWS của bạn:

1. **Usage Budgets**: Loại ngân sách này theo dõi việc sử dụng tài nguyên AWS (ví dụ: phiên bản EC2, bộ lưu trữ, v.v.) và giúp bạn đảm bảo rằng bạn không vượt quá mức sử dụng dự kiến. Nó có thể được cấu hình để giám sát nhiều số liệu sử dụng khác nhau, chẳng hạn như số giờ chạy phiên bản EC2 hoặc lượng dữ liệu được lưu trữ trong Amazon S3.

2. **Ngân sách chi phí**: Loại ngân sách này giúp bạn theo dõi chi tiêu AWS của mình theo thời gian. Nó giám sát tổng chi phí của bạn, cung cấp cho bạn thông tin chi tiết về cách chi tiêu của mình và cho phép bạn đặt ngưỡng chi tiêu để đảm bảo bạn không vượt quá ngân sách của mình. Bạn có thể thiết lập cảnh báo để thông báo cho bạn khi chi phí của bạn vượt quá ngân sách được xác định trước.

3. **Ngân sách dự trữ**: Đối với các tổ chức sử dụng ** Reserved Instances (RIs)** hoặc các dịch vụ dự trữ khác, loại ngân sách này giúp theo dõi việc sử dụng các tài nguyên đó. Bạn có thể sử dụng nó để theo dõi hiệu suất của RI và đảm bảo chúng được sử dụng hiệu quả. Điều này đặc biệt hữu ích đối với các tài nguyên EC2, ElastiCache, RDS và Redshift, những tài nguyên này có thể được dự trữ để tiết kiệm chi phí theo thời gian.

4. **Savings Plans Ngân sách**: Ngân sách này giúp bạn theo dõi ** Savings Plans** của mình, cung cấp mức giá chiết khấu để đổi lấy việc cam kết ở một mức sử dụng nhất định. Bạn có thể theo dõi số tiền bạn đang tiết kiệm với Savings Plans của mình và đặt cảnh báo để theo dõi xem bạn có đang đi đúng hướng để đạt được mức tiết kiệm dự kiến hay không.

## Tùy chọn lọc

Khi tạo ngân sách, AWS Budgets cung cấp các tùy chọn lọc linh hoạt, cho phép bạn thu hẹp phạm vi ngân sách của mình dựa trên các tiêu chí cụ thể. Bạn có thể lọc theo:

- **Service** (ví dụ: EC2, S3, Lambda)
- **Tài khoản được liên kết** (dành cho các tổ chức có nhiều tài khoản AWS)
- **Tag** (đối với thẻ phân bổ chi phí)
- **Tùy chọn mua** (ví dụ: Phiên bản theo yêu cầu hoặc Phiên bản dự trữ)
- **Loại phiên bản** (ví dụ: loại phiên bản EC2)
- **Region** (các khu vực địa lý nơi tài nguyên của bạn được triển khai)
- **Vùng sẵn sàng**
- **API Hoạt động**
- Và nhiều hơn nữa, bao gồm các tùy chọn có sẵn trong AWS Cost Explorer.

## Quản lý chi phí và sử dụng

Với AWS Budgets, bạn có thể kiểm soát chi tiêu và mức sử dụng của mình trên các dịch vụ, tài khoản, khu vực và tài nguyên AWS khác nhau. Bằng cách kết hợp các tính năng theo dõi và cảnh báo mạnh mẽ với các bộ lọc có thể tùy chỉnh, bạn có thể quản lý và tối ưu hóa chi phí một cách hiệu quả trên quy mô lớn.

## Tính linh hoạt của thông báo

AWS Budgets hỗ trợ tối đa các chủ đề **5 SNS cho mỗi ngân sách**, cho phép bạn gửi thông báo đến những người nhận khác nhau hoặc thực hiện hành động dựa trên ngưỡng ngân sách của bạn. Ví dụ: bạn có thể thiết lập thông báo để các thành viên khác trong nhóm được cảnh báo khi ngân sách vượt quá một tỷ lệ phần trăm nhất định hoặc bạn có thể tự động hóa các hành động như dừng các tài nguyên chưa được sử dụng đúng mức.

## Định giá

AWS Budgets cho phép bạn tạo tối đa **2 ngân sách miễn phí** cho mỗi tài khoản. Sau đó, mỗi ngân sách bổ sung có giá ** Z$0,02 mỗi ngày**. Điều này làm cho nó trở thành một lựa chọn hợp lý cho các tổ chức muốn thực hiện kiểm soát chi phí mà không cần chi phí đáng kể.
