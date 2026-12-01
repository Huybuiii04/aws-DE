# AWS Lake Formation

## Note ôn thi DEA-C01

- **Chọn Lake Formation** để cấp quyền dữ liệu tập trung trên data lake S3 và bảng Glue Catalog. Đăng ký S3 location, cấp quyền phù hợp trên database/table, rồi truy vấn qua dịch vụ tích hợp như Athena.
- **Quyền**: `SELECT` cho đọc dữ liệu, data filters cho hàng/cột/ô, LF-Tags để mở rộng cấp quyền theo phân loại. `DATA_LOCATION_ACCESS` phục vụ tạo catalog resource trỏ đến vị trí đã đăng ký; quyền đọc bảng cấp riêng. IAM vẫn kiểm soát quyền gọi API và các quyền nền.
- **Chia sẻ cross-account**: grant qua Lake Formation, chia sẻ qua AWS RAM khi áp dụng, tạo resource link ở tài khoản nhận để công cụ truy vấn tham chiếu. Quản lý quyền S3 trực tiếp và prefix query results riêng để tránh đường truy cập ngoài luồng.
- **Tự kiểm tra.** Hai nhóm cùng dùng bảng, mỗi nhóm thấy vùng khác nhau và không thấy cột PII? Dùng data filter và quyền Lake Formation. Khi đề cần ACID/upsert trên S3, xem Iceberg và engine hỗ trợ.

