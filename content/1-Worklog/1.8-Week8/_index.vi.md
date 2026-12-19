---
title: "Worklog Tuần 8"
date: 2026-11-16
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:
* Xây dựng giao diện Web Dashboard trực quan (Next.js / React) cho phép ban quản trị theo dõi biểu đồ phản hồi, tra cứu ticket và quản lý trạng thái xử lý.
* Thiết lập hệ thống quản lý danh tính, xác thực và phân quyền người dùng an toàn bằng Amazon Cognito (User Pools & App Clients).
* Bảo vệ các REST API bằng Cognito JWT Authorizer và triển khai toàn bộ ứng dụng frontend lên nền tảng đám mây với AWS Amplify / S3 kết hợp Amazon CloudFront.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu dịch vụ xác thực và định danh người dùng Amazon Cognito: Cấu hình Cognito User Pool, thiết lập chính sách độ phức tạp mật khẩu, cấu hình kích hoạt xác thực hai yếu tố (MFA).<br>- Tạo App Client và cấu hình xác thực không lưu trữ client secret phù hợp với ứng dụng Single Page Application (SPA). | 16/11/2026 | 16/11/2026 | <https://docs.aws.amazon.com/cognito/latest/developerguide/> |
| 3 | - **Tích hợp bảo mật API Gateway:**<br>&emsp;+ Cấu hình Amazon Cognito User Pool Authorizer trên API Gateway.<br>&emsp;+ Áp dụng Authorizer để bảo vệ các endpoints nhạy cảm (`GET /feedbacks`, `PATCH /feedback/{id}/resolve`).<br>&emsp;+ Kiểm thử truyền Bearer ID Token trong Authorization Header: Xác minh chặn thành công request chưa đăng nhập (mã lỗi 401 Unauthorized). | 17/11/2026 | 17/11/2026 | <https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html> |
| 4 | - Xây dựng giao diện Frontend Dashboard (Next.js / Tailwind CSS):<br>&emsp;+ Trang Đăng nhập / Đăng xuất tích hợp AWS Amplify Auth SDK.<br>&emsp;+ Trang chủ hiển thị KPI Cards (Tổng số phản hồi, Tỷ lệ hài lòng, Số ca tiêu cực cần xử lý).<br>&emsp;+ Biểu đồ trực quan hóa dữ liệu theo thời gian (Sentiment Trends chart).<br>&emsp;+ Bảng danh sách chi tiết có chức năng lọc theo kênh, cảm xúc và hiển thị tóm tắt gợi ý từ AI. | 18/11/2026 | 18/11/2026 | <https://docs.amplify.aws/> |
| 5 | - Triển khai Frontend lên hạ tầng AWS:<br>&emsp;+ Kết nối repository GitHub với dịch vụ AWS Amplify Hosting.<br>&emsp;+ Cấu hình biến môi trường (Environment Variables: User Pool ID, Client ID, API Endpoint) và thiết lập quy trình tự động Build & Deploy khi có commit mới.<br>&emsp;+ Kiểm tra phân phối nội dung toàn cầu qua mạng phân phối nội dung Amazon CloudFront với giao thức bảo mật HTTPS/SSL. | 19/11/2026 | 19/11/2026 | <https://docs.aws.amazon.com/amplify/latest/userguide/> |
| 6 | - Kiểm thử người dùng toàn diện (End-to-End User Testing):<br>&emsp;+ Đăng ký tài khoản Admin, nhận mã xác thực qua email và đăng nhập.<br>&emsp;+ Gửi một phản hồi mới từ API, kiểm tra Dashboard cập nhật dữ liệu tự động.<br>&emsp;+ Đánh giá trải nghiệm người dùng (UX/UI) và sửa đổi các lỗi giao diện nhỏ. | 20/11/2026 | 20/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 8:
* **Bảo mật & Quản lý người dùng chuẩn quốc tế:**
  * Hoàn thành phân hệ xác thực an toàn bằng Amazon Cognito tuân theo tiêu chuẩn OpenID Connect / OAuth 2.0.
  * Bảo vệ tuyệt đối các giao diện lập trình ứng dụng RESTful APIs bằng cơ chế kiểm tra token tự động tại cửa ngõ API Gateway mà không cần viết code kiểm tra quyền thủ công trong từng hàm Lambda.
* **Phát triển & Triển khai Ứng dụng Web hoàn chỉnh:**
  * Xây dựng thành công giao diện Web Dashboard hiện đại, trực quan, hỗ trợ đắc lực cho việc theo dõi tâm lý khách hàng theo thời gian thực.
  * Thiết lập quy trình tự động hóa triển khai frontend (CI/CD Hosting) với AWS Amplify, đảm bảo thời gian tải trang nhanh chóng nhờ mạng lưới phân phối CloudFront CDN toàn cầu.
