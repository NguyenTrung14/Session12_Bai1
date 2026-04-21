# Phân tích Spring Boot Starter

## 1. Vì sao spring-boot-starter-web được gọi là "Starter"?

spring-boot-starter-web được gọi là "Starter" vì nó là một gói dependency tổng hợp (starter package) giúp lập trình viên không cần tự thêm từng thư viện riêng lẻ.

Thay vì phải cấu hình thủ công nhiều thư viện phức tạp, Spring Boot cung cấp sẵn các starter để "khởi động nhanh" (quick start) ứng dụng.

## 2. Nó giúp tránh phải khai báo những thư viện nào?

Khi dùng spring-boot-starter-web, ta KHÔNG cần khai báo thủ công:

- spring-web
- spring-webmvc
- jackson (xử lý JSON)
- tomcat-embed-core (server Tomcat nhúng)
- tomcat-embed-websocket
- validation API

## 3. Lợi ích

- Giảm cấu hình phức tạp (không cần XML)
- Tự động cấu hình (Auto-configuration)
- Có sẵn Embedded Server (Tomcat)
- Tiết kiệm thời gian phát triển

=> Đây là lý do Spring Boot giúp thay thế hệ thống legacy phức tạp.