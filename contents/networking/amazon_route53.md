# Amazon Route 53

## Note ôn thi DEA-C01

- **Route 53** phục vụ DNS. Public hosted zone trả lời tên công cộng; private hosted zone cho mạng VPC liên kết. Alias hỗ trợ một số đích AWS và dùng được ở apex; CNAME trỏ tên sang tên khác và không dùng ở apex.
- **Routing**: weighted chia traffic theo tỷ lệ, latency chọn endpoint theo độ trễ, failover trả primary/secondary theo thiết lập health check. Với hybrid DNS, Resolver inbound nhận truy vấn từ on-prem vào AWS, outbound chuyển truy vấn theo rule tới resolver bên ngoài.
- **Tự kiểm tra.** App on-prem cần phân giải private zone AWS qua kết nối mạng riêng? Dùng Route 53 Resolver inbound endpoint và cấu hình forwarding từ DNS on-prem.

[Amazon Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)

---

Amazon Route 53 là dịch vụ web Hệ thống tên miền (DNS) có tính sẵn sàng cao và có khả năng mở rộng do AWS cung cấp. Nó được thiết kế để dịch các tên miền mà con người có thể đọc được như `www.example.com` thành các địa chỉ IP mà máy có thể đọc được như `203.0.113.77`. Bản dịch này đảm bảo rằng người dùng có thể dễ dàng truy cập các ứng dụng được lưu trữ trên AWS hoặc bất kỳ nơi nào khác bằng cách chỉ cần nhập tên miền, thay vì ghi nhớ các địa chỉ IP số phức tạp.

## Các loại bản ghi và tính năng

### Bản ghi CNAME

Bản ghi **CNAME** (Tên chuẩn) cho phép bạn ánh xạ tên miền này sang tên miền khác. Ví dụ: bạn có thể muốn ánh xạ `acme.example.com` thành `example.com` hoặc `zenith.example.org`. Tuy nhiên, điều quan trọng cần lưu ý là DNS không cho phép tạo bản ghi CNAME cho **zone apex**, nút trên cùng của không gian tên DNS (ví dụ: chính `example.com`).

### Bản ghi bí danh

Bản ghi **Alias** là phần mở rộng dành riêng cho AWS của chức năng DNS tiêu chuẩn, cho phép bạn định tuyến lưu lượng truy cập đến các tài nguyên AWS như bucket ** Amazon S3**, ** CloudFront phân phối** hoặc các bản ghi Route 53 khác. Một trong những lợi ích chính của bản ghi Bí danh là chúng có thể được tạo tại ** zone apex** (gốc miền của bạn), điều này không thể thực hiện được với bản ghi CNAME.

Ví dụ: bạn không thể tạo bản ghi CNAME cho `example.com`, nhưng bạn có thể tạo bản ghi bí danh định tuyến lưu lượng truy cập từ `example.com` đến một CloudFront phân bổ. Ngoài ra, Route 53 không tính phí đối với các truy vấn được thực hiện đối với các bản ghi bí danh định tuyến lưu lượng truy cập đến AWS tài nguyên, không giống như bản ghi CNAME, có tính phí.

### Bản ghi A

Bản ghi **A** (Bản ghi địa chỉ) được sử dụng để ánh xạ tên miền tới địa chỉ IPv4. Ví dụ: bản ghi A có thể ánh xạ `www.example.com` tới địa chỉ IPv4 `203.0.113.25`. Những bản ghi này rất cần thiết để định tuyến lưu lượng truy cập đến các tài nguyên có địa chỉ IPv4.

### Bản ghi AAAA

Bản ghi **AAAA** tương tự như bản ghi A nhưng được sử dụng để ánh xạ tên miền tới địa chỉ ** IPv6**. Chẳng hạn, bản ghi AAAA có thể được sử dụng để ánh xạ `ipv6.example.com` tới địa chỉ IPv6 `2001:0db8:85a3:0000:0000:8a2e:0370:7334`. Khi việc áp dụng IPv6 tăng lên, những bản ghi này ngày càng quan trọng để đảm bảo rằng các tài nguyên có thể truy cập được qua mạng IPv6 mới hơn.

