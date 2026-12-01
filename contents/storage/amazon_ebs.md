# Tổng quan về Amazon Elastic Block Store (EBS)

## Note ôn thi DEA-C01

- **EBS là block storage** gắn vào EC2 trong cùng AZ. `gp3` cho SSD đa dụng, `io2` cho IOPS cần đảm bảo, `st1` cho throughput tuần tự trên HDD tương thích. Chọn theo IOPS, throughput và latency.
- **Snapshot** là backup theo thời điểm, lưu theo cơ chế incremental phía AWS. Dùng snapshot tạo volume mới, DLM hoặc AWS Backup để đặt lịch. Multi-Attach chỉ áp dụng volume/instance hỗ trợ và ứng dụng phải điều phối ghi.
- **Tự kiểm tra.** Hai worker cần cùng đọc/ghi thư mục qua NFS ở nhiều AZ? Dùng EFS Regional. Database trên EC2 cần volume block riêng? Chọn EBS.

[Amazon EBS](https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html)

---

Amazon Elastic Block Store (EBS) là dịch vụ lưu trữ khối bền bỉ, hiệu suất cao được thiết kế để hoạt động liền mạch với Amazon EC2 cho nhiều yêu cầu workload khác nhau, bao gồm cả ứng dụng cần nhiều thông lượng và ứng dụng cần nhiều giao dịch. EBS cung cấp bộ lưu trữ liên tục, có thể mở rộng, có thể được điều chỉnh để đáp ứng các nhu cầu cụ thể về chi phí, hiệu suất và khả năng phục hồi dữ liệu, giúp nó phù hợp với nhiều ứng dụng doanh nghiệp.

EBS cung cấp bộ lưu trữ cấp khối mang lại hiệu suất phù hợp cho các ứng dụng quy mô lớn như cơ sở dữ liệu, kho dữ liệu và nhật ký.

## Các tính năng và lợi ích chính

1. **Các loại ổ đĩa lưu trữ**:
   EBS cung cấp nhiều loại ổ đĩa mang lại sự linh hoạt để tối ưu hóa hiệu suất, chi phí hoặc cả hai, dựa trên yêu cầu workload. Các tùy chọn bao gồm:
   - Các tập tin được hỗ trợ bởi **SSD**: Thích hợp cho các ứng dụng giao dịch yêu cầu độ trễ thấp và IOPS nhất quán, chẳng hạn như cơ sở dữ liệu hoặc khối lượng khởi động hệ điều hành.
     - **SSD IOPS được cung cấp (io2)**: Mang lại tính nhất quán IOPS cao nhất cho workload quan trọng.
     - **SSD đa năng (gp3)**: Cân bằng cho hầu hết các ứng dụng yêu cầu hiệu năng SSD nhưng với chi phí thấp hơn.
   - Các khối được hỗ trợ bởi **HDD**: Lý tưởng cho workload tuần tự có nhu cầu thông lượng cao, chẳng hạn như xử lý dữ liệu lớn.
     - **HDD được tối ưu hóa thông lượng (st1)**: Để lưu trữ thông lượng cao, chi phí thấp.
     - **Cold HDD (sc1)**: Sự lựa chọn tiết kiệm nhất, phù hợp với dữ liệu được truy cập không thường xuyên.

2. **Cấu hình lưu trữ và khởi động phiên bản**:
   Khi khởi chạy phiên bản EC2, bạn có thể chọn giữa hai loại ổ đĩa gốc:
   - AMIs** được ** EBS hỗ trợ: Cung cấp bộ lưu trữ liên tục còn lại sau khi phiên bản dừng. Hãy nhớ rằng các ổ EBS không được đính kèm về mặt vật lý. Họ sử dụng mạng để liên lạc, điều đó có nghĩa là độ trễ sẽ cao hơn so với kho lưu trữ phiên bản.
   - **Instance AMIs** được lưu trữ dựa trên: Cung cấp bộ nhớ tạm thời nằm trên các đĩa vật lý, bộ nhớ này sẽ bị xóa khi phiên bản dừng. Điều này làm cho nó phù hợp với dữ liệu bộ nhớ đệm, nhật ký tạm thời hoặc workload nhất thời.

    Theo mặc định, ổ đĩa gốc cho AMI được hỗ trợ bởi Amazon EBS sẽ bị xóa khi phiên bản kết thúc. Bạn có thể thay đổi hành vi mặc định để đảm bảo rằng ổ đĩa vẫn tồn tại sau khi phiên bản kết thúc. Các ổ đĩa EBS không phải root vẫn có sẵn ngay cả sau khi bạn chấm dứt một phiên bản mà các ổ đĩa được đính kèm vào đó.
3. **Sao chép dữ liệu tự động**:
   Mỗi ổ đĩa EBS được tự động sao chép trong Vùng sẵn sàng (AZ) của nó để bảo vệ khỏi mất dữ liệu do lỗi phần cứng. Các ổ đĩa có thể được gắn vào các phiên bản EC2 trong cùng một AZ, đảm bảo khả năng phục hồi dữ liệu và tính sẵn sàng cao.

   Bạn có thể đính kèm ổ Amazon EBS vào phiên bản Amazon EC2 trong cùng Vùng sẵn sàng (AZ). Các tập EBS được liên kết với AZ!

