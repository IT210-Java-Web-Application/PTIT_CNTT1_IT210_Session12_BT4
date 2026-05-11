# PHẦN 1 - PHÂN TÍCH

## 1. Spring Boot quản lý cấu hình mặc định như thế nào?

Spring Boot sử dụng cơ chế **Auto Configuration** để tự động cấu hình ứng dụng dựa trên:

- Dependency trong project
- Môi trường runtime
- File cấu hình `application.properties`

Ví dụ:

- Nếu có `spring-boot-starter-web` → Spring Boot tự cấu hình Embedded Tomcat.
- Nếu không cấu hình port → Spring Boot mặc định dùng port `8080`.

---

## 2. Default Properties là gì?

Default Properties là các giá trị cấu hình mặc định được Spring Boot cung cấp sẵn, ví dụ:

```properties
server.port=8080
spring.application.name=application
logging.level.root=INFO
```

Nếu lập trình viên không tự cấu hình thì Spring Boot sẽ dùng các giá trị mặc định này.

---

## 3. Có thể tìm danh sách cấu hình ở đâu?

Danh sách cấu hình của Spring Boot có thể xem tại:

**Official Documentation:**
https://docs.spring.io/spring-boot/appendix/application-properties/index.html

Hoặc trong IDE:

- Mở file `application.properties` hoặc `application.yml`
- IntelliJ sẽ tự gợi ý các property được hỗ trợ

---

## 4. Lợi ích của việc cấu hình bằng `application.properties`

### Không cần sửa code Java
Có thể thay đổi các thông số sau mà không cần biên dịch lại mã nguồn:

| Thông số | Ví dụ |
|---|---|
| Port | `server.port=9090` |
| Context Path | `server.servlet.context-path=/api` |
| Database | `spring.datasource.url=...` |
| Logging | `logging.level.root=DEBUG` |

### Dễ triển khai nhiều môi trường
Mỗi môi trường có thể dùng cấu hình riêng:

```
application-dev.properties
application-test.properties
application-prod.properties
```

### Tăng tính bảo trì
Tách biệt rõ ràng giữa:

- **Business Logic** — code Java
- **System Configuration** — file properties

---

## Kết luận

Spring Boot sử dụng **Auto Configuration** và **Default Properties** để tự động cấu hình ứng dụng. Lập trình viên có thể ghi đè các cấu hình mặc định thông qua `application.properties` mà không cần thay đổi mã nguồn Java.