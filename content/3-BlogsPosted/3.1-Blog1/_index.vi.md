---
title: "Blog 1"
date: 2026-12-09
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# FROM CHATBOT TO AUTONOMOUS AGENT: TÌM HIỂU KIRO CREW BOTS

Bạn đã bao giờ tưởng tượng một AI không chỉ trả lời câu hỏi khi được yêu cầu, mà còn có thể **ghi nhớ mục tiêu**, **chủ động kiểm tra tiến độ** và **tiếp tục thực hiện công việc** ngay cả khi bạn không mở cuộc trò chuyện?

Đó chính là hướng tiếp cận của **Autonomous AI Agent** — một bước tiến đáng chú ý trong quá trình phát triển các hệ thống AI hiện đại. Một ví dụ tiêu biểu cho mô hình này là **Bots trong Kiro Crew**.

---

## 1. Từ Chatbot đến Autonomous AI Agent

Để hiểu rõ sự khác biệt, hãy so sánh hai cách làm việc giữa **Chatbot truyền thống** và **Autonomous AI Agent**:

| Tiêu chí | Chatbot truyền thống | Autonomous AI Agent |
| :--- | :--- | :--- |
| **Cách khởi tạo** | Người dùng gửi từng câu hỏi hoặc yêu cầu rời rạc | Người dùng xác định mục tiêu cần đạt được |
| **Cơ chế xử lý** | AI xử lý và trả về câu trả lời cho từng prompt | Agent phân tích và xây dựng kế hoạch thực hiện |
| **Khả năng hành động** | Chủ yếu phản hồi văn bản | Có thể sử dụng công cụ (tools) để thực hiện nhiệm vụ |
| **Tính chủ động** | Khi muốn làm việc mới, người dùng phải tiếp tục gửi prompt | Theo dõi tiến độ và tự tiếp tục xử lý theo cơ chế đã cấu hình |
| **Ngữ cảnh & bộ nhớ** | Giới hạn trong từng phiên làm việc riêng lẻ | Ghi nhớ thông tin để duy trì tính liên tục giữa các phiên |

Điểm khác biệt quan trọng không chỉ nằm ở khả năng trả lời thông minh hơn, mà ở việc AI chuyển từ mô hình **phản hồi theo yêu cầu** sang mô hình **thực hiện công việc hướng mục tiêu**.

![Kiến trúc Autonomous Agent](/images/3-BlogsPosted/3.1-Blog1/autonomous-agent-architecture.png)

---

## 2. Kiro Crew Bots là gì?

**Kiro Crew Bot** là một dạng **Persistent AI Agent** được thiết kế để duy trì mục tiêu và ngữ cảnh làm việc trong thời gian dài.

Thay vì chỉ tạo một cuộc hội thoại rồi kết thúc, mỗi Bot duy trì một môi trường làm việc riêng với **7 thành phần cốt lõi**:

* **Identity:** Danh tính, tên và cấu hình riêng của Bot.
* **Memory:** Lưu trữ thông tin và kinh nghiệm rút ra trong quá trình làm việc.
* **Workspace:** Không gian chứa các tài liệu và dữ liệu phục vụ công việc.
* **Goals:** Những mục tiêu dài hạn mà Bot cần hoàn thành.
* **Milestones:** Các cột mốc giúp chia nhỏ và theo dõi tiến độ.
* **Workers:** Các Agent con thực hiện những nhiệm vụ cụ thể được phân công.
* **Schedules:** Lịch trình thực hiện công việc định kỳ.

Nhờ các thành phần này, Bot không chỉ xử lý một yêu cầu đơn lẻ mà còn duy trì được một quy trình làm việc liên tục.

![Giao diện Kiro Crew Bots](/images/3-BlogsPosted/3.1-Blog1/kiro-crew-bots-ui.png)

---

## 3. Những cơ chế đáng chú ý của Kiro Crew Bots

### 3.1. Persistent Memory — Bộ nhớ dài hạn
Một trong những hạn chế lớn nhất khi làm việc với AI thông thường là phải cung cấp lại toàn bộ ngữ cảnh mỗi khi mở một phiên mới. **Kiro Crew** giải quyết vấn đề này bằng cơ chế **Persistent Memory**, cho phép Bot ghi nhớ:
* Thông tin tổng quan về dự án.
* Những quy tắc và hướng dẫn làm việc.
* Các quyết định kỹ thuật đã được thống nhất.
* Kinh nghiệm và thông tin hữu ích từ những lần thực hiện trước.

Nhờ đó, tính liên tục được duy trì xuyên suốt vòng đời công việc.

### 3.2. Goals & Milestones — Quản lý mục tiêu
Thay vì ra lệnh từng thao tác nhỏ, người dùng có thể giao cho Bot một mục tiêu dài hạn.

