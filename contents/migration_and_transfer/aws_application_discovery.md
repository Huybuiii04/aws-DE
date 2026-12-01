# AWS Application Discovery Service

## Note ôn thi DEA-C01

- **Discovery nằm trước migration**: thu inventory server, mức sử dụng tài nguyên và dependency để phân nhóm ứng dụng, ước lượng kích cỡ và lên migration waves. Agentless phù hợp thu inventory từ môi trường hỗ trợ; agent trên host cho dữ liệu chi tiết hơn.
- **Tình trạng dịch vụ**: AWS đưa Application Discovery Service vào chế độ bảo trì. Với dự án discovery mới, AWS hướng dẫn dùng AWS Transform. Nhận diện mục đích discovery khi đọc đề/tài liệu cũ.
- **Tự kiểm tra.** Chưa biết các server phụ thuộc nhau thế nào và chưa định ngày cutover? Thực hiện discovery và assessment trước, rồi chọn công cụ migration.

[Application Discovery Service](https://docs.aws.amazon.com/application-discovery/latest/userguide/what-is-appdiscovery.html) · [Tình trạng dịch vụ](https://aws.amazon.com/about-aws/whats-new/2025/10/aws-service-availability/)

---

AWS Application Discovery Service là một công cụ mạnh mẽ được thiết kế để hợp lý hóa việc lập kế hoạch và thực hiện di chuyển sang đám mây AWS. Bằng cách thu thập dữ liệu cấu hình và sử dụng chi tiết từ các máy chủ và cơ sở dữ liệu tại chỗ, nó cung cấp những hiểu biết sâu sắc rất quan trọng để quá trình di chuyển suôn sẻ và hiệu quả.

Với việc tích hợp vào **AWS Migration Hub**, Application Discovery Service tăng cường theo dõi di chuyển bằng cách cung cấp một nền tảng tập trung nơi người dùng có thể trực quan hóa các máy chủ được phát hiện, nhóm chúng thành các ứng dụng và theo dõi tiến trình di chuyển. Việc tập trung hóa này giúp đơn giản hóa quy trình và đảm bảo quá trình di chuyển được tổ chức tốt. Đối với workload cơ sở dữ liệu, ** AWS Database Migration Service Fleet Advisor** bổ sung quy trình này bằng cách đánh giá các tùy chọn một cách kỹ lưỡng, đảm bảo đưa ra quyết định mang tính chiến lược và sáng suốt.

## Phương pháp tiếp cận khám phá

AWS Application Discovery Service cung cấp hai phương pháp riêng biệt để thực hiện khám phá và thu thập dữ liệu về máy chủ tại chỗ:

### 1. Khám phá không cần tác nhân

Phương pháp **Agentless Discovery** sử dụng ** Application Discovery Service Agentless Collector** được triển khai trong môi trường ** VMware vCenter**. Phương pháp này loại bỏ nhu cầu cài đặt các tác nhân trên các máy ảo (VM) riêng lẻ, đơn giản hóa quá trình khám phá.

- **Khả năng**:
  - Xác định các máy ảo và máy chủ liên quan trong môi trường vCenter.
  - Thu thập **dữ liệu cấu hình tĩnh**, chẳng hạn như:
    - Tên máy chủ
    - địa chỉ IP
    - Địa chỉ MAC
    - Phân bổ tài nguyên đĩa
    - Các phiên bản và lược đồ công cụ cơ sở dữ liệu
  - tập hợp **số liệu sử dụng**, bao gồm các giá trị trung bình và đỉnh của:
    - CPU
    - RAM
    - Vào/ra đĩa
  - Hỗ trợ khám phá cơ sở dữ liệu và máy chủ phân tích, cho phép thu thập khoảng không quảng cáo và phân tích số liệu hiệu suất mà không yêu cầu cài đặt trên từng máy chủ.

Phương pháp này lý tưởng cho các môi trường ưu tiên sự gián đoạn tối thiểu và triển khai nhanh chóng.

### 2. Khám phá dựa trên tác nhân

Phương pháp **Agent-Based Discovery** sử dụng ** AWS Application Discovery Agent** được cài đặt trực tiếp trên mỗi VM hoặc máy chủ vật lý. Cách tiếp cận này cung cấp thông tin chuyên sâu chi tiết hơn so với phương pháp khám phá không cần tác nhân, thu thập dữ liệu hệ thống và hiệu suất chuyên sâu theo thời gian.

- **Khả năng**:
  - Ghi lại **dữ liệu cấu hình tĩnh**.
  - Thu thập **số liệu hiệu suất chi tiết**, chẳng hạn như:
    - Sử dụng CPU và bộ nhớ
    - Sử dụng đĩa
    - Tiến trình đang chạy
  - Theo dõi **Các kết nối mạng vào và ra **, cung cấp cái nhìn toàn diện về sự phụ thuộc lẫn nhau và các mẫu lưu lượng truy cập mạng.

Phương pháp này phù hợp để lập kế hoạch di chuyển chi tiết và tối ưu hóa hiệu suất, đặc biệt đối với các môi trường phức tạp đòi hỏi khả năng hiển thị chi tiết.

## Trường hợp sử dụng

### **AKhám phá nhẹ nhàng**

- Phù hợp nhất cho các tổ chức có máy ảo trong môi trường VMware vCenter.
- Nhanh chóng thu thập thông tin hệ thống bằng cách triển khai thiết bị tại chỗ trong vCenter.
- Cung cấp một kho rộng rãi các máy ảo, máy chủ và cấu hình của chúng mà không yêu cầu cài đặt rộng rãi.

### **AKhám phá dựa trên tác nhân**

- Lý tưởng cho các môi trường cần có thông tin chi tiết về hiệu suất hệ thống, các quy trình đang chạy và sự phụ thuộc vào mạng.
- Hỗ trợ các hệ thống **Windows** và ** Linux**, khiến nó trở nên linh hoạt cho các môi trường máy chủ đa dạng.

## Những lợi ích và tính năng chính

### Lập kế hoạch di cư

AWS Application Discovery Service tạo điều kiện lập kế hoạch di chuyển hiệu quả bằng cách cung cấp thông tin chi tiết toàn diện về trung tâm dữ liệu tại chỗ, cho phép các tổ chức:

- Hiểu **việc sử dụng máy chủ** và các phần phụ thuộc.
- Tối ưu hóa chiến lược di chuyển dựa trên dữ liệu hiệu suất.

### Quản lý dữ liệu tập trung

Thông qua việc tích hợp với **AWS Migration Hub**, tất cả dữ liệu khám phá có thể được xem ở một nơi, cho phép các nhóm:

- Trực quan hóa các máy chủ được phát hiện và nhóm chúng thành các ứng dụng.
- Theo dõi tiến trình di chuyển trong thời gian thực.

### Tính linh hoạt trong thu thập dữ liệu

- **Agentless Discovery** tập trung vào môi trường VMware, cung cấp giải pháp nhanh chóng, ít tác động để thu thập các số liệu chính.
- **Agent-Based Discovery** đào sâu hơn, nắm bắt chi tiết chi tiết cho các môi trường yêu cầu kế hoạch di chuyển được tinh chỉnh.

### Thông tin chi tiết toàn diện

- Thu thập và phân tích các số liệu hiệu suất **trong lịch sử và thời gian thực**, bao gồm:
  - Mức sử dụng CPU, bộ nhớ và ổ đĩa cho máy ảo.
  - Cấu hình hệ thống và chi tiết kết nối mạng cho máy chủ vật lý.

## Tích hợp với Trung tâm di chuyển AWS

Bằng cách tích hợp với **AWS Migration Hub**, Application Discovery Service đơn giản hóa việc quản lý di chuyển. Người dùng đạt được:

- **Chế độ xem tập trung** của tất cả nội dung và ứng dụng được phát hiện.
- Khả năng **nhóm tài nguyên** và theo dõi trạng thái di chuyển của chúng trong bảng điều khiển.
- Theo dõi liền mạch các hoạt động khám phá và di chuyển trong khu vực AWS quê hương của họ.
