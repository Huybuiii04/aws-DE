# Amazon Elastic Kubernetes Service (Amazon EKS)

## Note ôn thi DEA-C01

- **Chọn EKS** khi workload dùng Kubernetes API, manifest và hệ sinh thái operator. AWS quản lý control plane. Chạy pod trên managed node group, Fargate hoặc compute được hỗ trợ.
- **Scale và quyền**: HPA điều chỉnh số pod. Karpenter hoặc Cluster Autoscaler tăng/giảm node. Dùng EKS Pod Identity hoặc IRSA cấp IAM cho workload qua service account. EBS thường phục vụ volume theo AZ, EFS phục vụ file share NFS.
- **Tự kiểm tra.** HPA đã tạo thêm pod nhưng pod Pending vì thiếu CPU? Kiểm tra scheduling và node capacity. Cần mở rộng node, hoặc điều chỉnh yêu cầu tài nguyên nếu đặt sai.

[Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)

---

Amazon Elastic Kubernetes Service (EKS) là dịch vụ được quản lý hoàn toàn giúp đơn giản hóa việc triển khai, quản lý và mở rộng quy mô các cụm Kubernetes trên AWS. Kubernetes là một hệ thống điều phối nguồn mở để tự động hóa việc triển khai, mở rộng quy mô và quản lý các ứng dụng được chứa trong vùng chứa.

## Tính năng chính

- **Cụm Kubernetes được quản lý:** EKS cho phép bạn chạy workload Kubernetes với chi phí vận hành tối thiểu. Nó tích hợp hoàn hảo với các công cụ hệ sinh thái Kubernetes.
- **Tính linh hoạt:** Hỗ trợ cả phiên bản ** EC2** (nút công nhân) và ** AWS Fargate** cho các vùng chứa serverless.
- **Khả năng tương thích đa đám mây:** Kubernetes không phụ thuộc vào đám mây, khiến EKS phù hợp với các tổ chức chuyển đổi từ Kubernetes tại chỗ hoặc các nhà cung cấp đám mây khác.
- **Triển khai khu vực:** Để có tính sẵn sàng cao và khắc phục thảm họa, hãy triển khai một cụm EKS cho mỗi khu vực.

## Linh kiện EKS

### Quản lý nút

1. **Nhóm nút được quản lý:**
   - Các nút (phiên bản EC2) được EKS tự động tạo và quản lý.
   - Các nút là một phần của Nhóm Auto Scaling (ASG) để có khả năng mở rộng linh hoạt.
   - Hỗ trợ **On-Demand** và ** Spot Instances** để tối ưu hóa chi phí.

2. **Các nút tự quản lý:**
   - Các nút được người dùng cung cấp thủ công và đăng ký vào cụm EKS.
   - Hỗ trợ **Amazon EKS AMI** được tối ưu hóa để thiết lập nhanh chóng.
   - Cung cấp sự linh hoạt nhưng yêu cầu quản lý bổ sung.

3. **AWS Fargate:**
   - Tùy chọn **serverless** để chạy workload Kubernetes.
   - Loại bỏ sự cần thiết phải quản lý các nút.
   - Lý tưởng cho các ứng dụng yêu cầu khả năng mở rộng cao với độ phức tạp vận hành tối thiểu.

### Tích hợp lưu trữ

Amazon EKS hỗ trợ nhiều giải pháp lưu trữ AWS thông qua **Container Storage Interface (CSI):**

- **Amazon EBS:** Chặn lưu trữ cho các ổ đĩa liên tục.
- **Amazon EFS:** Lưu trữ tệp chia sẻ, tương thích với Fargate.
- **Amazon FSx dành cho Lustre:** Hệ thống tệp hiệu suất cao.
- **Amazon FSx dành cho NetApp ONTAP:** Khả năng lưu trữ cấp doanh nghiệp.

Để sử dụng lưu trữ được tối ưu hóa:

- Chỉ định tệp kê khai **StorageClass** trong cấu hình cụm EKS.
- Tận dụng khối lượng tạm thời gắn liền với vòng đời nhóm cho **workload có độ trễ thấp**, chẳng hạn như sử dụng RAM nút để lưu trữ tạm thời.

## Mở rộng quy mô và hiệu suất

Amazon EKS cung cấp các cơ chế mở rộng quy mô mạnh mẽ để đảm bảo hiệu suất và sử dụng tài nguyên tối ưu.

