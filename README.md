## 🌐 Overview

**Attendance Management API** solves the core trust problem in digital attendance systems: how do you prove an employee was physically present, without GPS, while still preventing fraud?

The answer here is a **time-boxed, cryptographically signed QR session**. An admin generates a session, it's signed with HMAC-SHA256, cached in Redis with a TTL, and any employee can scan it — but each employee can only use it **once**. No global lockout, no GPS dependency, no client-side trust.


## ✨ Features

### 🔐 Authentication & Security
- JWT access tokens (15 min) + rotating refresh tokens (7 days, hashed in DB)
- Account lockout after 5 failed login attempts
- Stateless sessions — token revocation via Redis blacklist on logout
- BCrypt password hashing

### 👥 Role-Based Access Control
Three roles enforced at the method level via `@PreAuthorize`:

| Role | Scope |
|---|---|
| `SUPER_ADMIN` | Full system access — users, departments, schedules, deletions |
| `HR_MANAGER` | Employees, attendance, leave approval, reporting |
| `EMPLOYEE` | Own attendance, leave submission, notifications |

### 🏢 Workforce Management
- Department CRUD with delete-guard (blocks deletion if employees are assigned)
- Configurable work schedules — start/end time, late threshold, half-day threshold
- Employee lifecycle: create, transfer department, activate/deactivate

### 📲 QR Attendance Engine
- HMAC-SHA256 signed, time-boxed QR sessions
- Per-employee, per-session usage tracking in Redis (not a global one-time flag)
- Automatic status calculation: `PRESENT` / `LATE` / `HALF_DAY` based on schedule thresholds
- Daily scheduled job marks unrecorded employees `ABSENT`

### 🌴 Leave Management
- Submit leave with overlap detection against existing requests
- HR approval/rejection workflow with optional rejection reason
- On approval: automatically backfills or overwrites `attendance_records` for the full leave range as `ON_LEAVE`
- In-app notifications on every approval/rejection

### 📊 Reporting
- Daily attendance (all employees + live status)
- Monthly per-employee summary (status counts)
- Late arrivals with exact minutes-late calculation
- Absence report via recursive CTE (date range × active employees, anti-joined against records)
- Department-wise statistics
- All five reports support pagination (`?page=&size=&sort=`)

---

### Sample: Login → Refresh Token Rotation

<p align="center">
  <img src="https://github.com/user-attachments/assets/358a2b16-202a-47b3-880f-5abfa79b8574" width="700"/>
</p>

### Sample: QR Session Generation

<p align="center">
  <img src="https://github.com/user-attachments/assets/18ef0bfa-cba8-467a-855e-78e2e14e3834" width="800"/>
</p>

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Language | Java 21 | Core language |
| Framework | Spring Boot 4.0 | Application framework |
| Security | Spring Security + JJWT | Stateless JWT auth |
| Persistence | Spring Data JPA / Hibernate 7 | ORM & DB access |
| Database | MySQL 8 | Primary data store |
| Migrations | Flyway | Versioned schema (V1–V8) |
| Cache | Redis 7 | QR sessions, dedup keys, token blacklist |
| Reporting | `EntityManager` + native SQL | Multi-table aggregation, recursive CTE |
| Docs | SpringDoc OpenAPI 3 | Swagger UI |
| Build | Maven | Dependency management |
| Utilities | Lombok | Boilerplate reduction |
| Deployment | Docker Compose | MySQL + Redis + App, one command |

---

## 🔒 Security

- **Stateless JWT** — no server-side session, `SessionCreationPolicy.STATELESS`
- **HMAC-SHA256** signing on every QR payload — forged QR codes are rejected before any DB lookup
- **Refresh token rotation** — old token is revoked the moment a new one is issued
- **Account lockout** — 5 failed logins locks the account, requiring admin intervention
- **Token blacklist** — logout immediately invalidates the access token via Redis, with TTL matching remaining token life
- **Method-level RBAC** — every endpoint declares its allowed roles via `@PreAuthorize`, not just route-level filtering

---

