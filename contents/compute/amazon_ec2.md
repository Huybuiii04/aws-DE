# Amazon EC2

## Note ôn thi DEA-C01

- **Chọn EC2** khi cần kiểm soát OS, instance type hoặc phần mềm chạy lâu. Chọn compute-optimized cho CPU, memory-optimized cho bộ nhớ, storage-optimized cho I/O cục bộ. Graviton dùng Arm nên kiểm tra tương thích binary/image.
- **Chi phí và dữ liệu**: On-Demand cho tải không cam kết, Spot cho job chịu gián đoạn, Savings Plans cho mức dùng ổn định. Instance store phù hợp scratch; dùng EBS hoặc S3 để giữ dữ liệu/checkpoint. Gắn IAM role qua instance profile để đọc S3.
- **Tự kiểm tra.** ETL song song có thể chạy lại từng phần và cần tiết kiệm chi phí? Dùng Spot với checkpoint bền vững; chọn On-Demand cho phần không chịu gián đoạn.

[Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)

---

**AMazon Elastic Computing Cloud (EC2)** là một dịch vụ cơ bản trong hệ sinh thái Amazon Web Services (AWS), cung cấp khả năng tính toán có thể mở rộng trên đám mây. Nó cho phép các doanh nghiệp và nhà phát triển chạy ứng dụng trên máy chủ ảo mà không cần đầu tư hoặc duy trì cơ sở hạ tầng vật lý. EC2 là một phần trong các dịch vụ IaaS (Cơ sở hạ tầng dưới dạng dịch vụ) của AWS và cung cấp các tùy chọn tối ưu hóa chi phí, kiểm soát và linh hoạt rộng rãi.

## 1. Phiên bản **EC2**

Cốt lõi của Amazon EC2 là **EC2 instance** – một máy chủ ảo chạy trong trung tâm dữ liệu của AWS có thể lưu trữ các ứng dụng, cơ sở dữ liệu và dịch vụ. Phiên bản này hoàn toàn có thể tùy chỉnh, cung cấp nhiều cấu hình phù hợp để đáp ứng các nhu cầu tính toán khác nhau.

### Các loại phiên bản

Các phiên bản EC2 được phân loại dựa trên hồ sơ tài nguyên và trường hợp sử dụng được tối ưu hóa của chúng. Các gia đình lớn bao gồm:

- **Phiên bản mục đích chung**: Cân bằng tài nguyên điện toán, bộ nhớ và mạng cho nhiều workload đa dạng.
  - **T-series** (ví dụ: `t4g`, `t3`): Phiên bản hiệu suất ổn định.
  - **M-series** (ví dụ: `m6i`, `m5`): Tài nguyên cân bằng cho nhiều loại workload.

- **Tối ưu hóa tính toán**: Phiên bản được thiết kế cho workload điện toán nặng như xử lý hàng loạt, mã hóa video, v.v.
  - **C-series** (ví dụ: `c7g`, `c5`): Bộ xử lý hiệu suất cao.

- **Tối ưu hóa bộ nhớ**: Dành cho workload yêu cầu dung lượng bộ nhớ cao, chẳng hạn như bộ nhớ đệm trong bộ nhớ và phân tích dữ liệu lớn theo thời gian thực.
  - **R-series** (ví dụ: `r6g`, `r5`): Các tác vụ đòi hỏi nhiều bộ nhớ.

- **Tối ưu hóa lưu trữ**: Dành cho workload yêu cầu quyền truy cập đọc và ghi tuần tự, cao vào các tập dữ liệu rất lớn.
  - **I-series** (ví dụ: `i3`, `i3en`): Các tác vụ nặng về lưu trữ cục bộ.

- **AĐiện toán tăng tốc**: Những phiên bản này cung cấp các bộ tăng tốc phần cứng chuyên dụng như GPU hoặc FPGA, hữu ích cho machine learning, trí tuệ nhân tạo hoặc tính toán khoa học.
  - **P-series** (ví dụ: `p4d`): phiên bản được hỗ trợ GPU cho ML và điện toán hiệu năng cao.
  - **Inf1**: Các phiên bản được thiết kế để suy luận deep learning.

## 2. **Auto Scaling**

**Auto Scaling** là tính năng tự động điều chỉnh số lượng phiên bản EC2 để đáp ứng nhu cầu, đảm bảo tính sẵn sàng cao và hiệu quả chi phí.

