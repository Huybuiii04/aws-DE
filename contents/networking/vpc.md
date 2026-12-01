# Đám mây riêng ảo (VPC)

## Note ôn thi DEA-C01

- **Subnet public** có route tới internet gateway; tài nguyên muốn dùng IPv4 công cộng còn cần public IP. **Subnet private** có thể dùng NAT gateway cho egress internet, hoặc endpoint để truy cập dịch vụ AWS qua mạng riêng.
- **Gateway endpoint** cho S3/DynamoDB gắn vào route table. **Interface endpoint** dùng ENI và security group cho dịch vụ tương thích. Security group stateful, áp tại tài nguyên; NACL stateless, áp ở subnet.
- **Debug pipeline**: job Glue/Lambda không tới database private thì kiểm tra DNS, subnet/route, security group và cổng DB. VPC Flow Logs giúp xem traffic ACCEPT/REJECT, không ghi payload.
- **Tự kiểm tra.** ETL trong private subnet chỉ cần đọc S3 và không có NAT? Dùng gateway endpoint S3, cấu hình route table và các policy tương ứng.

[Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) · [Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)

---

Amazon Virtual Private Cloud (VPC) là một dịch vụ cơ bản cho phép bạn tạo một mạng cách ly hợp lý trong đám mây AWS. Nó cho phép xác định phạm vi địa chỉ IP, mạng con, bảng định tuyến và cổng mạng của riêng bạn. VPC được thiết kế để cách ly tài nguyên AWS của bạn khỏi các khách hàng khác, cung cấp khả năng kiểm soát lưu lượng mạng và đảm bảo an ninh trong môi trường của bạn.

## Mạng con

mạng con được sử dụng để chia VPC thành các phân đoạn mạng nhỏ hơn. Mỗi mạng con được liên kết với một vùng sẵn sàng (AZ) cụ thể trong một khu vực và có thể là mạng con công cộng hoặc mạng con riêng tư

- **Mạng con công khai**: Mạng con công cộng là mạng con được cấu hình để cho phép liên lạc giữa các tài nguyên trong mạng con và internet. Các phiên bản được đặt trong mạng con công cộng có thể có địa chỉ IP công cộng và thường được sử dụng cho các tài nguyên cần truy cập từ Internet, chẳng hạn như máy chủ web hoặc bộ cân bằng tải.
  - Trường hợp sử dụng: Máy chủ web, Cân bằng tải.
- **Mạng con riêng tư**: Mạng con riêng tư là mạng con được cách ly khỏi quyền truy cập trực tiếp vào internet. Các phiên bản trong mạng con riêng tư không thể giao tiếp với internet trừ khi được định cấu hình bằng Cổng NAT hoặc Phiên bản NAT trong mạng con công cộng.
  - Trường hợp sử dụng: Cơ sở dữ liệu, dịch vụ phụ trợ.

### Khối CIDR IPv6 và VPC

Theo mặc định, VPC sử dụng địa chỉ IPv4 nhưng chúng có thể được cấu hình ở chế độ xếp chồng kép, cho phép cả IPv4 và IPv6. Chế độ này mang đến cho bạn sự linh hoạt khi sử dụng IPv4 cho các ứng dụng cũ đồng thời hỗ trợ IPv6 cho các hoạt động triển khai mới hơn.

Về mặt địa chỉ IP, các khối CIDR VPC phải được chọn từ một phạm vi cụ thể. Khối nhỏ nhất là `/28` (16 địa chỉ IP) và khối lớn nhất là `/16` (65.536 địa chỉ IP). Các giới hạn này đảm bảo rằng VPC của bạn có thể mở rộng quy mô dựa trên số lượng tài nguyên cần thiết.

Ví dụ: nếu ứng dụng của công ty trong một VPC cần truy cập vào cụm ECS trong một VPC khác trong khi tuân thủ chính sách nghiêm ngặt về không tiếp xúc với internet, giải pháp đúng đắn là sử dụng AWS PrivateLink trong mô hình nhà cung cấp dịch vụ. Trong thiết lập này, VPC lưu trữ ECS đóng vai trò là nhà cung cấp dịch vụ và triển khai NLB, trong khi VPC lưu trữ ứng dụng đóng vai trò là consumer và kết nối thông qua endpoint giao diện PrivateLink.

## Endpoint VPC

endpoint VPC cho phép kết nối riêng tư giữa các dịch vụ VPC và AWS hoặc các ứng dụng được lưu trữ riêng tư mà không làm lộ lưu lượng truy cập vào internet công cộng. Tính năng này được cung cấp bởi AWS PrivateLink và giúp đơn giản hóa đáng kể kiến trúc mạng đồng thời tăng cường bảo mật.

