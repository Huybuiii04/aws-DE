# AWS Cost Explorer

## Note ôn thi DEA-C01

- **Chọn Cost Explorer** để xem xu hướng, lọc và group chi phí theo service/account/tag, rồi điều tra dịch vụ gây tăng. Forecast ngoại suy từ lịch sử; Budgets dùng cho ngưỡng cảnh báo.
- **Phân tích chi tiết**: khi cần truy vấn SQL trên line item hoặc kết hợp dữ liệu kinh doanh, dùng AWS Data Exports/CUR và Athena.
- **Tự kiểm tra.** Chi phí AWS tăng tuần rồi và cần xem service nào đóng góp nhiều nhất? Group by Service trong Cost Explorer rồi lọc sâu theo account hoặc tag.

[AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)

---

AWS Cost Explorer là một công cụ mạnh mẽ được thiết kế để cung cấp cho bạn cái nhìn chi tiết và toàn diện về chi phí và mức sử dụng AWS của bạn theo thời gian. Nó giúp các tổ chức quản lý tài nguyên AWS của họ hiệu quả hơn bằng cách cung cấp thông tin chi tiết về mô hình chi tiêu, xu hướng sử dụng và cơ hội tối ưu hóa chi phí. Với Cost Explorer, bạn có thể trực quan hóa, phân tích và quản lý chi tiêu AWS của mình trên các tài khoản, dịch vụ và tài nguyên khác nhau.

## Báo cáo tùy chỉnh

AWS Cost Explorer cho phép bạn tạo báo cáo tùy chỉnh để phân tích dữ liệu chi phí và sử dụng của bạn một cách linh hoạt. Bạn có thể xem chi tiết các cấp độ chi tiết khác nhau—chẳng hạn như tổng chi phí trên tất cả các tài khoản hoặc chi phí cụ thể theo dịch vụ, khu vực hoặc tài nguyên. Mức độ tùy chỉnh này cho phép bạn tập trung vào các khía cạnh quan trọng nhất trong việc sử dụng của bạn, giúp bạn đưa ra quyết định sáng suốt về chi tiêu AWS của mình.

## Tối ưu hóa chi phí

Cost Explorer cung cấp khả năng hiển thị sâu sắc về việc sử dụng tài nguyên AWS của bạn ở các cấp độ khác nhau, cho phép bạn xác định các cơ hội để tối ưu hóa chi phí. Ví dụ: bạn có thể phát hiện các tài nguyên chưa được sử dụng đúng mức, chẳng hạn như các phiên bản EC2 nhàn rỗi hoặc các phiên bản có kích thước quá lớn và thực hiện hành động để giảm mức chi tiêu của mình. Khả năng phân tích dữ liệu chi phí ở cấp độ chi tiết, chẳng hạn như theo dịch vụ hoặc nguồn lực riêng lẻ, giúp dễ dàng xác định các khu vực nơi tài nguyên đang bị lãng phí hoặc nơi có thể đạt được hiệu quả.

## Phân tích xu hướng

AWS Cost Explorer cho phép bạn phân tích chi phí và xu hướng sử dụng theo thời gian, với các báo cáo có sẵn tại **mức độ chi tiết hàng tháng**. Phân tích xu hướng này cho phép bạn xác định những biến động trong cách sử dụng và chi tiêu, giúp bạn hiểu rõ hơn về chi phí của mình và lập kế hoạch ngân sách hiệu quả hơn. Bạn có thể kiểm tra dữ liệu sử dụng lịch sử của mình trong nhiều năm, điều này đặc biệt hữu ích để dự báo chi phí trong tương lai và điều chỉnh chúng cho phù hợp với mục tiêu tổ chức của bạn.

## Dữ liệu cấp tài nguyên

Cost Explorer cung cấp dữ liệu chi tiết về chi phí tại **cấp độ tài nguyên**, cho phép bạn xác định chính xác các tài nguyên AWS cụ thể dẫn đến chi phí đáng kể nhất. Ví dụ: bạn có thể theo dõi chi tiêu của từng phiên bản EC2 riêng lẻ, xác định phiên bản nào đắt nhất và điều chỉnh việc phân bổ tài nguyên của bạn cho phù hợp. Khả năng hiển thị ở cấp độ tài nguyên này giúp đảm bảo rằng bạn chỉ trả tiền cho những tài nguyên bạn thực sự cần, tối ưu hóa cơ sở hạ tầng và giảm thiểu lãng phí.

## Dự báo mức sử dụng trong tương lai

Một trong những tính năng hữu ích nhất của AWS Cost Explorer là khả năng **dự báo mức sử dụng** lên tới ** trước 12 tháng**, dựa trên dữ liệu lịch sử của bạn. Bằng cách phân tích xu hướng sử dụng trong quá khứ, Cost Explorer có thể dự đoán mức sử dụng trong tương lai và ước tính chi phí trong tương lai, cho phép bạn lập kế hoạch cho các chi phí sắp tới và phân bổ ngân sách của mình tốt hơn. Điều này đặc biệt hữu ích cho các tổ chức có workload năng động và biến động vì nó cho phép quản lý chi phí một cách chủ động.

## Savings Plans

Cost Explorer giúp bạn xác định các cơ hội mua **Savings Plans**, cung cấp mức giảm giá đáng kể trên hóa đơn AWS của bạn để đổi lấy cam kết về các kiểu sử dụng cụ thể. Bằng cách xem xét dữ liệu chi phí và mức sử dụng của bạn, Cost Explorer có thể giúp bạn chọn Kế hoạch tiết kiệm phù hợp nhất để giảm chi phí AWS tổng thể của bạn. Các kế hoạch này là một cách tuyệt vời để tối ưu hóa chi tiêu dài hạn và giữ mức lãi suất thấp hơn cho workload có thể dự đoán được.