## Trình phân giải DNS Route 53

Trong mỗi VPC, Amazon cung cấp một máy chủ DNS mặc định được gọi là **VPC máy chủ DNS**, chịu trách nhiệm dịch tên miền thành địa chỉ IP cho cả miền công cộng và riêng tư. Khi độ phân giải DNS được bật trong VPC, Route 53 Trình phân giải giúp dịch tên miền thành địa chỉ IP, cho phép các phiên bản trong VPC để truy cập cả tài nguyên bên trong và bên ngoài.

Đối với các vùng được lưu trữ riêng tư, các truy vấn DNS chỉ có thể được giải quyết bởi máy chủ DNS VPC. Do đó, việc bật cả tên máy chủ **DNS hỗ trợ** và ** DNS** là điều kiện tiên quyết để giải quyết thành công các truy vấn cho vùng được lưu trữ riêng tư.

## Các loại vùng được lưu trữ

Route 53 cho phép bạn tạo hai loại vùng được lưu trữ: **vùng lưu trữ DNS công khai** và ** vùng lưu trữ DNS riêng**.

1. **Vùng lưu trữ công cộng** được sử dụng để phân giải các tên miền có thể truy cập qua internet. Vùng lưu trữ công khai thường được sử dụng để quản lý miền và định tuyến lưu lượng truy cập cho các miền như `example.com` và các miền phụ của nó, chẳng hạn như `www.example.com`. Các vùng được lưu trữ công khai cho phép truy vấn DNS từ mọi nơi trên internet.

2. **Khu vực lưu trữ riêng tư** được sử dụng để quản lý tên miền trong một hoặc nhiều Đám mây riêng ảo (VPC) của Amazon. Các vùng này đảm bảo rằng chỉ các tài nguyên trong (các) VPC được chỉ định mới có thể giải quyết các truy vấn DNS cho tên miền trong vùng được lưu trữ riêng. Ví dụ: bạn có thể tạo vùng lưu trữ riêng cho miền nội bộ như `internal.example.com`, được sử dụng cho các ứng dụng nội bộ không thể truy cập qua internet.

Để vùng lưu trữ riêng hoạt động bình thường, VPC phải được định cấu hình bằng hai cài đặt DNS quan trọng:

- `enableDnsHostnames`: Đảm bảo rằng các phiên bản trong VPC được tự động gán tên máy chủ DNS, chẳng hạn như `ec2-203-0-113-25.compute-1.amazonaws.com`.
- `enableDnsSupport`: Cho phép Trình phân giải Route 53 của Amazon giải quyết các truy vấn DNS cho cả tên miền internet và tài nguyên VPC nội bộ.

## Kiểm tra tình trạng và chuyển đổi dự phòng DNS

Amazon Route 53 cung cấp Kiểm tra tình trạng **DNS** để đảm bảo rằng lưu lượng truy cập chỉ được định tuyến đến các endpoint lành mạnh. Nếu bạn có nhiều tài nguyên thực hiện cùng một chức năng (ví dụ: nhiều máy chủ web hoặc bộ cân bằng tải), bạn có thể định cấu hình ** DNS Failover** để định tuyến lại lưu lượng truy cập từ tài nguyên không lành mạnh sang tài nguyên lành mạnh. Điều này rất quan trọng để xây dựng các ứng dụng linh hoạt và có tính sẵn sàng cao.

- **Chuyển đổi dự phòng chủ động-thụ động**: Trong cấu hình này, tài nguyên chính xử lý phần lớn lưu lượng, trong khi tài nguyên phụ vẫn ở chế độ chờ để tiếp quản nếu tài nguyên chính không khả dụng.
- **Active-Active Failover**: Trong cấu hình này, tất cả tài nguyên đều đang hoạt động và Route 53 sử dụng kiểm tra tình trạng để xác định xem có tài nguyên nào không tốt hay không. Lưu lượng truy cập chỉ được định tuyến đến các tài nguyên lành mạnh, đảm bảo sự gián đoạn ở mức tối thiểu.

