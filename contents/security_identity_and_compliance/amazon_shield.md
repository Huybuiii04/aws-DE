# Amazon Shield

## Note ôn thi DEA-C01

- **Shield Standard** có sẵn để giảm thiểu DDoS phổ biến. **Shield Advanced** cung cấp bảo vệ, giám sát và hỗ trợ bổ sung cho tài nguyên đủ điều kiện. Dùng theo yêu cầu sẵn sàng của điểm truy cập public.
- **Phân biệt**: Shield ưu tiên chống DDoS; WAF lọc và giới hạn HTTP request theo rule. Kết hợp khi hệ thống vừa gặp tải tấn công, vừa cần lọc request layer 7.
- **Tự kiểm tra.** Điểm API public cần bảo vệ trước DDoS lớn và hỗ trợ ứng phó bổ sung? Xem Shield Advanced cho tài nguyên ở phía trước API được hỗ trợ.

[AWS Shield](https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html)

---

Amazon Shield là dịch vụ bảo vệ từ chối dịch vụ phân tán (DDoS) được quản lý được thiết kế để bảo vệ tài nguyên AWS trước các cuộc tấn công lớp mạng và ứng dụng. Có hai cấp độ bảo vệ AWS Shield: **Shield Standard** và ** Shield Advanced**. Cả hai dịch vụ đều giúp bảo vệ khách hàng của AWS khỏi các cuộc tấn công DDoS tinh vi, quy mô lớn, đảm bảo rằng các ứng dụng và dịch vụ vẫn khả dụng trong thời gian có thể xảy ra gián đoạn.

## Tính năng chính của Amazon Shield

1. **AWS Shield Tiêu chuẩn**:
   - **Dịch vụ miễn phí**: Shield Standard được kích hoạt tự động cho tất cả khách hàng AWS và cung cấp khả năng bảo vệ chống lại các cuộc tấn công DDoS thông thường mà không phải trả thêm phí.
   - **Bảo vệ lớp mạng và truyền tải**: Shield Standard cung cấp khả năng bảo vệ chống lại các cuộc tấn công cơ bản như SYN/UDP Floods, tấn công Reflection và các cuộc tấn công lớp 3 và lớp 4 khác.
   - **Automatic Protection**: Shield Standard tự động bảo vệ tất cả tài nguyên AWS (ví dụ: EC2, ELB, CloudFront và Route 53) khỏi các mối đe dọa phổ biến này mà không cần thực hiện thêm hành động nào.

2. **AWS Shield Nâng cao**:
   - **Dịch vụ trả phí**: Shield Advanced cung cấp khả năng bảo vệ bổ sung, mạnh mẽ hơn cho những khách hàng cần tăng cường bảo mật trước các cuộc tấn công DDoS lớn hơn và phức tạp hơn. Nó có giá 3.000 USD mỗi tháng cho mỗi tổ chức.
   - **Bảo vệ toàn diện**: Lá chắn nâng cao bảo vệ khỏi các cuộc tấn công nhắm vào Amazon EC2, Cân bằng tải đàn hồi (ELB), Amazon CloudFront, AWS Global Accelerator và Amazon Route 53. Nó vượt xa khả năng bảo vệ của Shield Standard bằng cách cung cấp khả năng phòng thủ chống lại các cuộc tấn công tinh vi hơn vào lớp ứng dụng (Lớp 7).
   - **24/7 Truy cập vào Nhóm phản hồi DDoS (DRT)**: Khách hàng có thể truy cập Nhóm phản hồi DDoS của AWS để được hướng dẫn về cách giảm thiểu các cuộc tấn công và cải thiện tình trạng bảo mật.
   - **Bảo vệ khỏi các đợt sử dụng tăng vọt liên quan đến DDoS**: Shield Advanced cũng chi trả các khoản phí bổ sung có thể phát sinh do mức sử dụng tăng đột biến trong một cuộc tấn công DDoS, chẳng hạn như tăng lưu lượng truy cập hoặc tiêu thụ tài nguyên.
   - **Giảm thiểu lớp ứng dụng**: Shield Advanced hoạt động với ** AWS WAF (Tường lửa ứng dụng web)** để cung cấp khả năng giảm thiểu DDoS lớp ứng dụng (Lớp 7) tự động. Tính năng này đánh giá và triển khai các quy tắc AWS WAF để bảo vệ chống lại lưu lượng truy cập web độc hại nhắm vào ứng dụng của bạn.

3. **Hỗ trợ nhiều tài khoản**:
   - Shield Advanced có thể được kích hoạt trên nhiều tài khoản AWS dưới một ô thanh toán tổng hợp duy nhất. Sau khi được bật trên mỗi tài khoản thông qua Bảng điều khiển quản lý hoặc API AWS, nó sẽ cung cấp khả năng bảo vệ DDoS trên tất cả các tài khoản AWS được liên kết, hợp lý hóa việc quản lý phòng thủ DDoS trên các môi trường lớn.

## Các trường hợp sử dụng chính

1. **Protection dành cho EC2, ELB, CloudFront, Global Accelerator và Route 53**:
   - Shield Advanced cung cấp các lớp bảo vệ bổ sung cho tài nguyên AWS, bao gồm các phiên bản EC2, bộ cân bằng tải và các điểm phân phối toàn cầu như CloudFront và Route 53, đảm bảo rằng chúng vẫn có khả năng phục hồi trước các cuộc tấn công DDoS quy mô lớn.

2. **EBảo vệ ứng dụng web nâng cao**:
   - Bằng cách sử dụng **AWS WAF** cùng với Shield Advanced, khách hàng có thể tạo các quy tắc tùy chỉnh để lọc và chặn lưu lượng truy cập web độc hại, bảo vệ các ứng dụng web khỏi các cuộc tấn công Lớp 7 tinh vi như chèn SQL, tấn công tập lệnh chéo trang (XSS) và các cuộc tấn công do bot điều khiển.

3. **Khả năng phục hồi và sẵn sàng sau thảm họa**:
   - Với khả năng hiển thị các cuộc tấn công gần như theo thời gian thực, Shield Advanced cho phép phản hồi nhanh chóng nhằm giảm thiểu các cuộc tấn công DDoS, đảm bảo rằng các ứng dụng quan trọng vẫn trực tuyến và hoạt động.

4. **Bảo vệ chi phí trong các cuộc tấn công**:
   - Shield Advanced giúp giảm thiểu tác động tài chính của các cuộc tấn công DDoS bằng cách bù đắp chi phí tài nguyên gia tăng có thể do lưu lượng truy cập tăng đột biến hoặc mức sử dụng cao hơn liên quan đến giảm thiểu cuộc tấn công.
