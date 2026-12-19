---
title: "Worklog Tuần 9"
date: 2026-11-23
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:
* Chuyển đổi toàn bộ tài nguyên kiến trúc đám mây của dự án thành mã nguồn Hạ tầng dưới dạng Code (Infrastructure as Code - IaC) bằng Terraform hoặc AWS Cloud Development Kit (CDK).
* Xây dựng quy trình tự động hóa kiểm thử và triển khai liên tục (CI/CD Pipeline) bằng GitHub Actions để hiện đại hóa quy trình phát hành phần mềm.
* Thực hiện kiểm thử tải (Stress Testing) và đánh giá khả năng tự động co giãn (Auto-scaling) của kiến trúc Serverless.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Nghiên cứu nguyên lý Infrastructure as Code (IaC): So sánh CloudFormation, AWS CDK và HashiCorp Terraform.<br>- Cấu hình lưu trữ trạng thái từ xa (Terraform Remote State) trên Amazon S3 và cơ chế khóa trạng thái (State Locking) với Amazon DynamoDB để tránh xung đột khi làm việc nhóm. | 23/11/2026 | 23/11/2026 | <https://developer.hashicorp.com/terraform/docs> |
| 3 | - **Lập trình định nghĩa hạ tầng bằng IaC:**<br>&emsp;+ Khai báo các module mạng và bảo mật: IAM Roles, Cognito User Pool.<br>&emsp;+ Khai báo lưu trữ và cơ sở dữ liệu: DynamoDB Table với GSIs và Streams, SQS Queues và DLQ, SNS Topic.<br>&emsp;+ Khai báo tầng tính toán và API: AWS Lambda functions (cấu hình biến môi trường, memory, timeout), Amazon API Gateway REST API. | 24/11/2026 | 24/11/2026 | <https://docs.aws.amazon.com/cdk/v2/guide/home.html> |
| 4 | - Thực hiện kiểm tra cú pháp và triển khai hạ tầng tự động qua dòng lệnh (`terraform plan` & `terraform apply` hoặc `cdk deploy`).<br>- Kiểm chứng tính toàn vẹn của hệ sinh thái tài nguyên sau khi triển khai tự động, đảm bảo tương thích 100% với phiên bản đã cấu hình thủ công trước đó. | 25/11/2026 | 25/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - **Xây dựng CI/CD Pipeline bằng GitHub Actions:**<br>&emsp;+ Thiết lập GitHub Actions Workflow tự động kích hoạt khi có Pull Request hoặc Push vào nhánh `main`.<br>&emsp;+ Tự động kiểm tra chất lượng mã nguồn (Linter: Flake8 / Black), chạy Unit Tests tự động.<br>&emsp;+ Tự động đóng gói Lambda function code và deploy cập nhật lên AWS bằng AWS Credentials an toàn (sử dụng GitHub OIDC với AWS IAM Role, không dùng Long-term Access Keys). | 26/11/2026 | 26/11/2026 | <https://docs.github.com/en/actions> |
| 6 | - Tiến hành bài kiểm thử tải trọng cao (Stress Testing) sử dụng công cụ Locust / Artillery để gửi liên tục 1,000+ requests phản hồi vào hệ thống.<br>- Đánh giá khả năng tự động mở rộng (Auto-scaling) của API Gateway và Lambda Concurrency; quan sát độ ổn định của DynamoDB On-Demand capacity mode.<br>- Tổng kết kết quả đo lường và hoàn thiện tài liệu hướng dẫn triển khai IaC. | 27/11/2026 | 27/11/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/monitoring-concurrency.html> |

### Kết quả đạt được tuần 9:
* **Hạ tầng dưới dạng Code (IaC) chuyên nghiệp:**
  * Tự động hóa 100% quá trình tạo lập và quản lý tài nguyên AWS thông qua mã nguồn IaC có phiên bản kiểm soát rõ ràng.
  * Tái tạo toàn bộ môi trường hệ thống chỉ trong vài phút, loại bỏ hoàn toàn các sai sót phát sinh từ việc cấu hình thủ công trên Console.
* **Tự động hóa CI/CD theo chuẩn DevSecOps:**
  * Xây dựng thành công quy trình phân phối liên tục hiện đại với GitHub Actions, áp dụng chuẩn xác thực OpenID Connect (OIDC) với AWS giúp loại bỏ việc lưu trữ Access Key bí mật dài hạn trên GitHub.
  * Tự động hóa khâu kiểm tra lỗi mã nguồn và kiểm thử trước khi đưa lên môi trường hoạt động thực tế.
* **Chứng thực Năng lực chịu tải của Kiến trúc Serverless:**
  * Hệ thống vượt qua bài kiểm thử với lưu lượng lớn một cách ổn định, tự động co giãn trơn tru mà không xảy ra tình trạng nghẽn cổ chai hay sập dịch vụ.