Có hai loại endpoint VPC. Loại đầu tiên, endpoint giao diện, sử dụng Giao diện mạng đàn hồi (ENI) trong mạng con làm điểm truy cập cho lưu lượng truy cập đến các dịch vụ AWS hoặc các dịch vụ được lưu trữ bởi các tài khoản khác. Các endpoint này được tính phí dựa trên số giờ chúng hoạt động và dữ liệu chúng xử lý. Loại thứ hai, endpoint cổng, được sử dụng riêng cho **Amazon S3 và DynamoDB**. Các endpoint này được thêm vào bảng định tuyến và không phải trả thêm phí, cung cấp kết nối đáng tin cậy mà không yêu cầu thiết bị NAT.

## Cổng Internet

Cổng Internet (IGW) tạo điều kiện liên lạc giữa VPC và internet. Nó hoạt động như một mục tiêu trong bảng định tuyến cho lưu lượng truy cập internet và thực hiện Dịch địa chỉ mạng (NAT) cho các phiên bản có IP công cộng. Nó hỗ trợ cả lưu lượng IPv4 và IPv6, đồng thời kiến trúc có quy mô theo chiều ngang của nó đảm bảo tính sẵn sàng cao mà không gây ra các hạn chế về băng thông hoặc rủi ro về tính khả dụng.

Để cho phép truy cập internet đối với các tài nguyên trong VPC, IGW phải được gắn vào VPC và tuyến đến IGW phải được thêm vào bảng tuyến của mạng con. Các mạng con được liên kết với bảng định tuyến bao gồm tuyến đến IGW được coi là mạng con công cộng, trong khi những mạng con không có tuyến đường như vậy là mạng con riêng tư. Ngoài ra, các phiên bản trong mạng con công cộng phải có địa chỉ IP duy nhất trên toàn cầu, chẳng hạn như địa chỉ IPv4 công cộng hoặc IP đàn hồi, đồng thời nhóm bảo mật liên quan và ACL mạng phải cho phép lưu lượng truy cập phù hợp.

## Cổng NAT

Cổng NAT cho phép các phiên bản trong mạng con riêng truy cập Internet hoặc các dịch vụ AWS khác trong khi chặn các kết nối đến được bắt đầu từ Internet. Cổng NAT được tạo trong mạng con công cộng và được liên kết với địa chỉ Elastic IP. Sau khi tạo, bảng định tuyến của mạng con riêng tư phải được cập nhật để hướng lưu lượng truy cập internet ra ngoài tới Cổng NAT.

Không giống như các phiên bản NAT, Cổng NAT được quản lý hoàn toàn bởi AWS, đảm bảo khả năng mở rộng và độ tin cậy. Cổng NAT hỗ trợ chuyển tiếp cổng và có thể có các nhóm bảo mật được liên kết với chúng. Mặc dù Cổng NAT có hiệu quả về mặt chi phí và có thể mở rộng nhưng chúng phải chịu phí dựa trên mức sử dụng và xử lý dữ liệu hàng giờ.

Mặt khác, Phiên bản NAT yêu cầu quản lý và bảo trì thủ công, điều này khiến chúng kém lý tưởng hơn trong hầu hết các trường hợp sử dụng. Đối với lưu lượng IPv6, nên sử dụng Cổng Internet chỉ dành cho người đi ra thay vì NAT.

## Kết nối ngang hàng VPC

Kết nối ngang hàng VPC cung cấp liên kết mạng riêng giữa hai VPC, cho phép chúng định tuyến lưu lượng truy cập bằng địa chỉ IP riêng. Tuy nhiên, tiên phong VPC không hỗ trợ tiên phong bắc cầu. Ví dụ: nếu VPC A được ngang hàng với VPC B và VPC C, thì sẽ không có liên lạc trực tiếp giữa VPC B và VPC C thông qua VPC A. Để khắc phục những hạn chế đó, có thể sử dụng AWS Transit Gateway. Nó hoạt động như một trung tâm trung tâm để kết nối nhiều VPC và mạng tại chỗ, đơn giản hóa kiến trúc mạng phức tạp.

## Chia sẻ VPC