- **Chính sách mở rộng quy mô**: Auto Scaling có thể được định cấu hình để thêm hoặc xóa phiên bản dựa trên số liệu cụ thể (ví dụ: mức sử dụng CPU, mức sử dụng bộ nhớ, v.v.).
- **Kiểm tra tình trạng**: Bạn có thể tận dụng cả kiểm tra trạng thái phiên bản Amazon EC2 và kiểm tra tình trạng ELB để đưa ra các quyết định về quy mô và tình trạng về các phiên bản trong nhóm. Theo mặc định, nó sử dụng kiểm tra trạng thái EC2. Khi một phiên bản được báo cáo là trạng thái bị suy giảm, Amazon EC2 Auto Scaling sẽ đợi vài phút để phiên bản đó phục hồi và nếu không thì sẽ chấm dứt nó. Amazon EC2 Auto Scaling không chấm dứt một phiên bản dựa trên kiểm tra trạng thái Amazon EC2 và kiểm tra tình trạng Cân bằng tải đàn hồi (ELB) cho đến khi hết thời gian gia hạn kiểm tra tình trạng.

Bằng cách tích hợp **Auto Scaling** với ** ECân bằng tải đàn hồi (ELB)**, bạn có thể đảm bảo rằng lưu lượng truy cập luôn được phân phối trên các phiên bản lành mạnh, có thể mở rộng, tối ưu hóa hiệu suất ứng dụng.

Amazon EC2 Auto Scaling không chấm dứt một phiên bản dựa trên kiểm tra trạng thái Amazon EC2 và kiểm tra tình trạng Cân bằng tải đàn hồi (ELB) cho đến khi hết thời gian gia hạn kiểm tra tình trạng.

### Mẫu khởi chạy

Mẫu khởi chạy chỉ định thông tin cấu hình phiên bản. Nó bao gồm ID của Amazon Machine Image (AMI), loại phiên bản, cặp khóa, nhóm bảo mật và các tham số khác được sử dụng để khởi chạy phiên bản EC2.

Khi bạn tạo Mẫu khởi chạy, giá trị mặc định cho đối tượng thuê phiên bản sẽ được chia sẻ và đối tượng thuê phiên bản được kiểm soát bởi thuộc tính đối tượng thuê của VPC. Nếu bạn đặt Hợp đồng thuê mẫu khởi chạy thành chia sẻ (mặc định) và Hợp đồng thuê VPC được đặt thành chuyên dụng thì các phiên bản sẽ có hợp đồng thuê chuyên dụng. Nếu bạn đặt Hợp đồng thuê mẫu khởi chạy thành dành riêng và Hợp đồng thuê VPC được đặt thành mặc định thì các phiên bản lại có hợp đồng thuê chuyên dụng.

Bạn chỉ có thể thay đổi thời gian thuê của một phiên bản từ dành riêng cho máy chủ hoặc từ máy chủ sang dành riêng sau khi bạn khởi chạy nó.

## 3. **Mạng trong EC2**

### một. **Đám mây riêng ảo (VPC)**

Một phiên bản EC2 chạy trong **Virtual Private Cloud (VPC)**, một mạng được cách ly về mặt logic cho phép bạn xác định phạm vi địa chỉ IP, mạng con và bảng định tuyến của mình. Mỗi VPC được cách ly với các VPC khác trong AWS, nhưng bạn có thể kết nối chúng bằng VPC Peering hoặc Transit Gateway.

- **Subnets**: Các phân đoạn trong dải địa chỉ IP của VPC có thể chứa các phiên bản. Bạn có thể có mạng con công cộng và riêng tư.
- **Nhóm bảo mật**: Tường lửa ảo kiểm soát lưu lượng truy cập vào và ra đến các phiên bản.
- **Network ACLs**: Cung cấp lớp bảo mật bổ sung ở cấp mạng con, lọc lưu lượng truy cập vào và rời khỏi mạng con.

### b. **EBộ cân bằng tải đàn hồi (ELB)**

**ECân bằng tải đàn hồi (ELB)** tự động phân phối lưu lượng đến trên nhiều phiên bản EC2 để đảm bảo tính sẵn sàng cao và khả năng chịu lỗi. ELB giúp bảo vệ trước sự gia tăng lưu lượng truy cập đột ngột bằng cách tự động điều chỉnh quy mô khi cần. Có ba loại ELB:

- **Cân bằng tải cổ điển**: Cung cấp cân bằng tải cơ bản cho các phiên bản EC2.
- **Cân bằng tải ứng dụng (ALB)**: Tốt nhất cho lưu lượng HTTP và HTTPS, định tuyến các yêu cầu dựa trên đường dẫn URL hoặc tên máy chủ.
- **Network Load Balancer (NLB)**: Được thiết kế để xử lý lưu lượng TCP ở thông lượng rất cao với độ trễ thấp.

### c. **Elastic IP (EIP)**

