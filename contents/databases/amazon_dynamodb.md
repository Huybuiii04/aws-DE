# Amazon DynamoDB

## Note ôn thi DEA-C01

- **Thiết kế theo access pattern**. Partition key phân phối dữ liệu, sort key sắp thứ tự trong cùng khóa partition. `Query` cần giá trị partition key; `Scan` đọc bảng/index rộng. FilterExpression lọc sau khi đọc, nên thường không tiết kiệm read capacity.
- **GSI** cho khóa truy vấn khác và chỉ eventual consistency. **LSI** dùng cùng partition key, sort key khác, tạo lúc tạo bảng và có thể đọc strongly consistent. Đọc trực tiếp base table có thể yêu cầu strong consistency.
- **On-demand** hợp tải khó dự đoán; **provisioned + auto scaling** hợp tải có thể hoạch định. Hot key cần sửa thiết kế phân bố. DAX cache đọc cho mẫu phù hợp. Streams ghi thay đổi item để kích Lambda hoặc xử lý CDC.
- **Tự kiểm tra.** Bảng dùng khóa `order_id`, cần tìm đơn theo khách hàng và sắp theo ngày? Tạo GSI với `customer_id` làm partition key và ngày làm sort key, chấp nhận eventual consistency.

[DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) · [Secondary indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/SecondaryIndexes.html)

---

Amazon DynamoDB là cơ sở dữ liệu NoSQL được quản lý hoàn toàn, serverless, được thiết kế cho các ứng dụng hiệu suất cao. DynamoDB cung cấp độ trễ mili giây một chữ số ở mọi quy mô, hỗ trợ các mô hình dữ liệu tài liệu và khóa-giá trị cho nhiều trường hợp sử dụng. Kiến trúc serverless của nó giải phóng các nhà phát triển khỏi việc cung cấp hoặc quản lý máy chủ, cho phép họ tập trung vào phát triển ứng dụng thay vì bảo trì cơ sở dữ liệu.

Ngoài hiệu suất cao, DynamoDB còn cung cấp tính năng bảo mật tích hợp, sao chép giữa các khu vực thông qua các bảng toàn cầu và mô hình định giá linh hoạt thích ứng với các nhu cầu thông lượng khác nhau. Nó tích hợp rộng rãi với các dịch vụ AWS khác như AWS CloudFormation, Amazon CloudWatch, Amazon S3, IAM và AWS Auto Scaling, hợp lý hóa khả năng mở rộng và vận hành dễ dàng.

DynamoDB Streams mở rộng hơn nữa chức năng của DynamoDB bằng cách cho phép xử lý dữ liệu theo thời gian thực, vì nó nắm bắt luồng thông tin theo thứ tự, liên tục về các thay đổi đối với các mục trong bảng.

## Chế độ công suất

Amazon DynamoDB cung cấp hai chế độ dung lượng để xử lý thông lượng bảng:

### Công suất theo yêu cầu

Với chế độ công suất theo yêu cầu, DynamoDB tự động thay đổi quy mô dựa trên nhu cầu workload mà không cần lập kế hoạch công suất trước. Mô hình trả tiền cho mỗi yêu cầu này lý tưởng cho các ứng dụng có lưu lượng truy cập không thể đoán trước hoặc thay đổi.

### Công suất cung cấp

Trong chế độ dung lượng được cung cấp, bạn chỉ định thông lượng đọc và ghi cần thiết. Phù hợp nhất cho các ứng dụng có workload có thể dự đoán được, chế độ này cho phép tối ưu hóa chi phí cho các mẫu lưu lượng truy cập ổn định. thông lượng được đo bằng đơn vị công suất:

- **Đơn vị công suất đọc (RCU):** Một RCU cung cấp một lần đọc nhất quán mạnh mẽ mỗi giây (hoặc hai lần đọc cuối cùng nhất quán) cho các mục có kích thước tối đa 4 KB.
- **Đơn vị công suất ghi (WCU):** Một WCU hỗ trợ một yêu cầu ghi mỗi giây cho các mục có kích thước tối đa 1 KB.

#### Đọc tính nhất quán