Với tính năng chia sẻ VPC, được kích hoạt thông qua Trình quản lý truy cập tài nguyên AWS, chủ sở hữu VPC có thể chia sẻ mạng con với các tài khoản AWS khác trong cùng một Tổ chức AWS. Những người tham gia có thể sử dụng mạng con được chia sẻ để tạo và quản lý tài nguyên của họ nhưng không thể xem hoặc sửa đổi tài nguyên của những người tham gia khác.

## Nhật ký luồng VPC

Nhật ký luồng VPC cho phép thu thập thông tin chi tiết về lưu lượng truy cập đến và đi từ các tài nguyên trong VPC. Ví dụ: ghi lại nhật ký luồng cho cụm Amazon RedShift có thể giúp giám sát các hoạt động truyền dữ liệu như lệnh SAO CHÉP và UNLOAD. Các nhật ký này có thể được lưu trữ trong bộ chứa Amazon S3 để phân tích bằng Amazon Athena, cung cấp thông tin chi tiết toàn diện về hoạt động mạng và chuyển động dữ liệu.

## Kết nối VPN

Kết nối VPN tạo đường hầm an toàn giữa môi trường tại chỗ và đám mây AWS. Điều này đảm bảo tính bảo mật và toàn vẹn của dữ liệu được truyền giữa hai môi trường. Để tăng cường bảo mật hơn nữa, JDBC với mã hóa SSL có thể được sử dụng cho các kết nối cơ sở dữ liệu, đảm bảo truyền dữ liệu an toàn qua VPN.

## Nhóm bảo mật

**Security Group** hoạt động như một tường lửa ảo cho các phiên bản để kiểm soát lưu lượng vào và ra. Nó được sử dụng để bảo vệ các phiên bản Amazon EC2 và các tài nguyên AWS khác bằng cách xác định các quy tắc kiểm soát lưu lượng được phép.

- **Stateful**: Nhóm bảo mật có trạng thái, nghĩa là nếu một yêu cầu được cho phép vào thì phản hồi sẽ tự động được cho phép ra, bất kể quy tắc vào hay ra.
- **Rules**: Nhóm bảo mật chỉ có các quy tắc ** allow**. Bạn không thể tạo quy tắc từ chối lưu lượng truy cập; tất cả lưu lượng truy cập bị từ chối sẽ bị loại bỏ hoàn toàn.
- **Hành vi mặc định**: Theo mặc định, nhóm bảo mật cho phép tất cả lưu lượng truy cập đi nhưng không có lưu lượng truy cập vào trừ khi được chỉ định rõ ràng.
- **Assocation**: Bạn có thể chỉ định một hoặc nhiều nhóm bảo mật cho một phiên bản và các quy tắc của tất cả các nhóm bảo mật liên quan sẽ được đánh giá để xác định xem lưu lượng truy cập có được phép hay không.
- **Modification**: Quy tắc nhóm bảo mật có thể được sửa đổi bất kỳ lúc nào và các thay đổi sẽ tự động được áp dụng cho tất cả các phiên bản được liên kết với nhóm bảo mật.

Mặt khác, **Network Access Control List (ACL)** là một lớp bảo mật bổ sung hoạt động ở cấp mạng con, kiểm soát lưu lượng truy cập vào và ra cho tất cả các tài nguyên trong mạng con đó.

### Sự khác biệt chính

| Tính năng                  | **Nhóm bảo mật**                                | ** ACL mạng**                              |
|--------------------------|----------------------------------------------------|------------------------------------------------|
| **Phạm vi**                | Cấp độ phiên bản                                    | Cấp mạng con                                  |
| **Trạng thái/Không trạng thái**   | Stateful (tự động theo dõi trạng thái kết nối)   | Không quốc tịch (phải cho phép cả lưu lượng truy cập vào và ra) |
| **Quy tắc**                | Chỉ các quy tắc ** allow**                               | Cả hai quy tắc ** allow** và ** deny**              |
| **Hành vi mặc định**     | Cho phép tất cả gửi đi, không gửi vào trừ khi được chỉ định   | Cho phép tất cả các lệnh inbound và outbound theo mặc định    |
| **Đánh giá lưu lượng**   | Đánh giá tất cả các quy tắc từ tất cả các nhóm bảo mật liên quan | Đánh giá luật theo thứ tự đánh giá (trận đầu thắng) |
| **Sửa đổi**         | Tự động áp dụng các thay đổi cho tất cả các phiên bản     | Phải được cập nhật riêng cho từng mạng con    |
| **Trường hợp sử dụng**             | Được sử dụng để kiểm soát lưu lượng truy cập đến các phiên bản riêng lẻ    | Được sử dụng cho lớp bảo mật cấp mạng con bổ sung |
