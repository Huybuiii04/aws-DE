# AWS CloudFormation

## Note ôn thi DEA-C01

- **Template** mô tả trạng thái hạ tầng, **stack** quản lý nhóm resource. Dùng Parameters/Outputs cho đầu vào và đầu ra; change set xem trước resource nào sẽ thêm, sửa, xóa hoặc thay thế.
- **Dữ liệu**: xem replacement trước khi đổi tên/thuộc tính tài nguyên. Dùng `DeletionPolicy` cho xóa stack hoặc bỏ resource khỏi template và `UpdateReplacePolicy` cho thay thế do update.
- **Tự kiểm tra.** Đổi thuộc tính có thể tạo lại database. Làm sao xem tác động trước? Tạo change set và kiểm tra trạng thái replacement cùng chính sách giữ dữ liệu.

[AWS CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) · [Change sets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html)

---

**AWS CloudFormation** là dịch vụ cho phép bạn lập mô hình và thiết lập toàn bộ cơ sở hạ tầng AWS của mình bằng cách sử dụng mã khai báo, được gọi là ** Infrastructure as Code (IaC)**. Với CloudFormation, bạn xác định các tài nguyên AWS mong muốn của mình (ví dụ: phiên bản EC2, nhóm S3, nhóm bảo mật, v.v.) trong một tệp mẫu, sau đó được CloudFormation sử dụng để tự động tạo, cập nhật và quản lý các tài nguyên đó theo đúng thứ tự.

## Ngăn xếp là gì?

- **stack** là hình thức tổ chức tài nguyên CloudFormation đơn giản nhất của bạn. Về cơ bản, đây là tập hợp các tài nguyên AWS được tạo và quản lý bởi một mẫu CloudFormation duy nhất. Sau khi tạo ngăn xếp, bạn có thể quản lý toàn bộ cơ sở hạ tầng dưới dạng một thực thể duy nhất.
- **Stack Creation**: Khi bạn tạo một ngăn xếp, CloudFormation cung cấp tất cả các tài nguyên được chỉ định trong mẫu (ví dụ: phiên bản EC2, nhóm S3, nhóm bảo mật).
- Bản cập nhật **Stack**: Khi các thay đổi được thực hiện đối với mẫu CloudFormation (chẳng hạn như thêm phiên bản EC2 mới hoặc sửa đổi nhóm bảo mật), bạn có thể cập nhật ngăn xếp để tự động áp dụng những thay đổi đó và CloudFormation xử lý việc quản lý phụ thuộc.
- **Xóa ngăn xếp**: Khi bạn xóa một ngăn xếp, tất cả tài nguyên trong ngăn xếp đó sẽ tự động bị xóa, giúp bạn quản lý vòng đời của cơ sở hạ tầng.

> StackSets cho phép bạn tạo, cập nhật hoặc xóa ngăn xếp CloudFormation trên nhiều tài khoản và vùng AWS bằng một mẫu CloudFormation duy nhất.

## Tính năng chính của CloudFormation

1. **Cơ sở hạ tầng khai báo dưới dạng Code**:
   - CloudFormation cho phép bạn khai báo cơ sở hạ tầng bạn cần bằng cách sử dụng các mẫu ở định dạng **JSON** hoặc ** YAML**. Bạn chỉ cần chỉ định trạng thái mong muốn của cơ sở hạ tầng của mình và CloudFormation sẽ đảm nhiệm việc thực thi.
   - Ví dụ: trong một mẫu, bạn có thể chỉ định rằng:
     - Bạn muốn một **nhóm bảo mật**.
     - Bạn muốn **hai phiên bản EC2** sử dụng nhóm bảo mật này.
     - Bạn muốn có một thùng **S3**.
     - Bạn muốn có bộ cân bằng tải **Z (ELB)** trước các phiên bản EC2 này.
   - CloudFormation đảm bảo rằng các tài nguyên này được tạo theo đúng thứ tự và với cấu hình chính xác mà bạn xác định.

