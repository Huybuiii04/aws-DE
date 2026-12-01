# **Site-to-Site VPN vs AWS Direct Connect**

## Note ôn thi DEA-C01

- **Direct Connect** là đường kết nối riêng từ cơ sở doanh nghiệp tới AWS, phù hợp truyền dữ liệu lớn thường xuyên và cần độ ổn định hơn. **Site-to-Site VPN** mã hóa IPsec, có thể thiết lập nhanh qua internet.
- **Tách yêu cầu kết nối và mã hóa**: Direct Connect không mặc định mã hóa dữ liệu đầu cuối. Dùng TLS, MACsec trên kết nối tương thích hoặc VPN/IPsec tùy nhu cầu. Thiết kế đường dự phòng khi yêu cầu HA.
- **Tự kiểm tra.** Muốn sao chép dữ liệu on-prem sang AWS mỗi ngày với băng thông ổn định? Cân nhắc Direct Connect cho kết nối và DataSync/DMS cho lớp di chuyển dữ liệu phù hợp.

[AWS Direct Connect](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html)

---

## **Site-to-Site VPN**

Amazon VPC cung cấp kết nối **Site-to-Site VPN**, cho phép bạn kết nối an toàn mạng tại chỗ với Amazon VPC qua internet. Kết nối dựa trên giao thức ** IPsec** để cung cấp liên lạc được mã hóa giữa mạng tại chỗ của bạn và tài nguyên AWS. Dưới đây là các thành phần chính:

1. **Cổng riêng ảo (VGW)**: endpoint ở phía AWS của kết nối VPN. Nó đóng vai trò là đối tác AWS của thiết bị Cổng khách hàng.

2. Kết nối **VPN**: Liên kết an toàn giữa mạng tại chỗ và VPC AWS của bạn. Kết nối sử dụng hai Đường hầm ** VPN** để có tính sẵn sàng cao, đảm bảo rằng nếu một đường hầm bị hỏng thì đường hầm kia vẫn có thể duy trì kết nối.

3. **VPN Tunnel**: Một liên kết giao tiếp được mã hóa nơi dữ liệu được truyền giữa mạng tại chỗ của bạn và AWS.

4. **Customer Gateway**: Tài nguyên AWS chứa thông tin về ** Customer Gateway Device** tại chỗ của bạn, thường là thiết bị vật lý hoặc ứng dụng phần mềm bên phía bạn.

Trong trường hợp có nhiều kết nối Site-to-Site VPN, AWS cung cấp **VPN CloudHub**, cho phép liên lạc an toàn giữa các địa điểm khác nhau (ví dụ: văn phòng từ xa) bằng mô hình trung tâm và nan hoa. Mô hình này có thể được sử dụng cho cả kết nối chính và dự phòng. Cấu hình này hữu ích khi bạn có nhiều văn phòng từ xa được kết nối với AWS và muốn tạo điều kiện liên lạc giữa các địa điểm này mà không yêu cầu VPC.

**Đặc điểm chính:**

- thông lượng thấp hơn và độ trễ cao hơn so với AWS Direct Connect, vì nó phụ thuộc vào kết nối internet.
- Hiệu suất có thể bị ảnh hưởng bởi các yếu tố bên ngoài như nhà cung cấp dịch vụ internet.
- Có thể thiết lập nhanh chóng và tiết kiệm chi phí so với Direct Connect.
- Thích hợp cho môi trường có nhu cầu băng thông thấp đến trung bình.
- Có thể được sử dụng như một giải pháp tạm thời hoặc sao lưu cho các phương thức kết nối khác.

## **AWS Direct Connect**

**AWS Direct Connect** thiết lập kết nối mạng chuyên dụng giữa trung tâm dữ liệu tại chỗ của bạn và AWS, bỏ qua hoàn toàn Internet công cộng. Điều này cho phép hiệu suất mạng ổn định và đáng tin cậy hơn, cùng với chi phí mạng có thể thấp hơn.

Đặc điểm chính của **AWS Direct Connect**:

- **Kết nối mạng riêng**: Không giống như VPN, Direct Connect sử dụng liên kết riêng, chuyên dụng, lý tưởng cho các ứng dụng yêu cầu thông lượng cao hoặc độ trễ thấp.
- **thông lượng cao hơn và độ trễ thấp hơn**: Direct Connect cung cấp tốc độ cao hơn, từ 50 Mbps đến 100 Gbps, đồng thời mang lại trải nghiệm mạng ổn định và nhất quán hơn.
- **Không mã hóa**: Direct Connect không mã hóa lưu lượng truy cập theo mặc định. Để mã hóa, bạn phải sử dụng dịch vụ mã hóa thích hợp, chẳng hạn như IPsec với VPN.
- **Chi phí & Thiết lập**: Direct Connect yêu cầu khoản đầu tư trả trước cao hơn và có thể mất hơn một tháng để thiết lập.
- **Kết hợp với VPN**: Bạn có thể kết hợp ** AWS Direct Connect** với Site-to-Site VPN để có kết nối riêng tư, được mã hóa. Giải pháp này giúp giảm chi phí mạng, tăng thông lượng và cải thiện độ tin cậy so với kết nối VPN dựa trên internet.

Bạn có thể liên kết **AWS Direct Connect** với:

- **Transit Gateway**: Nếu bạn có nhiều VPC trong cùng một Vùng AWS.
- **Cổng riêng ảo**: Nếu bạn đang sử dụng một VPC duy nhất.

Khi sử dụng AWS Direct Connect với **VPN** để dự phòng, bạn kết hợp các lợi ích của kết nối riêng tư, tốc độ cao với mã hóa IPsec an toàn.

>Lưu ý: Quá trình thiết lập kết nối trực tiếp mất một tháng.

## **Bảng so sánh khóa**

| Tính năng                     | **Site-to-Site VPN**                           | ** AWS Direct Connect**                        |
|-----------------------------|------------------------------------------------|---------------------------------------------|
| **Loại kết nối**         | Dựa trên Internet, được mã hóa qua IPsec            | Kết nối chuyên dụng, riêng tư               |
| **Băng thông**               | Thường thấp hơn, phụ thuộc vào tốc độ internet | Cung cấp 50 Mbps đến 100 Gbps                  |
| **Độ trễ**                 | Cao hơn do định tuyến internet                 | Thấp hơn, với kết nối riêng tư trực tiếp       |
| **Độ tin cậy**             | Phụ thuộc vào nhà cung cấp dịch vụ internet         | Liên kết riêng tư, đáng tin cậy hơn                 |
| **Chi phí**                    | Nói chung thấp hơn, sử dụng internet hiện có        | Chi phí thiết lập cao hơn, chi phí liên tục cho các kết nối chuyên dụng |
| **Mã hóa**              | Tích hợp mã hóa IPsec                      | Không cung cấp mã hóa; phải sử dụng IPsec hoặc các phương thức mã hóa khác |
| **Thời gian thiết lập**              | Thiết lập nhanh, thường trong vòng vài phút            | Thời gian thiết lập lâu hơn, thường là hơn một tháng   |
| **Trường hợp sử dụng lý tưởng**          | Băng thông thấp đến trung bình, kết nối dự phòng  | Ứng dụng có băng thông cao, độ trễ thấp    |
| **Dự phòng**              | Hỗ trợ đường hầm kép cho tính sẵn sàng cao    | Tính sẵn sàng cao với kết nối kép    |
| **Hiệu suất**             | Bị ảnh hưởng bởi hiệu suất Internet và ISP       | Hiệu suất ổn định hơn, không có sự tham gia của internet công cộng |
