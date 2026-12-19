---
title: "Event 3"
date: 2026-12-12
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch “Workshop Cloud Mastery (FCAJ x FPTU)”

### Thông Tin Sự Kiện

- **Tên sự kiện:** Workshop Cloud Mastery (FCAJ x FPTU)
- **Thời gian:** 09:00 – 12:00, Thứ Bảy, ngày 12/12/2026
- **Địa điểm:** Tầng 26, Bitexco Financial Tower, 02 Hải Triều, Phường Sài Gòn (Quận 1 cũ), TP. Hồ Chí Minh
- **Vai trò:** Người tham dự (Thực tập sinh chương trình First Cloud AI Journey)

---

### Mục Đích Của Sự Kiện

- Cung cấp góc nhìn toàn diện và chuyên sâu về tiến trình chuyển đổi hạ tầng đám mây hiện đại ở quy mô doanh nghiệp do **FCAJ** phối hợp cùng **Đại học FPT (FPTU)** tổ chức.
- Hệ thống hóa 4 trụ cột kỹ thuật cốt lõi trong vận hành Cloud thực tế:
  1. Bảo mật mã nguồn (*Shift Left Security*) và chiến lược phát hành an toàn (*Deployment vs. Release*).
  2. Tự động hóa CloudOps theo mô hình **Build – Break – Heal** tiến tới AIOps / Agentic Ops.
  3. Kiến trúc mạng đa VPC & đa tài khoản cho khối doanh nghiệp và ngân hàng.
  4. Thiết kế hệ thống Khả dụng cao (**High Availability - HA**) và kiểm chứng độ bền vững thực tế.
- Chia sẻ các bài học thực chiến, con số định lượng và cạm bẫy cấu hình thường gặp từ các kỹ sư đang trực tiếp vận hành hệ thống sản xuất.

---

### Danh Sách Diễn Giả

- **Duy Khánh** – Thành viên quản trị (Admin), Team FCJ *(Bảo mật mã nguồn với Snyk, CloudOps & Chiến lược triển khai/phát hành an toàn với Feature Flags)*
- **Phúc Khang** – Thành viên Team FCJ *(Hành trình tự động hóa CloudOps theo mô hình Build – Break – Heal)*
- **Lực** – Cloud Native Engineer tại LBC Corporation *(Kết nối mạng đa VPC với VPC Peering trong mô hình doanh nghiệp/ngân hàng)*
- **Nguyễn Văn Duy Khiêm** – DevOps Engineer tại Style Solution *(Kiến trúc mạng đa tài khoản với AWS Transit Gateway)*
- **Anh Hiếu** – CloudOps Engineer *(Thiết kế hệ thống High Availability - HA và áp dụng thực tế trong doanh nghiệp)*

---

### Nội Dung Nổi Bật

#### 1. Bảo mật Mã nguồn & Chiến lược Phát hành An toàn (Anh Duy Khánh)
- **Quản trị CloudOps (Governance):** Chuẩn hóa hạ tầng qua **Infrastructure as Code (IaC)** đã được kiểm duyệt sẵn, kết hợp **Service Control Policies (SCP)** để khóa các region không hợp lệ và **AWS Config** để bắt buộc gắn thẻ (tagging) tài nguyên.
- **Shift Left Security với Snyk:** Đưa kiểm thử bảo mật vào ngay giai đoạn commit/Pull Request trong CI/CD nhằm giảm chi phí sửa lỗi về sau, bao gồm: **SAST** (phát hiện SQL Injection, Prompt Injection), **Dependency Scanning** (tìm CVE), **Container Security** và **IaC Security**.
- **So sánh Deployment Strategies & Feature Flags:** Phân biệt ưu/nhược điểm giữa *Big Bang*, *Rolling*, *Blue/Green* và *Canary*; nhấn mạnh việc sử dụng **Feature Flags** (như *LaunchDarkly*) để tách rời khái niệm **Deploy (Triển khai code)** và **Release (Bật tính năng cho người dùng)**, cho phép rollback tính năng tức thì mà không cần deploy lại.

