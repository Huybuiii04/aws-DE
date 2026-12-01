# AWS Step Functions

## Note ôn thi DEA-C01

- **Step Functions** điều phối bằng state machine. `Task` gọi dịch vụ, `Choice` rẽ nhánh, `Parallel` chạy các nhánh khác nhau, `Map` áp dụng cùng chuỗi bước lên nhiều phần tử. Dùng service integration để gọi Glue, Batch hoặc Lambda.
- **Standard** phục vụ workflow dài có lịch sử thực thi chi tiết và mẫu chờ job/callback hỗ trợ. **Express** hợp workflow ngắn, lưu lượng cao. Đặt `Retry` cho lỗi tạm thời và `Catch` cho nhánh xử lý lỗi. Thiết kế bước ghi có thể chạy lại an toàn.
- **Tự kiểm tra.** Phải chờ Glue job xong rồi mới load kết quả và gửi báo lỗi nếu job thất bại? Dùng Standard với tích hợp Glue `.sync`, `Retry` và `Catch` phù hợp.

[Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html) · [Standard và Express](https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html)

---

AWS Step Functions là một dịch vụ được quản lý hoàn toàn cho phép thiết kế và thực hiện các quy trình công việc, được gọi là **state machine**. Step Functions giúp dễ dàng điều phối và sắp xếp các vi dịch vụ, ứng dụng serverless và hệ thống phân tán. Bằng cách xác định quy trình công việc một cách trực quan và khai báo, nhà phát triển có thể lập mô hình các quy trình phức tạp, kết hợp xử lý lỗi và theo dõi lịch sử thực thi một cách hiệu quả.

## Các khái niệm chính

### Máy trạng thái

- A **quy trình** trong Step Functions được gọi là ** máy trạng thái**.
- Mỗi bước trong quy trình làm việc được thể hiện dưới dạng **state**.
- Máy trạng thái xác định luồng thực thi và logic để chuyển đổi giữa các trạng thái.

### Các loại tiểu bang

AWS Step Functions cung cấp nhiều loại trạng thái khác nhau để phù hợp với các yêu cầu quy trình làm việc đa dạng:

1. **Trạng thái nhiệm vụ**:
   - Đại diện cho một đơn vị công việc, chẳng hạn như gọi:
     - Chức năng AWS Lambda.
     - endpoint API Gateway.
     - Tích hợp SDK AWS (ví dụ: tương tác với DynamoDB, S3, v.v.).
     - API của bên thứ ba.
   - Tập trung vào việc thực thi các hành động nhưng **không bao gồm logic phân nhánh**.

2. **Trạng thái lựa chọn**:
   - Thêm logic điều kiện bằng cách đánh giá **Quy tắc lựa chọn** (ví dụ: so sánh) với dữ liệu đầu vào.
   - Cho phép quy trình công việc lựa chọn giữa nhiều nhánh thực thi.
   - Lý tưởng cho quy trình làm việc năng động trong đó bước tiếp theo phụ thuộc vào đặc điểm của đầu vào.
   - Trường hợp sử dụng ví dụ:
     - Quy trình làm việc quyết định xem có chuyển đổi dữ liệu hay không trước khi tải dữ liệu đó vào Amazon DynamoDB, dựa trên nội dung của dữ liệu.

3. **Trạng thái chờ**:
   - Trì hoãn việc thực thi trong một thời gian nhất định hoặc cho đến một dấu thời gian nhất định.
   - Hữu ích cho các tình huống yêu cầu phối hợp dựa trên thời gian giữa các bước.

4. **Trạng thái song song**:
   - Thực hiện đồng thời nhiều nhánh của quy trình công việc.
   - Tổng hợp kết quả từ tất cả các nhánh song song trước khi tiếp tục quy trình làm việc.
   - Hữu ích cho việc xử lý các tác vụ có thể được thực thi đồng thời.
   - **Note**: Không bao gồm logic có điều kiện để chọn đường dẫn.

5. **Bản đồ trạng thái**:
   - Lặp lại một tập hợp các mục (ví dụ: mảng JSON) và thực hiện các bước cho từng mục.
   - Cho phép xử lý hàng loạt hoặc song song các bộ dữ liệu, chẳng hạn như:
     - Xử lý tệp trong bucket S3.
     - Chạy tính toán trên dữ liệu CSV.
   - Đặc biệt có liên quan đến các nhiệm vụ kỹ thuật dữ liệu.
   - **Note**: Giống như Song song, trạng thái Bản đồ không đánh giá các điều kiện để chọn đường dẫn.

6. **Đạt trạng thái**:
   - Chuyển dữ liệu đầu vào sang đầu ra mà không sửa đổi.
   - Hữu ích cho việc thử nghiệm hoặc giữ chỗ trong quy trình làm việc.

7. **Trạng thái thành công**:
   - Đánh dấu một quy trình công việc là đã hoàn thành thành công.

8. **Trạng thái lỗi**:
   - Đánh dấu quy trình làm việc là không thành công bằng một thông báo lỗi được chỉ định.

## Tính năng và lợi ích

### Trực quan hóa quy trình làm việc

