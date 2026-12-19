---
title: "Worklog Tuần 10"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:
* Tiến hành đánh giá toàn diện hệ thống theo 6 trụ cột của Khung kiến trúc AWS Well-Architected Framework.
* Tối ưu hóa chi phí vận hành (FinOps), áp dụng vòng đời dữ liệu (DynamoDB TTL) và tinh chỉnh hiệu năng tính toán với AWS Lambda Power Tuning.
* Hoàn thiện kiến trúc bảo mật với AWS Systems Manager Parameter Store và khởi động biên soạn tài liệu hướng dẫn thực hành Workshop trên Hugo.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Thực hiện rà soát kiến trúc bằng công cụ AWS Well-Architected Tool: Đánh giá chi tiết qua 6 trụ cột (Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability).<br>- Ghi nhận danh sách các điểm rủi ro cần cải thiện (High/Medium Risk Issues) và lên kế hoạch xử lý dứt điểm. | 30/11/2026 | 30/11/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/userguide/> |
| 3 | - **Tối ưu hóa Chi phí & Hiệu năng (FinOps):**<br>&emsp;+ Cấu hình tính năng Time-to-Live (TTL) trên bảng Amazon DynamoDB: Tự động xóa hoặc lưu trữ lạnh các phản hồi cũ quá 180 ngày nhằm tiết kiệm chi phí lưu trữ.<br>&emsp;+ Chạy công cụ mã nguồn mở AWS Lambda Power Tuning để tìm điểm giao thoa tối ưu nhất giữa cấu hình bộ nhớ (Memory Allocation) và chi phí thực thi trên mỗi triệu request. | 01/12/2026 | 01/12/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html> |
| 4 | - **Tăng cường Bảo mật & Khả năng quan sát (Observability):**<br>&emsp;+ Chuyển đổi toàn bộ cấu hình nhạy cảm và thông số hệ thống sang lưu trữ tập trung tại AWS Systems Manager Parameter Store (SecureString).<br>&emsp;+ Kích hoạt AWS X-Ray phân tán (Distributed Tracing) cho API Gateway và Lambda: Phân tích biểu đồ Service Map để xác định chính xác thời gian phản hồi của từng dịch vụ bên thứ ba. | 02/12/2026 | 02/12/2026 | <https://docs.aws.amazon.com/xray/latest/devguide/> |
| 5 | - Khởi tạo cấu trúc tài liệu Workshop bài bản trong thư mục `content/5-Workshop/` của trang báo cáo Hugo.<br>- Biên soạn hoàn chỉnh Chương 5.1: Giới thiệu tổng quan đề tài, bài toán kinh doanh thực tế, sơ đồ kiến trúc giải pháp và công nghệ sử dụng.<br>- Biên soạn Chương 5.2: Hướng dẫn người học chuẩn bị tài khoản AWS, cài đặt công cụ cần thiết (AWS CLI, Node.js, Python) và cấu hình quyền hạn ban đầu. | 03/12/2026 | 03/12/2026 | AWS Study Group Workshop Templates |
| 6 | - Báo cáo tiến độ và demo toàn diện hệ thống với Mentor phụ trách: Trình diễn luồng tiếp nhận phản hồi thực tế, bảng điều khiển Dashboard và báo cáo tối ưu chi phí.<br>- Tiếp thu các ý kiến đóng góp từ Mentor để hoàn thiện các chương hướng dẫn thực hành chi tiết tiếp theo của bài Workshop trong Tuần 11 và Tuần 12. | 04/12/2026 | 04/12/2026 | FCAJ Mentorship Program |

### Kết quả đạt được tuần 10:
* **Chuẩn hóa Kiến trúc theo AWS Well-Architected:**
  * Nhận diện và xử lý triệt để các rủi ro bảo mật và độ khả dụng, đưa hệ thống tiệm cận với tiêu chuẩn vận hành sản phẩm thực tế của AWS.
* **Tối ưu hóa Chi phí và Nâng cao Hiệu năng:**
  * Giảm thiểu đáng kể chi phí lưu trữ dài hạn nhờ cơ chế DynamoDB TTL tự động dọn dẹp dữ liệu hết hạn.
  * Đạt cấu hình RAM tối ưu cho AWS Lambda, giúp rút ngắn thời gian xử lý và tiết kiệm chi phí vận hành hàng tháng.
* **Bảo mật Tập trung & Quan sát toàn diện (Observability):**
  * Quản lý tập trung toàn bộ cấu hình hệ thống bằng SSM Parameter Store, loại bỏ triệt để việc lộ lọt thông tin nhạy cảm.
  * Phân tích và theo dõi trực quan đường đi của request thông qua AWS X-Ray Service Map.
* **Khởi động Thành công Tài liệu Workshop:**
  * Xây dựng bộ khung tài liệu hướng dẫn thực hành rõ ràng, chi tiết, mở đường cho việc hoàn thiện toàn bộ bài báo cáo thực tập xuất sắc ở các tuần cuối cùng.
