# Amazon MemoryDB for Redis

## Note ôn thi DEA-C01

- **Chọn MemoryDB** cho dữ liệu chính trong bộ nhớ cần độ trễ thấp và độ bền nhờ transaction log Multi-AZ. Tài liệu hiện gọi dịch vụ là Amazon MemoryDB, hỗ trợ engine tương thích Valkey hoặc Redis OSS theo phiên bản.
- **Phân biệt**: nếu nguồn chuẩn vẫn ở RDS/DynamoDB và chỉ cần cache kết quả, xem ElastiCache hoặc DAX cho DynamoDB. Cluster/shard mở rộng tải; replica hỗ trợ đọc và failover.
- **Tự kiểm tra.** Cần ứng dụng dùng Redis API làm primary store, vẫn phục hồi dữ liệu sau failover? Chọn MemoryDB.

[Amazon MemoryDB](https://docs.aws.amazon.com/memorydb/latest/devguide/what-is-memorydb.html)

---

**Amazon MemoryDB for Redis** là một ** dịch vụ cơ sở dữ liệu trong bộ nhớ, tương thích với Redis, được quản lý hoàn toàn** được cung cấp bởi AWS, được thiết kế đặc biệt cho các ứng dụng hiện đại đòi hỏi hiệu suất, khả năng mở rộng và tính khả dụng cao. Với MemoryDB, bạn có thể đạt được ** Hoạt động đọc và ghi cực nhanh, dưới một phần nghìn giây**, khiến nó đặc biệt phù hợp với các ứng dụng cần truy cập dữ liệu theo thời gian thực. Các trường hợp sử dụng phổ biến bao gồm ** bộ nhớ đệm**, ** cửa hàng phiên**, ** bảng xếp hạng chơi game**, ** dịch vụ không gian địa lý**, Và ** phân tích thời gian thực**.

## Khả năng tương thích với Redis

MemoryDB là **tương thích với Redis**, một kho lưu trữ cấu trúc dữ liệu trong bộ nhớ nguồn mở được áp dụng rộng rãi, đóng vai trò là cơ sở dữ liệu, bộ nhớ đệm và trình trung chuyển tin nhắn. Khả năng tương thích này cho phép bạn tận dụng ** mã ứng dụng Redis, ứng dụng khách và lệnh hiện có** trong MemoryDB, đơn giản hóa cả việc di chuyển và tích hợp với các ứng dụng dựa trên Redis hiện có. Bằng cách duy trì khả năng tương thích với Redis, MemoryDB hỗ trợ quá trình chuyển đổi liền mạch cho các tổ chức đang tìm cách chuyển workload của họ sang dịch vụ tương thích với Redis được quản lý hoàn toàn trong AWS.

## Lưu trữ dữ liệu liên tục

Trong khi các giải pháp bộ nhớ đệm truyền thống thường cung cấp **lưu trữ tạm thời** (nơi dữ liệu bị mất nếu bộ đệm được khởi động lại), Amazon MemoryDB vượt xa bộ nhớ đệm bằng cách cung cấp ** độ bền dữ liệu và tính sẵn sàng cao**:

- **Sao chép sáu chiều trên ba vùng sẵn sàng**: MemoryDB tự động sao chép dữ liệu theo sáu cách trên ** ba vùng sẵn sàng AWS riêng biệt**, cung cấp khả năng chịu lỗi cao. Kiến trúc này đảm bảo dữ liệu vẫn có sẵn ngay cả trong trường hợp có nhiều lỗi phần cứng.
- **Sao lưu liên tục vào Amazon S3**: MemoryDB liên tục sao lưu dữ liệu vào ** Amazon S3** để cung cấp khả năng lưu trữ lâu bền, đảm bảo rằng dữ liệu quan trọng có thể được khôi phục trong trường hợp mất điện.

Cách tiếp cận hai lớp này đối với độ bền làm cho Amazon MemoryDB một lựa chọn mạnh mẽ cho các ứng dụng không chỉ yêu cầu truy cập dữ liệu nhanh mà còn **tính bền vững của dữ liệu và tính sẵn sàng cao**.

## Tính năng bảo mật

Amazon MemoryDB cung cấp khung bảo mật toàn diện với nhiều lớp để bảo vệ dữ liệu và hỗ trợ tuân thủ quy định. Các tính năng bảo mật chính bao gồm:

- **Emã hóa tại Rest**: MemoryDB sử dụng ** AWS Key Management Service (KMS)** để mã hóa dữ liệu ở trạng thái nghỉ ngơi, bảo vệ dữ liệu được lưu trữ khỏi bị truy cập trái phép.
- **Emã hóa trong Transit**: Để bảo mật dữ liệu trong quá trình truyền, MemoryDB sử dụng ** ZTransport Layer Security (TLS)**, bảo vệ dữ liệu khi di chuyển giữa các nút MemoryDB và ứng dụng khách.
- **VPC Support**: MemoryDB tích hợp với ** Amazon Virtual Private Cloud (VPC)**, cung cấp khả năng cách ly mạng để kiểm soát tốt hơn quyền truy cập vào cơ sở dữ liệu của bạn. Bằng cách sử dụng VPC, bạn có thể đảm bảo rằng MemoryDB hoạt động trong môi trường mạng chuyên dụng, biệt lập.

Những khả năng bảo mật này rất cần thiết đối với các tổ chức có yêu cầu bảo vệ dữ liệu nghiêm ngặt, đảm bảo rằng thông tin nhạy cảm vẫn được bảo mật trong khi vẫn được hưởng lợi từ hiệu suất cao của MemoryDB.

## Hiệu suất cao và độ trễ thấp

Một trong những ưu điểm cốt lõi của MemoryDB là **Z có độ trễ cực thấp**. Bằng cách hoạt động như một cơ sở dữ liệu trong bộ nhớ, MemoryDB cung cấp ** hoạt động đọc và ghi dưới một phần nghìn giây**, điều này rất quan trọng đối với các ứng dụng thời gian thực không thể chịu được sự chậm trễ trong việc truy xuất hoặc cập nhật dữ liệu. Tốc độ này đặc biệt có lợi trong các tình huống như bảng xếp hạng trò chơi, trong đó điểm số của người chơi cần cập nhật tức thì hoặc trong phân tích trực tiếp, nơi việc truy cập nhanh vào dữ liệu sẽ tác động đến việc ra quyết định.

## Các trường hợp sử dụng chính

Tính sẵn sàng cao, khả năng tương thích Redis và hiệu suất có độ trễ thấp của MemoryDB khiến nó trở nên lý tưởng cho nhiều ứng dụng có nhu cầu cao:

- **Caching**: Truy xuất nhanh chóng dữ liệu được truy cập thường xuyên để giảm tải cho cơ sở dữ liệu chính và cải thiện thời gian phản hồi của ứng dụng.
- **Session Stores**: Lưu trữ và quản lý phiên của người dùng với khả năng truy cập nhanh vào dữ liệu phiên, mang lại trải nghiệm mượt mà cho người dùng trên các ứng dụng web.
- **Bảng xếp hạng trò chơi**: Xử lý và cập nhật thứ hạng người chơi theo thời gian thực, điều này rất cần thiết đối với các trò chơi có yếu tố cạnh tranh.
- **Dịch vụ không gian địa lý**: Lưu trữ và truy xuất dữ liệu không gian địa lý một cách hiệu quả, thường được sử dụng trong các dịch vụ điều hướng, theo dõi giao hàng và lập bản đồ.
- **Phân tích thời gian thực**: Hệ thống phân tích sức mạnh yêu cầu quyền truy cập gần như tức thì vào dữ liệu được cập nhật liên tục.

## Hiệu quả chi phí

MemoryDB là dịch vụ được quản lý hoàn toàn, giúp giảm chi phí hoạt động và cho phép các nhóm tập trung vào việc xây dựng ứng dụng thay vì quản lý cơ sở hạ tầng. **Tự động chia tỷ lệ** và ** Khả năng tương thích của Redis** giúp giảm chi phí di chuyển vì các công cụ và mã Redis hiện có có thể được sử dụng lại. Hơn nữa, ** bạn chỉ trả tiền cho những tài nguyên bạn sử dụng** dựa trên mức giá dựa trên mức sử dụng của MemoryDB, khiến nó trở thành lựa chọn linh hoạt cho các ứng dụng có workload khác nhau.
