# Phần 1 - Phân tích

**1. Tại sao `spring-boot-starter-web` được gọi là một "Starter"?**
`spring-boot-starter-web` được gọi là một "Starter" vì nó đóng vai trò như một bộ gom các dependency (dependency descriptor) đã được định nghĩa sẵn. Khái niệm "Starter" trong Spring Boot giúp đơn giản hóa quá trình khởi tạo dự án. Thay vì lập trình viên phải tự tìm kiếm, thêm từng thư viện liên quan đến Web và phải giải quyết bài toán xung đột phiên bản, thì chỉ cần khai báo một dependency "Starter" duy nhất này, Spring Boot sẽ tự động thiết lập và cung cấp một bộ công cụ hoàn chỉnh để bắt đầu phát triển ứng dụng Web.

**2. Nó giúp chúng ta không phải khai báo những thư viện nhỏ lẻ nào?**
Khi sử dụng `spring-boot-starter-web`, nó sẽ tự động "kéo" theo các thư viện nhỏ lẻ thiết yếu sau (Transitive dependencies) mà ta không cần phải khai báo thủ công:
- **Spring Web và Spring WebMVC:** (`spring-web`, `spring-webmvc`) Là các thư viện cốt lõi của Spring Framework để xây dựng ứng dụng web và RESTful API.
- **Embedded Tomcat:** (`spring-boot-starter-tomcat`) Cung cấp sẵn một máy chủ Web nhúng (Tomcat) để ứng dụng có thể chạy độc lập (standalone) ngay lập tức mà không cần cài đặt và cấu hình Server ngoài (Legacy).
- **Jackson:** (`jackson-databind`, `jackson-core`, `jackson-annotations`) Thư viện dùng để ánh xạ và chuyển đổi dữ liệu (ví dụ như tự động parse từ Java Object sang JSON/XML và ngược lại).
- **Core Spring Boot Starter:** (`spring-boot-starter`) Lõi của Spring Boot bao gồm tính năng tự động cấu hình (Auto-configuration), hỗ trợ đọc cấu hình từ file properties/yaml và hệ thống Logging mặc định.
