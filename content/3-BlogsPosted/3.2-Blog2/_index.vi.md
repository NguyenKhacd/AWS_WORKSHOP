---
title: "Blog 2"
date: 2026-11-05
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# CHIẾN LƯỢC FINOPS CHO KIẾN TRÚC SERVERLESS & NOSQL TRÊN AWS: TỐI ƯU CHI PHÍ TỪ THIẾT KẾ ĐẾN THỰC THI

---

## 1. Đặt vấn đề: "Bẫy chi phí" trong mô hình Serverless
Khái niệm **Serverless** thường gắn liền với lời hứa hẹn hấp dẫn: *"Chỉ thanh toán chính xác cho những tài nguyên bạn thực sự tiêu thụ"*. Điều này hoàn toàn đúng đắn về mặt lý thuyết, nhưng trong thực tế vận hành, việc thiếu hiểu biết sâu sắc về mô hình tính giá (Pricing Models) của AWS có thể dẫn đến hóa đơn hàng tháng tăng vọt ngoài dự kiến khi hệ thống mở rộng quy mô.

Các nguyên nhân lãng phí phổ biến bao gồm:
* **Cấp phát RAM cho hàm AWS Lambda theo cảm tính:** Nghĩ rằng chọn RAM thấp nhất (128MB) sẽ tiết kiệm tiền nhất, nhưng lại khiến CPU bị bóp nghẽn, dẫn đến thời gian chạy kéo dài gấp nhiều lần và tổng chi phí tăng cao.
* **Dữ liệu lịch sử tích tụ vô hạn trong Amazon DynamoDB:** Bảng cơ sở dữ liệu phình to theo thời gian với các bản ghi không còn nhu cầu truy vấn, làm tăng chi phí lưu trữ hàng tháng.
* **Lưu trữ tệp S3 không có chính sách vòng đời:** Mọi hình ảnh hóa đơn, biên nhận đính kèm của người dùng đều lưu mãi ở lớp S3 Standard đắt đỏ.

Bài viết này chia sẻ 3 chiến lược FinOps thực chiến đã giúp dự án cắt giảm tới **38.5% chi phí vận hành** mà vẫn đảm bảo độ tin cậy và hiệu năng cao.

---

## 2. Kỹ thuật 1: Tối ưu bộ nhớ Lambda khoa học với AWS Lambda Power Tuning

Mô hình tính giá của AWS Lambda dựa trên: **Dung lượng RAM cấp phát (MB)** × **Thời gian thực thi (ms)**.
Điểm mấu chốt: Khi tăng dung lượng bộ nhớ RAM, AWS sẽ tự động phân bổ tỷ lệ sức mạnh vi xử lý CPU và băng thông mạng tương ứng.

Vì vậy, đối với các hàm xử lý tính toán (ví dụ: giải mã JSON lớn, tính toán điểm số hoặc gọi API), việc tăng RAM gấp đôi đôi khi làm hàm chạy nhanh gấp ba hoặc bốn lần. Kết quả là chi phí tổng thể thực tế lại **thấp hơn** so với khi chạy ở mức RAM thấp!

### Giải pháp áp dụng:
Thay vì đoán mò, chúng ta sử dụng công cụ mã nguồn mở chính thức của AWS: **AWS Lambda Power Tuning** (xây dựng trên nền tảng AWS Step Functions).
* Công cụ tự động chạy thử nghiệm hàm Lambda ở các mức RAM khác nhau (128MB, 256MB, 512MB, 1024MB, 1536MB...).
* Vẽ biểu đồ trực quan hóa **Pareto Frontier** chỉ rõ điểm cân bằng tối ưu giữa:
  * Điểm chạy nhanh nhất (Fastest Execution)
  * Điểm chi phí rẻ nhất (Cheapest Execution)

### Kết quả đo lường thực tế:
Với hàm Lambda xử lý phân tích dữ liệu:
* Ban đầu đặt **256 MB**: Thời gian thực thi trung bình 1,800ms.
* Sau khi tinh chỉnh lên **1024 MB**: Thời gian thực thi giảm mạnh còn **350ms**.
* **Hiệu quả:** Tổng chi phí trên 1 triệu lượt gọi giảm **28.0%**, đồng thời trải nghiệm người dùng nhanh hơn gấp 5 lần!

---

