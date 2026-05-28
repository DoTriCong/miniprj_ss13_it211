# BÁO CÁO SAU BUỔI THỰC HÀNH

- **Môn học:** Java Web Service
- **Tên buổi thực hành:** Mini Project – Employee Management API
- **Thời gian thực hành:** 180 phút
- **Họ và tên sinh viên:** Đỗ Trí Công
- **Mã sinh viên:** PTIT-HN-103
- **Lớp:** HN-KS24-CNTT2
- **Nhóm:** 1

---

# I. NỘI DUNG ĐÃ THỰC HÀNH

## 1. Trình bày các giải pháp

Trong buổi thực hành, em đã thiết kế và xây dựng hệ thống RESTful API quản lý nhân viên “Employee Management API” bằng Java Spring Boot dựa trên yêu cầu đặc tả hệ thống.

Giải pháp chính là phân tích các thành phần của hệ thống theo mô hình kiến trúc 3 tầng gồm:

- Controller Layer
- Service Layer
- Repository Layer

Sau khi phân tích yêu cầu, em đã thực hiện các bước sau:

- Thiết kế entity `Employee` để quản lý thông tin nhân viên.
- Kết nối dữ liệu bằng Spring Data JPA với H2 In-Memory Database.
- Xây dựng `EmployeeRepository` kế thừa `JpaRepository`.
- Xây dựng các API CRUD cho nhân viên.
- Áp dụng Validation để kiểm tra dữ liệu đầu vào.
- Sử dụng `ResponseEntity` để trả về HTTP Status Code phù hợp.
- Tích hợp Spring AOP để ghi log hệ thống.
- Sử dụng SLF4J để quản lý logging theo cấp độ INFO, WARN, ERROR.
- Viết Unit Test cho tầng Service và Controller bằng JUnit 5 và Mockito.
- Kiểm thử API bằng Postman.

---

## 2. Liệt kê các câu hỏi từ nhóm khác và câu hỏi phản biện

### Vì sao sử dụng kiến trúc 3 tầng?
(Để tách biệt logic xử lý, giúp hệ thống dễ bảo trì và mở rộng.)

### Vì sao dùng Spring Data JPA thay vì viết SQL thủ công?
(Spring Data JPA giúp giảm code boilerplate và thao tác dữ liệu nhanh hơn.)

### Vì sao cần dùng Validation?
(Để kiểm tra dữ liệu đầu vào và tránh dữ liệu không hợp lệ lưu vào database.)

### Tại sao sử dụng H2 Database?
(H2 là database in-memory nhẹ, phù hợp cho mục đích học tập và kiểm thử nhanh.)

### Vì sao cần sử dụng AOP Logging?
(Giúp tách logic logging ra khỏi business logic và dễ quản lý hơn.)

### Tại sao phải viết Unit Test?
(Để đảm bảo chức năng hoạt động chính xác và giảm lỗi khi thay đổi code.)

---

## 3. Thực hành triển khai code

### a. Các nội dung lập trình đã sử dụng

- RESTful API
- Spring Boot
- Spring Data JPA
- H2 Database
- Validation Annotation
- Spring AOP
- Logging với SLF4J
- ResponseEntity
- Unit Test với JUnit 5
- Mockito
- Exception Handling
- Kiến trúc 3 tầng

---

### b. Cấu trúc chương trình gồm

- `entity/Employee.java`: quản lý thông tin nhân viên.
- `repository/EmployeeRepository.java`: thao tác dữ liệu.
- `service/EmployeeService.java`: xử lý nghiệp vụ.
- `controller/EmployeeController.java`: xử lý request API.
- `aspect/LoggingAspect.java`: xử lý AOP logging.
- `test/`: chứa các lớp Unit Test.

---

### c. Thao tác với dữ liệu nhân viên

- Lấy danh sách nhân viên.
- Lấy chi tiết nhân viên theo ID.
- Thêm nhân viên mới.
- Cập nhật thông tin nhân viên.
- Xóa nhân viên khỏi hệ thống.
- Validate dữ liệu đầu vào.
- Ghi log request và kết quả xử lý.
- Kiểm thử API bằng Postman.