**Elastic IP** là địa chỉ IPv4 tĩnh được thiết kế cho điện toán đám mây động. Không giống như địa chỉ IP công cộng thông thường, Elastic IP có thể được gán lại cho bất kỳ phiên bản EC2 nào trong cùng khu vực, cho phép phục hồi và linh hoạt trong trường hợp thất bại. Điều này đảm bảo rằng ngay cả khi phiên bản của bạn bị lỗi, IP vẫn có thể được ánh xạ lại sang phiên bản khác, duy trì thời gian hoạt động và tính liên tục.

## 4. **Amazon EC2 Tùy chọn lưu trữ**

### a. **Amazon EBS (Elastic Block Store)**

Các phiên bản EC2 thường sử dụng **Amazon Elastic Block Store (EBS)** để lưu trữ liên tục. Ổ đĩa EBS cung cấp bộ lưu trữ cấp khối có tính sẵn sàng cao, tồn tại ngay cả khi phiên bản bị dừng hoặc chấm dứt. Các loại khối lượng EBS bao gồm:

- **SSD đa dụng (gp3)**: Giá cả và hiệu suất cân bằng cho hầu hết workload.
- **SSD IOPS được cung cấp (io2)**: Ổ đĩa hiệu suất cao cho các ứng dụng sử dụng nhiều I/O.
- **Magnetic**: Tùy chọn chi phí thấp, hiệu suất thấp cho dữ liệu lưu trữ.

### b. **Cửa hàng phiên bản**

**Instance Store** cung cấp bộ lưu trữ cấp khối tạm thời được gắn vật lý vào máy chủ lưu trữ. Dữ liệu bị mất khi phiên bản bị dừng, do đó nó chỉ phù hợp cho việc lưu trữ không liên tục.

### c. **Amazon S3 (Simple Storage Service)**

Mặc dù S3 không được gắn trực tiếp vào các phiên bản EC2 nhưng nó thường được sử dụng cùng với EC2 để lưu trữ lượng lớn dữ liệu, bản sao lưu hoặc nhật ký phi cấu trúc. S3 cung cấp giải pháp lưu trữ có thể mở rộng, bền bỉ và chi phí thấp cho các trường hợp sử dụng yêu cầu lưu trữ và truy xuất dữ liệu quy mô lớn.

## 5. **Tính năng bảo mật trong EC2**

### một. **Nhóm bảo mật và cặp khóa**

- **Nhóm bảo mật**: Hoạt động như tường lửa ảo cho các phiên bản EC2. Chúng xác định lưu lượng truy cập vào và ra được phép, hoạt động ở cấp độ phiên bản. Nhóm bảo mật có trạng thái, nghĩa là nếu bạn cho phép lưu lượng truy cập vào thì lưu lượng phản hồi sẽ tự động được cho phép, bất kể quy tắc gửi đi.
- **Cặp khóa**: Cặp khóa được sử dụng để truy cập SSH an toàn vào các phiên bản EC2. Khi khởi chạy phiên bản EC2, bạn phải liên kết nó với cặp khóa hiện có hoặc tạo một phiên bản mới. Khóa riêng phải được giữ an toàn để đảm bảo truy cập an toàn.

### b. **IAM Vai trò và chính sách**

**AWS Identity and Access Management (IAM)** được sử dụng để xác định các quyền chi tiết cho người dùng, nhóm và vai trò nhằm kiểm soát quyền truy cập vào các phiên bản EC2 và các dịch vụ AWS khác. Bạn có thể gán vai trò IAM cho các phiên bản EC2 để cho phép chúng tương tác với các dịch vụ AWS khác, chẳng hạn như S3 hoặc DynamoDB mà không cần nhúng thông tin xác thực truy cập vào ứng dụng của bạn.

### c. **Endpoint VPC**

Dữ liệu trong quá trình truyền có thể được bảo mật bằng cách bật mã hóa endpoint VPC, đảm bảo rằng dữ liệu được bảo vệ trong quá trình truyền giữa EC2 và EBS.

## 6. **Mô hình định giá**

### a. **On-Demand Instances**

Phiên bản theo yêu cầu cho phép bạn trả phí cho công suất điện toán theo giờ mà không cần cam kết dài hạn. Mô hình này lý tưởng cho workload ngắn hạn hoặc mô hình lưu lượng truy cập không thể đoán trước.

### b. **Reserved Instances**

Phiên bản dự trữ yêu cầu cam kết về một loại phiên bản và khu vực cụ thể trong thời hạn một hoặc ba năm. Đổi lại, AWS cung cấp mức giảm giá đáng kể (lên tới 75%) so với giá phiên bản theo yêu cầu. Điều này lý tưởng cho workload ổn định, có thể dự đoán được.

