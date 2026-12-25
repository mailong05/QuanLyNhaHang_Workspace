# Hệ Thống Quản Lý Nhà Hàng & Đặt Bàn Trực Tuyến (Web)

[![Java](https://img.shields.io/badge/Java-17%20LTS-ED8B00?style=flat&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.5-6DB33F?style=flat&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat&logo=react&logoColor=black)](https://react.dev/)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-2022-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat&logo=docker&logoColor=white)](https://www.docker.com/)

> 🇬🇧 [Read English version (README.md)](./README.md)

Hệ thống quản lý nhà hàng và đặt bàn toàn diện xây dựng bằng **Spring Boot 3**, **Microsoft SQL Server 2022**, **React 19** và **Docker Compose**, kết nối liền mạch giữa **cổng đặt bàn trực tuyến cho khách hàng (B2C)** và **hệ thống vận hành POS, thu ngân, quản trị (B2B)**.

---

## Tính năng nổi bật

### 1. Phân hệ Khách hàng (B2C)
- **Đặt bàn trực tuyến:** Tra cứu bàn trống theo ngày, khung giờ, số người và chọn bàn trực tiếp trên **sơ đồ nhà hàng trực quan**.
- **Tài khoản cá nhân:** Đăng ký tài khoản, theo dõi lịch sử đặt bàn, hủy đặt bàn và tích điểm thành viên.

### 2. Phân hệ Vận hành & Thu ngân (POS)
- **Quản lý bàn & gọi món:** Mở bàn, đổi bàn, gộp bàn, gọi món và cập nhật trạng thái bàn theo thời gian thực.
- **Thanh toán & Khuyến mãi:** Tính hóa đơn tự động áp dụng Voucher và thuế VAT.
- **Quản lý ca làm việc:** Mở ca, giao ca và đối soát tiền mặt cuối ca.

### 3. Phân hệ Quản trị (Admin Dashboard)
- **Quản lý nhân sự & phân quyền:** Cấp phát tài khoản và phân quyền chặt chẽ theo vai trò.
- **Quản lý danh mục & khách hàng:** Thực đơn, khu vực, bàn ăn, voucher và hạng thành viên.
- **Báo cáo & Thống kê:** Biểu đồ doanh thu trực quan bằng Recharts.

---

## Điểm nhấn kỹ thuật (Backend)

- **Kiến trúc RESTful phân tầng:** `Controller → Service → Repository → DTO`, tích hợp Bean Validation (Regex) và xử lý ngoại lệ tập trung.
- **Chống đặt trùng (Concurrency Control):** Sử dụng **JPA Pessimistic Write Locking (`PESSIMISTIC_WRITE`)**, `@Transactional` đảm bảo ACID và sinh mã an toàn đa luồng.
- **Bảo mật & Chống spam:** **Spring Security 6 + Stateless JWT** với RBAC (`Admin`, `Staff`, `Customer`), mã hóa mật khẩu và bộ lọc **Token Bucket Rate Limiting** (`HTTP 429`).
- **Tối ưu cơ sở dữ liệu:** Truy vấn có đánh chỉ mục trên SQL Server, phân trang phía server (`Pageable`), JPA Auditing và xóa mềm (Soft Delete).
- **Đóng gói Docker hoàn chỉnh:** Multi-stage Maven/JRE build, **Nginx** reverse proxy cho React, **SQL Server 2022** kèm healthcheck & tự động khởi tạo DB, tách cấu hình theo Spring Profiles và tài liệu **Swagger/OpenAPI**.

---

## Công nghệ sử dụng

| Tầng | Công nghệ |
| :--- | :--- |
| **Backend** | Java 17, Spring Boot 3, Spring Data JPA / Hibernate, Spring Security 6 (JWT), Springdoc OpenAPI (Swagger), Lombok, Maven |
| **Database** | Microsoft SQL Server 2022 |
| **Frontend** | React 19, Vite, Ant Design v6, React Router, Axios, Day.js, Recharts |
| **DevOps** | Docker, Docker Compose, Nginx |

---

## Hướng dẫn cài đặt & chạy dự án

### Cách 1: Chạy nhanh bằng Docker Compose (Khuyên dùng)

Yêu cầu cài đặt [Docker Desktop](https://www.docker.com/). Chạy 1 lệnh duy nhất từ thư mục gốc:

```bash
docker compose up -d --build
```

- **Web Frontend:** `http://localhost` (hoặc `http://localhost:5173`)
- **Backend API & Swagger UI:** `http://localhost:8080/swagger-ui.html`

Dừng toàn bộ hệ thống:
```bash
docker compose down
```

### Cách 2: Chạy thủ công trên máy cục bộ

#### 1. Khởi chạy Backend
```bash
cd backend
# Cấu hình kết nối DB tại: src/main/resources/application-local.properties
mvn clean install
mvn spring-boot:run
```

#### 2. Khởi chạy Frontend
```bash
cd frontend
npm install
npm run dev
```

---

## Tác giả

- **Mai Vân Long** — Backend Developer  
  [GitHub](https://github.com/mailong05) · [LinkedIn](https://www.linkedin.com/in/mailong05/)
