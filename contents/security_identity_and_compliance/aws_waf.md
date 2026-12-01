# AWS WAF – Tường lửa ứng dụng web

## Note ôn thi DEA-C01

- **AWS WAF** lọc HTTP(S) ở layer 7 trên dịch vụ hỗ trợ như CloudFront, ALB và API Gateway REST API. Web ACL chứa rule, có thể dùng managed rule group, IP set và rate-based rule.
- **Vận hành**: dùng Count để quan sát tác động trước khi Block khi cần. Theo dõi sampled requests và log để tránh chặn nhầm. IAM và API authorizer vẫn cấp quyền hoặc xác thực theo danh tính.
- **Tự kiểm tra.** Cần giới hạn truy cập HTTP quá mức và nhận diện request khớp mẫu SQL injection? Dùng rate-based rule và managed rule group phù hợp trên WAF.

[AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html)

---

AWS WAF (Tường lửa ứng dụng web) là một dịch vụ bảo mật được thiết kế để bảo vệ các ứng dụng web khỏi các hoạt động khai thác web phổ biến có thể ảnh hưởng đến bảo mật, ảnh hưởng đến tính khả dụng hoặc tiêu thụ quá nhiều tài nguyên. Nó hoạt động ở **Layer 7** (HTTP/HTTPS) và cung cấp khả năng bảo vệ mạnh mẽ chống lại các ứng dụng web nhắm mục tiêu lưu lượng truy cập độc hại.

## Các tính năng và triển khai chính

- **Layer 7 Protection**: Bảo vệ chống lại các cuộc tấn công như tiêm SQL, Cross-Site Scripting (XSS) và các cách khai thác dựa trên HTTP phổ biến khác.
- **Tùy chọn triển khai**:
  - **Trình cân bằng tải ứng dụng** (ALB)
  - **Amazon API Gateway**
  - **Amazon CloudFront** (giải pháp CDN)
  - **AppSync GraphQL API**
  - **Cognito Nhóm người dùng**

## Thành phần chính

- **Web ACL (Danh sách kiểm soát truy cập web)**: Xác định bộ quy tắc để lọc lưu lượng truy cập web dựa trên các điều kiện bạn chỉ định. Bạn có thể xác định các quy tắc để cho phép hoặc chặn các mẫu lưu lượng truy cập cụ thể.
  - **IP Set**: Cho phép tối đa 10.000 địa chỉ IP; nhiều quy tắc có thể được sử dụng để xử lý nhiều IP hơn.
  - Điều kiện **HTTP**: Bao gồm tiêu đề HTTP, nội dung HTTP hoặc chuỗi URI.
  - **Quy tắc dựa trên tỷ lệ**: Hữu ích để giảm thiểu các cuộc tấn công DDoS bằng cách hạn chế các yêu cầu dựa trên tốc độ lưu lượng truy cập đến.
  - **Geo-Match**: Chặn lưu lượng truy cập từ các quốc gia cụ thể.
  - **Ràng buộc kích thước**: Kiểm soát kích thước yêu cầu để chặn các yêu cầu quá khổ hoặc bất thường.
- **ZNhóm quy tắc**: Bộ quy tắc có thể tái sử dụng có thể được thêm vào Web ACL để đảm bảo tính nhất quán và dễ quản lý.
- **Triển khai khu vực**: AWS WAF dành riêng cho từng khu vực, ngoại trừ khi được triển khai với ** Amazon CloudFront**, cung cấp phạm vi phủ sóng toàn cầu thông qua Edge Locations.

## Kịch bản sử dụng

- **SQL Tiêm và Bảo vệ XSS**: AWS WAF chặn các kiểu tấn công phổ biến này bằng cách phân tích các yêu cầu HTTP.
- **ZChặn địa lý**: Chặn yêu cầu từ các quốc gia cụ thể bằng cách sử dụng điều kiện khớp địa lý, đảm bảo lưu lượng truy cập được lọc dựa trên nguồn gốc địa lý.
- **Giới hạn tỷ lệ**: Định cấu hình các quy tắc dựa trên tỷ lệ để bảo vệ khỏi các cuộc tấn công DDoS và sự gia tăng lưu lượng độc hại.

