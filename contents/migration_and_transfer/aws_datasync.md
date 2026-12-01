# AWS DataSync

## Note ôn thi DEA-C01

- **Chọn DataSync** để sao chép dữ liệu file/object qua mạng giữa kho on-premises, cloud và AWS storage tương thích. Task khai báo nguồn/đích, lịch, include/exclude và verification. Nguồn on-prem thường cần agent phù hợp.
- **Vận hành**: dùng chạy lần đầu rồi đồng bộ phần thay đổi, theo dõi qua CloudWatch, xác minh dữ liệu và quyền truy cập đích. Với đối tác phải tiếp tục dùng SFTP, chọn Transfer Family.
- **Tự kiểm tra.** Cần chuyển hàng triệu file NFS vào S3 và tiếp tục đồng bộ phần thay đổi mỗi đêm? Dùng DataSync agent và task theo lịch.

[AWS DataSync](https://docs.aws.amazon.com/datasync/latest/userguide/what-is-datasync.html)

---

AWS DataSync là dịch vụ truyền dữ liệu trực tuyến được quản lý hoàn toàn giúp đơn giản hóa, tự động hóa và tăng tốc quá trình sao chép các tập dữ liệu lớn đến và từ các dịch vụ lưu trữ AWS. Được thiết kế để mang lại khả năng mở rộng và hiệu quả, DataSync có thể truyền dữ liệu nhanh hơn tới 10 lần so với các công cụ dòng lệnh truyền thống bằng cách tận dụng giao thức mạng được xây dựng có mục đích và kiến trúc mở rộng quy mô.

## Tính linh hoạt trong truyền dữ liệu

- **On-Premises/Đám mây khác sang AWS**: Truyền dữ liệu từ Hệ thống tệp mạng (NFS), Khối thông báo máy chủ (SMB), Hệ thống tệp phân tán Hadoop (HDFS) hoặc bộ lưu trữ đối tượng tự quản lý sang các dịch vụ lưu trữ AWS. Quá trình này yêu cầu triển khai một tác nhân trong môi trường nguồn.
- **AWS sang AWS Chuyển**: Di chuyển dữ liệu giữa các dịch vụ lưu trữ AWS khác nhau (ví dụ: Amazon S3 sang Amazon EFS) mà không cần tác nhân.
- **Hỗ trợ nhiều dịch vụ**: Hỗ trợ đồng bộ hóa dữ liệu trên:
  - **Amazon S3**: Tất cả các lớp lưu trữ, bao gồm Glacier và Glacier Deep Archive.
  - **Amazon EFS**: Để lưu trữ tệp linh hoạt và có thể mở rộng.
  - **Amazon FSx**: Bao gồm FSx cho Máy chủ tệp Windows, FSx cho Lustre, FSx cho OpenZFS và FSx cho NetApp ONTAP.

## Độ tin cậy và toàn vẹn dữ liệu

- **Tối ưu hóa mạng**: Cơ chế thử lại và khả năng phục hồi tích hợp để xử lý các sự cố mạng tạm thời.
- **Xác minh tính toàn vẹn dữ liệu**: Đảm bảo tính nhất quán của dữ liệu trong và sau khi truyền bằng cách xác minh tính toàn vẹn.
- **Bảo quản siêu dữ liệu tệp**: Giữ lại các quyền và siêu dữ liệu của tệp, chẳng hạn như thuộc tính NFS POSIX và SMB.

## Khả năng mở rộng và hiệu suất

- Một tác nhân DataSync duy nhất có thể bão hòa liên kết mạng 10 Gbps, đảm bảo truyền tốc độ cao.
- Băng thông có thể được giới hạn để quản lý việc sử dụng mạng một cách hiệu quả.

## Tự động hóa và lập kế hoạch

- **Lập lịch tác vụ**: Tự động hóa các tác vụ lặp đi lặp lại với lịch trình hàng giờ, hàng ngày hoặc hàng tuần.
- **Giám sát và số liệu**: Cung cấp khả năng hiển thị chi tiết thông qua:
  - **Amazon CloudWatch**: Cung cấp số liệu, sự kiện và nhật ký để theo dõi chi tiết.
  - **AWS DataSync API và Console**: Tạo điều kiện thuận lợi cho việc tạo và quản lý tác vụ.

## Lưu trữ dài hạn và tối ưu hóa chi phí

- **Cold Data Management**: Chuyển dữ liệu tại chỗ được truy cập không thường xuyên sang các giải pháp lưu trữ AWS hiệu quả về mặt chi phí như Amazon S3 Glacier và Glacier Deep Archive.
- **Tích hợp với AWS Storage Gateway**: Để truy cập và cập nhật liên tục dữ liệu đã di chuyển.

## Bảo mật

- **ETruyền được mã hóa**: Đảm bảo di chuyển dữ liệu an toàn giữa nguồn và đích.
- **Tích hợp tự nhiên**: Hoạt động liền mạch với Amazon CloudWatch và AWS CloudTrail để kiểm tra và giám sát bảo mật.

## Trường hợp sử dụng

1. **Di chuyển quy mô lớn**: Di chuyển tập dữ liệu từ tại chỗ hoặc các đám mây khác sang dịch vụ lưu trữ AWS để áp dụng đám mây hoặc kiến trúc kết hợp.
2. Chuyển **AWS từ AWS sang AWS**: Di chuyển hoặc đồng bộ hóa dữ liệu giữa các dịch vụ lưu trữ AWS cho mục đích tuân thủ, tối ưu hóa hiệu suất hoặc khắc phục thảm họa.
3. **Data Archive**: Giảm tải dữ liệu tại chỗ được truy cập không thường xuyên sang S3 Glacier hoặc Glacier Deep Archive để giảm chi phí.
4. **HLưu trữ đám mây Hybrid**: Giữ lại quyền truy cập vào dữ liệu đã di chuyển bằng Cổng tệp AWS Storage Gateway.

## Hạn chế

- **Di chuyển cơ sở dữ liệu**: AWS DataSync được thiết kế chủ yếu để truyền dữ liệu dựa trên tệp. Nó thiếu các tính năng dành riêng cho cơ sở dữ liệu như xử lý lược đồ, sao chép liên tục (Thu thập dữ liệu thay đổi) và tích hợp JDBC/ODBC. Để di chuyển cơ sở dữ liệu, nên sử dụng AWS Database Migration Service (DMS).
- **OYêu cầu tác nhân tại chỗ**: Để truyền từ môi trường đám mây tại chỗ hoặc không phải AWS, một tác nhân phải được triển khai.

## Giải pháp thay thế

- **AWS Snowcone**: Dành cho các môi trường có kết nối hạn chế hoặc khi việc di chuyển dựa trên thiết bị vật lý thực tế hơn.
- **AWS Storage Gateway**: Dành cho các giải pháp lưu trữ kết hợp cho phép truy cập liên tục tại chỗ vào dữ liệu được lưu trữ trên AWS.

AWS khuyên bạn nên sử dụng AWS DataSync để di chuyển dữ liệu hiện có từ tại chỗ sang Amazon S3, sau đó sử dụng cấu hình Cổng tệp của AWS Storage Gateway để giữ quyền truy cập vào dữ liệu đã di chuyển và để cập nhật liên tục từ các ứng dụng dựa trên tệp tại chỗ của bạn.
