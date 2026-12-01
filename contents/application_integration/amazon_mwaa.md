# Amazon Managed Workflows for Apache Airflow (MWAA)

## Note ôn thi DEA-C01

- **Chọn MWAA** khi pipeline đã dùng Apache Airflow, cần DAG Python, operator/plugin, lịch chạy và backfill. DAG xác định dependency giữa task. MWAA quản lý môi trường Airflow.
- **Vận hành**: dùng execution role, lưu DAG và cấu hình phụ thuộc trong S3, kiểm tra mạng VPC tới nguồn dữ liệu. Xem scheduler/worker/task log trong CloudWatch khi task bị queued hoặc failed.
- **Tự kiểm tra.** Có DAG Airflow nhiều bước, muốn backfill 30 ngày bằng cùng logic? Dùng MWAA và chạy theo từng data interval, thiết kế output idempotent theo ngày.

[Amazon MWAA](https://docs.aws.amazon.com/mwaa/latest/userguide/what-is-mwaa.html)

---

Amazon Managed Workflows for Apache Airflow (MWAA) là dịch vụ điều phối **được quản lý hoàn toàn** giúp đơn giản hóa việc chạy và mở rộng quy mô đường ống dữ liệu trong đám mây bằng cách sử dụng ** Apache Airflow**. Apache Airflow là một nền tảng nguồn mở được sử dụng cho ** tác giả, lập lịch và giám sát quy trình công việc**, là các chuỗi quy trình và nhiệm vụ có thể được liên kết với nhau trong biểu đồ tuần hoàn có hướng (DAG).

Với **Amazon MWAA**, bạn có thể tận dụng sức mạnh của Apache Airflow và Python để tự động hóa và quản lý quy trình công việc trên quy mô lớn mà không cần xử lý cơ sở hạ tầng cơ bản. Amazon MWAA ** tự động điều chỉnh quy mô khả năng thực thi quy trình làm việc của **, cho phép thay đổi quy mô hiệu quả và linh hoạt dựa trên nhu cầu của bạn, đồng thời đảm bảo tính sẵn sàng và bảo mật cao.

## Tổng quan về Apache Airflow

- **Công cụ quy trình làm việc theo định hướng hàng loạt**:
  - Apache Airflow được thiết kế để xử lý theo hàng loạt, trong đó quy trình làm việc bao gồm các tác vụ được thực hiện trên cơ sở được lên lịch hoặc được kích hoạt.

- **Đồ thị theo chu kỳ có hướng (DAG)**:
  - Quy trình công việc được xác định bằng cách sử dụng mã **ZPython**, tạo ra ** DAG**. Mỗi tác vụ trong quy trình làm việc là một nút trong biểu đồ và các cạnh xác định các phần phụ thuộc của tác vụ.

- **Logic tùy chỉnh**:
  - Luồng khí cho phép phát triển **các toán tử tùy chỉnh** và ** scripts**, cho phép bạn tích hợp nhiều nguồn dữ liệu và logic xử lý khác nhau.

- **EThư viện plugin mở rộng**:
  - Apache Airflow có một hệ sinh thái plugin rộng lớn, bao gồm **operators**, ** hooks** và ** executors**, giúp nó có khả năng mở rộng cao.

## Dịch vụ được quản lý hoàn toàn

- **Môi trường được quản lý**:
  - **Amazon MWAA** quản lý hoàn toàn cơ sở hạ tầng của Apache Airflow. Bạn không cần phải xử lý việc cài đặt, mở rộng quy mô hoặc bảo trì Apache Airflow, tiết kiệm thời gian và công sức.

- **Tự động chia tỷ lệ**:
  - MWAA hỗ trợ **auto-scaling** của ** Airflow Workers**, đảm bảo dịch vụ điều chỉnh linh hoạt số lượng Worker dựa trên các yếu tố như:
    - Số lượng nhiệm vụ trong hàng đợi.
    - Thời gian chạy tác vụ trung bình.
  - Việc chia tỷ lệ này diễn ra tự động mà không cần can thiệp thủ công.

- **Truy cập dữ liệu nhanh chóng và an toàn**:
  - Dịch vụ bảo mật **AWS** tích hợp hoàn hảo với Amazon MWAA, cung cấp quyền truy cập nhanh chóng, an toàn vào dữ liệu của bạn và đảm bảo rằng quy trình làm việc của bạn hoạt động trong một môi trường được tuân thủ và bảo vệ.

## Kết nối với hệ thống từ xa bằng SSH

- **SSHOperator**:
  - Amazon MWAA hỗ trợ **SSHOperator**, cho phép luồng công việc trong Apache Airflow để kết nối với ** xa Amazon EC2 trường hợp** hoặc các hệ thống khác có quyền truy cập SSH.

- **Quy trình thiết lập**:
  1. **Tải lên Khóa bí mật SSH**: Trước tiên, bạn phải tải khóa bí mật SSH (`.pem`) lên thư mục **DAGs của môi trường của bạn** trong ** Amazon S3**.
  2. **Install Dependency**: Sử dụng tệp `requirements.txt` để chỉ định các gói Python cần thiết. Để truy cập SSH, bạn cần cài đặt gói `apache-airflow-providers-ssh`:

     ```text
     -c https://raw.githubusercontent.com/apache/airflow/constraints-Airflow-version/constraints-Python-version.txt apache-airflow-providers-ssh
     ```

  3. **Tạo kết nối luồng không khí**: Trong giao diện người dùng luồng không khí, tạo kết nối ** SSH mới** trỏ đến phiên bản từ xa mục tiêu.
  4. **Viết DAG**: Sau khi cài đặt các phần phụ thuộc và định cấu hình kết nối SSH, hãy viết DAG kết nối với phiên bản từ xa thông qua SSH và thực thi các tác vụ trên phiên bản đó.

## Điều phối quy trình làm việc với Apache Airflow

- Mã **Zython cho DAGs**:
  - Quy trình làm việc được xác định là **ZPython code** ở dạng ** DAGs**. Các DAG này mô tả các nhiệm vụ và sự phụ thuộc của chúng, cho phép bạn điều phối các quy trình công việc phức tạp.

- **Lưu trữ trong S3**:
  - **DAGs** (tập lệnh Python) và các tệp liên quan của bạn được lưu trữ trong ** Amazon S3**.
  - Amazon MWAA chọn các DAG này và quản lý việc thực thi chúng theo lịch trình đã chỉ định.

- **EThực thi trong VPC**:
  - MWAA chạy trong **VPC)**, cung cấp khả năng cách ly và truy cập mạng an toàn.
  - Bạn có thể chọn sử dụng **private** hoặc ** điểm cuối công khai** để truy cập giao diện người dùng Web Airflow hoặc tương tác với quy trình công việc của bạn.

