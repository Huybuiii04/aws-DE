# Amazon Aurora

## Note ôn thi DEA-C01

- **Chọn Aurora** cho OLTP tương thích MySQL/PostgreSQL cần storage chia sẻ tự mở rộng và quản lý failover. Writer endpoint dùng cho ghi; reader endpoint phân phối **kết nối** đến replica để scale đọc.
- **Chọn tính năng theo bài toán**: Serverless v2 cho compute co giãn, Global Database cho đọc gần người dùng và DR đa Region, clone cho môi trường thử nghiệm từ dữ liệu thật, PITR cho khôi phục đến thời điểm trước lỗi.
- **Zero-ETL** với nguồn/đích tương thích đưa thay đổi từ Aurora sang Redshift cho analytics. Đánh giá engine, Region và cấu hình nguồn được hỗ trợ.
- **Tự kiểm tra.** Muốn dashboard phân tích dữ liệu giao dịch gần thời gian thực với ít pipeline tự viết? Dùng Aurora–Redshift zero-ETL nếu tương thích; DMS CDC nếu kịch bản yêu cầu đường replication khác.

[Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html) · [Zero-ETL](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/zero-etl.html)

---

Aurora là cơ sở dữ liệu quan hệ được quản lý hoàn toàn, kết hợp tốc độ và tính sẵn có của cơ sở dữ liệu thương mại cao cấp với tính đơn giản và hiệu quả về mặt chi phí của cơ sở dữ liệu nguồn mở. Nó tương thích với MySQL và PostgreSQL. Lưu trữ và tính toán được tách ra.

Aurora có hệ thống lưu trữ phân tán, có khả năng chịu lỗi và tự phục hồi, được tách rời khỏi tài nguyên điện toán và tự động mở rộng quy mô lên tới 128 TiB cho mỗi phiên bản cơ sở dữ liệu. Nó mang lại hiệu suất cao và tính khả dụng với tối đa 15 bản sao đọc có độ trễ thấp, khôi phục tại thời điểm, sao lưu liên tục vào Amazon Simple Storage Service (Amazon S3) và sao chép tự động trên ba Vùng sẵn sàng (AZ).

## Sao chép dữ liệu

Theo mặc định, Aurora lưu trữ các bản sao của dữ liệu trong một cụm DB trên ba Vùng sẵn sàng trong một Vùng AWS duy nhất. Khi dữ liệu được ghi vào phiên bản DB chính, Aurora sẽ sao chép đồng bộ dữ liệu trên ba Vùng sẵn sàng (AZ) thành sáu nút lưu trữ được liên kết với ổ đĩa cụm của bạn. Làm như vậy sẽ cung cấp khả năng dự phòng dữ liệu, loại bỏ tình trạng đóng băng I/O và giảm thiểu độ trễ tăng đột biến trong quá trình sao lưu hệ thống. Ngay cả khi một số hoặc tất cả các phiên bản DB không còn khả dụng thì dữ liệu vẫn an toàn do có sáu kho lưu trữ nút trải rộng trên 3 AZ.

Không giống như triển khai RDS Multi-AZ, trong đó phiên bản DB chính có phiên bản dự phòng ở một AZ khác, Aurora sử dụng Bản sao chỉ có quyền đọc có quyền truy cập vào cùng dữ liệu cơ bản như phiên bản chính. Không có phiên bản dự phòng nào trong Aurora.

## Bản sao đọc Aurora

Bản sao chỉ có quyền đọc Aurora là các endpoint độc lập tùy chọn trong cụm DB Aurora, được sử dụng tốt nhất để mở rộng các hoạt động đọc. Có thể phân phối tối đa 15 Bản sao Aurora trên các Vùng sẵn sàng (AZ) mà cụm DB trải rộng trong Khu vực AWS. Bạn cũng có thể thiết lập hai cụm DB Aurora MySQL ở các Khu vực AWS khác nhau bằng cách tạo Bản sao chỉ có quyền đọc Aurora của cụm DB Amazon Aurora MySQL ở một Khu vực AWS khác. Bằng cách này, Bản sao đọc Aurora có thể được triển khai trên toàn cầu. Bản sao không đồng bộ. Mặc dù các bản sao chỉ có quyền đọc truy cập vào cùng một ổ lưu trữ cơ bản như phiên bản chính nhưng khả năng hiển thị của dữ liệu mới bị chậm một chút.