- **Số lần đọc nhất quán cao:** Trả về phiên bản dữ liệu mới nhất, đảm bảo rằng lần đọc phản ánh ngay lập tức mọi lần ghi trước đó.
- **ESố lần đọc nhất quán cuối cùng:** Cung cấp tùy chọn đọc hiệu quả hơn về mặt chi phí, mặc dù các lần ghi gần đây có thể không được phản ánh ngay lập tức.

Tính toán ví dụ:

1. 9 lần đọc nhất quán mạnh mẽ mỗi giây đối với các mục 4 KB yêu cầu 9 RCU.
2. Cuối cùng, 16 lần đọc nhất quán mỗi giây đối với các mục 12 KB yêu cầu 24 RCU.
3. Viết 10 mục mỗi giây ở tốc độ 2 KB mỗi mục cần 20 WCU.
4. Viết 6 mục mỗi giây với dung lượng 4,5 KB, cần tổng cộng 30 WCU.

Bảng điều khiển quản lý AWS bao gồm Công cụ tính toán công suất để giúp ước tính RCU và WCU dựa trên yêu cầu ứng dụng.

## Chỉ số phụ

Mỗi bảng DynamoDB chứa các mục có thể nhận dạng duy nhất bằng khóa chính. Khóa chính này có thể là:

- **Đơn giản:** Một khóa phân vùng duy nhất.
- **Composite:** Một khóa phân vùng và một khóa sắp xếp, cho phép nhiều mục có cùng khóa phân vùng được lưu trữ cùng nhau.

### Chỉ số thứ cấp toàn cầu (GSI)

GSI cung cấp các mẫu truy cập linh hoạt bằng cách cho phép truy vấn trên các thuộc tính khóa không chính. Chúng hoạt động với khả năng được cung cấp độc lập và có thể được thêm vào bất kỳ lúc nào, ngay cả vào các bảng hiện có.

#### Ví dụ: Bảng BlogPosts

**Khóa chính:**

- **Khóa phân vùng:** `AuthorID` (mã định danh duy nhất cho mỗi tác giả).
- **Khóa sắp xếp:** `PostID` (mã định danh duy nhất cho mỗi bài đăng).

**Thuộc tính:**

- `Title`, `Content`, `Category`, `PublishDate`

**Global Chỉ mục phụ:** Cho phép truy vấn dựa trên `Category` và `PublishDate` để truy xuất các bài đăng theo danh mục, được sắp xếp theo ngày xuất bản.

### Chỉ số phụ cục bộ (LSI)

LSI nâng cao tính linh hoạt của truy vấn trong các phân vùng bằng cách cho phép các thuộc tính khóa sắp xếp bổ sung trong khi vẫn giữ nguyên khóa phân vùng. Không giống như GSI, LSI phải được xác định khi tạo bảng và chia sẻ khóa phân vùng với bảng cơ sở. LSI cho phép tối đa năm trên mỗi bảng, cung cấp các mẫu truy cập bằng cách chiếu các thuộc tính không khóa bổ sung để truy vấn hiệu quả. Quan trọng, LSI có cùng khả năng đọc và ghi như bảng cơ sở.

## Phân phối dữ liệu

Dữ liệu trong DynamoDB được phân phối trên nhiều phân vùng dựa trên **khóa phân vùng**. Sự phân phối này có thể dẫn đến "phân vùng nóng" nếu một tập hợp con nhỏ các khóa phân vùng nhận được phần lớn lưu lượng truy cập, có khả năng gây ra sự cố điều tiết. Tối ưu hóa thiết kế khóa phân vùng, chẳng hạn như sử dụng ** phím có số lượng cao**, giúp phân phối tải đồng đều trên các phân vùng để ngăn ngừa sự cố phân vùng nóng.

## Tự động mở rộng (Auto Scaling) và hiệu suất

 Mặc dù DynamoDB Auto Scaling có hiệu quả trong việc điều chỉnh dần công suất để đáp ứng với việc thay đổi mô hình truy cập, nhưng không phải lúc nào nó cũng có thể mở rộng quy mô đủ nhanh để đáp ứng lưu lượng truy cập tăng đột ngột, lớn, chẳng hạn như những lưu lượng được mong đợi trong một sự kiện giảm giá lớn. Auto Scaling điều chỉnh các đơn vị công suất dựa trên các chỉ số và ngưỡng sử dụng được xác định trước, điều này có thể gây ra độ trễ giữa thời điểm bắt đầu nhu cầu tăng và hành động mở rộng quy mô, có khả năng dẫn đến Ngoại lệ thông lượng được cung cấp trong thời gian lưu lượng truy cập tăng nhanh.

