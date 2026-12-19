---
title: "Worklog Tuần 2"
date: 2026-10-05
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:
* Nắm vững kiến trúc và nguyên lý hoạt động của dịch vụ điện toán đám mây Amazon Elastic Compute Cloud (EC2).
* Quản lý lưu trữ khối với Amazon Elastic Block Store (EBS), bao gồm phân loại volume, gắn/tháo volume và cơ chế snapshot sao lưu dữ liệu.
* Hiểu sâu về quản lý danh tính và phân quyền với AWS IAM (Roles, Policies, Instance Profiles), đồng thời làm chủ các phương thức kết nối máy chủ an toàn (SSH, AWS Systems Manager Session Manager).

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu tổng quan về dịch vụ Amazon EC2, vòng đời của một instance (running, stopping, terminated).<br>- Phân biệt các họ EC2 Instance Types (General Purpose, Compute/Memory/Storage Optimized) và các mô hình chi phí (On-Demand, Spot, Reserved Instances).<br>- Nghiên cứu về Amazon Machine Images (AMI): Public AMIs, Custom AMIs, AWS Marketplace. | 05/10/2026 | 05/10/2026 | <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/> |
| 3 | - Tìm hiểu dịch vụ lưu trữ khối Amazon EBS: So sánh các loại volume (gp3, gp2, io2, st1, sc1).<br>- **Thực hành:** Khởi tạo EC2 instance chạy Amazon Linux 2023, tạo và gắn thêm EBS Volume phụ (gp3).<br>- Thực hiện định dạng file system (`mkfs.xfs`) và mount volume vào thư mục hệ thống.<br>- Tạo EBS Snapshot sao lưu và thực hành khôi phục volume mới từ snapshot. | 06/10/2026 | 06/10/2026 | <https://docs.aws.amazon.com/ebs/latest/userguide/> |
| 4 | - Tìm hiểu cơ chế xác thực và bảo mật máy chủ: EC2 Key Pairs và Security Groups (Stateful firewall).<br>- Thực hành kết nối EC2 qua giao thức SSH.<br>- Cấu hình và trải nghiệm kết nối thông qua AWS Systems Manager (SSM) Session Manager (không cần mở cổng SSH 22, không cần Public IP). | 07/10/2026 | 07/10/2026 | <https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html> |
| 5 | - Nghiên cứu sâu về AWS IAM: Phân biệt User, Group, Role và Policy.<br>- Tìm hiểu cơ chế IAM Role gán cho EC2 Instance Profile.<br>- **Thực hành:** Tạo IAM Role cấp quyền truy cập S3 (`AmazonS3ReadOnlyAccess`), gán vào EC2 instance và kiểm tra truy cập dữ liệu S3 thông qua CLI trong EC2 mà không cần cấu hình Access Key. | 08/10/2026 | 08/10/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/> |
| 6 | - **Thực hành:** Triển khai một Web Server đơn giản (Nginx) bằng EC2 User Data script tự động khi khởi chạy.<br>- Tìm hiểu và gán Elastic IP (EIP) cho EC2 instance để duy trì địa chỉ IP tĩnh.<br>- Kiểm tra hoạt động của website qua trình duyệt, sau đó tiến hành dọn dẹp (terminate instance, release EIP) để tránh phát sinh chi phí. | 09/10/2026 | 09/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 2:
* **Quản trị tính toán Amazon EC2:**
  * Hiểu rõ cách lựa chọn kích thước và dòng instance phù hợp với từng bài toán kỹ thuật (đặc biệt là t2/t3.micro trong gói Free Tier).
  * Thành thạo quy trình khởi tạo EC2 qua cả Console và AWS CLI.
  * Tự động hóa quá trình cấu hình ban đầu máy chủ thông qua User Data scripts (cài đặt Nginx, thiết lập trang index tự động).
* **Quản lý lưu trữ Amazon EBS:**
  * Nắm vững kiến trúc tách rời giữa Compute và Storage của EC2 & EBS.
  * Tự tay phân vùng, định dạng ổ đĩa và mount EBS volume thành công trên Linux CLI.
  * Nắm chắc cơ chế tạo snapshot gia tăng (incremental snapshot) và cách phục hồi dữ liệu khi xảy ra sự cố.
* **Bảo mật & Kết nối hạ tầng:**
  * Phân biệt rành mạch sự khác nhau giữa Security Groups (stateful) và tường lửa thông thường.
  * Làm chủ phương pháp truy cập an toàn hiện đại qua AWS Systems Manager Session Manager, loại bỏ hoàn toàn rủi ro lộ port 22 ra internet.
  * Triển khai xuất sắc giải pháp bảo mật với IAM Instance Profile, tuân thủ nguyên tắc không lưu trữ cứng (no hardcoded) credentials trên máy chủ.
