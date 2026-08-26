# Phân Tích & Lựa Chọn Phương Thức Truyền Tải (Transport) Cho MCP Server

## 1. Ma Trận So Sánh Chi Tiết Phương Thức Truyền Tải

| Tiêu chí kỹ thuật | Stdio Transport (Standard Input/Output) | SSE Transport (Server-Sent Events qua HTTP) |
| :--- | :--- | :--- |
| **Kênh truyền thông vật lý** | Giao tiếp qua đường ống (pipes) stdin/stdout cục bộ của hệ điều hành. | Giao tiếp qua kết nối mạng (TCP/IP) sử dụng giao thức HTTP/1.1 hoặc HTTP/2. |
| **Phạm vi triển khai mạng** | Giới hạn nghiêm ngặt trên cùng một máy chủ vật lý hoặc container/VM (Local-only). | Phân tán mạng diện rộng (LAN, WAN, Internet, Cloud environments). |
| **Độ trễ (Latency)** | Cực thấp (Microsecond). Gần như không có độ trễ do truyền tải qua I/O stream bộ nhớ nội bộ. | Có độ trễ nhất định (Millisecond). Bị ảnh hưởng bởi khoảng cách mạng, DNS, định tuyến và thiết lập TLS. |
| **Mức độ phức tạp bảo mật (Security / Auth)** | Rất thấp. Kế thừa trực tiếp hệ thống phân quyền (Permissions/ACLs) của hệ điều hành. Không cần cấu hình mã hóa hay quản lý token. | Cao. Yêu cầu thiết lập mã hóa đường truyền (HTTPS/TLS), cơ chế xác thực (API Keys, OAuth2, JWT), và các quy tắc tường lửa (Firewall, CORS). |

---

## 2. Lựa Chọn Tối Ưu Cho Từng Kịch Bản Nghiệp Vụ

### Kịch Bản A: Local IDE Tooling
**Đọc database schema PostgreSQL cục bộ và hỗ trợ sinh SQL an toàn trong môi trường phát triển máy cá nhân.**

* **Lựa chọn tối ưu:** **Stdio Transport**
* **Lập luận kỹ thuật:** 
  Môi trường IDE cục bộ đòi hỏi tốc độ phản hồi ngay lập tức để không làm gián đoạn trải nghiệm của lập trình viên (IntelliSense, Auto-complete). Stdio là sự lựa chọn hoàn hảo vì MCP Client (Cursor/Antigravity) có thể trực tiếp spawn tiến trình MCP Server (viết bằng Java) dưới dạng tiến trình con (child process). Toàn bộ quá trình giao tiếp diễn ra bên trong không gian bộ nhớ máy tính cục bộ, tối ưu hoàn toàn về độ trễ và không yêu cầu bất kỳ cấu hình bảo mật mạng nào.
* **Rủi ro nếu chọn SSE:** 
  Việc mở một HTTP Server (port mạng) ngay trên máy tính cục bộ của lập trình viên tạo ra rủi ro bảo mật tiềm ẩn (Port scanning, CSRF attacks). Ngoài ra, lập trình viên sẽ phải tốn thời gian thiết lập quản lý vòng đời ứng dụng (tự khởi động/dừng server thủ công thay vì để IDE tự động quản lý qua sub-process), gây lãng phí tài nguyên hệ thống (overhead của HTTP stack).

### Kịch Bản B: Cloud Multi-Tenant Microservices
**Hệ thống tổng đài CSKH (Kubernetes) kết nối tới MCP Server quản lý GPS Tracker trên máy chủ Cloud của đối tác.**

* **Lựa chọn tối ưu:** **SSE Transport**
* **Lập luận kỹ thuật:**
  Đây là bài toán tích hợp hệ thống phân tán đa nền tảng (Distributed Systems) và vượt qua ranh giới mạng của hai tổ chức khác nhau (RikkeiExpress và Đối tác vận tải). SSE Transport (HTTP-based) là tiêu chuẩn thiết kế ứng dụng Cloud-native. Nó dễ dàng đi qua các Load Balancers, API Gateways, và Web Application Firewalls (WAF). Giao thức này cũng cho phép đối tác vận tải kiểm soát bảo mật chặt chẽ thông qua TLS (HTTPS) và token xác thực, giúp phân tách rõ ràng quyền lợi (Multi-Tenant) trong kiến trúc Microservices.
* **Rủi ro nếu chọn Stdio:**
  Về mặt kiến trúc, Kubernetes Cluster không thể và không nên dùng Stdio để kết nối sang một máy chủ từ xa của bên thứ ba, vì Stdio chỉ hoạt động trong cùng một node hệ điều hành. Nếu cố tình áp dụng (ví dụ thông qua SSH Tunnels hoặc Remote Execution wrapper), kiến trúc sẽ trở nên cực kỳ giòn (brittle), không thể mở rộng (scale up/down), không hỗ trợ load balancing, và phá vỡ toàn bộ các tiêu chuẩn bảo mật đám mây (không thể quản lý qua API Gateway hay Service Mesh).

### Kịch Bản C: Local Automated Testing Suite
**Ứng dụng Spring Boot chạy trên máy kiểm thử cần tích hợp công cụ đọc/ghi file log cục bộ thông qua ChatClient.**

* **Lựa chọn tối ưu:** **Stdio Transport**
* **Lập luận kỹ thuật:**
  Kịch bản này có tính chất hoàn toàn nội bộ và đóng gói trên một máy trạm QA duy nhất. Trọng tâm của bài toán là quyền truy cập hệ thống tệp tin cục bộ (C:/test-reports/). Thông qua Stdio, ChatClient có thể khởi chạy MCP Server với đúng định danh tài khoản người dùng của kỹ sư QA (User Identity), từ đó kế thừa chính xác các quyền (Read/Write) vào ổ C: mà không cần cấu hình thêm. 
* **Rủi ro nếu chọn SSE:**
  Sử dụng SSE trong kịch bản này là "dao mổ trâu giết gà". Việc phải duy trì một HTTP Server chạy nền chỉ để đọc ghi file trên cùng một máy tính sẽ làm tăng mức độ phức tạp không cần thiết (phải cấu hình port, xử lý port xung đột nếu chạy nhiều luồng test cùng lúc). Quan trọng hơn, nếu MCP Server lắng nghe trên giao diện mạng (0.0.0.0), nó vô tình làm lộ thư mục log cục bộ ra mạng LAN nếu kỹ sư kiểm thử cấu hình Firewall không cẩn thận, tạo ra lỗ hổng rò rỉ dữ liệu (Data Leakage).