[Lake Formation](https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html) · [Data filtering](https://docs.aws.amazon.com/lake-formation/latest/dg/data-filtering.html)

---

AWS Lake Formation là một dịch vụ được quản lý từ Amazon Web Services giúp đơn giản hóa quy trình xây dựng, bảo mật và quản lý hồ dữ liệu trên **Amazon S3**. Nó giúp người dùng tập trung bảo mật và quản trị, giúp quản lý các quyền đối với cả dữ liệu được lưu trữ trong hồ dữ liệu và siêu dữ liệu của nó trong ** AWS Glue Data Catalog** dễ dàng hơn.

AWS Lake Formation đóng một vai trò quan trọng trong việc cho phép các tổ chức tạo và quản lý hồ dữ liệu một cách an toàn, tuân thủ và được quản lý. Nó tích hợp hoàn hảo với nhiều dịch vụ AWS như **Amazon Athena, Amazon Redshift Spectrum, AWS Glue và Amazon EMR**, cho phép các tổ chức thực hiện phân tích, học máy và xử lý dữ liệu trên các tập dữ liệu lớn được lưu trữ trong Amazon S3.

Lợi ích cốt lõi của Lake Formation bao gồm khả năng đơn giản hóa việc tạo hồ dữ liệu và thực thi các biện pháp kiểm soát truy cập chi tiết, cho phép các tổ chức đáp ứng các yêu cầu tuân thủ và quản trị nghiêm ngặt thường cần thiết trong môi trường dữ liệu quy mô lớn.

## Quản trị dữ liệu tập trung

Lake Formation cung cấp mô hình quản trị thống nhất cho phép quản trị viên quản lý quyền truy cập dữ liệu một cách tập trung trên nhiều dịch vụ, giảm bớt sự phức tạp trong việc quản lý quyền đối với các hồ dữ liệu quy mô lớn. Cách tiếp cận tập trung này cung cấp quyền kiểm soát cả **data** và ** metadata** được đặt trong ** AWS Glue Data Catalog**, cho phép quản lý quyền truy cập trên nhiều dịch vụ phân tích và máy học AWS khác nhau một cách gắn kết và có thể mở rộng.

Dịch vụ này cũng đóng vai trò thiết yếu trong việc duy trì **security** và ** compliance** của hồ dữ liệu. Lake Formation hỗ trợ mã hóa dữ liệu cả khi ở trạng thái nghỉ và khi truyền, đảm bảo dữ liệu nhạy cảm luôn được bảo vệ. Hơn nữa, nó tích hợp hoàn hảo với ** ZAWS Identity and Access Management (IAM)** để kiểm soát truy cập và ** AWS CloudTrail** để ghi log kiểm tra, đảm bảo tuân thủ các tiêu chuẩn quy định như GDPR, HIPAA và SOC 2.

## Vai trò quản trị viên hồ dữ liệu

Vai trò Quản trị viên hồ dữ liệu là trọng tâm trong việc quản lý hồ dữ liệu trong AWS Lake Formation. Vai trò này chịu trách nhiệm giám sát các nhiệm vụ quan trọng, bao gồm:

- **Đăng ký các vị trí Amazon S3** nơi dữ liệu được lưu trữ, đảm bảo rằng các nguồn dữ liệu này được Lake Formation nhận dạng chính xác.
- **Quản lý danh mục dữ liệu** bằng cách tạo, cập nhật và xóa cơ sở dữ liệu và bảng trong AWS Glue.
- **Cấp và thu hồi quyền của người dùng và vai trò** để truy cập hồ dữ liệu.
- **Chạy quy trình làm việc** để nhập, chuyển đổi và xử lý dữ liệu.
- **Xem nhật ký CloudTrail** để theo dõi hoạt động của người dùng và đảm bảo tuân thủ kiểm tra.

Quản trị viên Data Lake thường có quyền nâng cao để quản lý quản trị và bảo mật dữ liệu trong môi trường hồ dữ liệu.

## Kiểm soát truy cập chi tiết

Một trong những tính năng nổi bật của AWS Lake Formation là mô hình kiểm soát truy cập chi tiết, cho phép quản trị viên quản lý quyền truy cập ở cấp độ cột, hàng và ô. Mức độ chi tiết tốt này mang lại tính linh hoạt và bảo mật cao hơn so với các quyền cấp bucket hoặc cấp đối tượng truyền thống trong Amazon S3. Các thành phần chính bao gồm:

- **Quyền cấp cột**: Điều này cho phép quản trị viên kiểm soát quyền truy cập vào các cột cụ thể trong bảng. Ví dụ: nhà phân tích có thể được cấp quyền truy cập vào các cột không nhạy cảm trong khi dữ liệu nhạy cảm (ví dụ: thông tin tài chính của khách hàng) bị ẩn.
- **Quyền cấp hàng (Bộ lọc dữ liệu)**: Kiểm soát truy cập cấp hàng cho phép ứng dụng bộ lọc hạn chế quyền truy cập vào các hàng dữ liệu cụ thể. Ví dụ: bạn có thể xác định các bộ lọc cấp quyền truy cập vào dữ liệu liên quan đến vai trò của người dùng, chẳng hạn như cho phép các nhà phân tích truy cập vào tập dữ liệu của các khu vực cụ thể chứ không phải toàn bộ tập dữ liệu.
- **ZQuyền cấp ô**: Điều này cung cấp mức kiểm soát truy cập chi tiết nhất bằng cách bật cài đặt quyền ở cấp ô dữ liệu riêng lẻ. Ví dụ: người dùng chỉ có thể xem dữ liệu của một ô nếu đáp ứng một số điều kiện nhất định (ví dụ: nhu cầu cụ thể của dự án hoặc quy định tuân thủ).

Những biện pháp kiểm soát này cho phép các tổ chức duy trì quản trị chặt chẽ trong khi vẫn cho phép truy cập rộng rãi vào dữ liệu để phân tích và học máy mà không ảnh hưởng đến bảo mật.

## Chia sẻ dữ liệu

Chia sẻ dữ liệu là một khả năng thiết yếu của AWS Lake Formation, cho phép người dùng chia sẻ tập dữ liệu trên các tài khoản AWS, tổ chức AWS hoặc thậm chí cả danh tính liên kết bên ngoài một cách an toàn. Với nhu cầu cộng tác ngày càng tăng giữa các nhóm hoặc đơn vị kinh doanh, Lake Formation cung cấp một cách hiệu quả và an toàn để chia sẻ dữ liệu cả nội bộ và bên ngoài.

Sự tích hợp của Lake Formation với **AWS Identity and Access Management (IAM)** đảm bảo rằng các quyền được kiểm soát chặt chẽ, do đó người dùng có thể chỉ định chủ thể IAM nào (người dùng, vai trò hoặc nhóm) có quyền truy cập vào các bộ dữ liệu cụ thể. Hơn nữa, bằng cách sử dụng ** bộ lọc dữ liệu**, quản trị viên có thể chỉ định chính xác các điều kiện có thể truy cập dữ liệu, đảm bảo rằng dữ liệu nhạy cảm được bảo vệ trong khi vẫn cho phép cộng tác giữa các tổ chức. Ví dụ: một tổ chức có thể chia sẻ dữ liệu với công ty đối tác nhưng hạn chế quyền truy cập vào các lĩnh vực nhạy cảm như thông tin tài chính.

## Tích hợp với AWS Glue Data Catalog

các AWS Glue Data Catalog đóng vai trò là kho lưu trữ siêu dữ liệu cho AWS Lake Formation. Nó chứa thông tin về các tập dữ liệu trong hồ dữ liệu, chẳng hạn như cấu trúc bảng, tên trường, kiểu dữ liệu và quy tắc kinh doanh để diễn giải dữ liệu. Lake Formation xây dựng trên nền tảng này bằng cách cho phép quản trị viên xác định và thực thi các chính sách bảo mật trên **danh mục đồ vật** (bảng, cột, v.v.), đảm bảo rằng quản trị siêu dữ liệu phù hợp với chính sách kiểm soát truy cập.

Với Lake Formation, các quyền có thể được xác định không chỉ trên chính dữ liệu mà còn trên siêu dữ liệu trong Glue Data Catalog. Điều này cho phép áp dụng các chính sách trên các đối tượng danh mục riêng lẻ như bảng, phân vùng hoặc cột, giúp đơn giản hóa việc quản lý khi có số lượng lớn tập dữ liệu và đối tượng siêu dữ liệu cần kiểm soát.

## Đơn giản hóa việc nhập và tích hợp dữ liệu

Đối với các tổ chức có nguồn dữ liệu đa dạng, Lake Formation đơn giản hóa quá trình nhập dữ liệu vào hồ dữ liệu. Nó cung cấp **blueprints** có thể được sử dụng để nhập dữ liệu từ nhiều nguồn khác nhau, bao gồm cơ sở dữ liệu quan hệ như ** MySQL, PostgreSQL, SQL Server, MariaDB và Oracle**. Các cơ sở dữ liệu này có thể nằm trong Amazon RDS, Amazon EC2 hoặc thậm chí các hệ thống tại chỗ.

Lake Formation hỗ trợ các mô hình truy cập kết hợp cho phép các tổ chức bảo mật và quản lý dữ liệu được phân loại bằng cả quyền Lake Formation và chính sách IAM truyền thống. Cách tiếp cận kết hợp này cho phép quản trị viên dữ liệu dần dần cấp quyền cho khung Lake Formation, mang lại sự linh hoạt cho các tổ chức để điều chỉnh mô hình bảo mật của họ cho phù hợp với các trường hợp sử dụng cụ thể khi chúng phát triển.

## Bảng quản trị

Lake Formation cung cấp khái niệm về Bảng quản trị để đảm bảo **tính nhất quán và toàn vẹn dữ liệu** trong hồ dữ liệu. Các bảng được quản lý thực thi ** ACID (Tính nguyên tử, tính nhất quán, sự cô lập, độ bền)** thuộc tính trên dữ liệu được lưu trữ trong Amazon S3, cho phép người dùng thực hiện các truy vấn đáng tin cậy và thực hiện phân tích mà không cần lo lắng về tính nhất quán của dữ liệu.

Tuy nhiên, Bảng được quản lý sẽ không được dùng nữa vào tháng 1 năm 2025 và người dùng được khuyến khích chuyển sang các giải pháp thay thế trước thời hạn này. Mặc dù việc ngừng sử dụng sẽ ảnh hưởng đến việc triển khai cụ thể các bảng được quản lý, Lake Formation sẽ tiếp tục cung cấp các khả năng nền tảng cho quản trị dữ liệu, bao gồm bảo mật cấp cột và cấp hàng.