#### 2. Tự động hóa CloudOps theo Mô hình “Build – Break – Heal” (Anh Phúc Khang)
Trong doanh nghiệp quy mô ~50 dev và 20 microservices, việc cấp phát môi trường thủ công có thể ngốn tới **75% tổng giờ làm việc của CloudOps** (150/200 giờ/tuần). Giải pháp gồm 3 giai đoạn khép kín:
- **BUILD (Self-Service & Ephemeral Envs):** Xây dựng Internal Developer Platform (IDP) với **Backstage** trên AWS tạo các *Golden Path* chuẩn hóa; xác thực **GitHub OIDC** thay vì lưu Access Key dài hạn; tự động dựng môi trường tạm thời (**Ephemeral Environments**) trên **AWS ECS Fargate** cho từng Pull Request và tự xóa khi đóng PR hoặc hết TTL.
- **BREAK (Chaos Engineering với AWS FIS):** Chủ động tiêm lỗi có kiểm soát theo 4 bước (*Steady State → Hypothesis → Inject Fault → Observe*), luôn giới hạn *Blast Radius* và cài đặt *Stop Condition* bằng CloudWatch Alarm.
- **HEAL (Self-Healing Loop):** Tự động hóa vòng lặp *Detect → Decide → Act → Verify* thông qua pipeline:
  - `CloudWatch Alarm (tỷ lệ lỗi %)` → `Amazon EventBridge` → `AWS Step Functions` → `AWS Lambda / SSM Automation` → `Rollback ECS Task Definition`.
- **Tiến trình vận hành:** Tiến hóa từ *Automation* (theo luật cứng) sang *AIOps* (phân tích log/metric tìm nguyên nhân gốc) và *Agentic Ops* (AI Agent kết hợp RAG đề xuất xử lý trong giới hạn Least Privilege).

#### 3. Kiến trúc Mạng Đa VPC & Đa Tài khoản trong Ngân hàng (Anh Lực & Anh Nguyễn Văn Duy Khiêm)
- **Bối cảnh & Phần cứng AWS Nitro:** Khối ngân hàng bắt buộc tách tài khoản theo nghiệp vụ (*Payment, Mobile App, Fraud Detection...*) để đảm bảo tuân thủ. Ở tầng phần cứng, **Nitro Card for VPC** giúp mã hóa lưu lượng liên VPC mà không tiêu tốn CPU máy chủ. Lưu ý: mỗi subnet `/24` (256 IP) bị AWS giữ lại 5 IP, chỉ dùng tối đa **251 IP**.
- **VPC Peering vs. AWS Transit Gateway (TGW):**
  - **VPC Peering (Anh Lực):** Kết nối trực tiếp, không có tính bắc cầu (non-transitive), số kết nối tăng theo cấp số nhân $N(N-1)/2$ (10 VPCs cần 45 peering; 20 VPCs cần 190 peering). Phù hợp hệ thống nhỏ ($\le 3$ VPCs, chi phí ~$10/tháng).
  - **AWS Transit Gateway (Anh Duy Khiêm):** Mô hình *Hub-and-Spoke* hỗ trợ tới 5.000 attachments, chia Route Table riêng cho Dev/Prod bằng *Association & Propagation*, chia sẻ qua **AWS RAM**. Ở quy mô 10 VPCs, TGW tốn ~$541/tháng tiền hạ tầng nhưng chỉ cần 10 attachments, giảm triệt để chi phí vận hành nhân sự.
- **Centralized Egress & Inspection VPC:** Gom toàn bộ lưu lượng ra Internet qua Inspection VPC (Firewall VM / GWLB), bắt buộc bật **Appliance Mode** trên TGW để tránh rớt gói tin do lệch AZ; kết nối On-Premise qua **Site-to-Site VPN** hoặc **AWS Direct Connect**.

#### 4. Thiết kế Hệ thống Khả dụng cao (HA) & Độ bền vững Thực tế (Anh Hiếu)
- **Toán học Độ sẵn sàng & 3 loại sự cố:** Ghép nối tiếp 5 dịch vụ có độ sẵn sàng `99.9%` sẽ kéo toàn hệ thống xuống còn `99.5%` (~43.7 giờ downtime/năm). Đáng sợ nhất là **Lỗi Xám (Grey Failure)** — hệ thống đã lỗi logic/suy giảm hiệu năng nhưng Health Check vẫn báo *Healthy*.
- **Các chỉ số cốt lõi:** $\text{Availability} = \frac{\text{MTBF}}{\text{MTBF} + \text{MTTR}}$, cùng **RTO**, **RPO**, và **SLO**.
- **Static Stability & Data Plane vs. Control Plane:** Không phụ thuộc vào Auto Scaling (*Control Plane*, dễ nghẽn khi có sự cố lớn) trong lúc ứng cứu. Phải dự phòng tĩnh theo tỷ lệ $N/(N-1)$ (ví dụ chạy 3 AZs thì 2 AZs còn lại phải gánh được 100% tải ngay lập tức) và thiết kế cơ chế khôi phục nằm hoàn toàn trên **Data Plane**.
- **Cạm bẫy cấu hình thực tế:**
  - Tránh cấu hình ALB Health Check chấp nhận HTTP `200–499` (khiến mã `401/403/404` vẫn bị coi là Healthy và gây Grey Failure).
  - Lưu ý **ASG Default Health Check Grace Period** là `300 giây` (5 phút) — nếu app lỗi ngay khi khởi động sẽ mất 5 phút mới được phát hiện.
  - Chủ động kiểm thử bằng **AWS FIS**, **AWS Resilience Hub**, và **Route 53 ARC Zonal Shift**.