Bản sao chỉ có quyền đọc Aurora có hai mục đích chính:

1. **Tỷ lệ hoạt động đọc**: Bạn có thể đưa ra truy vấn cho chúng để mở rộng quy mô hoạt động đọc cho ứng dụng của mình. Bạn thường làm như vậy bằng cách kết nối với endpoint reader của cụm. Bằng cách đó, Aurora có thể phân bổ tải cho các kết nối chỉ đọc trên nhiều Bản sao Aurora mà bạn có trong cụm.
2. **Tăng tính khả dụng**: Nếu phiên bản trình ghi trong một cụm không khả dụng, Aurora sẽ tự động thăng cấp một trong các phiên bản trình đọc để thay thế nó làm trình ghi mới.

Đối với Amazon Aurora, mỗi Bản sao đọc được liên kết với một bậc ưu tiên (0-15). Trong trường hợp chuyển đổi dự phòng, Amazon Aurora sẽ quảng bá Bản sao đọc có mức ưu tiên cao nhất (tầng được đánh số thấp nhất). Nếu hai hoặc nhiều Bản sao Aurora có cùng mức độ ưu tiên thì Amazon RDS sẽ quảng bá bản sao có kích thước lớn nhất. Nếu hai hoặc nhiều Bản sao Aurora có cùng mức độ ưu tiên và kích thước thì Amazon Aurora sẽ quảng bá một bản sao tùy ý trong cùng một cấp khuyến mãi.

## Nút và lưu trữ Aurora

Một nút hoặc phiên bản (tính toán) đề cập đến một phiên bản riêng lẻ trong cụm DB Aurora. Luôn có một nút chính xử lý tất cả các hoạt động ghi, nhưng nó cũng có thể phục vụ các truy vấn đọc và sau đó đọc các bản sao chỉ có mục đích đọc. Tất cả các nút trong một cụm đều có chung dung lượng lưu trữ cơ bản. Hãy cẩn thận, sáu nút lưu trữ không phải là nút tính toán, chúng hoạt động ở lớp lưu trữ phân tán.

## Aurora Serverless

Aurora Serverless là cấu hình tự động thay đổi quy mô, theo yêu cầu dành cho Amazon Aurora (các phiên bản tương thích với MySQL và PostgreSQL), trong đó cơ sở dữ liệu sẽ tự động khởi động, tắt và tăng hoặc giảm quy mô công suất dựa trên nhu cầu của ứng dụng của bạn. Nó cho phép bạn chạy cơ sở dữ liệu của mình trên đám mây mà không cần quản lý bất kỳ phiên bản cơ sở dữ liệu nào. Đó là một lựa chọn đơn giản, tiết kiệm chi phí cho workload không thường xuyên, không liên tục hoặc không thể đoán trước. Bạn trả tiền trên cơ sở mỗi giây cho dung lượng cơ sở dữ liệu bạn sử dụng khi cơ sở dữ liệu đang hoạt động và di chuyển giữa các cấu hình tiêu chuẩn và serverless chỉ bằng một vài cú nhấp chuột trong Bảng điều khiển quản lý Amazon RDS.

## Aurora Global Database

Cơ sở dữ liệu toàn cầu Aurora cung cấp khả năng chuyển đổi dự phòng toàn diện hơn so với chuyển đổi dự phòng được cung cấp bởi cụm DB Aurora mặc định. Bằng cách sử dụng cơ sở dữ liệu toàn cầu Aurora, bạn có thể lập kế hoạch và khôi phục sau thảm họa khá nhanh chóng.

 **Mục tiêu thời gian phục hồi** (thời gian cần thiết để hệ thống trở lại trạng thái hoạt động sau thảm họa), đối với cơ sở dữ liệu toàn cầu Aurora có thể theo thứ tự vài phút. ** Mục tiêu điểm phục hồi** thường được tính bằng giây.

