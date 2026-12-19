---
title: "Worklog Tuần 5"
date: 2026-10-26
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:
* Nắm vững kiến trúc RESTful API với Amazon API Gateway và tích hợp liền mạch với AWS Lambda.
* Khám phá và ứng dụng các dịch vụ AI/ML trên AWS (Amazon Comprehend / Amazon Bedrock) để phân tích sắc thái cảm xúc (Sentiment Analysis) từ văn bản người dùng.
* Xây dựng hoàn chỉnh mô hình thử nghiệm (PoC) cho đề tài thực tập: **"Hệ thống phân tích phản hồi khách hàng tự động đa kênh (Customer Feedback Analysis Pipeline)"** và hoàn thiện bản đề xuất Workshop Proposal.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu dịch vụ Amazon API Gateway: Phân biệt REST API và HTTP API, cơ chế Lambda Proxy Integration, quản lý Stage và kích hoạt Cross-Origin Resource Sharing (CORS).<br>- **Thực hành:** Tạo REST API endpoint `POST /feedback` nhận dữ liệu phản hồi (JSON payload) từ phía client và định tuyến trực tiếp vào hàm xử lý AWS Lambda. | 26/10/2026 | 26/10/2026 | <https://docs.aws.amazon.com/apigateway/latest/developerguide/> |
| 3 | - Tìm hiểu các dịch vụ Trí tuệ nhân tạo (AI Services) trên AWS: Amazon Comprehend (xử lý ngôn ngữ tự nhiên - NLP) và Amazon Bedrock (mô hình nền tảng Foundation Models).<br>- Thử nghiệm các API của Amazon Comprehend: `DetectSentiment` (phân loại POSITIVE, NEGATIVE, NEUTRAL, MIXED) và `DetectKeyPhrases` (trích xuất từ khóa trọng tâm).<br>- Viết script Python với thư viện Boto3 kiểm thử phân tích cảm xúc từ các câu đánh giá mẫu của khách hàng. | 27/10/2026 | 27/10/2026 | <https://docs.aws.amazon.com/comprehend/latest/dg/> |
| 4 | - **Thực hành xây dựng Pipeline Serverless hoàn chỉnh:**<br>&emsp;+ API Gateway tiếp nhận phản hồi của người dùng.<br>&emsp;+ AWS Lambda xử lý dữ liệu, gọi Amazon Comprehend để phân tích điểm số cảm xúc.<br>&emsp;+ Lưu trữ toàn bộ thông tin feedback cùng kết quả phân tích vào bảng Amazon DynamoDB.<br>&emsp;+ Nếu kết quả là `NEGATIVE` (tiêu cực) hoặc có mức độ rủi ro cao, Lambda tự động gửi cảnh báo khẩn cấp tới Amazon SNS Topic / Webhook. | 28/10/2026 | 28/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Cấu hình giám sát và ghi log với Amazon CloudWatch Logs & Metrics.<br>- Theo dõi số lượng request, độ trễ thực thi (latency) và tỷ lệ lỗi (4XX/5XX) của API Gateway cũng như Lambda.<br>- Thiết lập CloudWatch Alarm cảnh báo khi số lượng phản hồi tiêu cực tăng đột biến trong một khoảng thời gian nhất định.<br>- Thực hiện kiểm thử toàn diện end-to-end thông qua Postman và cURL. | 29/10/2026 | 29/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/> |
| 6 | - Tổng kết kết quả nghiên cứu, thiết kế chi tiết kiến trúc đề tài thực tập: **Hệ thống phân tích phản hồi khách hàng tự động đa kênh**.<br>- Soạn thảo sơ đồ kiến trúc (Architecture Diagram) và hoàn thiện nội dung bản Đề xuất Workshop (Workshop Proposal).<br>- Báo cáo tiến độ và trình bày đề xuất đề tài với Mentor, tiếp thu các ý kiến đóng góp định hướng cho các tuần tiếp theo. | 30/10/2026 | 30/10/2026 | AWS Architecture Center<br>Tài liệu hướng dẫn Proposal FCAJ |

### Kết quả đạt được tuần 5:
* **Tích hợp API Gateway & Serverless Compute:**
  * Xây dựng và triển khai thành công REST API an toàn với Amazon API Gateway, tích hợp cơ chế Lambda Proxy Integration.
  * Nắm vững kỹ thuật xử lý dữ liệu JSON request/response và cấu hình CORS phục vụ tích hợp giao diện web frontend.
* **Ứng dụng Trí tuệ nhân tạo (Cloud AI Services):**
  * Làm chủ API của Amazon Comprehend trong bài toán phân tích sắc thái cảm xúc và trích xuất thực thể văn bản tự động.
  * Hiểu cách kết hợp các dịch vụ AI sẵn có vào kiến trúc Serverless mà không cần tốn chi phí và thời gian huấn luyện mô hình phức tạp.
* **Xây dựng thành công PoC Đề tài thực tập:**
  * Hoàn thành luồng pipeline tự động hóa khép kín: Khách hàng gửi phản hồi -> API Gateway -> Lambda -> AI phân tích cảm xúc -> Lưu trữ DynamoDB -> Phát cảnh báo nguy cơ tức thì qua SNS / Email.
  * Thiết lập hệ thống giám sát toàn diện với CloudWatch Logs và Alarms.
  * Hoàn thiện bản đề xuất Workshop Proposal mới mẻ, mang tính ứng dụng thực tế cao và được Mentor đồng thuận phê duyệt.
