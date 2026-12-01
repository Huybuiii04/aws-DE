# AWS Config

## Note ôn thi DEA-C01

- **AWS Config** ghi lịch sử cấu hình của resource hỗ trợ và đánh giá tuân thủ bằng Config rules. Có thể dùng managed/custom rule và remediation qua Systems Manager Automation.
- **Dấu hiệu đề**: cấu hình thay đổi hoặc resource vi phạm chuẩn dùng Config; cần danh tính thực hiện API dùng CloudTrail; cần alarm theo metric hoặc truy vấn log dùng CloudWatch. Config đánh giá/phát hiện, remediation được cấu hình riêng.
- **Tự kiểm tra.** Cần phát hiện bucket lệch chuẩn và khắc phục tự động? Bật recorder, chọn Config rule phù hợp và cấu hình remediation.

[AWS Config](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html)

---

AWS Config là dịch vụ cho phép bạn đánh giá, kiểm tra và đánh giá cấu hình tài nguyên AWS của bạn. Với AWS Config, bạn có thể theo dõi lịch sử cấu hình của tài nguyên AWS và đánh giá mức độ tuân thủ của chúng với các nguyên tắc nội bộ và phương pháp hay nhất. Nó cung cấp lịch sử chi tiết về cấu hình tài nguyên và có thể đánh giá xem tài nguyên có đáp ứng các tiêu chuẩn tuân thủ hay không. AWS Config giúp trả lời các câu hỏi như *Tài nguyên AWS của tôi trông như thế nào tại một thời điểm cụ thể?* và *Cấu hình tài nguyên của tôi đã thay đổi như thế nào theo thời gian?*

> Mặc dù AWS Config tập trung vào lịch sử, kiểm tra và tuân thủ theo tài nguyên cụ thể nhưng nó không cung cấp phản hồi trực tiếp về các biện pháp thực hành tốt nhất về kiến trúc, không giống như các dịch vụ như AWS Well-Architected Tool.

## Tính năng chính của AWS Config

- **Lịch sử cấu hình tài nguyên**: AWS Config ghi lại cấu hình tài nguyên AWS của bạn và theo dõi cách chúng thay đổi theo thời gian. Bạn có thể xem lại cấu hình lịch sử và mối quan hệ giữa các tài nguyên.
- **Đánh giá tuân thủ**: AWS Config giúp đánh giá xem tài nguyên AWS của bạn có tuân thủ các quy tắc được xác định trước hay không và nó cho phép bạn tạo các quy tắc tùy chỉnh phù hợp với tiêu chuẩn tuân thủ của bạn.
- **Quy tắc được quản lý**: AWS Config cung cấp hơn 75 quy tắc do AWS quản lý được xác định trước mà bạn có thể sử dụng để đánh giá sự tuân thủ tài nguyên. Ví dụ: bạn có thể kiểm tra xem chứng chỉ ACM có hết hạn hay không hoặc liệu các nhóm bảo mật có cho phép truy cập SSH không hạn chế hay không.
- **Quy tắc tùy chỉnh**: Bạn có thể tạo quy tắc AWS Config tùy chỉnh, được xác định trong AWS Lambda, để đánh giá các điều kiện cụ thể trong môi trường của bạn, chẳng hạn như kiểm tra xem phiên bản EC2 có thuộc loại phiên bản cụ thể hay không (ví dụ: `t2.micro`) hoặc liệu đĩa EBS có thuộc loại nhất định hay không (ví dụ: `gp2`).
- **Theo dõi và thông báo thay đổi**: AWS Config theo dõi các thay đổi đối với cấu hình tài nguyên và có thể gửi cảnh báo (thông báo SNS) khi thay đổi xảy ra.
- **Khu vực cụ thể**: AWS Config là dịch vụ theo vùng, nhưng nó hỗ trợ tổng hợp trên nhiều vùng và tài khoản để quản lý tập trung.
- **Lưu trữ và phân tích**: Dữ liệu cấu hình có thể được lưu trữ trong Amazon S3 và bạn có thể phân tích dữ liệu này bằng Amazon Athena.

## Quy tắc cấu hình và cách khắc phục

- **ETrình kích hoạt đánh giá**: Quy tắc cấu hình có thể được kích hoạt khi xảy ra thay đổi cấu hình hoặc theo khoảng thời gian đã lên lịch (ví dụ: hàng ngày, hàng tuần). Điều này cho phép bạn liên tục theo dõi trạng thái tuân thủ của các tài nguyên AWS của mình.
- **Remediations**: Bạn có thể tự động hóa các hành động khắc phục đối với các tài nguyên không tuân thủ bằng cách gọi Tài liệu tự động hóa SSM hoặc các chức năng Lambda. Nếu một tài nguyên không tuân thủ sau nỗ lực khắc phục tự động, bạn có thể đặt số lần thử khắc phục.
- **Không có biện pháp phòng ngừa**: Các quy tắc AWS Config không ngăn cản việc thực hiện các hành động đối với tài nguyên (tức là chúng không "từ chối" các hành động); họ chỉ đơn giản cung cấp những hiểu biết sâu sắc về tình trạng tuân thủ.