Với cơ sở dữ liệu toàn cầu Aurora, bạn có thể chọn từ hai cách tiếp cận khác nhau để chuyển đổi dự phòng:

- **Chuyển đổi dự phòng theo kế hoạch được quản lý**: Tính năng này dành cho các môi trường được kiểm soát, chẳng hạn như các kịch bản thử nghiệm khắc phục thảm họa (DR), bảo trì vận hành và các quy trình vận hành theo kế hoạch khác. Chuyển đổi dự phòng theo kế hoạch được quản lý cho phép bạn di chuyển cụm DB chính của cơ sở dữ liệu toàn cầu Aurora sang một trong các Khu vực phụ. Vì tính năng này đồng bộ hóa các cụm DB thứ cấp với cụm DB chính trước khi thực hiện bất kỳ thay đổi nào khác nên RPO bằng 0 (không mất dữ liệu).
- **Chuyển đổi dự phòng không theo kế hoạch**: Để khôi phục sau sự cố ngừng hoạt động ngoài kế hoạch, bạn có thể thực hiện chuyển đổi dự phòng giữa các khu vực cho một trong các cơ sở dữ liệu phụ trong cơ sở dữ liệu toàn cầu Aurora của mình. RTO cho quy trình thủ công này tùy thuộc vào tốc độ bạn có thể thực hiện các tác vụ được liệt kê trong Khôi phục cơ sở dữ liệu toàn cầu Amazon Aurora khỏi sự cố ngừng hoạt động ngoài kế hoạch. RPO thường được tính bằng giây, nhưng điều này phụ thuộc vào độ trễ sao chép bộ lưu trữ Aurora trên mạng tại thời điểm xảy ra lỗi.

## Aurora Nhân bản và quay lui

Bạn có thể nhanh chóng tạo bản sao của DB Aurora bằng cách sử dụng tính năng sao chép cơ sở dữ liệu. Ngoài ra, nhân bản cơ sở dữ liệu sử dụng giao thức sao chép khi ghi, trong đó dữ liệu chỉ được sao chép tại thời điểm dữ liệu thay đổi, trên cơ sở dữ liệu nguồn hoặc cơ sở dữ liệu nhân bản. Nhân bản nhanh hơn nhiều so với ảnh snapshot thủ công của cụm DB. Bạn không thể sao chép cơ sở dữ liệu trên các vùng AWS. Cơ sở dữ liệu nhân bản phải được tạo trong cùng khu vực với cơ sở dữ liệu nguồn. Hiện tại, bạn bị giới hạn ở 15 bản sao dựa trên một bản sao, bao gồm cả các bản sao dựa trên các bản sao khác.

Bằng cách sử dụng **Backtracking**, bạn có thể "tua lại" cụm DB vào bất kỳ thời điểm nào bạn chỉ định. Một trong những ưu điểm chính của việc quay lui là nó có thể tua lại cụm cơ sở dữ liệu nhanh hơn nhiều so với việc khôi phục cụm cơ sở dữ liệu thông qua khôi phục tại thời điểm (PITR) hoặc thông qua ảnh snapshot cụm cơ sở dữ liệu thủ công, việc này có thể mất hàng giờ. Việc quay lui cụm cơ sở dữ liệu không yêu cầu cụm cơ sở dữ liệu mới và tua lại cụm cơ sở dữ liệu sau vài phút.

## Sao lưu và khôi phục Aurora

Aurora tự động sao lưu ổ đĩa cụm của bạn và giữ lại dữ liệu khôi phục trong suốt thời gian lưu giữ sao lưu. Các bản sao lưu Aurora diễn ra liên tục và tăng dần nên bạn có thể nhanh chóng khôi phục về bất kỳ điểm nào trong khoảng thời gian lưu giữ bản sao lưu. Không có tác động đến hiệu suất hoặc gián đoạn dịch vụ cơ sở dữ liệu xảy ra khi dữ liệu sao lưu đang được ghi.

