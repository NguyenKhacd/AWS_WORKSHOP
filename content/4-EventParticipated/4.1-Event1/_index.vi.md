---
title: "Event 1"
date: 2026-09-26
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch “CMC Global Buildrathon Kickoff – Code the Future with CMC Global”

### Thông Tin Sự Kiện

- **Tên sự kiện:** CMC Global Buildrathon Kickoff – Code the Future with CMC Global (thuộc chương trình FCAJ Buildrathon 2026 - Season 01)
- **Thời gian:** 09:00 – 12:00, Thứ Bảy, ngày 26/09/2026
- **Địa điểm:** Tầng 26, Bitexco Financial Tower, 02 Hải Triều, Phường Sài Gòn (Quận 1 cũ), TP. Hồ Chí Minh
- **Vai trò:** Người tham dự (Thực tập sinh chương trình First Cloud AI Journey)

---

### Mục Đích Của Sự Kiện

- Khởi động hành trình xây dựng sản phẩm thực tế về Cloud & AI kéo dài 6 tháng thuộc **FCAJ Buildrathon 2026 - Season 01** (3 tháng đầu đào tạo nền tảng Cloud/AI và sinh hoạt chuyên môn tại AWS Office; 3 tháng sau triển khai dự án thực tế theo nhóm và đánh giá kiểm định).
- Chia sẻ kinh nghiệm thực chiến từ đội ngũ kỹ sư CMC Global về cách ứng dụng Generative AI vào bài toán vận hành nội bộ doanh nghiệp.
- Hướng dẫn quy trình thiết kế và triển khai một **AI Support Chatbot** hoàn chỉnh sử dụng mô hình **Claude**, từ khâu thiết lập ngữ cảnh (Context), bộ nhớ hội thoại (Memory), màng lọc phản hồi (Guardrails) đến phân quyền truy cập (RBAC).
- Kết nối sinh viên thực tập với các mentor, Tech Lead và cộng đồng kỹ sư Cloud/AI.

---

### Danh Sách Diễn Giả

- **Thiên Lữ** – Program Manager, First Cloud AI Journey (FCAJ)
- **Trường Bùi** – Tech Lead, CMC Global
- **Phóng Phạm** – Program Manager, First Cloud AI Journey (FCAJ)

---

### Nội Dung Nổi Bật

#### 1. Lộ trình FCAJ Buildrathon 2026 & Định hướng sản phẩm thực tế
- **Giai đoạn 1 (3 tháng đầu):** Tập trung xây dựng nền tảng vững chắc về AWS Cloud, kiến trúc hệ thống và AI/GenAI; tham gia các buổi chia sẻ kỹ thuật, mentoring và kết nối trực tiếp tại văn phòng AWS (Bitexco).
- **Giai đoạn 2 (3 tháng sau):** Thành lập nhóm dự án để giải quyết các bài toán thực tế từ doanh nghiệp, hoàn thiện sản phẩm đầu cuối (End-to-End Product) và bảo vệ trước hội đồng kiểm định kỹ thuật.

#### 2. Bài toán thực tế: AI Chatbot hỗ trợ tiếp nhận & xử lý sự cố nội bộ
- **Vấn đề doanh nghiệp gặp phải:** Các phòng ban (Kinh doanh, Vận hành, CSKH, Kế toán...) thường xuyên gửi báo lỗi hệ thống hoặc yêu cầu hỗ trợ kỹ thuật qua nhiều kênh với mô tả thiếu cấu trúc, gây quá tải cho đội ngũ Support và mất nhiều thời gian để Developer tái hiện lỗi.
- **Giải pháp từ team kỹ thuật CMC Global:** Xây dựng một **AI Support Chatbot** đóng vai trò tuyến đầu thông minh:
  - Tiếp nhận báo lỗi tự nhiên từ nhân viên các phòng ban.
  - Chủ động hỏi thêm thông tin còn thiếu (màn hình lỗi, thời gian xảy ra, log hoặc ảnh chụp).
  - Tự động phân tích nguyên nhân sơ bộ, phân loại mức độ ưu tiên (Severity/Priority) và **soạn sẵn Case/Ticket chuẩn kỹ thuật** (Steps to Reproduce, Expected vs Actual Result, Suggested Component) chuyển thẳng cho đội ngũ Developer xử lý.

#### 3. Kiến trúc & Các bước triển khai Chatbot với Claude
Diễn giả **Trường Bùi** đã phân tích chi tiết các thành phần cốt lõi để đưa một con chatbot từ bản thử nghiệm (PoC) lên môi trường vận hành thực tế:

- **Bước 1 – Thiết lập môi trường & Ngữ cảnh (Context Setup):**
  - Thiết kế **System Prompt** rõ ràng, quy định vai trò của AI (IT Support Assistant), giọng văn chuyên nghiệp và định dạng đầu ra có cấu trúc (JSON/Markdown template cho dev case).
  - Kết hợp kỹ thuật **RAG (Retrieval-Augmented Generation)** hoặc nạp tài liệu kiến thức nội bộ (SOP, tài liệu API, danh mục lỗi thường gặp) vào ngữ cảnh để Claude trả lời chính xác theo nghiệp vụ công ty thay vì suy đoán.
