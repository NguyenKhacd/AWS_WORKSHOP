---
title: "Event 2"
date: 2026-12-05
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch “AWS re:Invent Watch and Build Party & Tổng quan Kỷ nguyên AI SDLC với Kiro”

### Thông Tin Sự Kiện

- **Tên sự kiện:** AWS re:Invent Watch and Build Party & Tổng quan Kỷ nguyên AI SDLC với Kiro
- **Thời gian:** 09:00 – 12:00, Thứ Bảy, ngày 05/12/2026
- **Địa điểm:** Tầng 26, Bitexco Financial Tower, 02 Hải Triều, Phường Sài Gòn (Quận 1 cũ), TP. Hồ Chí Minh
- **Vai trò:** Người tham dự & Builder (Mini Hackathon)

---

### Mục Đích Của Sự Kiện

- Cập nhật xu hướng công nghệ mới nhất từ **AWS re:Invent 2026**, trọng tâm là sự chuyển dịch từ quy trình phát triển phần mềm truyền thống sang **AI SDLC (AI Software Development Life Cycle)**.
- Giới thiệu chuyên sâu về công cụ **Kiro** (gồm **Kiro CLI** và **Kiro Bot**) cùng kiến trúc điều phối **Model Harness (HIS)** giúp tối ưu quy trình lập trình, quản lý ngữ cảnh và chuyển đổi linh hoạt giữa nhiều mô hình AI.
- Tổ chức **Mini Hackathon** thực hành xây dựng ứng dụng Full-stack hoàn chỉnh và triển khai trên AWS Free Tier trong điều kiện giới hạn tài nguyên (**50 credit miễn phí**).
- Tạo sân chơi kết nối, giao lưu và thực hành đóng gói sản phẩm chuẩn chỉnh (GitHub Repository + IaC + bài chia sẻ cộng đồng trên LinkedIn / AWS Builder Center).

---

### Danh Sách Diễn Giả

- **Tịnh** – AWS Community Builder
- **Đại diện Ban Tổ Chức AWS Study Group** – Điều phối & Hướng dẫn Mini Hackathon

---

### Nội Dung Nổi Bật

#### 1. Từ SDLC Truyền thống đến Kỷ nguyên AI SDLC
- **Hạn chế của SDLC truyền thống:** Chuỗi quy trình nối tiếp từ *Planning → Requirement Analysis → Design → Implementation → Testing → Deployment → Maintenance* thường kéo dài nhiều tháng đến cả năm và tiêu tốn nguồn lực nhân sự lớn.
- **Chu trình AI SDLC của AWS:** Con người đóng vai trò định hướng yêu cầu và phê duyệt (**Approve**), trong khi AI chủ động đề xuất kế hoạch (**Plan/Task**) và thực thi (**Code/Deploy**) theo vòng lặp liên tục, giúp rút ngắn đáng kể thời gian từ ý tưởng đến sản phẩm.

#### 2. Bản chất của Kiro & Khái niệm Harness (HIS)
- Một mô hình AI đơn lẻ (Claude, ChatGPT, Amazon Models...) giống như "bộ não", cần có lớp vỏ công cụ xung quanh để thao tác với tệp tin, terminal và dịch vụ bên ngoài.
- **Harness (HIS):** Là không gian và hệ thống điều phối bao quanh mô hình AI. Kiro đóng vai trò như một lớp khung định tuyến (ring/router), cho phép người dùng giữ nguyên luồng làm việc và ngữ cảnh liên tục ngay cả khi đổi công cụ/mô hình thực thi ở tầng dưới (ví dụ chuyển sang Claude Code, Fable, hoặc Open Code chạy local khi hết credit) mà **không phải thiết lập lại prompt từ đầu**.

#### 3. Giải pháp Kiro Bot cho bài toán Context Window
So với các phiên chat AI thông thường dễ bị nén ngữ cảnh (~70% context window) gây mất thông tin hoặc tốn token đọc lại, **Kiro Bot** hoạt động như một *Trợ lý Kỹ thuật số Cá nhân (PDA)* / *Project Manager*:
- **Tách Sub-session độc lập:** Tự động giao các tác vụ phụ (như tra cứu web, đọc tài liệu) cho các sub-session riêng biệt rồi tổng hợp kết quả về luồng chính, giữ ngữ cảnh chính luôn sạch và tiết kiệm token.
- **Memory & Lesson Learned:** Ghi nhớ bài học kinh nghiệm qua từng dự án với độ tin cậy (*confidence score*) tăng dần từ `0%` lên `100%`, giúp AI ngày càng chính xác hơn ở các lần xây dựng sau.

#### 4. Hướng dẫn Thực hành Kiro & Tích hợp MCP
- **Khởi động & Nhận tài nguyên:** Cài đặt Kiro CLI, chạy lệnh `kiro` trên terminal và đăng nhập qua Gmail (Google) để nhận **50 free credit**.
- **Workspace & Chế độ làm việc (Modes):** Chọn thư mục dự án để giới hạn phạm vi ngữ cảnh của AI, kết hợp linh hoạt giữa 3 chế độ:
  - **Normal:** Tương tác tiêu chuẩn theo từng bước.
  - **Read Only:** Chế độ chỉ đọc, an toàn khi kiểm tra hoặc rà soát mã nguồn.
  - **YOLO:** Cho phép AI tự động thực thi code và lệnh nhanh chóng để tăng tốc prototyping.
- **Tích hợp MCP (Model Context Protocol):** Kết nối trực tiếp với công cụ bên thứ ba như **Figma** chỉ bằng câu lệnh ngôn ngữ tự nhiên (ví dụ: *"Hãy kết nối MCP với Figma để đọc thiết kế"*), Kiro sẽ tự động hướng dẫn và thiết lập kết nối.

