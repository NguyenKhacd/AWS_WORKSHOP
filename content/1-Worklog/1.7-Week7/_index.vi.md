---
title: "Worklog Tuần 7"
date: 2026-11-09
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:
* Tích hợp nền tảng Generative AI Amazon Bedrock (mô hình Anthropic Claude 3 Haiku / Amazon Titan) để nâng cấp khả năng phân tích: Tự động tóm tắt ý kiến khách hàng và gợi ý câu trả lời hỗ trợ (Draft Resolution).
* Tối ưu hóa lược đồ dữ liệu Amazon DynamoDB với Global Secondary Indexes (GSIs) phục vụ truy vấn báo cáo theo thời gian thực.
* Khai thác DynamoDB Streams kết hợp AWS Lambda để xây dựng cơ chế phản ứng tức thì khi xuất hiện các phản hồi tiêu cực khẩn cấp.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu nền tảng Generative AI Amazon Bedrock: Khái niệm Foundation Models (FMs), cấu hình cấp quyền truy cập Model Access (Anthropic Claude 3 Haiku, Amazon Titan Text).<br>- Nghiên cứu kỹ thuật Prompt Engineering để hướng dẫn mô hình AI tóm tắt nội dung phản hồi trong 1-2 câu súc tích và đề xuất phương án giải quyết chuyên nghiệp. | 09/11/2026 | 09/11/2026 | <https://docs.aws.amazon.com/bedrock/latest/userguide/> |
| 3 | - **Thực hành lập trình tích hợp AI:**<br>&emsp;+ Viết module Python sử dụng thư viện Boto3 gọi Bedrock InvokeModel / Converse API.<br>&emsp;+ Kết hợp song song kết quả phân loại cảm xúc từ Amazon Comprehend với nội dung phân tích sâu từ Amazon Bedrock.<br>&emsp;+ Đóng gói hàm Lambda xử lý với đầy đủ IAM Permissions (`bedrock:InvokeModel`). | 10/11/2026 | 10/11/2026 | <https://docs.aws.amazon.com/bedrock/latest/userguide/inference.html> |
| 4 | - Tối ưu hóa thiết kế bảng Amazon DynamoDB `CustomerFeedback`: Cấu hình thêm Global Secondary Index (GSI) `Channel-Timestamp-Index` (truy vấn theo kênh gửi: Web, Email, Mobile) và `Sentiment-Timestamp-Index` (lọc nhanh các đánh giá NEGATIVE).<br>- Kiểm thử các câu lệnh Query tối ưu tốc độ so với thao tác Scan tốn kém chi phí. | 11/11/2026 | 11/11/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html> |
| 5 | - Tìm hiểu cơ chế ghi nhận luồng thay đổi dữ liệu Amazon DynamoDB Streams.<br>- **Thực hành:** Bật DynamoDB Streams (chế độ `NEW_AND_OLD_IMAGES`) trên bảng `CustomerFeedback`.<br>- Tạo một hàm Lambda chuyên biệt lắng nghe Stream: Khi phát hiện bản ghi mới có cảm xúc `CRITICAL_NEGATIVE`, tự động trích xuất thông tin và gửi alert khẩn cấp qua SNS Topic đến đội ngũ phụ trách. | 12/11/2026 | 12/11/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html> |
| 6 | - Viết Unit Tests (với PyTest) và kiểm thử tích hợp (Integration Tests) cho toàn bộ chu trình xử lý AI và Database Streams.<br>- Đo lường thời gian phản hồi (Inference Latency) và thống kê lượng Token sử dụng của Bedrock để ước tính chi phí vận hành.<br>- Dọn dẹp môi trường test và lưu trữ các test cases mẫu vào repository. | 13/11/2026 | 13/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 7:
* **Ứng dụng Trí tuệ nhân tạo tạo sinh (GenAI):**
  * Làm chủ việc gọi và tích hợp các mô hình ngôn ngữ lớn (LLMs) trên Amazon Bedrock trong môi trường Serverless.
  * Nâng cao giá trị bài toán: Không chỉ dừng lại ở phân loại cảm xúc đơn thuần (Comprehend) mà đã cung cấp bản tóm tắt nguyên nhân và gợi ý giải pháp xử lý tự động (Bedrock).
* **Nâng cao năng lực Cơ sở dữ liệu NoSQL:**
  * Thiết kế thành công các chỉ mục thứ cấp (GSIs) giúp truy vấn dữ liệu báo cáo với độ trễ tính bằng mili-giây và giảm thiểu tối đa chi phí đọc (Read Capacity Units).
  * Làm chủ kiến trúc Event-Driven với DynamoDB Streams, xử lý biến động dữ liệu theo thời gian thực mà không làm tăng tải lên luồng ghi chính.
* **Đảm bảo chất lượng & Hiệu năng phần mềm:**
  * Xây dựng bộ kiểm thử tự động, kiểm soát tốt độ trễ gọi AI và mức độ tiêu thụ token trên từng yêu cầu.
