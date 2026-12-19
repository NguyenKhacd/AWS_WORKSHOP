---
title: "Blog 1"
date: 2026-10-15
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# API GATEWAY + VPC LINK + INTERNAL ALB: ĐƯA BACKEND VÀO PRIVATE SUBNET THAY VÌ MỞ PUBLIC IP

---

## 1. Tại sao không nên để API Gateway gọi qua Public ALB?
Khi triển khai ứng dụng Backend (EC2 hoặc ECS) trên AWS, nhiều lập trình viên mới thường đặt Application Load Balancer (ALB) ở Public Subnet (`internet-facing`) để Amazon API Gateway gọi vào qua URL công khai. Cách này chạy được ngay, nhưng tồn tại 3 rủi ro lớn:
1. **Mở rộng bề mặt tấn công (Attack Surface):** ALB bắt buộc phải sở hữu Public IP và nằm trên Route Table có Internet Gateway. Bất kỳ ai biết được DNS mặc định của ALB đều có thể gửi request trực tiếp tới ALB, đi vòng qua toàn bộ lớp bảo vệ của API Gateway (Rate Limiting, API Key, JWT/Cognito Authorizer).
2. **Phức tạp cấu hình chống bypass:** Để chặn người dùng gọi thẳng vào ALB, bạn phải cấu hình thêm Custom Header bí mật (`X-Origin-Verify`) từ API Gateway và tạo Listener Rule trên ALB để chặn request thiếu header — hoặc gắn AWS WAF lên cả hai nơi, gây tốn kém chi phí và khó xoay vòng secret.
3. **Định tuyến vòng qua Internet:** Lưu lượng phải đi vòng từ AWS Edge ra mạng Internet công cộng rồi mới quay ngược vào lại VPC, thay vì đi hoàn toàn trong mạng xương sống nội bộ của AWS.

---

## 2. VPC Link & Luồng đi của gói tin (Under the Hood)
AWS cung cấp tính năng **API Gateway VPC Link** để kết nối trực tiếp từ API Gateway vào các tài nguyên nằm hoàn toàn trong Private Subnet (không Public IP, không Internet Gateway):

```
User / Browser ──(HTTPS :443)──► API Gateway ──(Private Integration)──► VPC Link (ENI) ──(HTTP :80)──► Internal ALB ──(HTTP :8080)──► Private EC2/ECS
```

Luồng đi thực tế của một request từ người dùng vào backend diễn ra qua 4 bước:
1. **Lớp biên:** User / Browser gửi request `HTTPS (:443)` tới Amazon API Gateway (`api.example.com`). API Gateway thực hiện TLS Termination, xác thực JWT Token (Cognito) và kiểm tra giới hạn tốc độ (Throttling).
2. **Cầu nối Private:** API Gateway chuyển tiếp request qua **Private Integration** sử dụng **VPC Link**. Về bản chất, AWS tự động tạo các Elastic Network Interface (ENI) mang IP nội bộ (ví dụ `10.0.1.x`, `10.0.2.x`) đặt trực tiếp trong Private Subnets của VPC bạn.
3. **Điều phối nội bộ:** Từ VPC Link ENI, traffic đi hoàn toàn trong mạng nội bộ VPC (`HTTP :80` hoặc HTTPS nội bộ) thẳng tới **Internal ALB** (`Scheme: internal`).
4. **Tầng ứng dụng:** Internal ALB kiểm tra Health Check và cân bằng tải xuống cụm `EC2 / ECS Backend 1 (10.0.1.10:8080)` ở AZ-a và `Backend 2 (10.0.2.20:8080)` ở AZ-b.

---

## 3. HTTP API (v2) hay REST API (v1) khi dùng VPC Link?
Đây là điểm đánh đổi kiến trúc (trade-off) rất dễ nhầm lẫn khi thiết kế:
* **REST API (v1):** VPC Link bắt buộc phải trỏ tới một **Network Load Balancer (NLB)**. Nếu backend cần tính năng định tuyến Layer 7 (path-based routing) của ALB, bạn phải nối chuỗi: `API Gateway -> VPC Link -> NLB -> ALB -> EC2`. Kiến trúc này tốn thêm chi phí cố định cho NLB (~16–20 USD/tháng) và tăng thêm một hop mạng.
* **HTTP API (v2):** Hỗ trợ VPC Link kết nối **trực tiếp tới Internal ALB** (hoặc AWS Cloud Map) thông qua VPC Link ENI mà không cần NLB trung gian — giúp loại bỏ hoàn toàn chi phí NLB, giảm độ trễ và tiết kiệm tới ~70% chi phí gọi API Gateway.
* **Trade-off cần lưu ý:** HTTP API không có sẵn một số tính năng nâng cao của REST API như Request Schema Validation phức tạp, API Gateway Response Caching hay Resource Policy cho Private API. Nếu hệ thống chỉ cần JWT/Cognito Auth + Rate Limiting + định tuyến vào Internal ALB, HTTP API (v2) là lựa chọn tối ưu nhất.