- Step Functions cung cấp **hình ảnh hóa dễ sử dụng** của quy trình làm việc:
  - Các biểu diễn đồ họa hiển thị luồng thực thi và logic phân nhánh.
  - Đơn giản hóa việc gỡ lỗi và giám sát.

### Cơ chế xử lý lỗi và thử lại

- Khả năng xử lý lỗi nâng cao bao gồm:
  - **Retries**: Tự động thử lại các bước không thành công dựa trên tiêu chí có thể định cấu hình.
  - **Catch**: Ghi lại các lỗi cụ thể và chuyển hướng đến các bước hoặc quy trình công việc thay thế.

### Lịch sử kiểm tra và thực hiện

- Step Functions tự động ghi lại **lịch sử thực hiện**, cho phép:
  - Theo dõi đầu vào, đầu ra và chuyển tiếp cho từng bước.
  - Kiểm tra quy trình công việc để gỡ lỗi và tuân thủ.

### Chờ các trạng thái để lập kế hoạch

- Trạng thái **Wait** cho phép quy trình công việc:
  - Tạm dừng thực hiện trong một khoảng thời gian tùy ý.
  - Đồng bộ hóa các quy trình hoặc chờ đợi các sự kiện bên ngoài.

### Khả năng mở rộng và hiệu suất

- Step Functions có thể xử lý nhiều trường hợp sử dụng, từ các trình tự đơn giản đến quy trình công việc phức tạp bao gồm hàng nghìn bước.
- Quy trình công việc có thể chạy với thời gian thực hiện tối đa là **1 năm**, giúp quy trình này phù hợp với các quy trình chạy dài.

## Trường hợp sử dụng

1. **Chuyển đổi và tải dữ liệu**:
   - Sử dụng **Choice States** để đánh giá xem dữ liệu có cần chuyển đổi hay không trước khi tải vào cơ sở dữ liệu như DynamoDB hoặc Redshift.

2. **Xử lý hàng loạt**:
   - Sử dụng **Map States** để xử lý các tập dữ liệu lớn (ví dụ: đối tượng JSON, S3, tệp CSV).

3. **Thực thi song song**:
   - Sử dụng **Parallel States** để xử lý đồng thời nhiều tác vụ độc lập, chẳng hạn như phân tích nhật ký và tạo báo cáo đồng thời.

4. **Quy trình làm việc dựa trên thời gian**:
   - Sử dụng **Wait States** cho thời gian trễ hoặc các sự kiện đã lên lịch (ví dụ: chờ hệ thống bên ngoài phản hồi).

5. **Khả năng phục hồi lỗi**:
   - Triển khai các chính sách thử lại và cơ chế bắt lỗi cho các quy trình công việc tương tác với các dịch vụ hoặc API không đáng tin cậy.

6. **Dàn nhạc serverless**:
   - Tích hợp Step Functions với AWS Lambda để điều phối các vi dịch vụ serverless.

---

## Tích hợp với các dịch vụ AWS khác

AWS Step Functions có thể điều phối các quy trình công việc liên quan đến nhiều dịch vụ AWS khác nhau, bao gồm:

- **AWS Lambda**: Kích hoạt các chức năng serverless để tính toán hoặc xử lý.
- **Amazon S3**: Xử lý các tệp hoặc đối tượng được tải lên.
- **Amazon DynamoDB**: Lưu trữ hoặc truy xuất dữ liệu liên quan đến quy trình làm việc.
- **Amazon SQS**: Quản lý hàng đợi tin nhắn như một phần của quy trình làm việc.
- **Amazon SNS**: Gửi thông báo hoặc kích hoạt các hệ thống hạ nguồn.
- **Amazon API Gateway**: Gọi các API bên ngoài như một phần của quy trình làm việc.

Step Functions cũng hỗ trợ **tích hợp dịch vụ** với hơn 200 dịch vụ AWS, cho phép tự động hóa quy trình làm việc liền mạch trên hệ sinh thái AWS.

## Bảng tóm tắt tính năng

| **Tính năng**             | ** Mô tả**                                                                                     |
|--------------------------|-----------------------------------------------------------------------------------------------------|
| **Trực quan hóa**        | Cung cấp biểu diễn đồ họa của quy trình công việc để gỡ lỗi và quản lý dễ dàng hơn.                |
| **Xử lý lỗi**       | Hỗ trợ cơ chế thử lại và bắt cho quy trình công việc mạnh mẽ.                                        |
| **Trạng thái chờ**          | Cho phép trì hoãn thời gian hoặc lập kế hoạch trong quy trình làm việc.                                             |
| **ELịch sử thực thi**    | Tự động ghi lại đầu vào, đầu ra và chuyển tiếp cho từng bước.                              |
| **Quy trình làm việc kéo dài**| Thời gian thực hiện tối đa 1 năm, phù hợp với các quy trình chạy dài.                             |
| **Thực thi song song**   | Cho phép thực thi đồng thời nhiều nhánh bằng trạng thái Song song.                           |
| **Xử lý hàng loạt**     | Xử lý bộ sưu tập các mục có trạng thái Bản đồ.                                                   |
| **DRa quyết định động**| Chỉ đạo quy trình công việc dựa trên dữ liệu đầu vào với trạng thái Lựa chọn.                                         |
