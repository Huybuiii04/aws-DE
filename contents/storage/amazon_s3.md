# Amazon S3

## Note ôn thi DEA-C01

- **S3 là object storage** cho raw, curated và output của data lake. Key/prefix tổ chức dữ liệu. S3 có strong consistency cho các thao tác object và LIST sau khi ghi/xóa thành công. S3 Tables dùng table bucket quản lý bảng Iceberg.
- **Định dạng và layout**: Parquet/ORC, nén, partition theo mẫu truy vấn và gộp small files giúp Athena/Glue giảm scan và overhead. Dùng multipart upload cho object lớn; dùng byte-range GET khi biết đoạn byte cần đọc. S3 Select là tính năng cũ đã đóng cho khách hàng mới.
- **Vòng đời**: Standard cho truy cập thường xuyên, Intelligent-Tiering khi mẫu truy cập khó đoán, Glacier cho archive với retrieval khác nhau theo class. Lifecycle chuyển class/hết hạn; với versioning, phân biệt current, noncurrent và delete marker.
- **Bảo vệ và sao chép**: Block Public Access, bucket policy, IAM, SSE-KMS theo yêu cầu. Object Lock cung cấp WORM trên version. Replication cần versioning hai phía và sao chép bất đồng bộ. S3 Batch Replication xử lý object hiện có theo điều kiện.
- **Tự kiểm tra.** Muốn giữ bản ghi audit không bị xóa trong 7 năm và chuyển sang lớp lưu trữ lạnh? Dùng versioning, Object Lock retention phù hợp và Lifecycle transition. Xem yêu cầu thời gian restore để chọn class.

[Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) · [S3 Select](https://docs.aws.amazon.com/AmazonS3/latest/userguide/selecting-content-from-objects.html) · [S3 Tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables.html)

---

S3 là dịch vụ lưu trữ đối tượng của Amazon Web Services, cung cấp khả năng mở rộng, tính khả dụng của dữ liệu, bảo mật và hiệu suất hàng đầu trong ngành. Điều này có nghĩa là khách hàng thuộc mọi quy mô và ngành nghề có thể sử dụng nó để lưu trữ và bảo vệ bất kỳ lượng dữ liệu nào cho nhiều trường hợp sử dụng, chẳng hạn như trang web, ứng dụng di động, sao lưu và khôi phục, lưu trữ, ứng dụng doanh nghiệp, thiết bị IoT và phân tích dữ liệu lớn.

## Cấu trúc đối tượng

Một đối tượng bao gồm những điều sau đây:

- **Key** – Tên mà bạn gán cho một đối tượng. Bạn sử dụng khóa đối tượng để lấy đối tượng.
- **Version ID** – Trong một bucket, khóa và ID phiên bản sẽ xác định duy nhất một đối tượng.
- **Value** – Nội dung bạn đang lưu trữ.
- **Metadata** – Một tập hợp các cặp tên-giá trị mà bạn có thể lưu trữ cùng với đối tượng. Siêu dữ liệu không được mã hóa khi được lưu trữ trong Amazon S3.
- **Subresources** – Được sử dụng để lưu trữ thông tin dành riêng cho đối tượng như Thông tin kiểm soát truy cập và Lớp lưu trữ.
- **Thông tin kiểm soát truy cập** – Thông tin kiểm soát quyền truy cập vào đối tượng.

## Amazon S3 Transfer Acceleration (S3TA)

Amazon S3 Transfer Acceleration (S3TA) có thể tăng tốc độ truyền nội dung đến và từ Amazon S3 lên tới 50-500 để truyền khoảng cách xa các vật thể lớn hơn. Những khách hàng có ứng dụng web hoặc thiết bị di động có nhiều người dùng hoặc ứng dụng được lưu trữ ở xa bucket S3 của họ có thể trải nghiệm tốc độ tải lên và tải xuống lâu dài và thay đổi qua Internet. S3 Transfer Acceleration (S3TA) làm giảm sự thay đổi trong định tuyến, tắc nghẽn và tốc độ Internet có thể ảnh hưởng đến việc truyền và rút ngắn khoảng cách một cách hợp lý đến S3 cho các ứng dụng từ xa.

S3TA cải thiện hiệu suất truyền tải bằng cách định tuyến lưu lượng truy cập thông qua Amazon CloudFront Vị trí biên được phân phối trên toàn cầu trở lên mạng đường trục của AWS và bằng cách sử dụng tối ưu hóa giao thức mạng. Đối với các ứng dụng tương tác với bucket Amazon S3 qua S3 API từ bên ngoài khu vực bucket của bạn, S3TA giúp tránh sự thay đổi trong định tuyến và tắc nghẽn Internet. Nó thực hiện điều này bằng cách định tuyến các nội dung tải lên và tải xuống của bạn qua hạ tầng mạng toàn cầu của AWS, do đó bạn có được lợi ích của các tối ưu hóa mạng của AWS.

Không có phí truyền dữ liệu S3 khi dữ liệu được truyền từ internet. Ngoài ra với S3TA, bạn chỉ phải trả tiền cho những lượt truyền dữ liệu được tăng tốc.

## Thông báo

Tính năng thông báo Amazon S3 cho phép bạn nhận thông báo khi một số sự kiện nhất định xảy ra trong bucket của bạn. Để bật thông báo, trước tiên bạn phải thêm cấu hình thông báo xác định các sự kiện bạn muốn Amazon S3 xuất bản và các điểm đến mà bạn muốn Amazon S3 gửi thông báo (có thể là SNS, SQS (tiêu chuẩn, không phải FIFO), Lambda).

Thông báo sự kiện Amazon S3 có thể được tận dụng để tự động kích hoạt công việc **AWS Glue DataBrew** khi dữ liệu mới được tải lên bucket S3. Việc tích hợp này cho phép ** xử lý quy trình chuẩn bị dữ liệu theo thời gian thực**, đảm bảo các bộ dữ liệu luôn cập nhật để phân tích. Bằng cách tự động bắt đầu các tác vụ xử lý dữ liệu khi có tệp mới, quy trình này có thể được sắp xếp hợp lý để mang lại hiệu quả cao hơn trong việc quản lý và phân tích dữ liệu.

## Tuân thủ và bảo mật

- **Chính sách nhóm**: chính sách kiểm soát truy cập dựa trên tài nguyên mà bạn đính kèm trực tiếp vào nhóm Amazon S3. Nó xác định các quyền được cấp cho các hành động cụ thể (như `GET`, `PUT`, `DELETE`) trên các đối tượng trong nhóm. Các chính sách này sử dụng cú pháp JSON và có thể cấp hoặc từ chối quyền cho người dùng, nhóm hoặc vai trò AWS IAM, cũng như quyền truy cập hoặc truy cập công khai từ các tài khoản AWS cụ thể.

- **Danh sách điều khiển truy cập (ACL)**: cung cấp một cách đơn giản để kiểm soát quyền truy cập vào các đối tượng hoặc nhóm. Chúng cho phép bạn chỉ định người dùng hoặc nhóm nào có thể thực hiện các hành động cụ thể trên tài nguyên S3. Mặc dù hiệu quả đối với các trường hợp sử dụng đơn giản hơn, các chính sách ** bucket** hoặc ** IAM ** thường được ưu tiên để kiểm soát truy cập phức tạp hoặc linh hoạt hơn.

- **S3 Object Lock**: Amazon S3 Object Lock là một tính năng Amazon S3 cho phép bạn lưu trữ các đối tượng bằng mô hình ghi một lần, đọc nhiều (WORM). Bạn có thể sử dụng tính năng bảo vệ WORM cho các tình huống bắt buộc dữ liệu không được thay đổi hoặc xóa sau khi được ghi. Cho dù doanh nghiệp của bạn có yêu cầu đáp ứng các quy định tuân thủ trong lĩnh vực tài chính hoặc chăm sóc sức khỏe hay bạn chỉ muốn lưu giữ một bản sao vàng của hồ sơ kinh doanh để kiểm tra và đối chiếu sau này, Amazon S3 Object Lock là công cụ phù hợp với bạn. Khóa đối tượng có thể giúp ngăn các đối tượng bị xóa hoặc ghi đè trong một khoảng thời gian cố định hoặc vô thời hạn.
- **Emã hóa**:
  - **Mã hóa phía máy chủ**: Yêu cầu Amazon S3 mã hóa đối tượng của bạn trước khi lưu nó vào các đĩa trong trung tâm dữ liệu của nó và sau đó giải mã nó khi bạn tải xuống các đối tượng.
    - SSE-S3 (Khóa được quản lý S3): S3 quản lý tất cả các khóa và tự động xử lý mã hóa và giải mã. Sử dụng mã hóa AES-256.
    - SSE-KMS (Khóa được quản lý dịch vụ quản lý khóa AWS): Sử dụng AWS KMS để quản lý các khóa mã hóa, cho phép kiểm soát và kiểm tra nhiều hơn. Hỗ trợ xoay phím và kiểm soát truy cập bổ sung thông qua KMS AWS.
    - SSE-C (Khóa do khách hàng cung cấp): Bạn cung cấp khóa mã hóa của riêng mình để S3 sử dụng khi mã hóa và giải mã các đối tượng. S3 không lưu trữ khóa; chúng phải được cung cấp theo từng yêu cầu.
  - **Mã hóa phía máy khách**: Mã hóa phía máy khách là hành động mã hóa dữ liệu của bạn cục bộ để giúp đảm bảo tính bảo mật của dữ liệu trong quá trình truyền tải và khi nghỉ ngơi. Để mã hóa các đối tượng của bạn trước khi gửi chúng tới Amazon S3, hãy sử dụng Máy khách mã hóa Amazon S3. Amazon S3 nhận các đối tượng đã được mã hóa của bạn; Amazon S3 không đóng vai trò mã hóa hoặc giải mã đối tượng của bạn.
  - **AWS Key Management Service (AWS KMS)**: Cho phép bạn quản lý các khóa mã hóa phía máy chủ để mã hóa.
- **AWS CloudTrailZ**: ghi log các yêu cầu truy cập vào bucket S3 để biết đầy đủ ai đang truy cập dữ liệu và những hành động họ đang thực hiện.

Để truy cập dữ liệu một cách an toàn trong Amazon S3 bằng **AWS Glue** trong khi vẫn duy trì kiểm soát và kiểm tra truy cập nghiêm ngặt, điều quan trọng là phải triển khai kết hợp:

- **Mã hóa phía máy chủ (SSE)** với ** AWS Khóa do KMS quản lý** để mã hóa dữ liệu.
- Định cấu hình vai trò dịch vụ **AWS Glue** với các quyền cần thiết để sử dụng khóa KMS.

> Lưu ý: Bạn có thể thực thi rằng tất cả các đối tượng đều được mã hóa bằng cách thêm một điều kiện vào chính sách bucket từ chối mọi yêu cầu PUT không bao gồm tiêu đề `x-amz-server-side-encryption`.

## Các lớp lưu trữ Amazon S3

Amazon S3 cung cấp nhiều loại lưu trữ để đáp ứng các nhu cầu lưu trữ dữ liệu khác nhau, cung cấp các tùy chọn để tối ưu hóa chi phí, hiệu suất và độ bền dựa trên tần suất truy cập và yêu cầu lưu giữ. Dưới đây là các lớp lưu trữ chính:

- **S3 Standard**:
  - **Trường hợp sử dụng**: Dữ liệu được truy cập thường xuyên như nội dung hoạt động, ứng dụng di động và tệp trò chơi.
  - **Tính năng**: Độ bền cao (99,999999999% hoặc 11 9), độ trễ thấp và thông lượng cao.
  - **Chi phí**: Chi phí lưu trữ cao hơn để truy cập có độ trễ thấp và hiệu suất cao.

- **S3 Intelligent-Tiering**:
  - **Trường hợp sử dụng**: Dữ liệu có kiểu truy cập không thể đoán trước; lý tưởng cho các trường hợp tần số truy cập thay đổi theo thời gian.
  - **Tính năng**: được thiết kế để tối ưu hóa chi phí bằng cách tự động di chuyển dữ liệu đến tầng truy cập tiết kiệm chi phí nhất mà không ảnh hưởng đến hiệu suất hoặc chi phí vận hành. Nó hoạt động bằng cách lưu trữ các đối tượng ở hai tầng truy cập: một tầng được tối ưu hóa cho truy cập thường xuyên và một tầng khác có chi phí thấp hơn được tối ưu hóa cho truy cập không thường xuyên.
  - **Thời lượng lưu trữ tối thiểu**: 30 ngày.
  - **Chi phí**: Phí giám sát nhỏ cho mỗi đối tượng nhưng không tính thêm phí khi chuyển đổi cấp độ.

- **S3 Standard-IA (Truy cập không thường xuyên)**:
  - **Trường hợp sử dụng**: Dữ liệu được truy cập không thường xuyên yêu cầu tính khả dụng ngay lập tức khi cần, chẳng hạn như các bản sao lưu và tệp khắc phục thảm họa.
  - **Tính năng**: Độ bền và tính khả dụng cao nhưng được tối ưu hóa để giảm chi phí lưu trữ kèm theo phí truy xuất.
  - **Thời lượng lưu trữ tối thiểu**: 30 ngày.
  - **Chi phí**: Chi phí lưu trữ thấp hơn S3 Standard; áp dụng phí truy xuất.

- **S3 One Zone-IA**:
  - **Trường hợp sử dụng**: Dữ liệu không yêu cầu khả năng phục hồi đa AZ và có thể được tạo lại nếu bị mất, chẳng hạn như các tập dữ liệu tạm thời hoặc có thể tái tạo dễ dàng.
  - **Tính năng**: Tùy chọn chi phí thấp hơn S3 Standard-IA, lưu trữ dữ liệu trong một Vùng sẵn sàng duy nhất.
  - **Thời lượng lưu trữ tối thiểu**: 30 ngày.
  - **Chi phí**: Thấp hơn 20% so với S3 Standard-IA, với thời gian lưu trữ tối thiểu là 30 ngày.

- **S3 Glacier**:
  - **Trường hợp sử dụng**: Lưu trữ lưu trữ dài hạn trong đó tốc độ truy xuất có thể linh hoạt, chẳng hạn như dữ liệu tuân thủ và quy định.
  - **Tính năng**: Chi phí lưu trữ cực thấp với ba tùy chọn truy xuất—** Expedited**, ** Standard** và ** Bulk**—mỗi tùy chọn có thời gian truy xuất khác nhau.
  - **Thời lượng lưu trữ tối thiểu**: 90 ngày.
  - **Chi phí**: Chi phí lưu trữ dữ liệu thấp nhất với phí truy xuất thay đổi tùy theo tốc độ truy xuất.

- **S3 Glacier Deep Archive**:
  - **Trường hợp sử dụng**: Dữ liệu hiếm khi được truy cập, thường một hoặc hai lần một năm và có thể có thời gian truy xuất từ 12 đến 48 giờ.
  - **Tính năng**: Loại lưu trữ có chi phí thấp nhất trong S3, cung cấp tốc độ lưu trữ cực thấp.
  - **Thời lượng lưu trữ tối thiểu**: 180 ngày.
  - **Chi phí**: Rẻ hơn đáng kể so với S3 Glacier, lý tưởng cho dữ liệu được lưu trữ trong thời gian dài.

### Phân tích Amazon S3

Amazon S3 Analytics giúp bạn hiểu rõ hơn về cách sử dụng bộ nhớ và cách truy cập của mình, cho phép bạn đưa ra quyết định sáng suốt về các giải pháp lưu trữ hiệu quả nhất về mặt chi phí. Dịch vụ này hoạt động bằng cách phân tích dữ liệu S3 của bạn và tạo đề xuất dựa trên tần suất truy cập và các số liệu khác.

S3 Analytics kiểm tra các mẫu truy cập để xác định xem việc chuyển đổi đối tượng từ S3 Standard sang S3 Standard-IA (hoặc ngược lại) có giúp tiết kiệm chi phí hay không. Nó không hoạt động cho One Zone-IA hoặc Glacier.

## Quản lý vòng đời

Tính năng **Lifecycle Management** của Amazon S3 cho phép tự động chuyển đổi và xóa các đối tượng theo thời gian dựa trên các quy tắc cụ thể. Điều này đặc biệt hữu ích cho việc lưu trữ dữ liệu, tối ưu hóa chi phí và tuân thủ các chính sách lưu giữ dữ liệu.

- Cấu hình vòng đời **S3**: Bạn có thể xác định các quy tắc để quản lý chi phí lưu trữ dữ liệu và sắp xếp dữ liệu của mình dựa trên nhu cầu truy cập. Ví dụ:
  - **Quy tắc chuyển đổi**: Di chuyển các đối tượng sang lớp lưu trữ có chi phí thấp hơn sau một số ngày được chỉ định. Ví dụ: chuyển đổi đối tượng sang S3 Standard-IA sau 30 ngày hoặc sang S3 Glacier sau 365 ngày.
  - **EQuy tắc hết hạn**: Tự động xóa các đối tượng sau một khoảng thời gian được chỉ định, điều này có thể giúp tuân thủ và vệ sinh dữ liệu.
  - **Trường hợp sử dụng**: Quản lý dữ liệu hiệu quả trong suốt vòng đời của nó để giảm chi phí lưu trữ bằng cách di chuyển dữ liệu sang lớp lưu trữ tiết kiệm chi phí nhất dựa trên tần suất truy cập và yêu cầu lưu giữ.

Các lớp lưu trữ Amazon S3 có thể được cấu hình ở cấp đối tượng và một bucket duy nhất có thể chứa các đối tượng được lưu trữ trong nhiều lớp lưu trữ. Bạn có thể tải đối tượng trực tiếp lên bộ lưu trữ lớp hoặc sử dụng chính sách Vòng đời S3 để chuyển đối tượng.

## Tính năng S3 dành cho nhà phát triển

Để lưu trữ một trang web tĩnh trên Amazon S3, bạn định cấu hình bucket Amazon S3 để lưu trữ trang web, sau đó tải nội dung trang web của bạn lên bucket. Khi định cấu hình bucket làm trang web tĩnh, bạn bật tính năng lưu trữ trang web tĩnh, đặt quyền và thêm tài liệu chỉ mục. Tùy thuộc vào yêu cầu trang web của bạn, bạn cũng có thể định cấu hình các tùy chọn khác, bao gồm chuyển hướng, ghi log lưu lượng truy cập web và tài liệu lỗi tùy chỉnh.

Khi bạn định cấu hình bucket của mình dưới dạng trang web tĩnh, trang web này sẽ có sẵn tại endpoint trang web dành riêng cho Vùng AWS của bucket. Tùy thuộc vào Khu vực của bạn, endpoint trang web Amazon S3 của bạn tuân theo một trong hai định dạng sau: s3-website dash (-) Region <http://bucket-name.s3-website-Region.amazonaws.com>, s3-website dot (.) Region <http://bucket-name.s3-website.Region.amazonaws.com> Các URL này trả về tài liệu chỉ mục mặc định mà bạn định cấu hình cho trang web.

Tất cả các thao tác GET, PUT và LIST của Amazon S3 cũng như các thao tác thay đổi thẻ đối tượng, ACL hoặc siêu dữ liệu đều nhất quán mạnh mẽ. Những gì bạn viết là những gì bạn sẽ đọc và kết quả của DANH SÁCH sẽ phản ánh chính xác những gì có trong bucket.

- Điểm truy cập **S3**: Điểm truy cập Amazon S3, một tính năng của S3, đơn giản hóa việc truy cập dữ liệu cho mọi dịch vụ AWS hoặc ứng dụng khách hàng lưu trữ dữ liệu trong S3. Với Điểm truy cập S3, khách hàng có thể tạo các chính sách kiểm soát truy cập duy nhất cho từng điểm truy cập để dễ dàng kiểm soát quyền truy cập vào bộ dữ liệu được chia sẻ. Bạn cũng có thể kiểm soát việc sử dụng điểm truy cập bằng cách sử dụng sự hỗ trợ của Tổ chức AWS cho SCP AWS.

- **S3 Object Lambda**: Với S3 Object Lambda, bạn có thể thêm mã của riêng mình vào S3 NHẬN yêu cầu sửa đổi và xử lý dữ liệu khi dữ liệu được trả về ứng dụng. Lần đầu tiên, bạn có thể sử dụng mã tùy chỉnh để sửa đổi dữ liệu được trả về bởi các yêu cầu S3 GET tiêu chuẩn để lọc hàng, thay đổi kích thước hình ảnh một cách linh hoạt, sắp xếp lại dữ liệu bí mật, v.v. Được hỗ trợ bởi các chức năng AWS Lambda, mã của bạn chạy trên cơ sở hạ tầng được AWS quản lý hoàn toàn, loại bỏ nhu cầu tạo và lưu trữ các bản sao phái sinh của dữ liệu hoặc chạy proxy đắt tiền, tất cả đều không cần thay đổi đối với ứng dụng của bạn.

> Mẹo: S3 Object Lambda cho phép chuyển đổi dữ liệu động để đáp ứng các yêu cầu GET của S3, giúp có thể điều chỉnh lại PII một cách nhanh chóng cho các nhóm người dùng cụ thể mà không cần duy trì nhiều bản sao dữ liệu.

## Tối ưu hóa truy cập và truy xuất dữ liệu

### Amazon S3 Select

Amazon S3 Select là một khả năng Amazon S3 mới được thiết kế để chỉ lấy dữ liệu bạn cần từ một đối tượng, điều này có thể cải thiện đáng kể hiệu suất và giảm chi phí của các ứng dụng cần truy cập dữ liệu trong Amazon S3. Bạn không thể sử dụng tham số Tìm nạp phạm vi byte với S3 Select để duyệt qua bucket Amazon S3 và lấy byte đầu tiên của tệp.

Xin lưu ý rằng với Amazon S3 Select, bạn có thể quét một tập hợp con của một đối tượng bằng cách chỉ định một phạm vi byte để truy vấn bằng tham số ScanRange. Khả năng này cho phép bạn quét song song toàn bộ đối tượng bằng cách chia công việc thành các yêu cầu Amazon S3 Select riêng biệt cho một loạt phạm vi quét không chồng chéo. Sử dụng tham số Amazon S3 Select ScanRange và Bắt đầu tại (Byte) và Kết thúc tại (Byte).

### Tải lên nhiều phần

S3 Tính năng tải lên nhiều phần với xác thực tổng kiểm tra MD5 cho từng phần. Phương pháp này cho phép chia các tệp lớn thành các phần nhỏ hơn, mỗi phần được tải lên riêng biệt, với tính toàn vẹn của từng phần được xác minh thông qua tổng kiểm MD5. Điều này đảm bảo rằng mỗi phân đoạn của tệp được tải lên thành công và nội dung khớp chính xác giữa phiên bản tại chỗ và phiên bản được lưu trữ trong S3. Tải lên nhiều phần không chỉ cung cấp giải pháp mạnh mẽ để ngăn chặn hỏng tệp trong quá trình tải lên mà còn cung cấp một cách hiệu quả và tiết kiệm chi phí để truyền các tệp lớn bằng cách cho phép tải lên song song các phần và giảm tác động của lỗi. Phương pháp này phù hợp với nhu cầu của công ty về độ tin cậy trong việc tải tệp lên trong khi vẫn duy trì chi phí tối thiểu.

## Sao chép dữ liệu

- **Sao chép hàng loạt**: Phương pháp này cho phép bạn sao chép các đối tượng hiện có đã được tạo trước khi bật sao chép, cũng như khôi phục từ các lỗi sao chép trước đó. Bạn sử dụng Batch Operations để sao chép hàng loạt các đối tượng này, cho phép bạn khắc phục mọi lỗ hổng trong quá trình sao chép.
- **Sao chép liên vùng (CRR)**: Tính năng này tự động sao chép dữ liệu từ bucket Amazon S3 trong một vùng AWS sang một vùng khác. Lưu ý: Theo mặc định, CRR chỉ áp dụng cho các đối tượng mới được tạo sau khi bật tính năng sao chép. Định cấu hình sao chép cho các đối tượng hiện có có thể yêu cầu hỗ trợ từ Bộ phận hỗ trợ AWS.
- **Live Replication**: Tính năng này cung cấp tính năng sao chép dữ liệu liên tục, theo thời gian thực giữa các bucket. Mọi thay đổi được thực hiện đối với các đối tượng trong bucket nguồn sẽ được sao chép tự động và ngay lập tức sang bucket đích. Để thiết lập bản sao trực tiếp cho các đối tượng hiện có, bạn cần liên hệ với bộ phận Hỗ trợ AWS để được hỗ trợ.

> Lưu ý: Phiên bản phải được kích hoạt để nhân rộng.

Trong khi sao chép hàng loạt xử lý việc sao chép các đối tượng hiện có và khắc phục các sự cố sao chép trong quá khứ, thì sao chép trực tiếp tập trung vào việc sao chép liên tục, theo thời gian thực các đối tượng mới khi chúng được tạo hoặc sửa đổi. Sự khác biệt chính là bản sao trực tiếp hoạt động liên tục, trong khi bản sao hàng loạt là bản sửa lỗi một lần.

Bạn không thể trực tiếp sử dụng bảng điều khiển AWS S3 để định cấu hình sao chép giữa các vùng cho các đối tượng hiện có. Theo mặc định, sao chép **chỉ hỗ trợ sao chép các đối tượng Amazon S3 mới sau khi được bật bằng bảng điều khiển AWS S3**. Nếu bạn muốn kích hoạt tính năng sao chép trực tiếp cho các đối tượng hiện có cho vùng lưu trữ của mình, bạn phải liên hệ với bộ phận Hỗ trợ AWS và gửi phiếu hỗ trợ. Điều này là cần thiết để đảm bảo rằng bản sao được cấu hình đúng.

## Chia sẻ tài nguyên đa nguồn gốc (CORS)

CORS là cần thiết khi ứng dụng web trên một miền (ví dụ: <www.example.com>) cố gắng truy cập các tài nguyên được lưu trữ trong bucket S3 trên một miền khác (ví dụ: storage.example.com). Bằng cách thiết lập CORS trên bucket S3, bạn cho phép truy cập nhiều miền vào tài nguyên, cho phép ứng dụng web phía máy khách của bạn tương tác với các đối tượng trong bucket.

## Lập phiên bản và xóa điểm đánh dấu

Lập phiên bản là một tính năng trong Amazon S3 cho phép bạn bảo toàn, truy xuất và khôi phục mọi phiên bản của mọi đối tượng được lưu trữ trong một bucket. Khi bật phiên bản cho một bucket, S3 sẽ giữ nhiều phiên bản của một đối tượng, ngay cả khi đối tượng đó bị ghi đè hoặc bị xóa. Nó được áp dụng ở cấp độ bucket.

Sau khi bạn bật tính năng tạo phiên bản trên một bucket, S3 sẽ bắt đầu theo dõi tất cả các phiên bản của mọi đối tượng được tải lên bucket đó. Điều này bao gồm các nội dung tải lên mới, phiên bản sửa đổi và nội dung xóa. Mỗi lần bạn tải lên một đối tượng có cùng tên với một đối tượng hiện có trong bucket đã được lập phiên bản, S3 sẽ tạo một phiên bản mới. Mỗi phiên bản đối tượng có một ID phiên bản duy nhất. Bằng cách này, bạn có thể khôi phục phiên bản cũ hơn của một đối tượng, ngay cả khi nó bị ghi đè hoặc xóa. Điều này mang lại cho bạn khả năng khôi phục sau khi vô tình xóa hoặc ghi đè.

Khi tính năng lập phiên bản được bật trên một bucket, việc xóa đối tượng sẽ không xóa đối tượng đó vĩnh viễn. Thay vào đó, S3 tạo điểm đánh dấu xóa, đây là phiên bản đặc biệt hoạt động như một trình giữ chỗ cho biết đối tượng đã bị xóa.

## Ghi chú bổ sung

### Lệnh đồng bộ hóa S3

Lệnh đồng bộ S3 sử dụng API CopyObject để **sao chép các đối tượng giữa bucket Amazon S3**. Lệnh đồng bộ hóa liệt kê các bucket nguồn và bucket đích để xác định các đối tượng nằm trong bucket nguồn nhưng không có trong bucket đích. Lệnh này cũng xác định các đối tượng trong bucket nguồn có ngày LastModified khác với các đối tượng trong bucket đích. Lệnh đồng bộ hóa trên bucket được lập phiên bản chỉ sao chép phiên bản hiện tại của đối tượng, các phiên bản trước đó không được sao chép. Nếu thao tác không thành công, bạn có thể chạy lại lệnh đồng bộ mà không cần sao chép các đối tượng đã sao chép trước đó.

### Tối ưu hóa truyền tệp

- **Range HTTP Header**: Điều này cho phép bạn truy xuất các phạm vi byte cụ thể của một đối tượng để cải thiện thông lượng và tốc độ thử lại. Bằng cách sử dụng tiêu đề HTTP phạm vi trong yêu cầu Đối tượng GET, bạn có thể tìm nạp phạm vi byte từ một đối tượng, chỉ truyền phần được chỉ định. Bạn có thể sử dụng các kết nối đồng thời tới Amazon S3 để tìm nạp các phạm vi byte khác nhau từ trong cùng một đối tượng. Điều này giúp bạn đạt được thông lượng tổng hợp cao hơn so với yêu cầu toàn bộ đối tượng. Việc tìm nạp phạm vi nhỏ hơn của một đối tượng lớn cũng cho phép ứng dụng của bạn cải thiện thời gian thử lại khi yêu cầu bị gián đoạn.

### Các phương pháp hay nhất về Amazon S3

- Việc có khu vực tổ chức trong Amazon S3 cho phép xử lý trước dữ liệu trước khi chuyển sang các giai đoạn khác của quy trình. Ví dụ: AWS Glue có thể được sử dụng để xử lý các phép biến đổi và sửa đổi lược đồ trong khu vực tổ chức này. Cách tiếp cận này cung cấp một lớp trừu tượng và tự động hóa, xử lý các thay đổi lược đồ trôi chảy hơn và đảm bảo rằng dữ liệu được chuẩn bị ở định dạng chính xác cho quá trình xử lý tiếp theo.
- Phân vùng dữ liệu trong Amazon S3 theo thứ nguyên truy vấn phổ biến—chẳng hạn như ngày, nguồn hoặc khu vực—có thể cải thiện đáng kể hiệu suất truy vấn và giảm chi phí truy vấn trong Amazon Athena. Việc chuyển đổi dữ liệu sang định dạng cột hiệu quả, chẳng hạn như Apache Parquet, sẽ tối ưu hóa hơn nữa dữ liệu đó để truy vấn. Cách tiếp cận này đảm bảo rằng các truy vấn nhanh hơn, hiệu quả hơn và tiết kiệm chi phí hơn bằng cách giảm thiểu lượng dữ liệu được đọc từ S3.
- Việc tách dữ liệu nhạy cảm vào bucket S3 của riêng nó là một phần trong các biện pháp thực hành tốt nhất của AWS để bảo mật và quản trị dữ liệu.
- Khi cấu trúc các tập dữ liệu lớn trong Amazon S3, hãy cân nhắc sử dụng các định dạng nguồn mở như **Apache Iceberg** hoặc ** Delta Lake**. Các định dạng này cung cấp khả năng giao dịch, cho phép bạn áp dụng các bản cập nhật ** Change Data Capture (CDC)** mà không cần phải viết lại toàn bộ tệp.

> Bạn có biết không? **Apache Iceberg** là định dạng bảng mở hiện đại được thiết kế cho các bộ dữ liệu phân tích rất lớn. Nó quản lý các bộ sưu tập tệp dưới dạng bảng, cung cấp hỗ trợ cho các truy vấn chèn, cập nhật, xóa và du hành thời gian ở cấp độ bản ghi. Nó tích hợp tốt với AWS Glue để phát triển lược đồ và cập nhật CDC, khiến nó trở thành lựa chọn lý tưởng cho các hồ dữ liệu được lưu trữ trên S3.

# S3 Glacier

Amazon S3 Glacier là lớp lưu trữ lưu trữ được thiết kế để lưu trữ dữ liệu lâu dài. Nó cung cấp nhiều tùy chọn truy xuất khác nhau, mỗi tùy chọn có hiệu suất và sự cân bằng chi phí khác nhau. S3 Glacier cung cấp nhiều lớp lưu trữ khác nhau để truy xuất tùy thuộc vào tốc độ bạn cần truy cập dữ liệu.

### Phương pháp truy xuất cho S3 Glacier

- **ETruy xuất nhanh**: Lý tưởng cho nhu cầu truy cập dữ liệu khẩn cấp. Truy xuất nhanh cung cấp cách nhanh nhất để truy cập dữ liệu được lưu trữ trong Glacier, nhưng chúng phải chịu chi phí cao hơn các phương pháp truy xuất khác. Điều này phù hợp khi bạn có yêu cầu dữ liệu ngay lập tức.

- **S3 Glacier Select**: Tính năng này cho phép bạn chạy các truy vấn SQL trực tiếp trên dữ liệu đã lưu trữ của bạn trong Glacier, cho phép bạn chỉ truy xuất các bản ghi cụ thể mà bạn cần mà không cần khôi phục toàn bộ tập dữ liệu.

### Các lớp lưu trữ S3 Glacier

- **Amazon S3 Glacier Instant Retrieval**: Cung cấp khả năng truy xuất tính bằng mili giây đối với dữ liệu được truy cập không thường xuyên, chẳng hạn như truy cập dữ liệu hàng quý. Lớp này có thời gian lưu trữ tối thiểu là 90 ngày.

- **Amazon S3 Glacier Flexible Retrieval**: Trước đây gọi là Amazon S3 Glacier, lớp này hỗ trợ:
  - **Expeded** (1 đến 5 phút),
  - **Standard** (3 đến 5 giờ),
  - **Bulk** (5 đến 12 giờ), tất cả đều không mất thêm phí truy xuất.

    Thời gian lưu trữ tối thiểu là 90 ngày.

- **Amazon S3 Glacier Deep Archive**: Loại lưu trữ có chi phí thấp nhất để lưu trữ lâu dài. Nó hỗ trợ:
  - **Truy xuất tiêu chuẩn** (12 giờ) và
  - **Truy xuất hàng loạt** (48 giờ).

    Nó có thời gian lưu trữ tối thiểu là 180 ngày.
