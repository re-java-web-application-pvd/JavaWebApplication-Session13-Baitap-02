Trong Spring Boot, khi dùng các dependency thuộc hệ sinh thái Spring, ta thường không cần ghi version thủ công vì Spring Boot đã có cơ chế:
Dependency Management

Spring Boot quản lý sẵn phiên bản tương thích giữa các thư viện thông qua:

spring-boot-dependencies
BOM (Bill Of Materials)

Ví dụ:

implementation 'org.springframework.boot:spring-boot-starter-validation'

dù không ghi version, Spring Boot vẫn tự chọn phiên bản phù hợp.

Vì sao điều này quan trọng?

Nếu tự ghi version lung tung kiểu:

implementation 'org.springframework:spring-core:4.0.0'
implementation 'org.springframework.boot:spring-boot-starter-web:3.5.0'

thì có thể xảy ra:

xung đột thư viện 
lỗi runtime
method không tương thích
project build thất bại

Spring Boot giống “nhạc trưởng giao hưởng” 🎼
Nó đảm bảo toàn bộ thư viện Spring chơi đúng cùng một nhịp