- **Lập kế hoạch và giám sát nhiệm vụ**:
  - MWAA tự động lên lịch và thực hiện các nhiệm vụ trong DAG. Bạn có thể theo dõi tiến trình và nhật ký của các tác vụ này bằng cách sử dụng **Airflow Web UI**.

## Tích hợp với Dịch vụ AWS

Amazon MWAA tích hợp với nhiều dịch vụ AWS để hỗ trợ quy trình làm việc dữ liệu liền mạch. Một số ví dụ bao gồm:

- **Lưu trữ và xử lý dữ liệu**:
  - **Amazon S3** để lưu trữ dữ liệu và DAG.
  - **Amazon Redshift**, ** Amazon DynamoDB** và ** Amazon Athena** để quản lý và phân tích dữ liệu.
  - **AWS Glue** cho các nhiệm vụ tích hợp dữ liệu và ETL.

- **Học máy & Khoa học dữ liệu**:
  - **Amazon SageMaker** để đào tạo và triển khai các mô hình machine learning.
  - **AWS Batch** để thực hiện các công việc xử lý hàng loạt quy mô lớn.

- **Máy tính & Vùng chứa**:
  - **Amazon EMR**, ** AWS Fargate**, ** Amazon EKS** và ** AWS Lambda** có thể được tích hợp cho các tác vụ điện toán nặng và thực thi trong vùng chứa.

- **EDịch vụ hướng đến sự kiện**:
  - **Amazon Kinesis** để truyền dữ liệu theo thời gian thực.
  - **Amazon SQS** và ** Amazon SNS** để xếp hàng và nhắn tin.

## Bảo mật và tuân thủ