---

# II. CÔNG VIỆC CÁC EM ĐÃ LÀM

## 1. Công việc cá nhân

- Phân tích yêu cầu nghiệp vụ.
- Thiết kế entity và repository.
- Xây dựng các API CRUD.
- Cấu hình H2 Database.
- Viết validation cho dữ liệu.
- Tích hợp Spring AOP Logging.
- Viết Unit Test cho Service và Controller.
- Kiểm thử API bằng Postman.
- Sửa lỗi và tối ưu chương trình.

---

## 2. Công việc nhóm

- Thảo luận kiến trúc hệ thống.
- Phân chia chức năng các thành viên.
- Hỗ trợ kiểm tra logic API.
- Hỗ trợ sửa lỗi validation và exception.
- Kiểm thử kết quả API.
- Góp ý cải thiện logging và testing.

---

# III. KẾT QUẢ CÁC EM ĐẠT ĐƯỢC

Sau buổi thực hành, em đã:

1. Hiểu rõ cách xây dựng RESTful API bằng Spring Boot.
2. Biết cách thao tác dữ liệu bằng Spring Data JPA.
3. Thành thạo CRUD API.
4. Áp dụng được Validation và Exception Handling.
5. Hiểu cơ chế hoạt động của Spring AOP.
6. Biết cách ghi log bằng SLF4J.
7. Viết được Unit Test với Mockito và JUnit 5.
8. Kiểm thử API thành công bằng Postman.
9. Hoàn thành đầy đủ các chức năng theo yêu cầu đề bài.

---

# IV. KHÓ KHĂN VÀ VẤN ĐỀ CÁC EM GẶP PHẢI

## 1. Các khó khăn

1. Gặp lỗi khi cấu hình H2 Database.
2. Lỗi Validation không hiển thị đúng.
3. Khó khăn khi cấu hình AOP Pointcut.
4. Lỗi HTTP Status trả về chưa chính xác.
5. Lỗi Unit Test khi mock dữ liệu.
6. Lỗi NullPointerException khi dữ liệu không tồn tại.

---

## 2. Cách khắc phục

- Kiểm tra lại cấu hình `application.properties`.
- Sử dụng `@Valid` và annotation validation đúng cách.
- Debug và kiểm tra pointcut expression trong AOP.
- Sử dụng `ResponseEntity` phù hợp.
- Mock dữ liệu chính xác bằng Mockito.
- Kiểm tra dữ liệu trước khi xử lý.

---

# V. KINH NGHIỆM RÚT RA

## 1. Kinh nghiệm từ bài thực hành

- Cần thiết kế cấu trúc project rõ ràng ngay từ đầu.
- Luôn validate dữ liệu đầu vào.
- Tách biệt business logic và logging.
- Test API thường xuyên trong quá trình code.
- Viết Unit Test giúp phát hiện lỗi sớm.
- Logging giúp debug hệ thống hiệu quả hơn.

---

## 2. Lưu ý cho các buổi thực hành sau

- Tổ chức package đúng chuẩn MVC.
- Viết code dễ mở rộng và tái sử dụng.
- Luôn xử lý exception đầy đủ.
- Backup source code thường xuyên.
- Đặt tên class và method rõ ràng.

---

# VI. ĐỀ XUẤT / KIẾN NGHỊ

Em kính đề nghị giảng viên tăng cường thêm các bài tập thực hành về RESTful API, Spring Security, JWT Authentication, Upload File và triển khai thực tế để sinh viên có thêm kinh nghiệm xây dựng backend chuyên nghiệp.

---

# VII. KẾT LUẬN

Qua buổi thực hành mini project “Employee Management API”, em tự đánh giá bản thân đã nắm vững kiến thức về xây dựng RESTful Web Service bằng Spring Boot, sử dụng Spring Data JPA, Validation, AOP Logging và Unit Testing.

Buổi thực hành giúp em nâng cao kỹ năng thiết kế backend, xử lý dữ liệu, kiểm thử API và tổ chức source code theo kiến trúc chuyên nghiệp, tạo nền tảng tốt cho các dự án Java Web thực tế sau này.