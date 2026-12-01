# AWS Backup

## Note ôn thi DEA-C01

- **Chọn AWS Backup** để quản lý backup nhiều dịch vụ bằng một backup plan, theo lịch, retention và điều kiện chọn resource. Backup vault lưu recovery points; kiểm tra resource hỗ trợ cross-account/cross-Region copy và PITR.
- **Vault Lock** bảo vệ recovery points. Governance mode có thể thay đổi bởi principal có quyền phù hợp; compliance mode trở thành bất biến sau grace period.
- **Tự kiểm tra.** Cần một chính sách backup chung cho EBS/RDS/EFS, kèm bản sao ở account phục hồi? Dùng AWS Backup plan theo tag và copy rule cho các resource được hỗ trợ. Thử restore để xác nhận RPO/RTO.

[AWS Backup](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html) · [Vault Lock](https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html)

---

AWS Backup là một dịch vụ tập trung, được quản lý hoàn toàn giúp đơn giản hóa quy trình quản lý, tự động hóa và bảo mật các bản sao lưu trên nhiều dịch vụ AWS khác nhau. AWS Backup được thiết kế để xử lý sao lưu cho workload đa dạng, từ cơ sở dữ liệu đến lưu trữ tệp, đồng thời đảm bảo tuân thủ luật về nơi lưu trữ dữ liệu và cung cấp khả năng quản lý sao lưu nhiều tài khoản, nhiều khu vực.

## Tính năng chính của AWS Backup

AWS Backup cung cấp một loạt tính năng giúp hợp lý hóa việc quản lý sao lưu, cung cấp lịch trình linh hoạt và tăng cường bảo mật. Dưới đây là tổng quan về các tính năng chính của nó:

- **Quản lý tập trung**: AWS Backup cho phép quản lý tập trung các chính sách sao lưu trên nhiều dịch vụ và tài khoản AWS. Điều này giúp loại bỏ nhu cầu về tập lệnh tùy chỉnh hoặc quy trình thủ công và đảm bảo tính nhất quán giữa các dịch vụ.
- **Sao lưu liên vùng và nhiều tài khoản**: AWS Backup hỗ trợ sao lưu trên các vùng và tài khoản AWS khác nhau, giúp triển khai sao lưu phân bổ theo địa lý dễ dàng hơn nhằm tăng cường khả năng khắc phục thảm họa và tuân thủ các quy định về nơi lưu trữ dữ liệu.
- **Phạm vi dịch vụ rộng khắp**: AWS Backup cung cấp hỗ trợ cho một số dịch vụ AWS, đảm bảo bạn có thể tập trung tất cả các chính sách bảo vệ dữ liệu cho các tài nguyên sau:
  - **Compute**: Amazon EC2 và Amazon EBS
  - **Storage**: Amazon S3, Amazon EFS và AWS Storage Gateway (Volume Gateway)
  - **Databases**: Amazon RDS (bao gồm tất cả các công cụ cơ sở dữ liệu được hỗ trợ), Amazon Aurora, Amazon DynamoDB, Amazon DocumentDB và Amazon Neptune
  - **File Systems**: Amazon FSx (cả Lustre và Windows File Server)

## Quản lý và lập lịch sao lưu

AWS Backup cung cấp tính linh hoạt trong việc lên lịch và quản lý các bản sao lưu, với các tùy chọn để đặt tần suất sao lưu, chính sách lưu giữ và thời gian chuyển tiếp cho kho lạnh. Người dùng có thể xác định nhu cầu sao lưu của mình bằng các tùy chọn sau:

- **Phục hồi theo thời điểm (PITR)**: Đối với các dịch vụ hỗ trợ PITR, AWS Backup cho phép khôi phục kịp thời các thời điểm cụ thể, giúp khôi phục dữ liệu bị mất hoặc bị hỏng.
- **OSao lưu theo yêu cầu và theo lịch trình**: AWS Backup hỗ trợ cả sao lưu theo yêu cầu và sao lưu theo lịch trình, giúp đáp ứng các yêu cầu lưu trữ và khôi phục đa dạng dễ dàng hơn.
- **ZChính sách sao lưu dựa trên thẻ**: Bạn có thể xác định chính sách sao lưu hoặc Gói sao lưu, dựa trên thẻ tài nguyên, cho phép sao lưu tự động dựa trên chính sách gắn thẻ trên nhiều dịch vụ và môi trường khác nhau.

## Thành phần kế hoạch dự phòng

Gói sao lưu trong AWS Backup hoàn toàn có thể tùy chỉnh và cho phép bạn chỉ định tần suất sao lưu, cài đặt lưu giữ và quy tắc chuyển đổi. Các yếu tố chính của kế hoạch dự phòng bao gồm:

- **Tần số sao lưu**: Người dùng có thể đặt tần suất sao lưu để chạy thường xuyên cứ sau 12 giờ hoặc tùy chỉnh tần số đó bằng cách sử dụng lịch trình hàng ngày, hàng tuần, hàng tháng hoặc thậm chí bằng biểu thức cron để biết thời gian phức tạp hơn.
- **Cửa sổ sao lưu**: Xác định khoảng thời gian cụ thể trong đó quá trình sao lưu diễn ra, giúp quản lý hiệu suất và việc sử dụng tài nguyên.
- **Chuyển sang kho lạnh**: AWS Backup cung cấp tùy chọn tự động chuyển các bản sao lưu cũ sang kho lạnh tiết kiệm chi phí. Bạn có thể định cấu hình chuyển đổi dựa trên các khoảng thời gian, chẳng hạn như ngày, tuần, tháng hoặc năm để phù hợp với chính sách lưu trữ dữ liệu của bạn.
- **Thời gian lưu giữ**: Tùy chỉnh khoảng thời gian lưu giữ các bản sao lưu với các tùy chọn từ vài ngày đến nhiều năm hoặc thậm chí “luôn luôn”, đảm bảo rằng dữ liệu lịch sử được lưu giữ theo nhu cầu vận hành và tuân thủ.

## Kho tiền và bảo mật AWS Backup

AWS Backup Vault đóng vai trò là vị trí lưu trữ an toàn để sao lưu, mang lại sự linh hoạt trong việc định cấu hình kiểm soát truy cập và các cơ chế bảo mật bổ sung. AWS Backup Vault Lock là một tính năng mạnh mẽ thực thi chính sách Viết một lần đọc nhiều (WORM), bổ sung thêm một lớp bảo vệ dữ liệu:

- **Backup Vaults**: AWS Backup Vault cho phép bạn sắp xếp và lưu trữ các bản sao lưu một cách an toàn với khả năng kiểm soát truy cập và gắn thẻ chi tiết.
- **Backup Vault Lock**: Tính năng này cho phép bạn định cấu hình trạng thái WORM cho tất cả các bản sao lưu được lưu trữ trong Backup Vault, ngăn chặn việc xóa vô tình hoặc có ác ý và đảm bảo thời gian lưu giữ bản sao lưu không bị thay đổi.
  - **Ngăn chặn việc xóa vô tình hoặc có ác ý**: Sau khi bật Khóa Vault dự phòng, ngay cả người dùng root tài khoản AWS cũng bị hạn chế xóa hoặc sửa đổi cài đặt lưu giữ, thêm một lớp bảo mật bổ sung vào bản sao lưu của bạn.
  - **Tính toàn vẹn của việc lưu giữ**: Khóa Vault dự phòng giúp bảo vệ các chính sách lưu giữ được đặt trong các gói sao lưu, ngăn chặn mọi thay đổi có thể ảnh hưởng đến tính toàn vẹn của quá trình lưu giữ dữ liệu của bạn.

## Tuân thủ và kiên cường

AWS Backup cung cấp một khuôn khổ để đảm bảo rằng các chính sách bảo vệ dữ liệu của tổ chức của bạn đáp ứng các yêu cầu tuân thủ quy định và tiêu chuẩn bảo vệ dữ liệu nội bộ. Bằng cách hỗ trợ cấu hình nhiều vùng và nhiều tài khoản, AWS Backup phù hợp với các phương pháp khắc phục thảm họa tốt nhất và cho phép:

- **Tuân thủ Luật lưu trữ dữ liệu**: Với khả năng chỉ định vùng để lưu trữ bản sao lưu, AWS Backup cho phép các tổ chức tuân thủ luật về nơi lưu trữ dữ liệu bằng cách đảm bảo các bản sao lưu vẫn ở trong các vị trí địa lý bắt buộc.
- **Quản lý nhiều tài khoản đơn giản hóa**: Khả năng sao lưu đa tài khoản của AWS Backup giúp các tổ chức có thiết lập AWS phức tạp duy trì quyền kiểm soát tập trung đối với các hoạt động sao lưu, đảm bảo tính nhất quán và tuân thủ giữa các tài khoản.
- **Disaster Recovery**: Sao lưu giữa các khu vực và nhiều tài khoản giúp các tổ chức nâng cao khả năng khắc phục thảm họa bằng cách đảm bảo rằng các bản sao lưu có thể truy cập được ngay cả trong trường hợp mất điện theo khu vực hoặc tài khoản cụ thể.
