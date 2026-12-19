---
title: "Tự đánh giá"
date: 2026-12-19
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong suốt thời gian thực tập tại **Công ty TNHH Amazon Web Services Viet Nam** theo chương trình **Workforce Bootcamp – First Cloud AI Journey (FCAJ)** từ ngày **01/10/2026** đến ngày **01/01/2027**, tôi đã có cơ hội học hỏi, rèn luyện và áp dụng kiến thức chuyên ngành Công nghệ thông tin (Trường Đại học Sư phạm Kỹ thuật TP.HCM – HCMUTE) vào môi trường điện toán đám mây thực tế.

Trong dự án nhóm **AgriPulse AI** (nền tảng serverless hỗ trợ quyết định nông nghiệp, giám sát thời tiết và giá cà phê Tây Nguyên trên AWS region `ap-southeast-1`), tôi đảm nhận vai trò **Thành viên 2 (TV2) – Analytics Engine & Transactional Outbox**. Các đầu việc chính tôi đã trực tiếp thiết kế, lập trình và triển khai gồm:

* Xây dựng hàm AWS Lambda `AnalysisEngine` (Python 3.12) với **6 động cơ phân tích miền** (`price_analytics`, `weather_window`, `water_balance`, `verification`, `rule_engine`, `reliability`), áp dụng **5 quy tắc nông học WASI (`APPROVED`)** và cổng kiểm soát độ tin cậy (**Reliability Gate**).
* Thiết kế hai bảng Amazon DynamoDB `Configuration` và `RegionalInsights` (kèm chỉ mục phụ `OutboxIndex` GSI), cấu hình **DynamoDB Streams** với `FilterCriteria` lọc bỏ bản ghi `HEALTH`/`SNAPSHOT#`, và cài đặt mẫu **Transactional Outbox** bảo đảm gửi sự kiện tin cậy sang Amazon SQS của phân hệ thông báo.
* Quản lý hạ tầng bằng **AWS SAM (`template.yaml`)** tách biệt hai môi trường `DEV` và `INT`, lập lịch tự động với **EventBridge Scheduler** (`tick` 15 phút và `digest` 06:30 giờ Việt Nam), viết **19/19 bài kiểm thử đơn vị (`pytest`)** đạt yêu cầu, và phối hợp tích hợp đầu–cuối với TV1, TV3 và TV4.

Qua kỳ thực tập này, tôi đã cải thiện rõ rệt kỹ năng thiết kế kiến trúc hướng sự kiện (event-driven), lập trình serverless bằng Python, viết Infrastructure as Code (IaC), kiểm thử tự động, đọc hiểu log/chẩn đoán lỗi trên AWS và làm việc nhóm theo hợp đồng tích hợp (integration contract).

Về tác phong, tôi luôn nỗ lực hoàn thành nhiệm vụ đúng tiến độ, chủ động phối hợp kiểm tra đầu vào/đầu ra với các thành viên khác, tuân thủ nguyên tắc bảo mật (không đưa credentials lên Git) và giữ thái độ cởi mở khi trao đổi tại văn phòng cũng như trên nhóm làm việc.

Để nhìn nhận khách quan quá trình thực tập của bản thân, tôi xin tự đánh giá theo 12 tiêu chí dưới đây:

| STT | Tiêu chí | Mô tả | Tốt | Khá | Trung bình |
| --- | --- | --- | --- | --- | --- |
| 1 | **Kiến thức và kỹ năng chuyên môn** | Áp dụng kiến thức AWS serverless (`Lambda`, `DynamoDB Streams`, `SQS`, `EventBridge Scheduler`, `SAM`) vào phân hệ TV2, đảm bảo chất lượng code và `19/19` test đạt | ✅ | ☐ | ☐ |
| 2 | **Khả năng học hỏi** | Nắm bắt nhanh công nghệ mới (IaC, Transactional Outbox, Data Contract) và áp dụng kịp thời vào dự án | ☐ | ✅ | ☐ |
| 3 | **Chủ động** | Tự dựng môi trường `DEV` cô lập với dữ liệu giả lập (fixture) để phát triển song song, không chờ phụ thuộc hoàn toàn vào các thành viên khác | ✅ | ☐ | ☐ |
| 4 | **Tinh thần trách nhiệm** | Hoàn thành đúng hạn các mốc tích hợp TV2, bàn giao đầy đủ Output/ARN và phối hợp kiểm thử đầu–cuối với TV1, TV3, TV4 | ✅ | ☐ | ☐ |
| 5 | **Kỷ luật** | Tuân thủ quy trình Git/branch, quy tắc bảo mật tài khoản AWS và nội quy thực tập; vẫn cần cân bằng tốt hơn lịch giữa học ở trường và tiến độ nhóm | ☐ | ✅ | ☐ |
| 6 | **Tính cầu tiến** | Sẵn sàng tiếp thu góp ý từ mentor và các thành viên trong nhóm khi rà soát sơ đồ kiến trúc, payload và tài liệu Workshop | ☐ | ✅ | ☐ |
| 7 | **Giao tiếp** | Biết trao đổi thông tin kỹ thuật và yêu cầu tích hợp với nhóm, nhưng cần trình bày ngắn gọn, có cấu trúc hơn khi báo cáo và viết tài liệu | ☐ | ✅ | ☐ |
| 8 | **Hợp tác nhóm** | Phối hợp chặt chẽ với 3 thành viên còn lại (TV1, TV3, TV4) trong suốt quá trình thống nhất contract, gộp nhánh và kiểm thử liên phân hệ | ✅ | ☐ | ☐ |
| 9 | **Ứng xử chuyên nghiệp** | Tôn trọng mentor, đồng đội và tuân thủ chuẩn mực trong môi trường làm việc thực tế tại AWS Vietnam | ✅ | ☐ | ☐ |
| 10 | **Tư duy giải quyết vấn đề** | Xử lý được các vấn đề thực tế như tránh vòng lặp DynamoDB Streams, lọc sự kiện thừa và đảm bảo không mất thông báo qua Outbox; cần rèn thêm khả năng dự phòng sớm | ☐ | ✅ | ☐ |
| 11 | **Đóng góp vào dự án/tổ chức** | Hoàn thiện phân hệ lõi `AnalysisEngine` cho AgriPulse AI, đóng góp kiểm thử tự động và tham gia hoàn thiện tài liệu báo cáo/Workshop của nhóm | ✅ | ☐ | ☐ |
| 12 | **Tổng thể** | Đánh giá chung toàn bộ quá trình thực tập tại chương trình FCAJ | ✅ | ☐ | ☐ |

### Cần cải thiện

* **Kỹ năng giao tiếp và trình bày kỹ thuật:** Rèn cách tóm tắt vấn đề, nêu rõ đầu vào/đầu ra và thống nhất sớm hợp đồng tích hợp (integration contract) với các thành viên ngay từ đầu giai đoạn thiết kế để giảm thời gian chỉnh sửa về sau.
* **Quản lý thời gian và tính kỷ luật:** Chủ động lập kế hoạch chi tiết theo từng tuần khi phải cân bằng giữa lịch học ở trường (HCMUTE) và các mốc bàn giao của dự án nhóm.
* **Tư duy chẩn đoán sự cố trên cloud (Cloud Debugging):** Rèn quy trình khoanh vùng lỗi bài bản hơn giữa DynamoDB Streams, Event Source Mapping, IAM Role và SQS DLQ thay vì xử lý rời rạc từng lỗi.
* **Đào sâu vận hành nâng cao (Observability, CI/CD & FinOps):** Bổ sung thêm kinh nghiệm về giám sát nâng cao trên CloudWatch (dashboard, log insights), tự động hóa kiểm thử/triển khai bằng GitHub Actions và kiểm soát chi phí AWS ngay từ bước thiết kế hạ tầng.