## Giá AWS Config

- **Mô hình định giá**: Định giá AWS Config dựa trên số lượng mục cấu hình được ghi lại trên mỗi khu vực và số lượng đánh giá quy tắc cho mỗi khu vực. Chi phí là:
  - 0,003 USD cho mỗi mục cấu hình được ghi trên mỗi khu vực
  - 0,001 USD cho mỗi lần đánh giá quy tắc cấu hình cho mỗi khu vực
- **Không có bậc miễn phí**: AWS Config không cung cấp bậc miễn phí cho dịch vụ của mình.

## So sánh CloudWatch, CloudTrail và AWS Config

| Tính năng | **AWS CloudWatch** | ** AWS CloudTrail** | ** AWS Config** |
| --- | --- | --- | --- |
| **Chức năng chính** | Theo dõi và ghi lại hiệu suất tài nguyên AWS, bao gồm số liệu và nhật ký | Theo dõi hoạt động của người dùng, việc sử dụng API và những thay đổi về tài nguyên AWS | Đánh giá, kiểm tra và theo dõi cấu hình và sự tuân thủ của tài nguyên AWS |
| **Khu vực tập trung** | Số liệu, Nhật ký, Cảnh báo, Trang tổng quan | Nhật ký sự kiện cho các hành động trên tài nguyên AWS | Lịch sử cấu hình, tuân thủ và kiểm tra tài nguyên |
| **EGhi nhật ký sự kiện** | Nhật ký và số liệu cho các tài nguyên và ứng dụng AWS | Nhật ký các lệnh gọi API AWS và các hoạt động tài nguyên | Theo dõi các thay đổi cấu hình và mối quan hệ giữa các tài nguyên |
| **Khả năng hiển thị** | Hiệu suất tài nguyên và tình trạng hoạt động | Hoạt động của người dùng và thay đổi tài nguyên (ví dụ: lệnh gọi API, đăng nhập) | Cấu hình lịch sử của tài nguyên và tuân thủ theo thời gian |
| **Lưu trữ dữ liệu** | Nhật ký và số liệu được lưu trữ trong CloudWatch, có thể được lưu trữ trong S3 | Nhật ký được lưu trữ trong S3 hoặc CloudWatch Logs | Lịch sử cấu hình được lưu trữ trong S3, có thể truy vấn bằng Athena |
| **Tác vụ tự động** | Cảnh báo, Auto Scaling, khắc phục tự động (thông qua Lambda) | Thông tin chi tiết về các sự kiện để phát hiện sự bất thường, có thể kích hoạt cảnh báo | Khắc phục thông qua SSM Automation, Lambda, thử lại đối với các tài nguyên không tuân thủ |
| **Quản lý quy tắc** | Có thể tạo cảnh báo tùy chỉnh và bộ lọc số liệu | Không có quy tắc (tập trung vào việc ghi log) | Các quy tắc do AWS quản lý được xác định trước và các quy tắc dựa trên Lambda có thể tùy chỉnh để tuân thủ |
| **Hành vi mặc định** | Luôn bật, thu thập dữ liệu và số liệu tài nguyên | Luôn bật, ghi log tất cả lệnh gọi và hoạt động API theo mặc định | Không phải lúc nào cũng bật, phải được cấu hình rõ ràng để theo dõi tài nguyên |
| **Thời gian lưu giữ** | Có thể định cấu hình dựa trên nhật ký (ví dụ: 7 ngày hoặc được lưu trữ trong S3) | Thời gian lưu giữ lên đến 7 năm | Thời gian lưu giữ lên đến 7 năm |
| **Tích hợp với các dịch vụ khác** | Tích hợp với Lambda, EC2, SNS, S3, v.v. | Tích hợp với CloudWatch, S3, EventBridge và các công cụ bảo mật | Tích hợp với Lambda, S3, Athena và Trung tâm bảo mật |
| **Trường hợp sử dụng** | Giám sát, cảnh báo, xử lý sự cố vận hành | Kiểm tra, giám sát bảo mật và theo dõi hoạt động của người dùng | Kiểm tra tuân thủ, theo dõi cấu hình tài nguyên và phân tích lịch sử |

- **AWS CloudWatch** tập trung vào giám sát hiệu suất, nhật ký và số liệu cho các tài nguyên và ứng dụng AWS, cung cấp khả năng giám sát và cảnh báo theo thời gian thực.
- **AWS CloudTrail** tập trung vào việc theo dõi hoạt động của người dùng và API trên các tài nguyên AWS, cung cấp nhật ký các lệnh gọi API và sự kiện quản lý cho mục đích kiểm tra và bảo mật.
- **AWS Config** chuyên theo dõi và kiểm tra cấu hình của tài nguyên AWS, cung cấp bản ghi lịch sử chi tiết để phân tích mối quan hệ tài nguyên và tuân thủ.