- **Bước 2 – Quản lý Bộ nhớ hội thoại (Memory Management):**
  - **Short-term Memory:** Lưu trữ lịch sử tin nhắn trong phiên làm việc hiện tại (sliding window hoặc tóm tắt hội thoại) để chatbot hiểu được ngữ cảnh nối tiếp khi nhân viên bổ sung thông tin lỗi.
  - **Long-term Memory:** Lưu trữ thông tin định danh người dùng, phòng ban hoặc các sự cố lặp lại theo thời gian nhằm cá nhân hóa trải nghiệm hỗ trợ và giảm thao tác nhập lại.
- **Bước 3 – Màng lọc phản hồi & Kiểm soát an toàn (Response Filtering & Guardrails):**
  - Thiết lập lớp kiểm duyệt đầu vào/đầu ra để ngăn chặn rò rỉ dữ liệu nhạy cảm (PII, thông tin tài khoản, API key nội bộ).
  - Hạn chế hiện tượng **Hallucination (ảo giác AI)** bằng cơ chế ràng buộc trích dẫn nguồn tài liệu nội bộ và từ chối trả lời các câu hỏi ngoài phạm vi công việc.
- **Bước 4 – Phân quyền truy cập (Authorization & RBAC):**
  - Tích hợp xác thực danh tính nhân viên theo phòng ban/vai trò (Role-Based Access Control).
  - Chỉ cho phép truy xuất dữ liệu hoặc tạo ticket thuộc đúng phân hệ và mức độ bảo mật mà người dùng được cấp quyền; tách biệt quyền của nhân viên thường, Support Lead và Developer.

---

### Những Gì Học Được

#### Tư Duy Triển Khai Sản Phẩm AI Thực Tế
- **AI không chỉ là gọi API LLM:** Một hệ thống AI Chatbot dùng được trong doanh nghiệp đòi hỏi phải đầu tư bài bản vào ngữ cảnh (Context), bộ nhớ (Memory), kiểm soát đầu ra (Guardrails) và bảo mật phân quyền (RBAC).
- **Chuẩn hóa quy trình đầu vào:** Dùng AI để chuyển đổi ngôn ngữ tự nhiên của người dùng phi kỹ thuật thành ticket chuẩn cho lập trình viên là một ứng dụng mang lại ROI rất rõ ràng.

#### Kiến Thức Kỹ Thuật Chuyên Sâu
- Hiểu rõ cách thiết kế pipeline xử lý hội thoại với **Claude** theo hướng chuẩn hóa đầu ra (Structured Output) phục vụ tích hợp với hệ thống quản lý task/ticket.
- Phân biệt được vai trò của **Context Window**, **Short-term / Long-term Memory** và cách tối ưu lượng token truyền vào để vừa giữ được mạch hội thoại vừa tiết kiệm chi phí.
- Nắm được nguyên tắc xây dựng **Guardrails** và **RBAC** khi triển khai trợ lý ảo nội bộ.

---

### Ứng Dụng Vào Công Việc & Đề Tài Thực Tập

- **Áp dụng vào đề tài thực tập (*Hệ thống phân tích phản hồi khách hàng tự động đa kênh*):**
  - Tham khảo mô hình chuẩn hóa case/ticket tự động từ sự kiện để thiết kế luồng phân loại mức độ khẩn cấp (`HIGH` / `NEGATIVE`) và tóm tắt nguyên nhân phản hồi bằng LLM (Amazon Bedrock / Claude).
  - Áp dụng tư duy **Guardrails & Filtering** để lọc nội dung đầu vào và đảm bảo dữ liệu đầu ra từ AI luôn đúng schema JSON trước khi lưu vào Amazon DynamoDB hoặc kích hoạt cảnh báo qua EventBridge.
- **Định hướng lộ trình 6 tháng:** Lập kế hoạch học tập chi tiết cho 3 tháng nền tảng AWS & GenAI để sẵn sàng bước vào giai đoạn xây dựng sản phẩm nhóm ở chặng tiếp theo.

---

### Trải Nghiệm Trong Event

Buổi Kickoff không chỉ đánh dấu cột mốc mở đầu cho hành trình **FCAJ Buildrathon 2026** mà còn mang lại rất nhiều góc nhìn thực tế về công việc của một kỹ sư Cloud/AI trong doanh nghiệp:

- **Không khí cởi mở & truyền cảm hứng:** Các Program Manager (anh Thiên Lữ, anh Phóng Phạm) đã chia sẻ rất rõ ràng kỳ vọng, lộ trình 6 tháng và cách tận dụng tối đa nguồn lực tại văn phòng AWS Bitexco.
- **Chia sẻ kỹ thuật sát thực tế:** Phần trình bày của anh Trường Bùi (CMC Global) giúp mình thoát khỏi góc nhìn "chỉ prompt thử trên web" để hiểu một AI Chatbot nội bộ thực sự cần những lớp bảo vệ và hạ tầng gì phía sau.
- **Kết nối cộng đồng:** Có cơ hội làm quen với các bạn thực tập sinh cùng khóa, trao đổi định hướng đề tài và lắng nghe kinh nghiệm chuẩn bị cho vòng đánh giá sản phẩm cuối kỳ.

#### Một số hình ảnh khi tham gia sự kiện


> Tổng thể, **CMC Global Buildrathon Kickoff** là bước đệm quan trọng giúp mình nắm rõ lộ trình 6 tháng của FCAJ Buildrathon 2026, đồng thời tích lũy thêm kiến thức thực chiến về kiến trúc AI Chatbot với Claude để áp dụng trực tiếp vào dự án thực tập.