- Thị trường phiên bản dự trữ: Một nền tảng để bán Reserved Instances chưa sử dụng, phục vụ cho các nhu cầu kinh doanh đang thay đổi như chuyển đổi khu vực, cập nhật loại phiên bản hoặc dung lượng chưa sử dụng.

### c. **Spot Instances**

**Spot Instances** cho phép bạn mua dung lượng EC2 chưa sử dụng với mức giá giảm đáng kể so với giá theo yêu cầu. Spot Instances có thể bị AWS chấm dứt bất cứ lúc nào với cảnh báo hai phút, vì vậy chúng phù hợp cho các ứng dụng linh hoạt, có khả năng chịu lỗi.

- **Spot Fleet**: Một tập hợp Spot Instances có thể được quản lý chung để đáp ứng công suất mục tiêu được chỉ định.
- **Spot Blocks**: Một cách để yêu cầu Spot Instances trong khoảng thời gian cố định (1 đến 6 giờ), đảm bảo rằng phiên bản sẽ chạy không bị gián đoạn trong thời gian chặn.

### d. **Savings Plans**

**EC2 Savings Plans** đưa ra mức giá linh hoạt cho việc sử dụng EC2 để đổi lấy cam kết sử dụng nhất quán trong thời hạn một hoặc ba năm. Có hai loại Savings Plans:

- **Compute Savings Plans**: Áp dụng cho mọi phiên bản EC2, bất kể khu vực hoặc loại phiên bản.
- **EC2 Phiên bản Savings Plans**: Áp dụng cho một họ phiên bản cụ thể trong một khu vực

## 7. **AWS Graviton**

AWS Graviton đề cập đến dòng bộ xử lý dựa trên ARM tùy chỉnh được phát triển bởi Amazon Web Services (AWS) để mang lại hiệu suất cao, tiết kiệm chi phí và tiết kiệm năng lượng cho workload trên đám mây. Những bộ xử lý này được thiết kế để cung cấp mức giá/hiệu năng vượt trội so với các bộ xử lý dựa trên x86 truyền thống, cho phép các tổ chức chạy nhiều workload khác nhau với hiệu quả nâng cao và chi phí vận hành thấp hơn.

Bộ xử lý Graviton được xây dựng bằng kiến trúc ARM, vốn nổi tiếng về hiệu quả sử dụng năng lượng và được tối ưu hóa cho nhiều phiên bản EC2. Điều này bao gồm các phiên bản có mục đích chung, tối ưu hóa điện toán, tối ưu hóa bộ nhớ và tối ưu hóa lưu trữ. Graviton2 và bộ xử lý Graviton3 mới hơn có sẵn trong nhiều loại phiên bản EC2, mang lại những cải tiến hiệu suất đáng kể so với các thế hệ bộ xử lý đa năng AWS trước đây.

Đối với các tác vụ xử lý dữ liệu vừa cần tính toán chuyên sâu vừa yêu cầu các giải pháp tiết kiệm chi phí, phiên bản c6g.2xlarge được hỗ trợ bởi bộ xử lý AWS Graviton2 là lựa chọn tối ưu. Bộ xử lý AWS Graviton2 cung cấp hiệu suất lên tới 7 lần so với bộ xử lý Graviton thế hệ đầu tiên, mang lại lợi ích vượt trội về giá-hiệu suất cho nhiều workload, bao gồm các hoạt động tính toán và sử dụng nhiều bộ nhớ liên quan đến việc chuẩn bị dữ liệu cho machine learning.

## 8. **Tùy chọn thuê nhà**

Amazon EC2 cung cấp ba tùy chọn cho thuê (cách phân bổ tài nguyên điện toán trong máy chủ vật lý) của phiên bản EC2 của bạn:

1. **Shared:** Mặc định, phần cứng được chia sẻ giữa các tài khoản AWS.
2. **Dedicated:** Phần cứng dành riêng cho một đối tượng thuê.
3. **DMáy chủ chuyên dụng:** Kiểm soát hoàn toàn tài nguyên máy chủ, có lợi cho việc tuân thủ và cấp phép phần mềm cũ.

## 9. **AMI**

Hình ảnh máy Amazon (AMI) cung cấp thông tin cần thiết để khởi chạy một phiên bản. Một AMI bao gồm những điều sau đây:

- Một hoặc nhiều ảnh snapshot Amazon EBS hoặc, đối với các AMI được lưu trữ trên phiên bản, một mẫu cho ổ đĩa gốc của phiên bản.
- Khởi chạy các quyền kiểm soát tài khoản AWS nào có thể sử dụng AMI để khởi chạy phiên bản.
- Ánh xạ thiết bị khối chỉ định các ổ đĩa cần đính kèm vào phiên bản khi nó được khởi chạy
