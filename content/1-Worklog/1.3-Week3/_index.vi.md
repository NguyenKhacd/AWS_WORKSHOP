---
title: "Worklog Tuần 3"
date: 2026-10-12
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:
* Nắm vững kiến thức nền tảng về mạng trên điện toán đám mây với dịch vụ Amazon Virtual Private Cloud (VPC).
* Tự tay thiết kế và xây dựng kiến trúc mạng tùy chỉnh (Custom VPC) phân tách Public Subnet và Private Subnet chuẩn mô hình bảo mật nhiều tầng.
* Cấu hình các thành phần định tuyến và bảo mật mạng: Internet Gateway (IGW), Route Tables, NAT Gateway, Bastion Host, Security Groups và Network ACLs.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu tổng quan về Amazon VPC: Khái niệm dải địa chỉ mạng IPv4 CIDR, Subnetting, phân chia Availability Zones (Multi-AZ).<br>- Phân tích mô hình mạng chuẩn trên AWS: Sự khác biệt và trường hợp sử dụng của Public Subnet và Private Subnet trong kiến trúc 2-tier / 3-tier. | 12/10/2026 | 12/10/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/> |
| 3 | - Tìm hiểu cơ chế định tuyến với Route Tables và Internet Gateway (IGW).<br>- **Thực hành:** Tự tay tạo một Custom VPC (dải CIDR `10.0.0.0/16`) với 2 Availability Zones (`ap-southeast-1a` và `ap-southeast-1b`).<br>- Khởi tạo 2 Public Subnets và 2 Private Subnets tương ứng.<br>- Tạo Internet Gateway, đính kèm (attach) vào VPC và cấu hình Route Table công khai điều hướng traffic `0.0.0.0/0` qua IGW. | 13/10/2026 | 13/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu cơ chế hoạt động của NAT Gateway: Cho phép tài nguyên trong Private Subnet truy cập ra Internet để cập nhật phần mềm nhưng chặn chiều ngược lại.<br>- Phân biệt chi phí và tính khả dụng cao (HA) của NAT Gateway.<br>- **Thực hành:** Khởi tạo NAT Gateway đặt tại Public Subnet (gán Elastic IP), cấu hình Route Table riêng của Private Subnet trỏ default route (`0.0.0.0/0`) tới NAT Gateway. | 14/10/2026 | 14/10/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html> |
| 5 | - So sánh hai lớp tường lửa bảo vệ mạng trên AWS: Security Groups (Stateful, cấp độ instance/ENI) và Network ACLs - NACL (Stateless, cấp độ subnet).<br>- **Thực hành:** Xây dựng mô hình Bastion Host (Jump Server) tại Public Subnet.<br>- Khởi tạo một EC2 instance hoàn toàn không có Public IP trong Private Subnet.<br>- Thực hiện SSH nhảy (jump) an toàn từ máy cá nhân -> Bastion Host -> Private EC2; kiểm tra Private EC2 có thể tải package internet qua NAT Gateway. | 15/10/2026 | 15/10/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Security.html> |
| 6 | - Kiểm tra toàn diện kết nối mạng, xử lý các sự cố định tuyến (troubleshooting routing & security rules).<br>- Tìm hiểu tổng quan về các giải pháp mở rộng mạng nâng cao: VPC Peering và VPC Endpoints.<br>- Dọn dẹp tài nguyên (xóa NAT Gateway, giải phóng EIP, terminate EC2 instances, xóa VPC) để tránh phát sinh chi phí. | 16/10/2026 | 16/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 3:
* **Thiết kế hạ tầng mạng đám mây:**
  * Hiểu sâu sắc cách phân đoạn địa chỉ IP theo chuẩn CIDR và nguyên tắc phân chia mạng con (Subnetting) trên nền tảng AWS.
  * Tự tay xây dựng thành công hạ tầng mạng Custom Multi-AZ VPC độc lập, bảo đảm tính sẵn sàng cao và an toàn thông tin.
* **Cơ chế định tuyến & Truy cập Internet an toàn:**
  * Nắm vững nguyên lý hoạt động của Internet Gateway và NAT Gateway.
  * Thiết lập thành công bảng định tuyến phân lập (Public Route Table vs Private Route Table), đảm bảo máy chủ trong mạng nội bộ chỉ kết nối ra ngoài khi cần thiết mà không bị rò rỉ địa chỉ IP ra internet.
* **An ninh mạng & Quản trị máy chủ cô lập:**
  * Phân biệt rành mạch sự khác biệt bản chất giữa Security Groups (kiểm tra trạng thái) và Network ACLs (không kiểm tra trạng thái, cần rule cả chiều vào và chiều ra).
  * Triển khai thành thạo mô hình Bastion Host để truy cập và quản trị an toàn các máy chủ trong Private Subnet.
  * Có kỹ năng phân tích và chẩn đoán lỗi kết nối mạng thông qua bảng routing và security rules.