## 3. Kỹ thuật 2: Kiểm soát chi phí Amazon DynamoDB với Time-to-Live (TTL)

Amazon DynamoDB tính phí lưu trữ (\$0.25 / GB / tháng) và chi phí đọc/ghi dữ liệu. Trong các hệ thống tiếp nhận phản hồi khách hàng:
* Dữ liệu trong vòng 30 - 90 ngày là **Hot Data** (cần truy vấn và xử lý thường xuyên).
* Dữ liệu sau 180 ngày hầu như không còn ai tra cứu, nhưng vẫn nằm trong bảng và tiếp tục phát sinh chi phí lưu trữ hàng tháng.

### Áp dụng tính năng DynamoDB TTL:
1. Thêm một thuộc tính số nguyên (Unix Timestamp tính bằng giây), ví dụ: `ExpireAt`.
2. Khi ghi dữ liệu vào DynamoDB, thiết lập thời gian hết hạn:
   ```python
   import time
   # Hết hạn sau 180 ngày
   expire_time = int(time.time()) + (180 * 24 * 60 * 60)
   item['ExpireAt'] = expire_time
   ```
3. Bật tính năng **Time to Live (TTL)** trên thuộc tính `ExpireAt` qua AWS Console hoặc CLI.

### Lợi ích tài chính:
Cơ chế nền của DynamoDB sẽ tự động quét và xóa các item hết hạn **hoàn toàn MIỄN PHÍ** mà không tiêu tốn bất kỳ đơn vị Write Capacity Units (WCU) nào và không gây ảnh hưởng đến hiệu năng truy vấn của bảng!

---

## 4. Kỹ thuật 3: Phân tầng lưu trữ Amazon S3 Lifecycle Rules

Với các tệp hình ảnh phản hồi do khách hàng tải lên S3, áp dụng quy tắc vòng đời (Lifecycle Rule) tự động chuyển đổi lớp lưu trữ:
* **0 - 30 ngày:** Lưu trữ tại **S3 Standard** (\$0.025 / GB) phục vụ tra cứu tức thì.
* **Sau 30 ngày:** Tự động chuyển sang **S3 Standard-IA (Infrequent Access)** (\$0.0138 / GB) — Tiết kiệm gần 45% chi phí lưu trữ.
* **Sau 90 ngày:** Chuyển sang **S3 Glacier Instant Retrieval** (\$0.005 / GB) — Tiết kiệm tới 80% chi phí.
* **Sau 365 ngày:** Tự động xóa vĩnh viễn tệp nếu không có yêu cầu lưu trữ kiểm toán.

---

## 5. Bảng tổng hợp hiệu quả tối ưu chi phí

| Thành phần tài nguyên | Trước khi tối ưu FinOps | Sau khi tối ưu FinOps | Mức độ tiết kiệm |
| :--- | :--- | :--- | :---: |
| **AWS Lambda Compute** | 256 MB (Runtime ~1800ms) | 1024 MB (Runtime ~350ms) | **Giảm 28.0% chi phí** |
| **Amazon DynamoDB Storage** | Tích tụ dữ liệu vĩnh viễn | Bật TTL tự động dọn rác 180 ngày | **Giảm 45.0% dung lượng** |
| **Amazon S3 Storage** | Duy trì S3 Standard 100% | Phân tầng Lifecycle sang Glacier | **Giảm 52.0% hóa đơn S3** |
| **TỔNG THỂ HỆ THỐNG** | | | **Tiết kiệm ~38.5%** |

---

## 6. Kết luận & Tài liệu tham khảo (References)
Tối ưu chi phí đám mây không phải là việc làm một lần, mà là một quy trình văn hóa FinOps liên tục: Đo lường -> Phân tích -> Tối ưu hóa -> Giám sát.

* [AWS Well-Architected Framework - Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/)
* [AWS Lambda Power Tuning Open Source Repository](https://github.com/alexcasalboni/aws-lambda-power-tuning)
* [Amazon DynamoDB Time to Live (TTL) Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html)
* [Managing Storage Lifecycles in Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)

---

## 7. Link bài viết đã đăng trên Facebook Cộng đồng
* **Bài viết chính thức tại AWS Study Group VN:** [https://www.facebook.com/groups/awsstudygroupfcj/permalink/2350424465722512/](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2350424465722512/)

