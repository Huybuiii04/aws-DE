# AWS Snow Family

## Note ôn thi DEA-C01

- **Dấu hiệu trong đề cũ**: dữ liệu quá lớn so với băng thông, mạng yếu hoặc địa điểm không có kết nối ổn định. Snow Family dùng thiết bị vật lý để chuyển dữ liệu offline hoặc xử lý tại biên tùy thiết bị.
- **Phân biệt**: Snow là luồng chuyển vật lý; DataSync là luồng online, đồng bộ theo lịch. Đánh giá thời gian truyền và cửa sổ downtime. AWS hiện ghi Snowball Edge chỉ dành cho khách hàng hiện hữu.
- **Tự kiểm tra.** Có link đủ nhanh và cần đồng bộ phần tăng thêm hằng ngày? Dùng DataSync. Bài toán offline theo tài liệu cũ mô tả hướng Snow Family; kiểm tra tính sẵn có khi áp dụng thực tế.

[Snowball Edge availability](https://docs.aws.amazon.com/snowball/latest/developer-guide/snowball-edge-availability-change.html)

---

các **AWS Snow Family** là một tập hợp các thiết bị và dịch vụ vật lý được thiết kế để truyền lượng lớn dữ liệu đến và đi từ AWS trong trường hợp các phương thức truyền dữ liệu truyền thống (như internet) quá chậm, tốn kém hoặc không thực tế. Nó đặc biệt phù hợp với môi trường có ** kết nối hạn chế**, khối lượng truyền dữ liệu cao hoặc yêu cầu bảo mật nghiêm ngặt. ** Đối với quá trình di chuyển mất hơn một tuần, hãy cân nhắc sử dụng thiết bị Snow**.

## AWS Nón Tuyết

- **Thiết bị nhỏ nhất**: Được thiết kế để mang lại tính di động và dễ sử dụng, AWS Snowcone cung cấp bộ lưu trữ SSD **8 TB hoặc 14 TB**.
- **Tùy chọn truyền dữ liệu**:
  - **Offline**: Gửi thiết bị đến AWS sau khi thu thập dữ liệu.
  - **Online**: Sử dụng ** AWS DataSync** trên Snowcone để truyền dữ liệu qua mạng.
- **Edge Computing**: Hỗ trợ thu thập và xử lý dữ liệu nhẹ.
- **Các trường hợp sử dụng**:
  - Truyền dữ liệu từ các địa điểm bị ngắt kết nối hoặc từ xa.
  - Xử lý dữ liệu khi đang di chuyển trước khi truyền.
- **Giới hạn**:
  - Không hỗ trợ phân cụm lưu trữ.
  - Tốt nhất để truyền dữ liệu quy mô nhỏ do khả năng lưu trữ của nó.

## Quả cầu tuyết AWS

### Biến thể

1. **Snowball Edge Tối ưu hóa lưu trữ**:
   - **Storage**: 80 TB dung lượng lưu trữ HDD có thể sử dụng.
   - **Compute**: 40 vCPUs và 1 TB SSD SATA để xử lý trước.
   - **Network**: Khả năng kết nối lên tới 40 Gb.
   - **Các trường hợp sử dụng**: Truyền dữ liệu quy mô lớn, lưu trữ cục bộ cho môi trường bị ngắt kết nối.

2. **Snowball Edge Tính toán được tối ưu hóa**:
   - **Compute**: 52 vCPUs, với GPU tùy chọn để học máy hoặc phân tích video.
   - **Storage**: Bao gồm bộ lưu trữ đối tượng tương thích với khối và S3.
   - **Các trường hợp sử dụng**: Tính toán biên, thu thập và xử lý dữ liệu nâng cao trong môi trường kết nối từ xa hoặc gián đoạn.

### Tính năng

- **Truyền dữ liệu**:
  - Truyền dữ liệu sang các bucket Amazon S3; sau này, hãy sử dụng các chính sách vòng đời cho bộ lưu trữ S3 Glacier.
  - Không thể chuyển trực tiếp sang S3 Glacier.
- **Khả năng mở rộng**: Các thiết bị có thể được gắn trên giá và phân cụm để cài đặt tạm thời lớn hơn.
- **Ứng dụng**:
  - Di chuyển dữ liệu lên tới **10 PB** tại các vị trí được phân phối.
  - Tài nguyên điện toán tạm thời trong môi trường bị ngắt kết nối hoặc khắc nghiệt.

### Chiến lược được đề xuất

- Sử dụng **Snowball** để chuyển dữ liệu lịch sử sang Amazon S3.
- Sử dụng **Amazon Kinesis Data Streams** để nhập dữ liệu theo thời gian thực sau khi dữ liệu lịch sử được tải lên.

## AWS Xe trượt tuyết

- **ETruyền dữ liệu quy môxabyte**:
  - Chuyển tối đa **100 PB** trên mỗi thiết bị.
  - Được giao dưới dạng **Container vận chuyển bền chắc 45 feet** được kéo bởi một chiếc xe tải sơ mi rơ moóc.
- **Ứng dụng**:
  - Di chuyển quy mô lớn như thư viện video, kho lưu trữ hình ảnh hoặc di chuyển toàn bộ trung tâm dữ liệu.
- **Khuyến nghị**:
  - Lý tưởng cho các bộ dữ liệu **10 PB trở lên** ở một vị trí.
  - Đối với các tập dữ liệu nhỏ hơn hoặc phân tán (<10 PB), thay vào đó, **hãy sử dụng Snowball**.

## Các trường hợp sử dụng cho Snow Family

1. **Di chuyển trung tâm dữ liệu**: Di chuyển các tập dữ liệu lớn một cách an toàn và tiết kiệm chi phí.
2. **Edge Computing**: Xử lý và phân tích dữ liệu trong môi trường bị ngắt kết nối hoặc từ xa.
3. **Di chuyển quy mô lớn**:
   - Dữ liệu lịch sử: Sử dụng Snowball hoặc Snowmobile để truyền dữ liệu số lượng lớn.
   - Dữ liệu thời gian thực: Sử dụng các dịch vụ như **Amazon Kinesis** sau khi di chuyển.
4. **HMôi trường đám mây lai**: Thu thập, xử lý và đồng bộ hóa dữ liệu giữa các môi trường tại chỗ và AWS.

## Ưu điểm của AWS Snow Family

- **Bảo mật cao**: Mã hóa hai đầu đảm bảo truyền dữ liệu an toàn.
- **Chắc chắn và di động**: Các thiết bị được thiết kế để có độ bền cao trong môi trường khắc nghiệt.
- **Echuyển giao hiệu quả**: Cho phép di chuyển nhanh chóng, đáng tin cậy và tiết kiệm chi phí cho các tập dữ liệu lớn.
- **Scalable**: Các tùy chọn có sẵn cho nhiều kích cỡ dữ liệu khác nhau, từ vài terabyte (Snowcone) đến exabyte (Snowmobile).

AWS Snow Family cung cấp các giải pháp toàn diện để di chuyển dữ liệu và điện toán biên, cung cấp các tùy chọn linh hoạt cho các môi trường và kích thước dữ liệu đa dạng.