---

## 4. Phòng thủ chiều sâu & 3 lỗi hay gặp khi triển khai thực tế
Để hệ thống vận hành an toàn theo nguyên tắc Least Privilege, ta áp dụng **Security Group Chaining**:
* **Security Group của VPC Link ENI:** Chỉ mở Outbound tới đúng port `80`/`443` của SG gắn trên Internal ALB.
* **Security Group của Internal ALB:** Inbound **không** mở `0.0.0.0/0` và cũng **không** mở cả dải VPC `10.0.0.0/16` — chỉ cho phép duy nhất nguồn từ SG của VPC Link ENI.
* **Security Group của EC2/ECS Backend:** Inbound chỉ mở port ứng dụng (`HTTP :8080`) từ đúng SG của Internal ALB.

**3 cạm bẫy hay gặp gây lỗi `503 Service Unavailable` hoặc `504 Gateway Timeout`:**
1. **Quên kiểm tra Health Check:** Internal ALB cần gọi endpoint `/health` vào port `8080` của Backend. Nếu Target Group cấu hình sai path (trả về `404`/`302` thay vì `200`) hoặc SG Backend thiếu rule cho phép ALB check, toàn bộ target sẽ báo `Unhealthy` và API Gateway trả `503`.
2. **Đặt VPC Link chỉ ở 1 AZ:** Nếu AZ đó gặp sự cố hoặc subnet hết IP rảnh để cấp cho ENI, toàn bộ API sẽ gián đoạn. Luôn gán VPC Link vào ít nhất 2 Private Subnets trên 2 AZs khác nhau.
3. **Chạm ngưỡng Timeout 30 giây & Payload 10 MB:** API Gateway có hard limit timeout là 30 giây và payload tối đa 10 MB. Với các tác vụ xử lý nặng quá 30s, hãy chuyển sang bất đồng bộ (SQS/Lambda) thay vì giữ kết nối qua VPC Link.

---

## 5. Cấu hình tham chiếu (AWS CLI) & Checklist Review

```bash
# 1. Tạo VPC Link đặt trong Private Subnets (Multi-AZ)
aws apigatewayv2 create-vpc-link \
  --name private-backend-vpclink \
  --subnet-ids subnet-0aaa1111 subnet-0bbb2222 \
  --security-group-ids sg-vpclink123

# 2. Tạo Private Integration trỏ tới Internal ALB Listener ARN
aws apigatewayv2 create-integration \
  --api-id <API_ID> \
  --integration-type HTTP_PROXY \
  --integration-method ANY \
  --connection-type VPC_LINK \
  --connection-id <VPC_LINK_ID> \
  --integration-uri arn:aws:elasticloadbalancing:ap-southeast-1:123456789012:listener/app/internal-alb/abc/def
```

**4 câu hỏi review kiến trúc Private Integration:**
1. Backend ALB đang đặt ở chế độ `internet-facing` hay `internal`?
2. VPC Link ENI đã được rải đều trên ít nhất 2 Availability Zones (Private Subnets) và kiểm tra số lượng IP khả dụng trong subnet chưa?
3. Security Group trên Internal ALB đã khóa chặt Inbound chỉ nhận traffic từ SG của VPC Link chưa, hay đang mở cả dải CIDR VPC `10.0.0.0/16`?
4. Đã chọn đúng HTTP API (v2) để đi thẳng vào Internal ALB nhằm tiết kiệm chi phí NLB trung gian, và kiểm soát giới hạn timeout 30s chưa?

---

## 6. Tài liệu tham khảo (References)
* [Amazon API Gateway - Working with VPC links for HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vpc-links.html)
* [Amazon API Gateway - Private integrations for HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-private.html)
* [Elastic Load Balancing - Internal Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-application-load-balancer.html)
* [Amazon API Gateway - Choosing between HTTP APIs and REST APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html)
* [AWS Architecture Center - Building Private Microservices with API Gateway](https://aws.amazon.com/architecture/)