---

### Những Gì Học Được

#### Tư Duy Kiến Trúc & Vận Hành Doanh Nghiệp
- **Tối ưu TCO (Total Cost of Ownership) thay vì chỉ nhìn hóa đơn dịch vụ:** Một giải pháp có phí hạ tầng AWS rẻ hơn (như VPC Peering) có thể trở thành thảm họa chi phí nhân sự khi hệ thống mở rộng.
- **Thiết kế cho sự cố thực tế:** Độ sẵn sàng trên giấy khác xa thực tế nếu bỏ qua *Grey Failure*, *Control Plane congestion* hoặc các tham số mặc định của dịch vụ AWS.

#### Kiến Thức Kỹ Thuật Chuyên Sâu
- Hiểu rõ quy trình **Shift Left Security** với Snyk, xác thực không khóa cứng qua **GitHub OIDC**, và tách biệt Deploy/Release bằng **Feature Flags**.
- Nắm được mô hình **Build – Break – Heal** và cách phối hợp EventBridge + Step Functions để tự động hóa khôi phục dịch vụ ECS.
- Phân biệt rõ khi nào dùng **VPC Peering** vs. **Transit Gateway**, vai trò của **Appliance Mode** trong Inspection VPC và nguyên tắc **Static Stability** $N/(N-1)$.

---

### Ứng Dụng Vào Công Việc & Đề Tài Thực Tập

- **Nâng cấp độ bền vững cho đề tài thực tập (*Hệ thống phân tích phản hồi khách hàng tự động đa kênh*):**
  - Bổ sung kiểm tra **Snyk / IaC Security** và sử dụng **GitHub OIDC** trong pipeline CI/CD (GitHub Actions) để loại bỏ hoàn toàn AWS Access Key dài hạn.
  - Áp dụng **CloudWatch Alarm theo tỷ lệ lỗi (%)** kết hợp EventBridge để phát hiện sớm bất thường trong luồng xử lý phản hồi bất đồng bộ thay vì chỉ đếm số lỗi tuyệt đối.
  - Rà soát lại cấu hình Health Check (chỉ chấp nhận `200`) và áp dụng tư duy phân tách nhiều Availability Zones theo hướng **Data Plane** để hạn chế rủi ro Grey Failure.

---

### Trải Nghiệm Trong Event

Workshop **Cloud Mastery (FCAJ x FPTU)** là một trong những buổi chia sẻ giàu hàm lượng kỹ thuật thực chiến nhất mà mình được tham dự trong kỳ thực tập tại tầng 26 Bitexco:

- **Nội dung đi thẳng vào bài toán thật:** Cả 5 diễn giả đều chia sẻ từ trải nghiệm vận hành hệ thống doanh nghiệp/ngân hàng thực tế — từ con số `75% giờ công CloudOps`, bài toán chi phí `$541` vs `$10` của Transit Gateway, cho tới cạm bẫy `300s Grace Period` của Auto Scaling Group.
- **Kết nối đa góc nhìn:** Việc kết hợp giữa các thành viên FCJ (anh Duy Khánh, anh Phúc Khang) và các kỹ sư đang làm việc tại doanh nghiệp (anh Lực, anh Duy Khiêm, anh Hiếu) giúp mình hình dung rất rõ khoảng cách giữa "làm lab chạy được" và "vận hành hệ thống production an toàn".
- **Gợi mở hướng phát triển nghề nghiệp:** Phần thảo luận về chuyển dịch từ *Automation* sang *AIOps* và *Agentic Ops* giúp mình thấy rõ giá trị của việc nắm vững nền tảng CloudOps trước khi tích hợp AI vào vận hành.

#### Một số hình ảnh khi tham gia sự kiện
![Hình ảnh tham gia Event 3](/images/4-EventParticipated/4.3-Event3/image.png)
> Tổng thể, **Workshop Cloud Mastery (FCAJ x FPTU)** đã trang bị cho mình bộ nguyên tắc hành động thực tế về **Shift Left Security**, **CloudOps tự động hóa**, **Mạng doanh nghiệp đa tài khoản** và **Kiến trúc High Availability**, giúp mình tự tin hơn rất nhiều khi hoàn thiện và bảo vệ đề tài thực tập.
