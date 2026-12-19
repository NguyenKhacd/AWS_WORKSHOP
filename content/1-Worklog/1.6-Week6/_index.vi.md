---
title: "Worklog Tuần 6"
date: 2026-11-02
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:
* Thiết kế kiến trúc giải pháp chi tiết (High-Level Architecture & Low-Level Design) cho đề tài thực tập.
* Áp dụng nguyên lý tách rời thành phần (Decoupling) bằng kiến trúc bất đồng bộ sử dụng Amazon Simple Queue Service (SQS) và Amazon EventBridge để xử lý lưu lượng phản hồi tăng đột biến.
* Khởi tạo kho mã nguồn dự án trên GitHub, chuẩn hóa quy tắc phân nhánh (GitFlow) và cấu trúc thư mục phát triển hệ thống.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Xây dựng tài liệu kiến trúc chi tiết cho dự án: Thiết kế luồng dữ liệu (Data Flow) và đặc tả cấu trúc bản tin JSON Schema cho phản hồi khách hàng.<br>- Khởi tạo Git repository trên GitHub, cấu hình quy tắc phân nhánh (Branching Strategy: main, develop, feature branches) và phân chia cấu trúc thư mục dự án theo chuẩn Serverless. | 02/11/2026 | 02/11/2026 | AWS Architecture Center |
| 3 | - Nghiên cứu dịch vụ hàng đợi Amazon Simple Queue Service (SQS): Phân biệt Standard Queue và FIFO Queue, cơ chế Visibility Timeout, Polling (Short vs Long polling) và Message Retention Period.<br>- Tìm hiểu cơ chế xử lý thông điệp hỏng với Dead Letter Queue (DLQ). | 03/11/2026 | 03/11/2026 | <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/> |
| 4 | - **Thực hành cấu hình SQS:**<br>&emsp;+ Khởi tạo Dead Letter Queue `FeedbackProcessingDLQ` để lưu trữ các thông điệp xử lý thất bại.<br>&emsp;+ Khởi tạo SQS Standard Queue `FeedbackProcessingQueue`, cấu hình gắn DLQ với ngưỡng Redrive Policy (maxReceiveCount = 3).<br>&emsp;+ Cấu hình API Gateway/Lambda Ingestion tiếp nhận phản hồi và đẩy trực tiếp vào hàng đợi SQS thay vì xử lý đồng bộ. | 04/11/2026 | 04/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu dịch vụ điều phối sự kiện Amazon EventBridge: Event Buses, Event Rules và Event Targets.<br>- **Thực hành:** Tạo custom EventBus `CustomerFeedbackBus` để phân loại và định tuyến các loại phản hồi khác nhau (khiếu nại nghiêm trọng, yêu cầu hỗ trợ kỹ thuật, khen ngợi chất lượng) đến các dịch vụ tiêu thụ tương ứng. | 05/11/2026 | 05/11/2026 | <https://docs.aws.amazon.com/eventbridge/latest/userguide/> |
| 6 | - Viết hàm AWS Lambda đóng vai trò Consumer đọc batch message từ hàng đợi SQS để xử lý.<br>- Thực hiện kiểm thử khả năng chịu tải (Load Testing) giả lập việc nhận hàng trăm phản hồi cùng một thời điểm: Kiểm tra tốc độ giải phóng hàng đợi và kiểm chứng cơ chế tự động chuyển message lỗi sang DLQ.<br>- Dọn dẹp tài nguyên và tổng kết bài học về thiết kế hệ thống chịu lỗi. | 06/11/2026 | 06/11/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html> |

### Kết quả đạt được tuần 6:
* **Thiết kế & Quản lý mã nguồn:**
  * Hoàn thành sơ đồ thiết kế kiến trúc chi tiết (LLD) và chuẩn hóa cấu trúc dữ liệu JSON cho toàn bộ pipeline.
  * Thiết lập kho mã nguồn GitHub chuyên nghiệp, tuân thủ quy trình cộng tác phát triển phần mềm chuẩn mực.
* **Kiến trúc phân tán & Bất đồng bộ (Decoupling):**
  * Nắm vững nguyên lý xây dựng hệ thống phân tán chịu tải cao (Scalable & Resilient Systems) trên AWS.
  * Tách rời thành công tầng tiếp nhận (Ingestion) và tầng xử lý (Processing) thông qua Amazon SQS, loại bỏ nguy cơ sập hệ thống khi lượng phản hồi gửi về tăng đột biến.
  * Thiết lập hoàn chỉnh cơ chế Dead Letter Queue (DLQ), đảm bảo không làm mất mát dữ liệu của khách hàng khi xảy ra sự cố xử lý logic hoặc gián đoạn mạng.
* **Định tuyến sự kiện thông minh:**
  * Khởi tạo thành công Amazon EventBridge để linh hoạt mở rộng các consumer xử lý phản hồi trong tương lai mà không cần can thiệp sửa đổi code tầng tiếp nhận.