#### 5. Thử thách Mini Hackathon Giới hạn Tài nguyên
- **Bài toán:** Hoàn thiện ứng dụng Full-stack (Front-end, Back-end, API cơ bản và deploy lên **AWS Free Tier**) chỉ với **50 credit** của Kiro.
- **2 Artifacts bắt buộc khi nộp bài:**
  1. **GitHub Repository:** Đầy đủ mã nguồn Front-end, Back-end, mã nguồn hạ tầng (**IaC**), tích hợp các file Markdown/Skills hướng dẫn từ sự kiện và đặt tên repo đúng chuẩn dự án.
  2. **Bài viết truyền thông (LinkedIn / AWS Builder Center):** Giới thiệu súc tích về sản phẩm, kèm ảnh đội thi hoặc sơ đồ kiến trúc hệ thống và hashtag `#AWSreinvent2026watchandbuildpartyHồChíMinhCity`.
- **Chấm điểm & Hoạt động tương tác:** BTC đánh giá chuyên sâu dựa trên commit cuối cùng trong ngày và tổ chức trò chơi **Đua vịt (Duck Race)** trao quà trực tiếp cho các đội hoàn thành form nộp bài.

---

### Những Gì Học Được

#### Tư Duy Làm Sản Phẩm AI Trong Điều Kiện Giới Hạn
- **Chiến lược sử dụng tài nguyên:** Như chia sẻ từ BTC AWS Study Group, bài toán thực tế không phải là có bao nhiêu credit, mà là biết cách lựa chọn mô hình, tách tác vụ hợp lý để vừa tiết kiệm chi phí vừa đảm bảo chất lượng sản phẩm cuối cùng.
- **Vai trò điều phối của kỹ sư:** Khi làm việc với AI SDLC, kỹ sư phần mềm cần chuyển từ việc gõ từng dòng code sang tư duy kiến trúc, chia nhỏ task, viết tiêu chuẩn rõ ràng và kiểm soát chất lượng đầu ra của AI.

#### Kỹ Thuật Điều Phối AI & Phát Triển Phần Mềm
- Nắm vững cách hoạt động của **Model Harness** và kỹ thuật tách **sub-session** để tránh suy giảm chất lượng khi ngữ cảnh dự án phình to.
- Hiểu cách tận dụng **MCP (Model Context Protocol)** để kết nối AI trực tiếp vào quy trình thiết kế – lập trình (từ Figma sang code và IaC).
- Rèn luyện thói quen lưu trữ **Lesson Learned** và chuẩn hóa tài liệu Markdown/Skills trong repository để tái sử dụng cho các dự án kế tiếp.

---

### Ứng Dụng Vào Công Việc & Đề Tài Thực Tập

- **Tăng tốc quy trình phát triển dự án thực tập (*Hệ thống phân tích phản hồi khách hàng tự động đa kênh*):**
  - Áp dụng tư duy **AI SDLC** (Human Approve → AI Execute) để đẩy nhanh việc hoàn thiện tài liệu kỹ thuật, viết test và tối ưu mã nguồn IaC (Terraform/CDK) triển khai trên AWS.
  - Quản lý chặt chẽ phạm vi **Workspace** và sử dụng chế độ **Read Only** khi kiểm tra bảo mật/cấu hình IAM trước khi áp dụng thay đổi lên hạ tầng thật.
- **Tối ưu chi phí LLM & Context:** Áp dụng nguyên tắc tách tác vụ nhỏ khi tương tác với các trợ lý lập trình AI nhằm giữ ngữ cảnh tinh gọn và giảm tiêu hao token/credit.

---

### Trải Nghiệm Trong Event

Sự kiện **AWS re:Invent Watch and Build Party** mang đến một buổi sáng thứ Bảy đầy năng lượng tại văn phòng AWS Bitexco với sự kết hợp nhịp nhàng giữa phần chia sẻ lý thuyết mới mẻ và thực hành Mini Hackathon căng thẳng nhưng thú vị:

- **Góc nhìn mới mẻ từ diễn giả:** Những ví dụ so sánh của anh **Tịnh (AWS Community Builder)**—ví Kiro Bot như một *Project Manager* điều phối các session nhân viên và khả năng tích lũy *Lesson Learned* từ `0%` lên `100%`—giúp mình hiểu rất nhanh bản chất của AI Agentic workflow.
- **Trải nghiệm chạy đua với 50 credit:** Tự tay khởi tạo Kiro CLI, cân nhắc từng bước chuyển chế độ *Normal / Read Only / YOLO*, đóng gói repo GitHub kèm IaC và viết bài chia sẻ trong thời gian giới hạn giúp mình rèn luyện phản xạ làm sản phẩm thực tế rất tốt.
- **Không khí gắn kết:** Khoảnh khắc cả hội trường cùng hào hứng theo dõi trò chơi **Đua vịt (Duck Race)** cuối giờ sau khi chốt commit nộp bài đã tạo nên một kỷ niệm rất đáng nhớ cùng cộng đồng AWS Study Group.

#### Một số hình ảnh khi tham gia sự kiện
![Hình ảnh tham gia Event 2](/images/4-EventParticipated/4.2-Event2/image-1.png)

> Tổng thể, **AWS re:Invent Watch and Build Party** không chỉ giúp mình tiếp cận sớm với **AI SDLC** và **Kiro**, mà còn rèn luyện tư duy tối ưu tài nguyên và tốc độ đóng gói sản phẩm Cloud/AI hoàn chỉnh.