Ứng dụng Auto Scaling với lịch trình được xác định trước là lý tưởng cho tình huống này, vì nó cho phép công ty tự động mở rộng quy mô công suất DynamoDB trong những khoảng thời gian đã biết có lưu lượng truy cập cao và giảm quy mô trong thời gian lưu lượng truy cập thấp.

## Bộ nhớ đệm với Bộ tăng tốc DynamoDB (DAX)

Khi các tập dữ liệu phát triển, thiết kế khóa chính vẫn rất quan trọng, nhưng đối với workload cần đọc nhiều, việc triển khai bộ nhớ đệm trong bộ nhớ có thể là yếu tố thay đổi cuộc chơi trong việc duy trì hiệu suất cao.

DAX là bộ nhớ đệm trong bộ nhớ giúp giảm thời gian đọc xuống còn micro giây cho các ứng dụng hiệu suất cao. Nó hỗ trợ:

- **Item Cache:** Lưu trữ các mục dựa trên các giá trị khóa chính cho các yêu cầu GetItem.
- **Query Cache:** Lưu trữ các tập hợp kết quả cho các hoạt động Truy vấn và Quét.

Cụm DAX bao gồm một hoặc nhiều nút. Mỗi nút chạy phiên bản riêng của phần mềm bộ nhớ đệm DAX. Một trong các nút đóng vai trò là nút chính cho cụm. Các nút bổ sung (nếu có) đóng vai trò là bản sao đọc.

Trong cụm DAX, việc điều tiết có thể xảy ra nếu tốc độ yêu cầu vượt quá khả năng của chính cụm DAX. Việc thêm nhiều nút hơn vào cụm sẽ tăng công suất của cụm và có thể giúp giảm thiểu sự cố này hoặc bổ sung logic thử lại.

## Bảng toàn cầu

Các bảng toàn cầu của DynamoDB cung cấp khả năng sao chép đa vùng, đa hoạt động, khiến nó trở nên lý tưởng cho các ứng dụng phân tán toàn cầu yêu cầu truy cập có độ trễ thấp. Các thay đổi dữ liệu lan truyền đến tất cả các vùng AWS được chỉ định, cho phép người dùng truy cập dữ liệu với độ trễ tối thiểu từ mọi nơi trên thế giới.

Các bảng toàn cầu DynamoDB lý tưởng cho các ứng dụng có quy mô lớn với người dùng phân tán trên toàn cầu. Trong môi trường như vậy, người dùng mong đợi hiệu suất ứng dụng rất nhanh. Các bảng toàn cầu cung cấp tính năng sao chép đa hoạt động tự động cho các Khu vực AWS trên toàn thế giới. Chúng cho phép bạn cung cấp quyền truy cập dữ liệu có độ trễ thấp cho người dùng của mình bất kể họ ở đâu.

- **Monitoring:** Bạn có thể sử dụng CloudWatch để quan sát số liệu `ReplicationLatency`. Điều này theo dõi thời gian đã trôi qua kể từ khi một mục được ghi vào bảng bản sao cho đến khi mục đó xuất hiện trong một bản sao khác trong bảng chung. Nó được biểu thị bằng mili giây và được phát ra cho mọi cặp Vùng nguồn và Vùng đích. Số liệu này được lưu giữ tại Khu vực nguồn. Đây là số liệu CloudWatch duy nhất được cung cấp bởi Global Tables v2

- **Thời gian tồn tại (TTL):** Với các bảng chung, bạn định cấu hình TTL trong một Khu vực và cài đặt đó được tự động sao chép sang (các) Khu vực khác. Khi một mục bị xóa thông qua quy tắc TTL, công việc đó được thực hiện mà không tiêu tốn Đơn vị ghi trên bảng nguồn - nhưng (các) bảng đích sẽ phải chịu chi phí Đơn vị ghi được sao chép.

