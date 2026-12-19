---
title: "Worklog Tuần 1"
date: 2026-10-01
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1:
* Tham gia buổi định hướng (Onboarding), nắm rõ quy chế, văn hóa làm việc và lộ trình 12 tuần của chương trình First Cloud AI Journey (FCAJ).
* Thiết lập môi trường làm việc cá nhân, tạo tài khoản AWS và cấu hình bảo mật nền tảng theo chuẩn AWS Well-Architected.
* Cài đặt, cấu hình và làm quen với AWS Management Console cũng như công cụ dòng lệnh AWS CLI v2.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 5 | - Gặp mặt Mentor và các thành viên trong chương trình FCAJ.<br>- Phổ biến mục tiêu thực tập, quy định bảo mật, nội quy đơn vị và kế hoạch làm việc 12 tuần.<br>- Đăng ký và kết nối các kênh liên lạc nội bộ (Slack, Discord, GitHub, AWS Study Group). | 01/10/2026 | 01/10/2026 | Sổ tay thực tập FCAJ |
| 6 | - Khởi tạo tài khoản AWS Free Tier / AWS Builder ID.<br>- Cấu hình bảo mật IAM cơ bản: kích hoạt Multi-Factor Authentication (MFA) cho tài khoản Root, tạo IAM Admin user phục vụ công việc hàng ngày theo nguyên tắc Least Privilege.<br>- Cài đặt và cấu hình AWS CLI v2 trên máy cục bộ (Access Key, Secret Key, default region `ap-southeast-1`).<br>- Thiết lập AWS CloudWatch Billing Alarm & AWS Budgets để giám sát chi phí tài nguyên. | 02/10/2026 | 02/10/2026 | <https://docs.aws.amazon.com/cli/latest/userguide/><br><https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 1:
* **Nhận thức & Quy trình:**
  * Hiểu rõ mục tiêu của chương trình thực tập First Cloud AI Journey và các cột mốc đánh giá trong 12 tuần.
  * Hoàn thiện các kênh trao đổi thông tin, thiết lập môi trường trao đổi kỹ thuật cùng mentor và các bạn thực tập sinh.
* **Bảo mật & Quản trị tài khoản AWS:**
  * Đăng ký thành công tài khoản AWS Free Tier.
  * Thiết lập cơ chế bảo mật nghiêm ngặt cho tài khoản Root với MFA phần mềm (Authenticator App), tuân thủ khuyến nghị không dùng Root account cho các tác vụ thường ngày.
  * Tạo IAM User có quyền AdministratorAccess, gắn MFA và tạo Access Key an toàn.
  * Cấu hình AWS Budgets với ngưỡng cảnh báo 0 USD / 1 USD để nhận email thông báo tức thì nếu phát sinh chi phí ngoài Free Tier.
* **Kỹ năng AWS CLI:**
  * Cài đặt thành công AWS CLI phiên bản 2 trên máy tính cá nhân.
  * Cấu hình `aws configure` chuẩn xác với region Singapore (`ap-southeast-1`) và định dạng đầu ra `json`.
  * Thực thi thành thạo các câu lệnh CLI kiểm tra tài khoản ban đầu:
    * `aws sts get-caller-identity` (xác thực danh tính người dùng hiện tại).
    * `aws ec2 describe-regions` (liệt kê danh sách các AWS Region khả dụng).
