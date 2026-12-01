# Amazon Kinesis Data Streams

## Note ôn thi DEA-C01

- **Chọn Kinesis Data Streams** khi producer ghi event, nhiều consumer đọc độc lập và cần replay trong thời gian retention. Shard là đơn vị throughput. Partition key phân bố record và xác định phạm vi thứ tự; một khóa quá nóng vẫn có thể bị throttling trong on-demand.
- **Producer và consumer**: `PutRecords` giúp gửi batch, cần kiểm tra lỗi từng record và xử lý retry. KCL dùng DynamoDB để điều phối/checkpoint; enhanced fan-out cấp throughput đọc riêng cho consumer thay vì chia sẻ lượt đọc.
- **Lambda consumer** đọc qua event source mapping. Thiết kế sink idempotent vì batch có thể chạy lại. Có thể bật partial batch response và cấu hình on-failure destination trên mapping. Quota kích thước record cũ trong ghi chú gốc đã thay đổi; stream phù hợp có thể bật large records đến 10 MiB.
- **Tự kiểm tra.** Chỉ một khách hàng gây nghẽn dù stream còn capacity? Xem phân bố partition key. Chia nhỏ khóa chỉ khi yêu cầu ordering của ứng dụng cho phép.

[Kinesis Data Streams](https://docs.aws.amazon.com/streams/latest/dev/introduction.html) · [Large records](https://docs.aws.amazon.com/streams/latest/dev/large-records.html) · [Lambda với Kinesis](https://docs.aws.amazon.com/lambda/latest/dg/with-kinesis.html)

---

Amazon Kinesis Data Streams (KDS) là một dịch vụ mạnh mẽ, có thể mở rộng để thu thập, xử lý và phân tích khối lượng lớn dữ liệu streaming trong thời gian thực. Nó được thiết kế để xử lý hàng gigabyte dữ liệu mỗi giây từ các nguồn như luồng nhấp chuột, nguồn cấp dữ liệu mạng xã hội và nhật ký ứng dụng, cho phép các ứng dụng xử lý dữ liệu gần như ngay lập tức để phân tích hoặc ra quyết định. Phần này đi sâu vào các thành phần thiết yếu, chế độ hoạt động, tích hợp của producer và consumer cũng như các phương pháp hay nhất để mở rộng quy mô Kinesis Data Streams.

## Kiến trúc

- **shard và phân vùng**
  - **Shards** là đơn vị công suất cơ bản trong Kinesis Data Streams, mỗi đơn vị có khả năng xử lý 1 MB/giây dữ liệu đầu vào và 2 MB/giây dữ liệu đầu ra. Một luồng bao gồm một hoặc nhiều shard và tổng công suất thông lượng của luồng được xác định bởi số lượng shard mà nó chứa.
  - Dữ liệu được phân chia thành các shard bằng cách sử dụng **khóa phân vùng** được chỉ định khi ghi bản ghi vào luồng. Các bản ghi có cùng khóa phân vùng được gán cho cùng một shard, giữ nguyên thứ tự các bản ghi trong mỗi shard.

- **Chế độ dịch vụ**
  - **Chế độ cung cấp**: Lý tưởng cho workload có thể dự đoán được, cho phép người dùng xác định trước số lượng shard. Chế độ này hỗ trợ tự động mở rộng quy mô trong giới hạn được xác định trước và yêu cầu giám sát và quản lý thường xuyên để đảm bảo hiệu suất tối ưu mà không cung cấp quá mức hoặc điều tiết.
  - **OChế độ theo yêu cầu**: Tốt nhất cho workload không thể đoán trước, tự động điều chỉnh công suất dựa trên khối lượng dữ liệu đến, giúp người dùng không phải quản lý số lượng shard. Chế độ này thuận tiện cho các ứng dụng có mẫu lưu lượng dữ liệu thay đổi hoặc không xác định.

## Bên ghi dữ liệu (producer)

Khi tích hợp với Amazon Kinesis Data Streams, AWS cung cấp một số công cụ và thư viện, bao gồm AWS SDK, Kinesis Producer Library (KPL) và Kinesis Agent.

- **AWS Bộ công cụ phát triển phần mềm (SDK)**:
  SDK AWS là một bộ thư viện và công cụ có sẵn cho nhiều ngôn ngữ và nền tảng lập trình khác nhau, cho phép các nhà phát triển tương tác với các dịch vụ AWS theo chương trình. Đối với Amazon Kinesis Data Streams, SDK AWS cho phép tạo, cấu hình và quản lý luồng trực tiếp cũng như gửi và nhận bản ghi dữ liệu từ các ứng dụng.

  Để chèn dữ liệu vào luồng, bạn thường sử dụng các thao tác API `PutRecord` hoặc `PutRecords`. **PutRecords** hỗ trợ gửi theo lô, giúp tăng thông lượng và giảm chi phí nhập dữ liệu bằng cách cho phép gửi tối đa 500 bản ghi hoặc 5 MB dữ liệu (tùy theo điều kiện nào đến trước) trong một lệnh gọi API.

- **Kinesis Producer Library (KPL)**:
  Kinesis Producer Library (KPL) là thư viện cấp cao, dễ sử dụng được thiết kế đặc biệt để chèn hàng loạt khối lượng lớn bản ghi dữ liệu vào Luồng dữ liệu Kinesis một cách hiệu quả. Được viết bằng Java (với lõi C++ gốc để tăng hiệu năng), KPL phù hợp nhất cho các ứng dụng yêu cầu nhập dữ liệu thông lượng cao, trong đó việc quản lý lô, đệm và thử lại theo cách thủ công sẽ không hiệu quả.

  KPL đơn giản hóa quy trình gửi dữ liệu tới Kinesis Data Streams bằng cách cung cấp các khả năng tích hợp để phân nhóm dữ liệu hiệu quả, hoạt động không đồng bộ để nâng cao thông lượng và cơ chế thử lại tự động để xử lý lỗi truyền. Điều này khiến nó trở nên lý tưởng để truyền trực tuyến dữ liệu nhấp chuột và nhật ký máy chủ từ các ứng dụng Java, đảm bảo thu thập dữ liệu hiệu quả, đáng tin cậy với nỗ lực phát triển tối thiểu.

  - **Xuất bản đồng bộ và không đồng bộ**:
    Trong KPL, dữ liệu có thể được xuất bản đồng bộ hoặc không đồng bộ, với xuất bản không đồng bộ là chế độ mặc định và được khuyến nghị. Tham số **RecordMaxBufferedTime** kiểm soát thời lượng một bản ghi sẽ được lưu vào bộ đệm (tính bằng mili giây) trước khi truyền tới Luồng dữ liệu Kinesis. Việc lưu vào bộ đệm này cho phép KPL tổng hợp các bản ghi thành các yêu cầu lớn hơn, tối ưu hóa hiệu suất mạng và thông lượng.

    - Đối với các ứng dụng nhạy cảm với độ trễ, thời gian đệm thấp hơn có thể được ưu tiên để đảm bảo xử lý dữ liệu gần thời gian thực.
    - Đối với các ứng dụng ưu tiên thông lượng tối đa, việc tăng thời gian lưu vào bộ đệm có thể cho phép tổng hợp nhiều bản ghi hơn theo yêu cầu, giảm lệnh gọi API và có khả năng giảm chi phí.

- **Kinesis Đại lý**:
  các Kinesis Agent là một ứng dụng Java độc lập, được xây dựng sẵn dành cho các hệ thống dựa trên Linux, cung cấp một cách đơn giản để thu thập và gửi dữ liệu tới Kinesis Data Streams (Và Kinesis Firehose) từ các tập tin. Tác nhân giám sát các thay đổi của tệp, phân tích các mục nhật ký và tự động gửi chúng đến Kinesis Data Streams, xử lý các tác vụ như xoay tệp, chấm điểm và thử lại. Thiết lập này đơn giản hóa quá trình gửi dữ liệu nhật ký và số liệu tới Kinesis mà không yêu cầu mã đăng nhập tùy chỉnh.

## Bên đọc dữ liệu (consumer)

Mỗi bản ghi dữ liệu trong Kinesis Data Streams có thể có kích thước lên tới 1 MB. Mỗi shard hỗ trợ thông lượng đọc lên tới 2 MB mỗi giây, được chia sẻ giữa tất cả consumer truy cập vào shard đó. Khi nhiều consumer truy cập đồng thời vào cùng một shard, họ sẽ chia sẻ băng thông này, ảnh hưởng đến tốc độ truy xuất dữ liệu.

Khi truy xuất dữ liệu bằng cách sử dụng `GetRecords` API, consumer có thể truy xuất tối đa 10 MB dữ liệu trong một yêu cầu từ một shard. Nếu một shard được polling ít thường xuyên hơn thì dữ liệu sẽ tích lũy trong shard đó, cho phép truy xuất hàng loạt lớn hơn (tối đa giới hạn 10 MB) cho mỗi cuộc gọi. các **Giới hạn cuộc gọi GetRecords** là 5 cuộc gọi mỗi giây trên mỗi shard. Vượt quá tốc độ này sẽ kích hoạt điều tiết và trả về một `ProvisionedThroughputExceededException`. Để tránh điều này, hãy xem xét việc thực hiện một **chiến lược lùi lại**, nơi consumer tạm dừng và thử lại các yêu cầu, đặc biệt là trong khoảng thời gian có thông lượng cao.

### Kinesis Client Library (KCL)

**Kinesis Client Library (KCL)** được thiết kế để xử lý luồng phân tán, đơn giản hóa việc truy xuất dữ liệu từ nhiều shard và cho phép cân bằng tải và phục hồi lỗi hiệu quả.

- **Xử lý phân tán**: KCL tự động quản lý việc phối hợp các bản ghi dữ liệu trên nhiều shard. Mỗi shard được xử lý song song bởi các bộ xử lý riêng biệt, được gọi là "công nhân", chạy trên các phiên bản tiêu dùng (ví dụ: phiên bản hoặc bộ chứa EC2). KCL đảm bảo rằng mỗi shard được chỉ định cho một nhân viên duy nhất tại bất kỳ thời điểm nào, duy trì quá trình xử lý dữ liệu cân bằng và hiệu quả.

- **Checkpointing**: Một trong những tính năng chính của KCL là điểm kiểm tra, cho phép các ứng dụng theo dõi tiến trình xử lý luồng. Bằng cách đặt các điểm xử lý thành công hay “điểm kiểm tra” trong shard, các ứng dụng có thể tiếp tục từ điểm kiểm tra cuối cùng trong trường hợp xảy ra lỗi hoặc khởi động lại. KCL sử dụng DynamoDB để lưu trữ các điểm kiểm tra.
  - **Quản lý chi phí và năng lực**: Việc kiểm tra thường xuyên sẽ làm tăng các hoạt động ghi DynamoDB, tiêu tốn nhiều đơn vị dung lượng ghi (WCU) hơn. Các nhà phát triển phải cân bằng giữa nhu cầu điểm kiểm tra chính xác với chi phí sử dụng DynamoDB để tránh vượt quá thông lượng được cung cấp. Điều chỉnh tần suất điểm kiểm tra dựa trên nhu cầu của ứng dụng giúp kiểm soát chi phí và duy trì hiệu suất tối ưu.

### Tích hợp AWS Lambda

AWS Lambda cung cấp giải pháp không cần máy chủ để sử dụng dữ liệu phát trực tuyến từ Kinesis Data Streams. Trong sự tích hợp này, Lambda tự động polling luồng Kinesis và xử lý dữ liệu mới khi có sẵn.

- **Polling and Scaling**: Lambda liên tục kiểm tra luồng và truy xuất các bản ghi mới. Nó tự động chia tỷ lệ dựa trên số lượng shard, với mỗi dữ liệu xử lý lệnh gọi Lambda từ một shard duy nhất.
- **Xử lý song song**: Cái ** Hệ số song song** trong Lambda cho phép nhiều quy trình đồng thời trên mỗi shard, nâng cao thông lượng cho các ứng dụng có khối lượng lớn.
- **Event Source Mapping**: Lambda có thể được cấu hình để kích hoạt tự động khi các bản ghi mới đến Luồng dữ liệu Kinesis bằng cách sử dụng ánh xạ nguồn sự kiện.
- **Hàng đợi thư chết (DLQ)**: Định cấu hình DLQ trong Lambda giúp quản lý các sự kiện chưa được xử lý bằng cách lưu trữ chúng để xem xét sau, cung cấp giải pháp an toàn cho việc xử lý lỗi trong xử lý dữ liệu.

Các thành phần và chiến lược này cho phép consumer truy xuất và xử lý dữ liệu từ Kinesis Data Streams một cách hiệu quả, cho phép các ứng dụng xử lý workload phân tán và thông lượng cao một cách hiệu quả.

## Chia tỷ lệ

- **Tách và hợp nhất shard**
  - Các shard trong Kinesis Data Streams có thể được chia nhỏ để tăng công suất hoặc hợp nhất để giảm chi phí. Việc tách một shard sẽ tăng gấp đôi khả năng xử lý các thao tác ghi và đọc, trong khi việc hợp nhất sẽ kết hợp hai shard liền kề để tiết kiệm tài nguyên khi khối lượng dữ liệu giảm. Quản lý chia tỷ lệ shard một cách hiệu quả yêu cầu các ứng dụng xử lý thứ tự dữ liệu trên các shard được phân tách và hợp nhất bằng cách xử lý tất cả dữ liệu từ shard gốc trước shard con.

  - Một ý nghĩa của việc chia tách và hợp nhất các shard là tác động tiềm tàng đến việc sắp xếp dữ liệu. Kinesis Data Streams đảm bảo thứ tự các bản ghi trong một shard, nhưng thứ tự này có thể trở nên phức tạp khi các shard được chia nhỏ hoặc hợp nhất. Khi một shard được phân chia, các bản ghi từng đi tới shard gốc dựa trên khóa phân vùng của chúng giờ đây sẽ được phân phối cho một trong hai shard con mới. Để duy trì tính toàn vẹn của chuỗi dữ liệu, các ứng dụng phải xử lý tất cả các bản ghi từ shard gốc trước khi xử lý các bản ghi từ shard con.

- **EQuạt ra nâng cao**
  - Theo mặc định, đầu ra 2MB/giây/shard được chia sẻ giữa tất cả các ứng dụng sử dụng dữ liệu từ luồng. **Enhanced Fan-Out** cung cấp thông lượng đọc chuyên dụng 2 MB/giây trên mỗi shard cho mỗi consumer đã đăng ký, tránh giới hạn chia sẻ thông lượng. Tính năng này rất quan trọng đối với các tình huống có độ trễ thấp, thông lượng cao, cho phép mỗi consumer (ví dụ: Lambda) xử lý dữ liệu một cách độc lập.

- **Chia sẻ lại**
  - Khi thông lượng dữ liệu vượt quá dung lượng shard được phân bổ, Kinesis có thể trả về **ProvisionedThroughputExceededException**. ** Resharding** (thêm nhiều shard), chiến lược ** backoff** (tạm dừng và thử lại yêu cầu) và khóa phân vùng ** Z** thích hợp giúp quản lý tốc độ đọc trong thời gian lưu lượng truy cập cao. Những chiến thuật này rất cần thiết để duy trì luồng dữ liệu ổn định và xử lý các tắc nghẽn thông lượng.

- **Chia tỷ lệ thủ công và tự động**
  - Mặc dù Kinesis Data Streams không tự động chia tỷ lệ số lượng shard dựa trên lưu lượng truy cập, AWS cung cấp API và công cụ để theo dõi và điều chỉnh số lượng shard theo cách thủ công. Hoạt động mở rộng quy mô có thể tốn thời gian, đôi khi mất tới vài giờ, vì vậy cần phải chủ động giám sát và điều chỉnh kịp thời để tránh bị thắt chặt và đảm bảo hoạt động trơn tru.

## Sao chép dữ liệu và độ tin cậy

Sự trùng lặp dữ liệu trong Amazon Kinesis Data Streams có thể phát sinh ở cả phía producer và consumer. Về phía **producer**, sự trùng lặp thường xảy ra do sự cố mạng hoặc lỗi dịch vụ trong đó xác nhận các bản ghi đã gửi bị mất, khiến producer gửi lại dữ liệu có thể đã được nhận thành công. Về phía ** consumer**, các bản sao có thể xảy ra do quá trình xử lý thử lại sau khi không thành công, đặc biệt nếu việc kiểm tra điểm (đánh dấu bản ghi là đã xử lý) không được quản lý chính xác.

Để giảm thiểu những thách thức này, nhà phát triển có thể sử dụng một số chiến lược:

- **Idempotent Writes**: Đảm bảo việc ghi bình thường, trong đó việc gửi cùng một dữ liệu nhiều lần không dẫn đến trùng lặp, thường liên quan đến việc chỉ định các mã định danh duy nhất cho mỗi bản ghi.
- **Khóa duy nhất trong kho dữ liệu mục tiêu**: Đảm bảo tính bình thường trong kho dữ liệu mục tiêu hoặc cơ sở dữ liệu có thể tự động giải quyết các bản sao bằng cách sử dụng các khóa duy nhất được lấy từ chính dữ liệu đó.

## Các phương pháp hay nhất để tối ưu hóa hiệu suất

1. **Thiết kế khóa phân vùng:**
Việc chọn khóa phân vùng phân phối đồng đều các bản ghi trên các shard là điều cần thiết để có thông lượng tối ưu. Các khóa phân vùng được phân phối kém có thể dẫn đến các shard nóng, trong đó một shard trở thành nút cổ chai trong khi các shard khác không được sử dụng đúng mức.

2. **Enhanced Fan-Out cho nhiều consumer:**
Enhanced Fan-Out có lợi trong các tình huống trong đó nhiều ứng dụng cần sử dụng dữ liệu từ cùng một shard. Tính năng này cung cấp thông lượng dành riêng cho từng consumer, cải thiện hiệu suất và giảm độ trễ truy xuất dữ liệu.

3. **Định cấu hình Lambda cho dữ liệu dung lượng lớn:**
Việc điều chỉnh Hệ số song song trong AWS Lambda cải thiện khả năng xử lý đồng thời và thông lượng, đặc biệt là trong các ứng dụng phát trực tuyến có dung lượng lớn. Việc kết hợp điều này với Enhanced Fan-Out có thể đảm bảo xử lý dữ liệu nhanh hơn và giảm thiểu IteratorAge (các bản ghi thời gian chờ trong luồng trước khi xử lý).