- Tích hợp **IAM**:
  - Quy trình làm việc có thể được kiểm soát và truy cập bằng cách sử dụng vai trò **IAM** để thực thi các quyền và kiểm soát truy cập nghiêm ngặt.

- **Quản lý bí mật**:
  - **AWS Secrets Manager** được tích hợp với MWAA để quản lý an toàn dữ liệu nhạy cảm, như khóa API hoặc thông tin xác thực, được sử dụng trong quy trình công việc.

- **Emã hóa**:
  - Dữ liệu có thể được mã hóa cả **in Transit** và ** at Rest** để đáp ứng yêu cầu bảo mật.

## Giao diện người dùng web luồng không khí

- **Giám sát và ghi nhật ký**:
  - Luồng khí cung cấp **Web UI** phong phú để giám sát DAG và trực quan hóa việc thực hiện nhiệm vụ.
  - **UI** cho phép bạn theo dõi tiến trình, xem nhật ký và hiểu rõ hơn về trạng thái hoạt động của quy trình làm việc của bạn.

- **Quản lý tác vụ**:
  - Người dùng có thể tạm dừng, kích hoạt hoặc chạy lại các tác vụ khi cần trực tiếp từ **Web UI**.

- **Tính năng giao diện người dùng phong phú**:
  - Trực quan hóa các phần phụ thuộc của nhiệm vụ và luồng thực thi.
  - Xem nhật ký chi tiết cho mục đích gỡ lỗi và giám sát.

## Trường hợp sử dụng

Amazon MWAA đặc biệt phù hợp với các quy trình làm việc phức tạp, bao gồm:

1. Phối hợp **ETL (Trích xuất, Chuyển đổi, Tải)**:
   - Tự động hóa việc di chuyển và chuyển đổi dữ liệu giữa các nguồn dữ liệu, công cụ xử lý và đích khác nhau (ví dụ: Amazon Redshift, S3, DynamoDB).

2. **Đường ống dữ liệu học máy**:
   - Tự động hóa việc thu thập, làm sạch và chuyển đổi dữ liệu cho các mô hình học máy.

3. **Xử lý dữ liệu**:
   - Tự động hóa quy trình xử lý hàng loạt, chẳng hạn như chuyển đổi, làm sạch và phân tích dữ liệu quy mô lớn.

4. **EDàn nhạc theo hướng sự kiện**:
   - Tích hợp với **AWS Lambda**, ** SQS** hoặc các dịch vụ khác dành cho quy trình làm việc phản ứng với các sự kiện, chẳng hạn như tải tệp lên hoặc thay đổi dữ liệu.

## Bảng tóm tắt

| **Tính năng**                        | ** Mô tả**                                                                 |
|------------------------------------|---------------------------------------------------------------------------------|
| **Được quản lýApache Airflow**         | Môi trường được quản lý hoàn toàn để chạy Apache Airflow mà không cần chi phí cơ sở hạ tầng. |
| **Tự động chia tỷ lệ**                   | Công nhân luồng không khí tự động mở rộng quy mô dựa trên tải nhiệm vụ và thời gian chạy.            |
| **DAGs**                           | Quy trình công việc được xác định là mã Python (DAG), thể hiện các nhiệm vụ và phần phụ thuộc.   |
| Tích hợp **SSH**                | Kết nối với các phiên bản EC2 từ xa hoặc các hệ thống hỗ trợ SSH khác bằng SSHOperator. |
| Tích hợp **AWS**                | Tích hợp liền mạch với các dịch vụ AWS như Lambda, S3, Glue, SageMaker, v.v. |
| **Bảo mật**                       | Hỗ trợ các vai trò IAM, AWS Secrets Manager và mã hóa để bảo vệ dữ liệu.     |
| **Giao diện người dùng web dành cho giám sát**          | Giao diện phong phú để theo dõi quá trình thực thi DAG và xem lại nhật ký.                   |
| **Lập lịch tác vụ**                | Lập kế hoạch và thực hiện nhiệm vụ tự động dựa trên cấu hình DAG.         |
| **Lưu trữ**                        | Lưu trữ DAG và dữ liệu trong Amazon S3, cho phép truy cập và quản lý dễ dàng.          |
| **Khả năng mở rộng**                    | Công nhân luồng khí tự động tăng quy mô để đáp ứng nhu cầu workload.                           |
