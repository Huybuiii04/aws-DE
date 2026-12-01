# AWS PrivateLink

## Note ôn thi DEA-C01

- **PrivateLink** cung cấp quyền truy cập riêng tới dịch vụ qua interface endpoint trong VPC của consumer. Endpoint có ENI/private IP và security group; private DNS có thể giữ nguyên hostname dịch vụ.
- **Phân biệt**: dùng peering/TGW nếu cần định tuyến mạng rộng giữa VPC. Dùng PrivateLink nếu chỉ cần mở endpoint của dịch vụ. Với S3/DynamoDB từ VPC, cân nhắc gateway endpoint nếu phù hợp đường truy cập.
- **Tự kiểm tra.** Worker private cần gọi Secrets Manager không qua internet hoặc NAT? Tạo interface VPC endpoint cho Secrets Manager, kiểm tra DNS và security group.

[AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)

---

**AWS PrivateLink** cho phép liên lạc riêng tư, an toàn giữa ** VPC** của bạn và các dịch vụ AWS được hỗ trợ, dịch vụ của bên thứ ba hoặc dịch vụ của riêng bạn trên các VPC khác nhau—mà không cần sử dụng Internet công cộng. Với PrivateLink, lưu lượng truy cập hoàn toàn nằm trong mạng ** AWS**, tránh tiếp xúc với internet, giúp mạng an toàn hơn.

AWS PrivateLink sử dụng **endpoint giao diện** để thiết lập các kết nối tới các dịch vụ. Các endpoint giao diện này là ** Giao diện mạng linh hoạt (ENI)** cung cấp địa chỉ IP riêng cho dịch vụ bạn đang kết nối, cho dù đó là dịch vụ AWS hay dịch vụ được lưu trữ trong một VPC khác.

## AWS PrivateLink hoạt động như thế nào

- **Nhà cung cấp dịch vụ VPC**: VPC lưu trữ dịch vụ mà bạn muốn chia sẻ. Dịch vụ này được cung cấp thông qua bộ cân bằng tải mạng **(NLB)** hoặc ** AWS endpoint dịch vụ**.

- **consumer dịch vụ VPC**: VPC sẽ sử dụng dịch vụ được cung cấp thông qua PrivateLink. Để truy cập dịch vụ, nó tạo ra một ** endpoint giao diện** kết nối với NLB hoặc endpoint dịch vụ của nhà cung cấp dịch vụ.

Điểm khác biệt chính ở đây là **PrivateLink** không liên quan đến bất kỳ loại kết nối VPN site-to-site nào hoặc thậm chí các kết nối vật lý chuyên dụng như AWS Direct Connect. Thay vào đó, nó tập trung vào ** truy cập riêng tư vào các dịch vụ** qua giao diện mạng với ** không tiếp xúc với internet công cộng**.

## PrivateLink so với Site-to-Site VPN & Direct Connect

- **Site-to-Site VPN** và ** AWS Direct Connect** chủ yếu được sử dụng để kết nối các mạng ** entire** (môi trường tại chỗ hoặc các VPC khác nhau) với cơ sở hạ tầng AWS của bạn.

- Mặt khác, **AWS PrivateLink** tập trung vào việc truy cập an toàn các dịch vụ cụ thể trong AWS. Bạn thường sử dụng PrivateLink khi muốn kết nối với các dịch vụ AWS (như S3, DynamoDB) hoặc các dịch vụ của riêng bạn được lưu trữ trong một VPC khác một cách an toàn qua mạng riêng mà không làm lộ lưu lượng truy cập vào Internet công cộng.

| Tính năng                        | **Site-to-Site VPN**                           | ** AWS Direct Connect**                        | ** AWS PrivateLink**                           |
|--------------------------------|------------------------------------------------|---------------------------------------------|---------------------------------------------|
| **Mục đích**                    | Kết nối mạng tại chỗ với AWS            | Thiết lập các kết nối riêng tư, chuyên dụng từ tại chỗ đến AWS | Kết nối an toàn với các dịch vụ AWS hoặc các dịch vụ được lưu trữ trong các VPC khác trong AWS |
| **Loại kết nối**            | Kết nối VPN qua internet               | Kết nối chuyên dụng, riêng tư               | Kết nối riêng tư qua mạng AWS (không tiếp xúc với internet) |
| **Trường hợp sử dụng**                   | Kết nối mạng AWS VPC tại chỗ    | Kết nối mạng AWS chuyên dụng, hiệu suất cao | Giao tiếp bảo mật giữa dịch vụ với dịch vụ hoặc dịch vụ với VPC |
| **Mã hóa**                 | Mã hóa IPsec theo mặc định                    | Không mã hóa; phải sử dụng IPsec hoặc các tùy chọn khác | Lưu lượng truy cập được mã hóa tự động trong mạng AWS |
| **Chi phí**                       | Chi phí thấp hơn (sử dụng internet công cộng)              | Chi phí cao hơn (mạng chuyên dụng)             | Trả tiền khi bạn di chuyển dựa trên endpoint và truyền dữ liệu |
| **Độ trễ và thông lượng**     | Thay đổi tùy theo điều kiện internet            | Độ trễ thấp, thông lượng cao                | Độ trễ thấp, tối ưu cho liên lạc giữa các dịch vụ |
| **Độ phức tạp về cấu hình**   | Thiết lập dễ dàng, nhanh chóng                              | Yêu cầu thời gian thiết lập và đầu tư cao hơn    | Cấu hình đơn giản, không cần cơ sở hạ tầng vật lý |

## Các trường hợp sử dụng PrivateLink

- **Truy cập dịch vụ trên các VPC**: PrivateLink cho phép bạn truy cập các dịch vụ một cách an toàn trên các VPC. Ví dụ: nếu bạn có một dịch vụ trong một VPC và muốn một VPC khác truy cập dịch vụ đó một cách riêng tư, PrivateLink có thể kích hoạt giao tiếp đó mà không cần sử dụng địa chỉ IP công cộng hoặc hiển thị dịch vụ trên internet.

- **Truy cập các dịch vụ AWS một cách riêng tư**: Nếu bạn muốn truy cập các dịch vụ AWS như ** S3** hoặc ** DynamoDB** một cách an toàn từ VPC của mình, bạn có thể thiết lập PrivateLink để tránh sự cần thiết của một cổng internet.

- **Tích hợp dịch vụ của bên thứ ba**: Nhiều nhà cung cấp dịch vụ bên thứ ba lưu trữ dịch vụ của họ thông qua ** AWS PrivateLink**, giúp bạn dễ dàng kết nối với các dịch vụ của mình một cách an toàn mà không cần rời khỏi AWS mạng.