4. **Mã hóa dữ liệu với AWS Key Management Service (KMS)**:
   Các ổ đĩa EBS có thể được mã hóa để bảo mật dữ liệu ở trạng thái lưu trữ, dữ liệu truyền giữa phiên bản và ổ đĩa cũng như dữ liệu trong các ảnh snapshot liên quan. Mã hóa được thực hiện thông qua AWS KMS, đảm bảo rằng thông tin nhạy cảm vẫn được bảo vệ.

   Khi bạn tạo một mã hóa Amazon EBS ổ đĩa và đính kèm vào loại phiên bản được hỗ trợ, dữ liệu được lưu trữ ở trạng thái nghỉ trên ổ đĩa, dữ liệu di chuyển giữa ổ đĩa và phiên bản, ảnh snapshot được tạo từ ổ đĩa và các ổ đĩa được tạo từ các ảnh snapshot đó đều được mã hóa. Nó sử dụng AWS Key Management Service (AWS KMS) khóa chính của khách hàng (CMK) khi tạo khối lượng và ảnh snapshot được mã hóa. Hoạt động mã hóa diễn ra trên các máy chủ lưu trữ Amazon EC2 các phiên bản, đảm bảo tính bảo mật của cả dữ liệu ở trạng thái nghỉ và dữ liệu đang truyền giữa một phiên bản và các phiên bản được đính kèm của nó Amazon EBS kho.

5. **ETập đàn hồi**:
   Ổ đĩa đàn hồi cho phép thay đổi nhanh chóng các thuộc tính ổ đĩa EBS—chẳng hạn như kích thước, hiệu suất và loại ổ đĩa—mà không cần tách ổ đĩa hoặc dừng phiên bản. Tính linh hoạt này hỗ trợ điều chỉnh workload theo thời gian thực, giúp mở rộng quy mô lưu trữ dễ dàng hơn khi nhu cầu tăng lên mà không phát sinh thời gian ngừng hoạt động.

## Phiên bản Nitro và Multi-Attach EBS

Amazon EBS Multi-Attach cho phép một **SSD IOPS được cung cấp (io1 hoặc io2)** khối lượng được gắn vào nhiều ** Nitro dựa trên Linux EC2 trường hợp** trong cùng AZ. Multi-Attach cung cấp quyền truy cập đọc và ghi cho từng phiên bản được kết nối, nâng cao tính sẵn sàng cao cho các ứng dụng được phân cụm. Tuy nhiên, tính năng này chỉ dành riêng cho ổ SSD IOPS được cung cấp.

## Phục hồi dữ liệu nâng cao với Amazon CloudWatch

Bạn có thể thiết lập cảnh báo Amazon CloudWatch để tự động khôi phục các phiên bản EC2 bị suy yếu gặp phải sự cố phần cứng hoặc các khiếm khuyết khác. Phiên bản được khôi phục giống hệt với phiên bản gốc, bao gồm ID phiên bản, địa chỉ IP riêng, địa chỉ Elastic IP và tất cả siêu dữ liệu của phiên bản. Nếu phiên bản bị suy yếu nằm trong nhóm vị trí thì phiên bản đã khôi phục sẽ chạy trong nhóm vị trí. Nếu phiên bản của bạn có địa chỉ IPv4 công khai, phiên bản này sẽ giữ lại địa chỉ IPv4 công khai sau khi khôi phục. Trong quá trình khôi phục phiên bản, phiên bản sẽ được di chuyển trong quá trình khởi động lại phiên bản và mọi dữ liệu trong bộ nhớ sẽ bị mất.

## Cấu hình RAID để cải thiện hiệu suất và dự phòng

Mảng RAID sử dụng nhiều ổ EBS để cải thiện hiệu suất hoặc tính dự phòng. Có hai loại:

- **RAID 1** (Phản chiếu): Tạo bản sao dữ liệu trên một ổ đĩa khác, cải thiện khả năng chịu lỗi.
- **RAID 0** (Striping): Phân phối dữ liệu trên nhiều ổ đĩa để nâng cao hiệu suất nhưng không cung cấp tính năng dự phòng.

Khi khả năng chịu lỗi quan trọng hơn hiệu suất I/O, nên sử dụng mảng RAID 1 để tạo bản sao dữ liệu của bạn để dự phòng thêm:

## Trình quản lý vòng đời dữ liệu của Amazon (DLM) dành cho bản kết xuất nhanh tự động

Amazon DLM tự động hóa việc tạo, lưu giữ và xóa bản kết xuất nhanh EBS, giảm chi phí quản lý thủ công và hỗ trợ tuân thủ quy định. DLM cho phép quản trị viên:

- Thực thi lịch sao lưu thường xuyên để bảo vệ dữ liệu quan trọng.
- Giữ lại ảnh snapshot để tuân thủ.
- Giảm chi phí lưu trữ bằng cách xóa ảnh snapshot cũ.

## EBS Ảnh snapshot ổ đĩa và lưu giữ bản sao lưu

Các ổ EBS có thể được sao lưu thông qua ảnh snapshot, được tăng dần và lưu trữ trong Amazon S3, cung cấp giải pháp sao lưu bền bỉ và có thể mở rộng. Ảnh snapshot cho phép khôi phục tại một thời điểm nhưng thời gian lưu giữ để sao lưu tự động chỉ là 35 ngày.