2. **Không tạo tài nguyên thủ công**:
   - CloudFormation loại bỏ nhu cầu tạo và định cấu hình tài nguyên theo cách thủ công, giảm khả năng xảy ra lỗi của con người và tăng khả năng kiểm soát cơ sở hạ tầng.
   - Tài nguyên trong mẫu được tự động tạo, cập nhật hoặc xóa theo những thay đổi được thực hiện đối với mẫu.

3. **Quản lý chi phí**:
   - CloudFormation cho phép bạn dễ dàng quản lý chi phí bằng cách gắn thẻ tài nguyên trong một ngăn xếp. Bạn có thể dễ dàng theo dõi chi phí của từng ngăn xếp riêng lẻ và xác định mỗi tài nguyên đóng góp bao nhiêu vào tổng chi phí.
   - Bạn cũng có thể **ước tính chi phí** của tài nguyên của bạn trực tiếp từ mẫu CloudFormation trước khi cung cấp chúng, giúp bạn đưa ra quyết định sáng suốt về chi phí cơ sở hạ tầng.

4. **Năng suất và tự động hóa**:
   - CloudFormation cải thiện năng suất bằng cách cho phép bạn tạo và phá hủy cơ sở hạ tầng một cách nhanh chóng. Khả năng phá hủy và tái tạo cơ sở hạ tầng của bạn một cách nhanh chóng là rất quan trọng đối với môi trường phát triển, thử nghiệm và khắc phục sự cố.
   - Bạn có thể tự động hóa các tác vụ như xóa và tạo lại môi trường vào những thời điểm cụ thể (ví dụ: tự động xóa mẫu vào buổi tối và tạo lại chúng vào buổi sáng), điều này có thể giúp tối ưu hóa chi phí và quản lý tài nguyên trong môi trường nhà phát triển.

5. **Lập trình khai báo**:
   - CloudFormation đơn giản hóa việc điều phối các thiết lập cơ sở hạ tầng phức tạp bằng cách tự động hóa việc sắp xếp và phụ thuộc tài nguyên. Không giống như lập trình mệnh lệnh, trong đó bạn phải xác định các quy trình từng bước, CloudFormation cho phép bạn xác định kết quả mong muốn mà không cần chỉ định cách đạt được kết quả đó.
   - CloudFormation tự động xử lý sự phụ thuộc giữa các tài nguyên và đảm bảo chúng được tạo hoặc cập nhật theo đúng thứ tự.

6. **Mẫu và khả năng sử dụng lại**:
   - Bạn không cần phải phát minh lại bánh xe. CloudFormation cho phép bạn sử dụng các mẫu hiện có có sẵn từ tài liệu, cộng đồng hoặc các nguồn khác của AWS.
   - Các mẫu này có thể được tùy chỉnh hoặc mở rộng để phù hợp với nhu cầu cụ thể, tiết kiệm thời gian và công sức trong việc tạo kiến trúc.

7. **Hỗ trợ tài nguyên AWS**:
   - CloudFormation hỗ trợ **gần như tất cả các tài nguyên AWS** và bạn có thể tạo mẫu cho các tài nguyên như EC2, S3, VPC, Lambda, RDS, v.v.
   - Đối với các tài nguyên không được hỗ trợ theo mặc định, bạn có thể sử dụng **tài nguyên tùy chỉnh**, cho phép bạn mở rộng CloudFormation để quản lý các tài nguyên khác hoặc các dịch vụ bên ngoài không được hỗ trợ nguyên bản.

8. **Ánh xạ trong CloudFormation**:
   - **Mappings** là các cặp khóa-giá trị được sử dụng để xác định cấu hình dành riêng cho môi trường.
   - Điều này cho phép bạn điều chỉnh một mẫu duy nhất cho phù hợp với nhiều môi trường (chẳng hạn như **dev**, ** staging** hoặc ** prod**) mà không cần các mẫu riêng cho từng môi trường. Ví dụ: cấu hình của cụm EMR có thể thay đổi tùy theo môi trường và bạn có thể sử dụng ánh xạ để tự động đặt các cấu hình đó trong cùng một mẫu.