## Tích hợp với Dịch vụ AWS

- **Amazon CloudFrontZ**: Bằng cách tích hợp AWS WAF với CloudFront, các quy tắc bảo mật được áp dụng tại các vị trí biên của AWS, giảm tác động của lưu lượng truy cập độc hại trước khi nó đến cơ sở hạ tầng của bạn.
- **Bộ cân bằng tải ứng dụng**: Khi được tích hợp với ALB, AWS WAF có thể bảo vệ cả bộ cân bằng tải công cộng và nội bộ, lọc các yêu cầu độc hại trước khi chúng đến máy chủ của bạn.
- **API Gateway**: Bảo vệ API khỏi các hoạt động khai thác web phổ biến, bảo vệ hệ thống phụ trợ của bạn khỏi các cuộc tấn công.

## AWS WAF với Trình quản lý tường lửa AWS Shield và AWS

- Trong khi **AWS WAF** bảo vệ khỏi các cuộc tấn công web thông thường thì ** AWS Shield** được thiết kế để bảo vệ DDoS. Sử dụng ** AWS ShieldZ** với ** AWS WAF** cung cấp khả năng phòng thủ toàn diện chống lại cả các cuộc tấn công ứng dụng web Lớp 7 và các mối đe dọa DDoS.
- **AWS Trình quản lý tường lửa** đơn giản hóa việc quản lý bằng cách cho phép bạn áp dụng các quy tắc AWS WAF trên nhiều tài khoản và tài nguyên. Nó cũng tích hợp với các dịch vụ bảo mật khác như ** AWS Shield Advanced**, ** Amazon VPC Security Groups** và ** AWS Network Wall**, đảm bảo trạng thái bảo mật thống nhất trong toàn tổ chức của bạn.

## So sánh AWS WAF và AWS Shield

- **AWS WAF**: Bảo vệ đặc biệt chống lại các cuộc tấn công Lớp 7 như tiêm SQL, XSS và các hoạt động khai thác dựa trên HTTP khác.
- **AWS Shield**: Tập trung vào bảo vệ DDoS và cung cấp các chiến lược giảm thiểu bổ sung cho các cuộc tấn công quy mô lớn, quy mô lớn.
- **Combination**: Để bảo mật tối ưu, hãy sử dụng AWS WAF kết hợp với AWS Shield Advanced để bảo vệ chống lại cả các cuộc tấn công lớp ứng dụng và các mối đe dọa DDoS.

| Tính năng                    | AWS WAF                                        | AWS Shield                                    |
|----------------------------|-----------------------------------------------|-----------------------------------------------|
| **Lớp bảo vệ**        | Lớp ứng dụng (Lớp 7)                   | Lớp mạng & truyền tải (Lớp 3 & 4)      |
| **Công dụng chính**                | Bảo vệ chống lại việc tiêm SQL, XSS, v.v.     | Giảm thiểu các cuộc tấn công DDoS, bao gồm cả lũ lụt quy mô lớn |
| **Tích hợp dịch vụ**     | CloudFront, ALB, API Gateway, Đồng bộ hóa ứng dụng         | EC2, ELB, CloudFront, Máy gia tốc toàn cầu, Route 53 |
| **Chi phí**                    | Mô hình trả tiền theo yêu cầu                         | 3.000 USD mỗi tháng cho Shield Advanced          |
| **ATính năng bổ sung**     | Giới hạn tỷ lệ, chặn địa lý, hạn chế kích thước | Truy cập 24/7 vào Nhóm phản hồi DDoS (DRT), Giảm thiểu tấn công tự động |
| **Sử dụng kết hợp**            | Sử dụng tốt nhất với AWS Shield để bảo vệ hoàn toàn  | Được sử dụng tốt nhất để giảm thiểu DDoS quy mô lớn, bổ sung với WAF cho các mối đe dọa ở lớp ứng dụng |
