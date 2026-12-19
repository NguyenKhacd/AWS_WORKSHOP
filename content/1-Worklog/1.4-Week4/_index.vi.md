---
title: "Worklog Tuần 4"
date: 2026-10-19
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:
* Nắm vững dịch vụ lưu trữ đối tượng Amazon Simple Storage Service (S3), các chính sách bảo mật (Bucket Policy, Block Public Access) và vòng đời dữ liệu (Lifecycle Rules).
* Phân biệt và thực hành với cơ sở dữ liệu quan hệ Amazon RDS và cơ sở dữ liệu NoSQL Amazon DynamoDB trên AWS.
* Làm quen với nền tảng tính toán không máy chủ (Serverless) thông qua AWS Lambda và dịch vụ thông báo tin nhắn Amazon Simple Notification Service (SNS).

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu dịch vụ lưu trữ đối tượng Amazon S3: Cấu trúc Bucket & Object, các lớp lưu trữ (Standard, Intelligent-Tiering, Standard-IA, Glacier).<br>- Cấu hình bảo mật S3: S3 Block Public Access, Bucket Policy (JSON format), Server-Side Encryption (SSE-S3, SSE-KMS).<br>- **Thực hành:** Tạo S3 Bucket, cấu hình Object Versioning và Lifecycle Rule tự động chuyển dữ liệu cũ sang Glacier.<br>- Triển khai Static Website Hosting trên S3. | 19/10/2026 | 19/10/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/> |
| 3 | - Tìm hiểu cơ sở dữ liệu quan hệ Amazon RDS (Relational Database Service): Multi-AZ deployment, Read Replicas, cơ chế Automated Backups & Snapshots.<br>- **Thực hành:** Tạo một Amazon RDS MySQL instance đặt trong Private Subnet (Subnet Group trải rộng 2 AZs).<br>- Cấu hình Security Group cho phép kết nối từ EC2 Web Server đến cổng 3306 của RDS; kiểm tra kết nối từ máy chủ ứng dụng tới database. | 20/10/2026 | 20/10/2026 | <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/> |
| 4 | - Tìm hiểu cơ sở dữ liệu NoSQL Amazon DynamoDB: Mô hình dữ liệu Key-Value & Document, Partition Key, Sort Key, Global Secondary Index (GSI).<br>- Phân tích các chế độ tải: On-Demand Capacity vs Provisioned Capacity.<br>- **Thực hành:** Tạo bảng DynamoDB `CustomerFeedback` với Partition Key `FeedbackID` (String) và Sort Key `Timestamp` (Number).<br>- Thực hiện các thao tác PutItem, GetItem, Query bằng AWS Console và Boto3 Python SDK. | 21/10/2026 | 21/10/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/> |
| 5 | - Giới thiệu kiến trúc tính toán Serverless trên AWS: Dịch vụ tính toán hướng sự kiện AWS Lambda.<br>- Tìm hiểu vòng đời thực thi của hàm Lambda: Event source triggers, Execution Role, Memory, Timeout và Concurrency.<br>- **Thực hành:** Viết một hàm Lambda đơn giản bằng ngôn ngữ Python 3.12 để tiếp nhận và ghi nhận dữ liệu sự kiện. | 22/10/2026 | 22/10/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/> |
| 6 | - Tìm hiểu dịch vụ gửi thông báo phân tán Amazon Simple Notification Service (SNS).<br>- **Thực hành:** Tạo SNS Topic `CustomerAlertTopic`, cấu hình subscription qua Email cá nhân.<br>- Viết hàm Lambda tự động publish message tới SNS Topic khi có sự kiện mẫu được kích hoạt.<br>- Kiểm tra email thông báo tự động và dọn dẹp các tài nguyên RDS/Lambda để tránh chi phí ngoài ý muốn. | 23/10/2026 | 23/10/2026 | <https://docs.aws.amazon.com/sns/latest/dg/> |

### Kết quả đạt được tuần 4:
* **Lưu trữ đối tượng Amazon S3:**
  * Hiểu rõ cơ chế phân tầng lưu trữ tối ưu chi phí và kiểm soát phiên bản (Versioning) chống xóa nhầm dữ liệu.
  * Nắm chắc cách viết các chính sách phân quyền chi tiết (Bucket Policies) và cấu hình mã hóa dữ liệu tại chỗ (SSE).
* **Quản trị Cơ sở dữ liệu đám mây (RDS & DynamoDB):**
  * Nắm vững kiến trúc triển khai RDS bảo mật trong mạng nội bộ (Private Subnet) và cơ chế tự động chuyển vùng dự phòng (Multi-AZ Failover).
  * Hiểu sâu về thiết kế bảng NoSQL trong DynamoDB, lựa chọn Partition Key/Sort Key tối ưu cho việc truy vấn theo thời gian.
  * Có kỹ năng sử dụng thư viện Boto3 trên Python để thao tác CRUD với dữ liệu NoSQL.
* **Nền tảng Serverless & Kiến trúc hướng sự kiện:**
  * Tiếp cận mô hình kiến trúc Event-Driven Architecture (EDA) hiện đại trên đám mây.
  * Viết và triển khai thành công hàm AWS Lambda tích hợp phát cảnh báo qua Amazon SNS Topic.
  * Xây dựng nền tảng vững chắc để kết nối các khối dịch vụ này trong dự án phân tích phản hồi khách hàng tự động.