> **Ví dụ:** *"Mỗi tuần kiểm tra repository, tìm các lỗi tiềm ẩn, phân tích nguyên nhân và đề xuất phương án khắc phục."*

Từ mục tiêu này, Bot có thể tự lập kế hoạch, chia nhỏ thành các **milestones** và theo dõi tiến độ hoàn thành theo từng giai đoạn.

### 3.3. Heartbeat — Cơ chế hoạt động chủ động
**Heartbeat** cho phép Bot được kích hoạt định kỳ để rà soát trạng thái công việc và xác định những nhiệm vụ cần tiếp tục xử lý:
* Kiểm tra các nhiệm vụ còn tồn đọng.
* Theo dõi tiến độ các mục tiêu hiện hành.
* Xác định công việc tiếp theo cần thực hiện.
* Cập nhật tình trạng thực hiện.

Khác với mô hình thụ động chờ người dùng gửi prompt, Bot có thể **chủ động thức dậy** theo đúng chu kỳ đã cấu hình.

### 3.4. Worker Agents — Phân công công việc
Kiro Crew cho phép Bot chính điều phối nhiều **Worker Agents** chạy song song cho từng mảng chuyên biệt. Ví dụ, một Bot quản lý dự án có thể phân công:
* **Worker 1:** Phân tích Backend.
* **Worker 2:** Kiểm tra Frontend.
* **Worker 3:** Phân tích Database.
* **Worker 4:** Kiểm tra các vấn đề bảo mật.

Bot chính giữ vai trò điều phối, theo dõi và tổng hợp kết quả từ tất cả các Worker.

---

## 4. Ví dụ thực tế: Xây dựng AI DevOps Assistant

Hãy tưởng tượng bạn triển khai một ứng dụng trên **AWS** và muốn có một AI Agent hỗ trợ theo dõi vận hành hệ thống. Bạn có thể cấu hình một Bot với mục tiêu:

> *"Theo dõi tình trạng vận hành của hệ thống AWS, phân tích các lỗi phát sinh và gửi báo cáo hằng ngày."*

Bot có thể được tổ chức với các nhiệm vụ cụ thể:
* Theo dõi trạng thái **EC2**.
* Phân tích **CloudWatch Logs**.
* Kiểm tra lỗi phát sinh trong **CI/CD Pipeline**.
* Tổng hợp các vấn đề cần chú ý.
* Gửi báo cáo định kỳ qua **Telegram** hoặc **Slack**.

Khi được kết nối với các công cụ và dịch vụ phù hợp, Bot có thể trở thành một trợ lý đắc lực hỗ trợ vận hành hệ thống.

{{% notice warning %}}
**Lưu ý bảo mật:** Đây là mô hình ứng dụng đề xuất. Mọi thao tác trên AWS cần được cấu hình thông qua công cụ tích hợp và **IAM permissions** tối thiểu phù hợp (**Least Privilege**). Không nên mặc định cấp toàn quyền thực thi cho AI.
{{% /notice %}}

---

## 5. Liệu Autonomous AI Agent có thể hoạt động hoàn toàn độc lập?

Mặc dù có khả năng tự thực hiện nhiều công việc lặp lại, Autonomous AI Agent vẫn đối mặt với 5 thách thức quan trọng cần kiểm soát:
* **Security:** Kiểm soát chặt chẽ quyền truy cập vào hệ thống và dữ liệu.
* **Reliability:** Agent có thể đưa ra quyết định sai hoặc thực hiện hành động ngoài ý muốn.
* **Cost:** Các lần thực thi định kỳ (Heartbeat/Schedules) và nhiều Worker chạy song song có thể làm tăng chi phí AI inference.
* **Observability:** Cần theo dõi đầy đủ lịch sử hoạt động, kết quả và lỗi của Agent.
* **Human-in-the-loop:** Những hành động quan trọng hoặc có rủi ro cao vẫn cần sự kiểm tra và phê duyệt của con người.

Vì vậy, mục tiêu đúng đắn không phải là để AI tự do thực hiện mọi thứ, mà là xây dựng một hệ thống **có khả năng tự động hóa nhưng luôn nằm trong phạm vi kiểm soát**.

---

## 6. Tài liệu tham khảo (References)

* [Bài đăng gốc trên AWS Study Group Vietnam (Facebook Group, 09/12/2026)](https://www.facebook.com/groups/awsstudygroupfcj/posts/2365131297585162)
* [Kiro Crew – Trang giới thiệu chính thức](https://kiro.dev/crew/)
* [GitHub – kirodotdev/KiroCrew](https://github.com/kirodotdev/KiroCrew)
* [Kiro Crew Documentation](https://kiro.dev/docs/crew/)
* [Introducing bots in Kiro Crew (Kiro Blog)](https://kiro.dev/blog/crew-bots/)