Sao lưu tự động diễn ra hàng ngày trong khoảng thời gian sao lưu ưu tiên. Nếu bản sao lưu yêu cầu nhiều thời gian hơn thời gian được phân bổ cho cửa sổ sao lưu, bản sao lưu sẽ tiếp tục sau khi cửa sổ kết thúc cho đến khi hoàn tất. Khoảng thời gian sao lưu không được trùng với khoảng thời gian bảo trì hàng tuần cho cụm DB. Các bản sao lưu Aurora được thực hiện liên tục và tăng dần, nhưng cửa sổ sao lưu được sử dụng để tạo bản sao lưu hệ thống hàng ngày được lưu giữ trong thời gian lưu giữ bản sao lưu. Thời gian có thể khôi phục mới nhất cho một cụm DB là thời điểm gần đây nhất mà bạn có thể khôi phục cụm DB của mình, thường là trong vòng 5 phút kể từ thời điểm hiện tại.

## Aurora Auto Scaling

Aurora Auto Scaling đặc biệt hữu ích cho các doanh nghiệp có workload luôn biến động. Nó đảm bảo rằng cụm cơ sở dữ liệu của bạn tăng hoặc giảm quy mô khi cần mà không cần can thiệp thủ công. Tính năng này giúp tiết kiệm thời gian và nguồn lực, cho phép doanh nghiệp tập trung vào các khía cạnh khác trong hoạt động của mình. Aurora Auto Scaling cũng tiết kiệm chi phí vì nó giúp giảm thiểu các chi phí không cần thiết liên quan đến việc cung cấp quá mức hoặc cung cấp dưới mức tài nguyên cơ sở dữ liệu.

## Endpoint Aurora

Bằng cách sử dụng endpoint, bạn có thể ánh xạ từng kết nối tới phiên bản hoặc nhóm phiên bản thích hợp dựa trên trường hợp sử dụng của bạn. Ví dụ: để thực hiện các câu lệnh DDL, bạn có thể kết nối với bất kỳ phiên bản nào là phiên bản chính. Để thực hiện truy vấn, bạn có thể kết nối với endpoint của đầu đọc, với Aurora tự động thực hiện cân bằng tải giữa tất cả các Bản sao Aurora. Đối với các cụm có phiên bản DB có dung lượng hoặc cấu hình khác nhau, bạn có thể kết nối với các endpoint tùy chỉnh được liên kết với các tập hợp con phiên bản DB khác nhau. Để chẩn đoán hoặc điều chỉnh, bạn có thể kết nối với endpoint phiên bản cụ thể để kiểm tra thông tin chi tiết về một phiên bản cơ sở dữ liệu cụ thể.

## Các hạn chế và tích hợp của Aurora

Mặc dù Amazon Aurora cung cấp nhiều tính năng nâng cao nhưng vẫn có một số hạn chế và cần cân nhắc khi nói đến các trường hợp sử dụng cụ thể:

### Bảo mật cấp hàng và tích hợp Amazon Cognito

Amazon Aurora hỗ trợ bảo mật cấp hàng; tuy nhiên, nó không tích hợp nguyên bản với Amazon Cognito để xác thực bằng tài khoản Amazon. Điều này có nghĩa là Aurora có thể không phải là lựa chọn tốt nhất nếu bạn đang tìm kiếm sự tích hợp chặt chẽ với Amazon Cognito để quản lý xác thực người dùng ở cấp độ chi tiết.

### Tích hợp Zero-ETL với Amazon Redshift

Aurora cung cấp khả năng tích hợp không ETL với Amazon Redshift, cho phép phân tích trực tiếp dữ liệu mà không cần thực hiện các công việc ETL truyền thống. Sự tích hợp này cho phép phân tích gần thời gian thực và học máy trên khối lượng lớn dữ liệu giao dịch.

Với sự tích hợp này, dữ liệu giao dịch từ Aurora được cung cấp trong Amazon Redshift trong vòng vài giây sau khi được ghi vào Aurora, giúp doanh nghiệp dễ dàng thực hiện phân tích thời gian thực trên các tập dữ liệu lớn mà không cần phải duy trì các đường ống ETL riêng biệt. Việc tích hợp này cung cấp giải pháp hợp lý, tiết kiệm chi phí cho các doanh nghiệp yêu cầu truy cập nhanh vào lượng lớn dữ liệu để phân tích.
