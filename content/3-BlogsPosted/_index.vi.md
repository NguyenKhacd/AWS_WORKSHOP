---
title: "Các bài blogs đã đăng"
date: 2026-10-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Trong suốt quá trình tham gia chương trình thực tập **First Cloud AI Journey (FCAJ)**, ngoài việc tiếp thu kiến thức nền tảng và triển khai đề tài thực tế, sinh viên được khuyến khích nghiên cứu sâu và chia sẻ các chủ đề kỹ thuật công nghệ điện toán đám mây tới cộng đồng kỹ sư trên nhóm [AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj).

Dưới đây là danh mục **3 bài blog kỹ thuật** do sinh viên tự nghiên cứu, tổng hợp và xuất bản:

---

### 1. [Blog 1 - API Gateway + VPC Link + Internal ALB: Đưa Backend vào Private Subnet thay vì mở Public IP](3.1-blog1/)
* **Chủ đề:** Kiến trúc mạng & Bảo mật Microservices trên AWS (Private Integration).
* **Tóm tắt:** Bài viết phân tích rủi ro khi đặt Application Load Balancer (ALB) công khai phía sau API Gateway và hướng dẫn cơ chế kết nối bảo mật bằng **API Gateway VPC Link** (HTTP API v2) đi thẳng vào **Internal ALB** và các máy chủ EC2/ECS trong Private Subnet. Đảm bảo cô lập hoàn toàn tầng ứng dụng khỏi Internet công cộng bằng Security Group chaining.
* **Đăng tải tại:** [AWS Study Group Vietnam - Facebook Group](https://www.facebook.com/groups/awsstudygroupfcj)

---

### 2. [Blog 2 - Chiến lược FinOps cho Kiến trúc Serverless & NoSQL trên AWS: Tối ưu chi phí từ thiết kế đến thực thi](3.2-blog2/)
* **Chủ đề:** Chiến lược tối ưu hóa chi phí (Cost Optimization / FinOps) trên AWS.
* **Tóm tắt:** Bài viết phân tích các bẫy chi phí thường gặp trong hệ thống Serverless và chia sẻ 3 chiến lược FinOps thực chiến: Sử dụng công cụ mã nguồn mở AWS Lambda Power Tuning để tìm điểm cấu hình RAM tối ưu; áp dụng DynamoDB Time-to-Live (TTL) và chế độ On-Demand Capacity để tự động dọn rác dữ liệu cũ hoàn toàn miễn phí; và cấu hình S3 Lifecycle phân tầng dữ liệu sang Glacier. Kết quả đo lường giúp cắt giảm tới gần 40% chi phí vận hành.
* **Đăng tải tại:** [AWS Study Group Vietnam - Facebook Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2350424465722512/)

---

### 3. [Blog 3 - Xây dựng Pipeline Xử lý Dữ liệu Phản hồi Bất đồng bộ Chịu tải cao với Amazon SQS, EventBridge và AWS Lambda](3.3-blog3/)
* **Chủ đề:** Hướng dẫn giải quyết bài toán thực tế bằng dịch vụ AWS (Resilient Architecture & Decoupling).
* **Tóm tắt:** Bài viết giải quyết bài toán quá tải khi hệ thống tiếp nhận phản hồi khách hàng đa kênh gặp các đợt lưu lượng tăng đột biến (traffic spikes). Hướng dẫn chi tiết kỹ thuật tách rời (Decoupling) bằng hàng đợi Amazon SQS, cấu hình Dead Letter Queue (DLQ) kèm Redrive Policy chống mất dữ liệu, và khai thác Amazon EventBridge để định tuyến thông minh các phản hồi khẩn cấp sang các kênh cảnh báo tức thì.
* **Đăng tải tại:** [AWS Study Group Vietnam - Facebook Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2350425189055773/)

---

### Bảng tổng hợp minh chứng bài đăng:
| STT | Tên bài Blog | Nhóm nội dung | Ngày đăng | Minh chứng liên kết |
| :---: | :--- | :--- | :---: | :--- |
| 1 | API Gateway + VPC Link + Internal ALB | Mạng & Bảo mật Private | 25/11/2026 | [Xem bài viết chi tiết](3.1-blog1/) |
| 2 | Chiến lược FinOps cho Serverless & NoSQL | Tối ưu chi phí | 05/11/2026 | [Link Facebook Post](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2350424465722512/) \| [Xem bài viết](3.2-blog2/) |
| 3 | Pipeline Bất đồng bộ với SQS & EventBridge | Bài toán thực tế | 25/11/2026 | [Link Facebook Post](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2350425189055773/) \| [Xem bài viết](3.3-blog3/) |
