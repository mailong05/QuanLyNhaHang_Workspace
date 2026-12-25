# Restaurant Management & Table Reservation System (Web)

[![Java](https://img.shields.io/badge/Java-17%20LTS-ED8B00?style=flat&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.5-6DB33F?style=flat&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat&logo=react&logoColor=black)](https://react.dev/)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-2022-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat&logo=docker&logoColor=white)](https://www.docker.com/)

> 🇻🇳 [Đọc phiên bản Tiếng Việt (README.vi.md)](./README.vi.md)

A full-stack restaurant management and table reservation platform built with **Spring Boot 3**, **Microsoft SQL Server 2022**, **React 19**, and **Docker Compose**. The system unifies a **B2C customer reservation portal** (interactive table map & online booking) with **B2B restaurant operations** (POS ordering, billing, shift handover, and revenue analytics).

---

## Key Features

### 1. Customer Portal (B2C)
- **Online Table Reservation:** Real-time table availability lookup by date, time slot, and party size with an interactive **cinema-style table map**.
- **Customer Account:** Self-registration, booking history tracking, reservation cancellation, and loyalty points.

### 2. POS & Staff Operations (B2B)
- **Table & Order Management:** Open, transfer, and merge tables; manage orders and live table status (`Available`, `Occupied`, `Reserved`).
- **Billing & Promotions:** Dynamic invoice calculation with voucher/promotion rules and VAT.
- **Shift Handover:** Structured shift open, handover, and cash reconciliation workflows.

### 3. Admin Dashboard
- **Staff & RBAC Management:** Account provisioning and role-based permissions.
- **Catalog & CRM:** Manage menus, dining areas, tables, vouchers, and customer loyalty tiers.
- **Revenue Analytics:** Interactive dashboards and charts powered by Recharts.

---

## Backend Engineering Highlights

- **Layered RESTful Architecture:** Clean `Controller → Service → Repository → DTO` separation with centralized exception handling and Bean Validation (Regex).
- **Concurrency & Double-Booking Prevention:** Prevents concurrent booking race conditions via **JPA Pessimistic Write Locking (`PESSIMISTIC_WRITE`)**, strict `@Transactional` ACID boundaries, and thread-safe code generation.
- **Security & Abuse Protection:** **Spring Security 6 + Stateless JWT** with RBAC (`Admin`, `Staff`, `Customer`), BCrypt password hashing, and a custom **Token Bucket Rate Limiting** filter returning `HTTP 429` against spam and brute-force attacks.
- **Database Performance:** Indexed SQL Server queries, server-side pagination (`Pageable`), JPA Auditing, and soft deletes.
- **Containerized Full Stack:** Multi-stage Maven/JRE Docker build, **Nginx** reverse proxy serving the React build, **SQL Server 2022** with healthchecks & automatic DB initialization, Spring Profiles secret isolation, and **Swagger/OpenAPI** documentation.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Java 17, Spring Boot 3, Spring Data JPA / Hibernate, Spring Security 6 (JWT), Springdoc OpenAPI (Swagger), Lombok, Maven |
| **Database** | Microsoft SQL Server 2022 |
| **Frontend** | React 19, Vite, Ant Design v6, React Router, Axios, Day.js, Recharts |
| **DevOps & Infra** | Docker, Docker Compose, Nginx |

---

## Security & Role-Based Access Control (RBAC)

1. **`Customer` (`KHACH_HANG`):** Access to public menu/availability APIs and personal booking/profile endpoints.
2. **`Staff` (`NHAN_VIEN`):** Access to POS operations, table management, billing, and shift handover (restricted from admin analytics).
3. **`Admin` (`ADMIN`):** Full access to staff accounts, system configuration, promotions, and revenue analytics.

---

## Getting Started

### Option 1: Run with Docker Compose (Recommended)

Requires [Docker Desktop](https://www.docker.com/). From the repository root:

```bash
docker compose up -d --build
```

This automatically starts:
1. **SQL Server 2022** (Port `1433`) with automatic `QuanLyDatBanNhaHang` database initialization.
2. **Spring Boot Backend** (Port `8080`).
3. **React Frontend via Nginx** (Port `80` / `5173`).

- **Web App:** `http://localhost` (or `http://localhost:5173`)
- **Swagger UI:** `http://localhost:8080/swagger-ui.html`

To stop all services:
```bash
docker compose down
```

### Option 2: Run Locally (Manual Setup)

#### Prerequisites
- **JDK 17+**, **Maven 3.8+**
- **Node.js 18+** & `npm`
- **Microsoft SQL Server 2019 / 2022**

#### 1. Start Backend
```bash
cd backend
# Configure DB connection in: src/main/resources/application-local.properties
mvn clean install
mvn spring-boot:run
```
- API & Swagger UI: `http://localhost:8080/swagger-ui.html`

#### 2. Start Frontend
```bash
cd frontend
npm install
npm run dev
```
- Frontend Dev Server: `http://localhost:5173`

---

## Author

- **Mai Van Long** — Backend Developer  
  [GitHub](https://github.com/mailong05) · [LinkedIn](https://www.linkedin.com/in/mailong05/)
