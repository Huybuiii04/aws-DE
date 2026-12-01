# AWS Batch

## Note ôn thi DEA-C01

- **Chọn AWS Batch** để xếp hàng và chạy job đóng gói container, như mô phỏng hoặc chuyển đổi file bằng binary riêng. Job definition khai báo image, CPU/RAM và retry. Job queue xếp việc, compute environment cấp EC2, Spot hoặc Fargate theo cấu hình.
- **So sánh**: Glue cho ETL tích hợp Catalog; Batch phù hợp workload container tổng quát. Dùng EventBridge Scheduler để kích theo lịch hoặc Step Functions để điều phối.
- **Tự kiểm tra.** Cần chạy cùng image trên hàng nghìn input độc lập, mỗi job lỗi có thể retry? Dùng AWS Batch, cân nhắc array job và Spot nếu chịu gián đoạn.

[AWS Batch](https://docs.aws.amazon.com/batch/latest/userguide/what-is-batch.html)

---

AWS Batch là một dịch vụ được quản lý hoàn toàn được thiết kế để chạy hiệu quả workload tính toán hàng loạt ở mọi quy mô. Nó cho phép bạn dễ dàng chạy các tác vụ hàng loạt dưới dạng hình ảnh Docker mà không cần quản lý cơ sở hạ tầng. AWS Batch tự động cung cấp số lượng và loại tài nguyên điện toán phù hợp, bao gồm EC2 và Spot Instances, dựa trên workload và yêu cầu. Với kiến trúc serverless, không cần phải quản lý cụm hoặc cung cấp cơ sở hạ tầng theo cách thủ công và bạn chỉ phải trả tiền cho các phiên bản EC2 được sử dụng để thực thi công việc.

AWS Batch có thể được tích hợp với **AWS Step Functions** để điều phối các quy trình công việc phức tạp và ** Amazon CloudWatch Events** để lên lịch các công việc hàng loạt. Ngoài ra, ** Amazon S3** đóng vai trò là giải pháp lưu trữ đáng tin cậy cho dữ liệu đầu vào và đầu ra trong quá trình xử lý.

## Tính năng chính

### Chạy các công việc hàng loạt dưới dạng hình ảnh Docker

  AWS Batch cho phép bạn đóng gói các tác vụ hàng loạt của mình dưới dạng hình ảnh Docker, cho phép bạn sử dụng các môi trường, thư viện và phần phụ thuộc tùy chỉnh cho từng công việc. Tính linh hoạt này đảm bảo rằng môi trường thực thi nhất quán trong suốt quá trình phát triển, thử nghiệm và sản xuất.

### Cung cấp động EC2 và Spot Instances

  AWS Batch tự động cung cấp các tài nguyên điện toán cần thiết (chẳng hạn như phiên bản EC2 và Spot Instances) dựa trên khối lượng và yêu cầu của công việc. Quy mô linh hoạt này đảm bảo phân bổ nguồn lực hiệu quả, tối ưu hóa chi phí và hiệu suất. Bạn không cần phải định cấu hình phiên bản theo cách thủ công hoặc lo lắng về việc cung cấp quá mức hoặc cung cấp dưới mức tài nguyên.

### Phân bổ nguồn lực tối ưu dựa trên khối lượng công việc và yêu cầu

  AWS Batch xác định một cách thông minh loại và số lượng phiên bản tốt nhất để chạy công việc của bạn. Nó tự động điều chỉnh các tài nguyên điện toán để đáp ứng nhu cầu của workload, đảm bảo đạt được sự cân bằng phù hợp giữa hiệu suất, chi phí và công suất mà không cần can thiệp thủ công.

### Hoàn toàn serverless, không cần quản lý cụm

  Với AWS Batch, bạn không cần quản lý cụm, điều này giúp giảm đáng kể chi phí vận hành. AWS xử lý việc cung cấp, thay đổi quy mô và quản lý tài nguyên điện toán cho bạn, cho phép bạn tập trung vào việc xây dựng và điều hành công việc của mình chứ không phải vào cơ sở hạ tầng.

### Chỉ trả tiền cho các phiên bản EC2 được sử dụng trong quá trình thực thi công việc

  AWS Batch hoạt động theo mô hình trả tiền theo mức sử dụng, nghĩa là bạn chỉ trả tiền cho các phiên bản EC2 được sử dụng trong quá trình thực hiện công việc. Mô hình tiết kiệm chi phí này đảm bảo rằng bạn không bị tính phí cho các tài nguyên nhàn rỗi và bạn chỉ trả tiền cho thời gian tính toán thực tế cần thiết để xử lý công việc của mình.

### Lên lịch công việc hàng loạt với CloudWatch Events

  AWS Batch tích hợp với **Amazon CloudWatch Events**, cho phép bạn lên lịch các công việc hàng loạt để chạy vào những thời điểm cụ thể hoặc để đáp ứng với một số kích hoạt nhất định. Bạn có thể tự động thực hiện công việc bằng cách thiết lập trình kích hoạt theo sự kiện, đảm bảo rằng các công việc hàng loạt được chạy mà không cần can thiệp thủ công.

### Sắp xếp công việc hàng loạt với AWS Step Functions

  AWS Batch tích hợp hoàn hảo với **AWS Step Functions**, cho phép bạn điều phối các quy trình công việc phức tạp yêu cầu nhiều bước hoặc dịch vụ. Ví dụ: bạn có thể xác định một chuỗi các công việc phụ thuộc, bao gồm thử lại và xử lý lỗi, để đảm bảo rằng workload theo lô của bạn được xử lý theo đúng thứ tự và đạt được kết quả mong muốn.

---

## Bảng so sánh: AWS Batch và AWS Glue

| Tính năng                        | AWS Batch                                      | AWS Glue                                     |
|--------------------------------|----------------------------------------------|---------------------------------------------|
| **Mục đích**                    | Tính toán hàng loạt cho các công việc song song, quy mô lớn | Tích hợp dữ liệu, ETL (Trích xuất, Chuyển đổi, Tải) |
| **Loại công việc**               | workload tính toán hàng loạt (ví dụ: xử lý dữ liệu, hiển thị hình ảnh, mô phỏng khoa học) | Chuẩn bị, chuyển đổi và tải dữ liệu để phân tích |
| **Tài nguyên máy tính**           | EC2 và Spot Instances (cung cấp động) | Serverless, cung cấp tài nguyên tính toán tự động |
| **Điều phối công việc**          | AWS Step Functions (dàn nhạc thủ công)     | Điều phối tích hợp (quy trình công việc ETL)       |
| **Tích hợp với kho dữ liệu**| Amazon S3 cho dữ liệu đầu vào/đầu ra              | Amazon S3 cho nguồn và đầu ra dữ liệu ETL  |
| **Trường hợp sử dụng**                   | Các công việc song song, hiệu suất cao để xử lý các tập dữ liệu lớn | Công việc ETL và xử lý dữ liệu để phân tích  |
