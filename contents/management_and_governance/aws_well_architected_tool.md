# AWS Well-Architected Tool

## Note ôn thi DEA-C01

- **Chọn Well-Architected Tool** để review một workload bằng câu hỏi/lens, ghi risk và theo dõi improvement qua milestone. Sáu trụ cột gồm vận hành, bảo mật, độ tin cậy, hiệu năng, tối ưu chi phí và bền vững.
- Áp dụng cho pipeline bằng câu hỏi cụ thể: retry và replay có an toàn? Có theo dõi freshness? Quyền dữ liệu có giới hạn? Storage class và compute phù hợp với cách truy cập?
- **Tự kiểm tra.** Muốn ghi lại rủi ro kiến trúc, tạo kế hoạch cải thiện và so sánh hai lần review? Dùng Well-Architected Tool với workload và milestones.

[AWS Well-Architected Tool](https://docs.aws.amazon.com/wellarchitected/latest/userguide/tool.html)

---

**AWS Well-Architected Tool** là một dịch vụ miễn phí được thiết kế để giúp bạn xem xét và đánh giá kiến trúc của mình dựa trên ** Well-Architected Framework** của AWS, tập trung vào các phương pháp hay nhất trên sáu trụ cột chính: Vận hành xuất sắc, Bảo mật, Độ tin cậy, Hiệu quả Hiệu suất, Tối ưu hóa Chi phí và Tính bền vững. Công cụ này cho phép bạn đánh giá workload của mình và xác định các lĩnh vực có thể thực hiện cải tiến để tuân thủ các biện pháp thực hành tốt nhất của AWS, cuối cùng là tối ưu hóa thiết kế và hiệu suất của kiến trúc đám mây của bạn.

## Nó hoạt động như thế nào

1. **Chọn workload của bạn**: Bắt đầu bằng cách chọn workload trong môi trường AWS mà bạn muốn đánh giá.
2. **Câu hỏi trả lời**: Cung cấp câu trả lời cho một loạt câu hỏi liên quan đến kiến trúc của bạn. Những câu hỏi này được thiết kế để đánh giá thiết kế hệ thống của bạn dựa trên sáu trụ cột của Well-Architected Framework.
3. **Đánh giá về sáu trụ cột**: Câu trả lời của bạn được phân tích để kiểm tra việc tuân thủ các phương pháp hay nhất trong các lĩnh vực như bảo mật, chi phí, hiệu suất, v.v.
4. **ONhận lời khuyên**: Sau khi hoàn thành bảng câu hỏi, bạn sẽ nhận được một báo cáo chi tiết, bao gồm:
   - **videos** và ** documentation** có liên quan để hướng dẫn bạn cải tiến.
   - **report** tóm tắt sự liên kết kiến trúc của bạn với các phương pháp hay nhất.
   - **dashboard** cung cấp cái nhìn tổng quan trực quan về điểm mạnh và điểm yếu trong kiến trúc của bạn.

- **Bảo mật và tuân thủ**: Công cụ này giúp đảm bảo workload của bạn tuân thủ các phương pháp bảo mật tốt nhất, chẳng hạn như sử dụng ** nguyên tắc đặc quyền tối thiểu**, ** mã hóa dữ liệu**, Và ** kiểm soát truy cập** cơ chế.

- **Báo cáo và Bảng điều khiển**: Sau khi đánh giá, công cụ này tạo ra các báo cáo cung cấp bản tóm tắt về điểm mạnh, điểm yếu và đề xuất cụ thể. Bảng điều khiển tương tác cho phép bạn theo dõi tiến độ, giám sát các cải tiến và xác định các lĩnh vực chính cần chú ý.

## Các phương pháp hay nhất: Ví dụ về cấu hình mạng

Đối với các môi trường có mức độ bảo mật cao, chẳng hạn như những môi trường xử lý dữ liệu nhạy cảm, nên sử dụng cấu hình **private VPC**. Một cách thực hành tốt nhất là:

- **Đặt tất cả dữ liệu vào VPC** riêng tư và vô hiệu hóa truy cập internet.
- **Yêu cầu quyền truy cập được thực hiện thông qua VPN hoặc Direct Connect** để hạn chế quyền truy cập trái phép.

Cấu hình này đảm bảo dữ liệu nhạy cảm được tách biệt khỏi Internet công cộng, bổ sung thêm một lớp bảo mật và giảm nguy cơ bị lộ trái phép. Quyền truy cập chỉ được phép thông qua các kênh được ủy quyền, an toàn, chẳng hạn như VPN hoặc Direct Connect, cung cấp khả năng kiểm soát cấp mạng mạnh mẽ.

## Lợi ích của AWS Well-Architected Tool

- **ZHiệu quả về chi phí**: Đây là một công cụ miễn phí, cho phép bạn đánh giá kiến trúc của mình mà không phải chịu thêm chi phí.
- **AThông tin chi tiết có thể hành động**: Công cụ này cung cấp các đề xuất cụ thể, hữu ích để cải thiện workload của bạn theo các phương pháp hay nhất của AWS.
- **Cải tiến liên tục**: Với các đánh giá thường xuyên, bạn có thể liên tục tối ưu hóa workload của mình để đảm bảo chúng vẫn an toàn, đáng tin cậy và tiết kiệm chi phí.
- **Chế độ xem toàn diện**: Công cụ này bao gồm nhiều yếu tố, mang đến cho bạn cái nhìn toàn diện về hiệu suất và bảo mật kiến trúc của bạn.
