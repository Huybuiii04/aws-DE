# AWS Application Migration Service (MGN)

## Note ôn thi DEA-C01

- **Chọn AWS Transform MGN** (tên cũ AWS Application Migration Service) khi cần rehost server lên EC2 với ít sửa ứng dụng. Agent sao chép block vào staging area; test launch xác minh hệ thống, cutover chuyển hệ thống đang phục vụ sang AWS.
- **Phân biệt**: Discovery lập bản đồ trước migration. MGN di chuyển cả server. DMS chuyển dữ liệu database/full load/CDC; DataSync sao chép file/object.
- **Tự kiểm tra.** Cần chuyển nguyên máy chủ có ứng dụng cũ, chạy thử trước và giảm downtime cutover? Chọn MGN, đồng bộ nguồn và test launch trước khi chuyển traffic.

[Application Migration Service](https://docs.aws.amazon.com/mgn/latest/ug/what-is-mgn.html)

---

AWS Application Migration Service (MGN) là giải pháp ** nâng và dịch chuyển (lưu trữ lại) ** tự động hóa cao giúp đơn giản hóa, tăng tốc và giảm chi phí di chuyển ứng dụng sang AWS. Nó được thiết kế để di chuyển liền mạch một số lượng lớn ** máy chủ vật lý, ảo hoặc đám mây** mà không gây ra các vấn đề tương thích, gây gián đoạn hiệu suất hoặc yêu cầu thời gian chuyển đổi dài.

MGN hoạt động bằng cách sao chép các máy chủ nguồn vào tài khoản AWS của bạn, tự động chuyển đổi và khởi chạy các máy chủ này trên AWS. Sau khi quá trình di chuyển hoàn tất, các tổ chức có thể ngay lập tức hưởng lợi từ việc tiết kiệm chi phí, nâng cao năng suất, khả năng phục hồi và tính linh hoạt khi vận hành trên đám mây. Hơn nữa, sau khi di chuyển, các doanh nghiệp có thể tận dụng các dịch vụ AWS cho **replatform** hoặc ** refactor** cho ứng dụng của họ, biến ** lift-and-shift** trở thành con đường hiện đại hóa nhanh chóng và hiệu quả.

## Các tính năng và khả năng chính

### 1. Di chuyển nâng và thay đổi (Rehost)

AWS Application Migration Service chuyên về di chuyển nâng và dịch chuyển, cung cấp một quy trình hợp lý để di chuyển các ứng dụng mà không yêu cầu thay đổi mã hoặc nỗ lực tái cấu trúc đáng kể.

- Đơn giản hóa việc di chuyển các ứng dụng sang AWS bằng cách lưu trữ lại chúng trực tiếp.
- Đảm bảo khả năng tương thích với môi trường AWS đồng thời giảm thiểu sự can thiệp thủ công.

### 2. Sao chép máy chủ nguồn

MGN sao chép các máy chủ nguồn, dù là vật lý, ảo hay dựa trên đám mây, vào tài khoản AWS của bạn. Nó hỗ trợ:

- **Chuyển đổi máy chủ tự động**, đảm bảo các máy chủ được di chuyển chạy nguyên bản trên AWS.
- **Có nhiều nền tảng**, hệ điều hành và cơ sở dữ liệu, khiến nó trở nên linh hoạt trong nhiều môi trường doanh nghiệp khác nhau.

### 3. Thời gian ngừng hoạt động tối thiểu và giảm chi phí

- MGN đảm bảo **gián đoạn tối thiểu** đối với các hoạt động đang diễn ra trong quá trình di chuyển bằng cách duy trì khoảng thời gian chuyển đổi thấp.
- Tự động hóa các tác vụ lặp đi lặp lại và tốn thời gian, giảm **costs** liên quan đến quá trình di chuyển thủ công.

### 4. Hiện đại hóa sau di cư

Khi các ứng dụng đang chạy trên AWS, MGN cho phép các tổ chức:

- Tận dụng các dịch vụ AWS cho **hiện đại hóa**.
- Các ứng dụng **Replatform** hoặc ** refactor** một cách nhanh chóng và hiệu quả để tận dụng tối đa khả năng của đám mây.

## So sánh với AWS Application Discovery Service

Mặc dù cả AWS Application Migration Service và **AWS Application Discovery Service** đều hỗ trợ hành trình di chuyển nhưng vai trò của chúng rất khác biệt:

| Tính năng                         | AWS Application Migration Service (MGN)        | AWS Application Discovery Service                 |
|---------------------------------|------------------------------------------------|--------------------------------------------------|
| **Tiêu điểm chính**               | Di chuyển thực tế các ứng dụng và máy chủ   | Giai đoạn lập kế hoạch di cư                     |
| **Mục đích**                     | Tự động hóa việc di chuyển thang máy và dịch chuyển            | Khám phá và thu thập thông tin về môi trường tại chỗ |
| **Khả năng**                | Lưu trữ lại các ứng dụng mà không có vấn đề tương thích | Thu thập thông số kỹ thuật của máy chủ, phụ thuộc mạng và dữ liệu hiệu suất |
| **Đầu ra**                      | Máy chủ được lưu trữ trên AWS sẵn sàng hoạt động         | Thông tin chuyên sâu để lập kế hoạch di chuyển chi tiết         |

MGN tập trung vào giai đoạn thực thi, đảm bảo chuyển đổi suôn sẻ workload sang AWS, trong khi Application Discovery Service nhấn mạnh giai đoạn lập kế hoạch bằng cách thu thập dữ liệu quan trọng.

## Trường hợp sử dụng

### 1. Di chuyển các ứng dụng cũ

Các tổ chức có ứng dụng cũ có thể sử dụng MGN để lưu trữ lại các ứng dụng này trên AWS với những thay đổi tối thiểu, giảm rủi ro liên quan đến nỗ lực tái thiết kế.

### 2. Di cư quy mô lớn

MGN lý tưởng cho các doanh nghiệp di chuyển một số lượng lớn máy chủ, cung cấp các công cụ tự động để đơn giản hóa quy trình và giảm thiểu lỗi.

### 3. Phục hồi và phục hồi sau thảm họa

Bằng cách di chuyển các ứng dụng sang AWS, doanh nghiệp có thể nâng cao khả năng khắc phục thảm họa và khả năng phục hồi trong khi vẫn duy trì thời gian ngừng hoạt động thấp trong quá trình di chuyển.