Route 53 tích hợp với **Elastic Load Balancing (ELB)** để quản lý việc kiểm tra tình trạng tài nguyên của bạn. Nếu bất kỳ tài nguyên nào đằng sau ELB trở nên không tốt, Route 53 sẽ tự động chuyển hướng lưu lượng truy cập khỏi tài nguyên bị lỗi.

## Chính sách định tuyến nâng cao

Amazon Route 53 cung cấp một số chính sách định tuyến nâng cao để tối ưu hóa quản lý lưu lượng và đảm bảo tính sẵn sàng cao trên các ứng dụng toàn cầu. Những chính sách này bao gồm:

1. **Định tuyến dựa trên độ trễ**: Chính sách định tuyến này hướng lưu lượng truy cập đến vùng AWS có độ trễ thấp nhất, đảm bảo rằng người dùng có thời gian phản hồi nhanh hơn khi truy cập tài nguyên của bạn.

2. **Định tuyến vị trí địa lý**: Với định tuyến vị trí địa lý, bạn có thể định tuyến lưu lượng truy cập dựa trên vị trí địa lý mà truy vấn DNS bắt nguồn. Điều này có thể hữu ích cho việc bản địa hóa nội dung hoặc đảm bảo tuân thủ các yêu cầu về nơi lưu trữ dữ liệu.

3. **ZĐịnh tuyến tiệm cận địa lý**: Định tuyến tiệm cận địa lý cho phép bạn định tuyến lưu lượng truy cập đến các tài nguyên dựa trên cả vị trí địa lý và độ lệch tương đối mà bạn chỉ định cho tài nguyên. Điều này có thể giúp phân phối lưu lượng truy cập đồng đều hơn hoặc tập trung lưu lượng truy cập vào các vùng cụ thể bằng cách điều chỉnh giá trị "độ lệch".

4. **Định tuyến có trọng số**: Chính sách này cho phép bạn xác định lượng lưu lượng truy cập được định tuyến đến từng tài nguyên dựa trên giá trị trọng số. Nó rất hữu ích cho việc cân bằng tải và có thể được tận dụng để thử nghiệm các phiên bản ứng dụng mới bằng cách định tuyến một tỷ lệ nhỏ lưu lượng truy cập sang phiên bản mới trong khi phần lớn lưu lượng truy cập tiếp tục chuyển sang phiên bản cũ.

## TTL (Thời gian để sống)

Cài đặt **Time to Live (TTL)** xác định khoảng thời gian mà trình phân giải DNS lưu vào bộ đệm một bản ghi trước khi truy vấn lại Route 53. TTL dài hơn có thể giảm số lượng truy vấn DNS, do đó giảm độ trễ và giảm chi phí. Tuy nhiên, nếu bạn cần thay đổi bản ghi thường xuyên, TTL ngắn hơn sẽ đảm bảo rằng các thay đổi được truyền đi nhanh hơn trên mạng.

## Chuyển tiếp truy vấn DNS

Route 53 cho phép tích hợp với các trình phân giải DNS bên ngoài, cho phép các truy vấn DNS từ VPC của bạn được chuyển tiếp tới mạng tại chỗ. Bạn có thể thiết lập **inbound** và ** điểm cuối đi ra** cho Trình giải quyết Route 53, cho phép chuyển tiếp các truy vấn từ mạng tại chỗ của bạn tới Route 53 và ngược lại.

- **Điểm cuối trong nước**: Điều này cho phép các truy vấn DNS từ trình phân giải DNS tại chỗ được chuyển tiếp đến Route 53.
- **Điểm cuối bên ngoài**: Điều này cho phép các truy vấn DNS từ Route 53 được chuyển tiếp đến các trình phân giải DNS bên ngoài trên mạng tại chỗ của bạn.

Để định cấu hình chuyển tiếp truy vấn DNS, bạn có thể thiết lập quy tắc **Resolver** để chỉ định tên miền cần chuyển tiếp (chẳng hạn như `example.com`) và trình phân giải DNS mục tiêu.
