# Amazon SageMaker

## Note ôn thi DEA-C01

- **SageMaker AI** là dịch vụ build, train và deploy model. Với DEA-C01, tập trung vào phần dữ liệu: Data Wrangler chuẩn bị dữ liệu, Feature Store quản lý và tái sử dụng feature, lineage theo dõi nguồn và các bước biến đổi. SageMaker Catalog trong Unified Studio phục vụ khám phá và quản trị tài sản dữ liệu.
- **Feature Store**: online store phục vụ feature mới cho inference độ trễ thấp, offline store lưu lịch sử phục vụ training và phân tích. Point-in-time join giúp tránh dùng dữ liệu tương lai trong bộ train.
- **Nhận diện công cụ**: Studio là môi trường làm việc, Experiments theo dõi lần thử, Model Monitor theo dõi drift/chất lượng sau triển khai, Canvas phục vụ thao tác trực quan.
- **Tự kiểm tra.** Training cần feature lịch sử, API inference cần feature mới theo entity? Dùng offline và online store của Feature Store theo từng đường đọc.

[SageMaker AI](https://docs.aws.amazon.com/sagemaker/latest/dg/whatis.html) · [Feature Store](https://docs.aws.amazon.com/sagemaker/latest/dg/feature-store.html)

---

Amazon SageMaker là dịch vụ được quản lý hoàn toàn cho phép các nhà khoa học và nhà phát triển dữ liệu nhanh chóng xây dựng, đào tạo và triển khai các mô hình học máy (ML) trên quy mô lớn. Nó cung cấp một bộ công cụ và tính năng toàn diện được thiết kế để hợp lý hóa toàn bộ quy trình học máy, từ chuẩn bị dữ liệu đến triển khai mô hình.

## Theo dõi dòng dõi SageMaker

Amazon SageMaker **Theo dõi dòng** cung cấp một tính năng mạnh mẽ để theo dõi và quản lý dòng sản phẩm máy học (ML). Điều này bao gồm các tập dữ liệu, thuật toán, tham số mô hình, công việc đào tạo và chuyển đổi tính năng. ** Biểu đồ tuyến tính** trong SageMaker cung cấp ** biểu diễn trực quan** của các phần phụ thuộc này, cho phép người dùng khám phá và hiểu mối quan hệ giữa các tạo phẩm khác nhau.

- **Mục đích**: Tính năng này là không thể thiếu đối với ** quản trị kiểu mẫu** và đảm bảo tính minh bạch, chính xác và đáng tin cậy trong quy trình làm việc ML.
- **Khả năng**:
  - Cung cấp bản ghi chi tiết về mọi tạo phẩm được sử dụng trong quy trình ML.
  - Đảm bảo **auditability** và ** tuân thủ quy định** bằng cách nắm bắt mọi thay đổi, phiên bản và mối quan hệ trong vòng đời phát triển mô hình.
  - Tạo điều kiện thuận lợi cho **khả năng tái tạo** của các mô hình học máy, vì tất cả các bước và quyết định được đưa ra trong quá trình phát triển đều có thể theo dõi được.
  - Giúp **teams** nhanh chóng theo dõi quá trình phát triển của mô hình và tất cả dữ liệu liên quan, điều này rất cần thiết để gỡ lỗi, cải thiện và đảm bảo tính nhất quán trong quá trình phát triển mô hình.

## Trình sắp xếp dữ liệu SageMaker

**SageMaker Data Wrangler** đơn giản hóa quá trình tiền xử lý và làm sạch dữ liệu. Nó cung cấp một cách trực quan ** giao diện trực quan** cho phép người dùng nhập, làm sạch và khám phá các tập dữ liệu trước khi sử dụng chúng trong các mô hình học máy.

- **Lợi ích chính**:
  - **Dễ dàng nhập dữ liệu**: Cho phép nhập dễ dàng từ nhiều nguồn khác nhau như Amazon S3, Amazon Redshift và các nguồn khác.
  - **Chuyển đổi dữ liệu**: Nó cung cấp các công cụ để làm sạch dữ liệu, kỹ thuật tính năng và chuyển đổi mà không cần viết mã mở rộng.
  - **Exporting**: Sau khi xử lý, bạn có thể xuất dữ liệu đã chuyển đổi để sử dụng tiếp trong SageMaker hoặc các dịch vụ khác, đơn giản hóa đường truyền dữ liệu.

## SageMaker Canvas

**SageMaker Canvas** là tính năng ** no-code** của Amazon SageMaker cho phép người dùng từ bất kỳ nền tảng kỹ thuật nào xây dựng mô hình học máy mà không cần viết bất kỳ mã nào. Nó tự động hóa toàn bộ quá trình từ chuẩn bị dữ liệu đến đào tạo và triển khai mô hình.

- **Các loại mô hình**:
  - **Dự đoán số (hồi quy)**: Được sử dụng để dự đoán các giá trị số liên tục, chẳng hạn như giá nhà dựa trên mét vuông.
  - **Dự đoán phân loại (Phân loại)**: Để phân loại dữ liệu thành các nhóm. Có hai loại:
    - **Phân loại nhị phân**: Để dự đoán giữa hai danh mục, chẳng hạn như liệu khách hàng có rời bỏ hay không.
    - **Phân loại nhiều lớp**: Để dự đoán nhiều hơn hai loại, chẳng hạn như trạng thái khoản vay của khách hàng.
  - **Dự báo chuỗi thời gian**: Được sử dụng để đưa ra dự đoán theo thời gian, chẳng hạn như dự báo doanh số bán hàng cho quý tiếp theo.
  - **Dự đoán hình ảnh (Phân loại hình ảnh một nhãn)**: Được sử dụng cho các tác vụ gắn nhãn và phân loại hình ảnh.
  - **Dự đoán văn bản (Phân loại văn bản nhiều lớp)**: Hữu ích cho việc phân tích cảm tính của dữ liệu văn bản, chẳng hạn như phân loại đánh giá của khách hàng thành các danh mục tích cực, tiêu cực hoặc trung tính.

## Thí nghiệm SageMaker

SageMaker **EExperiments** giúp tổ chức, theo dõi và so sánh các lần lặp khác nhau của mô hình học máy. Mặc dù nó không tập trung vào việc theo dõi dòng tạo tác nhưng nó là một công cụ tuyệt vời để quản lý quy trình làm việc của các thử nghiệm, bao gồm các tham số, bộ dữ liệu và mô hình được sử dụng trong các thử nghiệm khác nhau.

- **Mục đích**: Giúp tổ chức nhiều phiên bản mô hình được thử nghiệm trong dự án ML, giúp quản lý và so sánh kết quả từ các thử nghiệm khác nhau dễ dàng hơn.

## Màn hình mẫu SageMaker

Sau khi các mô hình được triển khai vào sản xuất, **SageMaker Model Monitor** giúp đảm bảo rằng chúng tiếp tục hoạt động ở mức mong đợi. Nó tập trung vào ** giám sát hiệu suất của mô hình**, phát hiện sai lệch và đảm bảo rằng các mô hình duy trì độ chính xác cao theo thời gian.

- **Monitoring**: Tập trung vào việc phát hiện các vấn đề như sai lệch khái niệm hoặc sai lệch dữ liệu có thể ảnh hưởng đến độ chính xác của các mô hình được triển khai.

## Trình gỡ lỗi SageMaker

**SageMaker Debugger** cung cấp những hiểu biết sâu sắc về quá trình đào tạo. Nó giúp xác định các vấn đề tiềm ẩn như ** overfitting** hoặc ** underfitting** trong quá trình đào tạo mô hình. Trình gỡ lỗi SageMaker cung cấp thông tin gỡ lỗi chi tiết, có thể được sử dụng để tối ưu hóa các mô hình.

- **Focus**: Mặc dù giúp tối ưu hóa hiệu suất của mô hình trong quá trình đào tạo nhưng nó không theo dõi toàn bộ dòng tạo phẩm mô hình.

## SageMaker Studio

**Amazon SageMaker Studio** là một môi trường phát triển tích hợp (IDE) cho machine learning. Nó cung cấp giao diện dựa trên web nơi người dùng có thể xây dựng, đào tạo và triển khai các mô hình học máy. SageMaker Studio cung cấp một bộ công cụ toàn diện cho toàn bộ quy trình làm việc ML.

- **Giao diện thân thiện với người dùng**: Môi trường cộng tác giúp các nhà khoa học và nhà phát triển dữ liệu xây dựng mô hình mà không cần quản lý cơ sở hạ tầng.
- **Tích hợp với AWS Services**: SageMaker Studio hoạt động liền mạch với các dịch vụ AWS khác, chẳng hạn như ** AWS Lambda**, ** Amazon S3**, và ** AWS Glue**.
- **Permissions và Access**: Yêu cầu vai trò thực thi ** IAM** cấp các quyền cần thiết để truy cập các tài nguyên và dịch vụ AWS.

## Cửa hàng tính năng SageMaker

**Cửa hàng tính năng SageMaker** là kho lưu trữ được quản lý hoàn toàn để lưu trữ, quản lý và chia sẻ các tính năng được sử dụng trong các mô hình học máy. Nó giúp giải quyết những thách thức của ** kỹ thuật tính năng**, đảm bảo rằng các tính năng nhất quán, có thể truy cập và tái sử dụng trên các mô hình và quy trình làm việc khác nhau.

- **Mục đích**: Mục tiêu chính của Feature Store là cung cấp một vị trí tập trung để lưu trữ và quản lý các tính năng, đảm bảo ** khả năng sử dụng lại** và ** tính nhất quán** trên các mô hình ML khác nhau. Nó là một phần quan trọng của ** đường dẫn dữ liệu** và giúp đảm bảo rằng các tính năng có sẵn cho cả đào tạo và suy luận theo thời gian thực.

- **Khả năng chính**:
  - **Quản lý tính năng tập trung**: Sắp xếp các tính năng được sử dụng trên nhiều mô hình và nhóm, đảm bảo rằng chúng được xác định nhất quán và sẵn sàng để sử dụng.
  - **HDữ liệu lịch sử và thời gian thực**: Feature Store hỗ trợ cả tính năng ** batch** để đào tạo và ** Z tính năng thời gian thực** để suy luận. Điều này có nghĩa là các nhóm có thể lưu trữ các tính năng hữu ích cho cả mô hình học máy đào tạo và đưa ra dự đoán theo thời gian thực.
  - **Tính nhất quán của tính năng**: Giúp đảm bảo rằng các tính năng tương tự được sử dụng trong quá trình đào tạo cũng có sẵn trong suy luận thời gian thực, giảm thiểu sự khác biệt và cải thiện độ tin cậy của mô hình.
  - **Versioning và Tracking**: Hỗ trợ lập phiên bản các tính năng, giúp dễ dàng theo dõi các thay đổi và duy trì các bộ tính năng nhất quán cho các phiên bản mô hình khác nhau.

**Chia sẻ tính năng**:

- SageMaker cung cấp các công cụ giúp tổ chức, chia sẻ và quản lý các tính năng, đảm bảo rằng chúng có sẵn cho nhiều mô hình và quy trình công việc. Nó cho phép đào tạo mô hình nhanh hơn và phát triển mô hình nhất quán giữa các nhóm và dự án khác nhau.

## Bài học chính

- **Theo dõi tuyến tính** hỗ trợ quản trị mô hình và cung cấp khả năng hiển thị đầy đủ về quá trình phát triển mô hình.
- **Data Wrangler** đơn giản hóa quá trình tiền xử lý dữ liệu bằng giao diện trực quan.
- **SageMaker Canvas** cho phép người dùng ở mọi cấp độ kỹ thuật tạo mô hình ML mà không cần viết mã.
- **SageMaker Studio** cung cấp một IDE để đào tạo và phát triển mô hình ML hợp tác.
- **Feature Store** đảm bảo rằng các thuộc tính (tính năng) dữ liệu quan trọng được tổ chức và chia sẻ một cách hiệu quả trên các mô hình khác nhau.