- **Tính nhất quán:** Các bảng toàn cầu sử dụng phương pháp đối chiếu người viết cuối cùng sẽ thắng để xử lý xung đột ghi, điều này có thể xảy ra khi nhiều ứng dụng cập nhật cùng một mục ở các khu vực khác nhau cùng một lúc. Cách tiếp cận này đơn giản hóa thiết kế cho nhà phát triển bằng cách tự động giải quyết xung đột mà không cần logic giải quyết xung đột tùy chỉnh.

- **Streams:** Mỗi bảng toàn cầu duy trì Luồng DynamoDB riêng của nó để ghi lại tất cả các thao tác ghi được thực hiện trên bảng. Luồng này bao gồm các hoạt động ghi từ mọi khu vực tạo thành một phần của bảng toàn cầu. Nếu bạn muốn ghi cục bộ được xử lý nhưng không muốn ghi sao chép, bạn có thể thêm thuộc tính Vùng của riêng mình vào từng mục. Sau đó, bạn có thể sử dụng bộ lọc sự kiện Lambda để chỉ gọi Lambda để ghi trong Khu vực cục bộ.

## Luồng

Luồng Amazon DynamoDB là luồng thông tin được sắp xếp theo thứ tự về các thay đổi đối với các mục trong bảng Amazon DynamoDB. Khi bạn bật luồng trên bảng, DynamoDB sẽ nắm bắt thông tin về mọi sửa đổi đối với các mục dữ liệu trong bảng. Bất cứ khi nào một ứng dụng tạo, cập nhật hoặc xóa các mục trong bảng, DynamoDB Streams sẽ ghi một bản ghi luồng với các thuộc tính khóa chính của các mục đã được sửa đổi. Bản ghi luồng chứa thông tin về việc sửa đổi dữ liệu đối với mục **single** trong bảng DynamoDB. Nó có thể được kết nối với chức năng AWS Lambda sẽ được kích hoạt để phản ứng với những thay đổi này.

Một luồng bao gồm các bản ghi luồng. Mỗi bản ghi luồng thể hiện một sửa đổi dữ liệu duy nhất trong bảng DynamoDB mà luồng đó thuộc về. Mỗi bản ghi luồng được gán một số thứ tự, phản ánh thứ tự bản ghi được xuất bản lên luồng.

Các bản ghi luồng được sắp xếp thành các nhóm hoặc shard. Mỗi shard hoạt động như một nơi chứa nhiều bản ghi luồng và chứa thông tin cần thiết để truy cập và lặp qua các bản ghi này. Các bản ghi luồng trong shard sẽ tự động bị xóa **sau 24 giờ**.

Bạn có thể bật luồng trên bảng mới khi tạo luồng bằng AWS CLI hoặc một trong các SDK AWS. Bạn cũng có thể bật hoặc tắt luồng trên bảng hiện có hoặc thay đổi cài đặt của luồng. DynamoDB Streams hoạt động không đồng bộ, do đó không có tác động đến hiệu suất trên bảng nếu bạn bật luồng.

AWS duy trì các endpoint riêng biệt cho DynamoDB và DynamoDB Streams. Để làm việc với các bảng và chỉ mục cơ sở dữ liệu, ứng dụng của bạn phải truy cập endpoint DynamoDB. Để đọc và xử lý các bản ghi DynamoDB Streams, ứng dụng của bạn phải truy cập endpoint DynamoDB Streams trong cùng Khu vực. Để đọc và xử lý luồng, ứng dụng của bạn phải kết nối với endpoint DynamoDB Streams và đưa ra yêu cầu API.

## Hỗ trợ PartiQL

PartiQL, ngôn ngữ truy vấn tương thích với SQL, cung cấp cú pháp SQL quen thuộc để quản lý dữ liệu trong DynamoDB. Có sẵn thông qua Bảng điều khiển quản lý AWS, NoSQL Workbench, CLI và DynamoDB API, PartiQL đơn giản hóa việc truy vấn, cập nhật và xóa dữ liệu cho các nhà phát triển đã quen với SQL.