### Tự động chia tỷ lệ nhóm ngang (HPA)

Tính năng Tự động điều chỉnh theo chiều ngang của nhóm tự động điều chỉnh số lượng nhóm trong quá trình triển khai dựa trên mức sử dụng CPU hoặc bộ nhớ được quan sát. Ví dụ: nếu một ứng dụng gặp phải lưu lượng truy cập cao và mức sử dụng CPU tăng vượt quá ngưỡng xác định, HPA sẽ thêm nhiều nhóm hơn để xử lý tải. Ngược lại, trong thời gian lưu lượng truy cập thấp, nó sẽ giảm số lượng nhóm để bảo tồn tài nguyên. Điều này đảm bảo rằng các ứng dụng vẫn đáp ứng trong khi giảm thiểu chi phí tài nguyên.

>Lưu ý: Nhóm là đơn vị có thể triển khai nhỏ nhất trong Kubernetes. Nó đại diện cho một phiên bản duy nhất của một tiến trình đang chạy trong cụm của bạn.

### Mở rộng workload động với Carpenter

Carpenter là một công cụ mở rộng quy mô dành cho EKS, giúp điều chỉnh linh hoạt các tài nguyên điện toán dựa trên nhu cầu workload. Nó cung cấp các nút có kích thước và loại phù hợp một cách thông minh, chẳng hạn như các phiên bản hỗ trợ GPU cho các tác vụ AI hoặc các phiên bản được tối ưu hóa bộ nhớ cho workload nặng về dữ liệu. Khi nhu cầu thay đổi, Carpenter đảm bảo rằng cụm có chính xác những gì cần thiết, giảm lãng phí trong khi vẫn duy trì hiệu suất ứng dụng.

### Cụm Auto Scaling với ASG

EKS tích hợp với Nhóm Auto Scaling (ASG) để quản lý việc mở rộng quy mô của các nút EC2. Cụm tự động tăng hoặc giảm số lượng phiên bản EC2 dựa trên các số liệu được xác định trước, chẳng hạn như mức sử dụng CPU hoặc bộ nhớ. Ví dụ: nếu nhiều nhóm không thể tìm thấy không gian trên các nút hiện có do hạn chế về tài nguyên, ASG sẽ thêm các phiên bản mới vào cụm. Tương tự, khi các nút không được sử dụng đúng mức, ASG sẽ giảm kích thước cụm để cắt giảm chi phí. Quy mô linh hoạt này duy trì tính sẵn sàng cao trong khi tối ưu hóa chi phí.

## Kiểm soát an ninh và truy cập

### Vai trò IAM dành cho tài khoản dịch vụ (IRSA)

- Gán trực tiếp các vai trò **IAM** cho các nhóm Kubernetes để truy cập an toàn và chi tiết vào các tài nguyên AWS như DynamoDB.
- Được đề xuất để truy cập an toàn và có ít đặc quyền nhất.

### Vết nhơ và sự dung túng

EKS tận dụng các vết bẩn và dung sai để kiểm soát vị trí của các nhóm trong cụm, cho phép lập lịch workload nâng cao và phân tách tài nguyên.

- Vết bẩn trên các nút: Các nút trong cụm có thể được chỉ định vết bẩn, hoạt động như "chất xua đuổi" đối với hầu hết các nhóm, ngăn không cho chúng được lên lịch trên các nút đó.
- Dung sai trên nhóm: Chỉ những nhóm có dung sai phù hợp (có thể "chịu đựng" vết bẩn) mới có thể được lên lịch trên các nút đó.

## Giám sát và ghi log

- Sử dụng **Amazon CloudWatch Container Insights** để giám sát toàn diện các số liệu và nhật ký.
- Tự động thu thập dữ liệu từ các cụm EKS, cung cấp bảng thông tin thời gian thực để khắc phục sự cố và tối ưu hóa hiệu suất.

## Khi nào nên chọn EKS

- Dành cho workload gốc Kubernetes yêu cầu kiểm soát rộng rãi và tích hợp hệ sinh thái.
- Khi di chuyển từ triển khai Kubernetes tại chỗ hoặc nhiều đám mây.
- Khi tối ưu hóa hiệu suất với các phiên bản EC2 dựa trên GPU hoặc thay đổi quy mô đáp ứng bằng HPA là rất quan trọng.
