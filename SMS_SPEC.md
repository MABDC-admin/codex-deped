# School Management System (DepEd Philippines) — Implementation Analysis & Step-by-Step Build

> **Purpose**: This document provides an implementation-oriented architecture and build plan for a DepEd-aligned K–12 School Management System (SMS) using the required stack: Next.js (React + TypeScript), NestJS, PostgreSQL, Prisma, optional Redis, and S3-compatible storage.

## 0. Stack Choices & Justification

- **Frontend**: Next.js + React + TypeScript + MUI for SSR/SSG, fast routing, and consistent UI components.
- **Backend**: NestJS with REST API for modularity, testability, and strong typing.
- **Database**: PostgreSQL with **Prisma** ORM.
  - **Why Prisma**: type-safe client, fast schema evolution with migrations, good DX, strong support for relational data and Postgres-specific features.
- **Caching**: Redis for token/session and hot-path caches (optional but recommended).
- **Documents**: S3-compatible object storage with signed URLs for secure access.

---

## 1. High-Level Architecture (Diagram Description)

**Web Client (Next.js)** → **API Gateway (NestJS)** → **Core Services** → **PostgreSQL / Redis / S3**

**Components**

1. **Next.js Web App**
   - SSR for dashboard pages, SSG for static informational pages.
   - React Query for data fetching, caching, and mutations.
   - Auth flows with access/refresh tokens (HTTP-only cookies).

2. **NestJS API**
   - Module-driven services: Auth, Users, Students, Enrollment, Curriculum, Attendance, Grading, Documents, Reports, Audit.
   - Guards + interceptors for RBAC, logging, and validation.

3. **PostgreSQL**
   - Source of truth for users, students, enrollments, grades, attendance, audit logs, and document metadata.

4. **Redis** (Optional)
   - Cache for hot queries and token/session checks.

5. **S3-Compatible Object Storage**
   - Document storage with signed URLs for secure downloads.

6. **Nginx Reverse Proxy**
   - TLS termination, HTTP/2, and routing to frontend/backend.

---

## 2. Core Bounded Contexts / Services

1. **Identity & Access**: Users, Roles, Permissions, JWTs, MFA, policies.
2. **Student Management**: Student master data, guardians, medical/SpEd info.
3. **Enrollment**: School year configuration, enrollment status, transfers.
4. **Curriculum & Scheduling**: Subjects, sections, schedules, rooms.
5. **Attendance**: Daily attendance, class attendance.
6. **Grading**: Gradebook, computation, approval workflow.
7. **Reports & Forms**: Form 138/137, class lists, summaries.
8. **Documents**: Uploads, certificates, secure download.
9. **Audit & Logging**: Full activity trails and export.

---

## 3. Data Model (ERD-Level Description)

Below is a relational overview (primary keys = **id**, foreign keys = **_id**):

### 3.1 Identity & Access

- **User**: id, email, password_hash, status, last_login_at, created_at
- **Role**: id, name, description
- **Permission**: id, key, description
- **RolePermission**: role_id, permission_id
- **UserRole**: user_id, role_id, school_id, school_year_id (scope)

### 3.2 School & Academic Structure

- **School**: id, name, type, address, division, region
- **SchoolYear**: id, school_id, name, start_date, end_date, status
- **GradeLevel**: id, school_id, code, description
- **Section**: id, grade_level_id, school_year_id, name, capacity, adviser_teacher_id
- **Room**: id, school_id, name, capacity

### 3.3 People

- **Student**: id, lrn, name fields, sex, birthdate, address, nationality, religion, learning_modality, shs_track, shs_strand
- **Guardian**: id, name fields, relationship, contact details, address
- **StudentGuardian**: student_id, guardian_id
- **Teacher**: id, employee_no, name fields, specialization

### 3.4 Enrollment

- **Enrollment**: id, student_id, school_year_id, grade_level_id, section_id, status, date_enrolled
- **TransferRecord**: id, student_id, type (in/out), reason, date

### 3.5 Curriculum & Scheduling

- **Subject**: id, code, name, type, grade_level_id, weekly_minutes
- **SubjectOffering**: id, subject_id, section_id, teacher_id, school_year_id
- **ScheduleSlot**: id, offering_id, room_id, day_of_week, start_time, end_time

### 3.6 Attendance

- **AttendanceSession**: id, section_id, date, session (AM/PM)
- **AttendanceEntry**: id, session_id, student_id, status (present/absent/tardy/excused)

### 3.7 Grading

- **GradingPolicy**: id, grade_level_id, subject_id, components, weights
- **GradeItem**: id, offering_id, period, component, max_score
- **GradeEntry**: id, grade_item_id, student_id, raw_score
- **FinalGrade**: id, offering_id, student_id, period, transmuted_grade, remarks
- **GradeApproval**: id, offering_id, period, status, approved_by, approved_at

### 3.8 Reports & Documents

- **ReportCard**: id, student_id, school_year_id, period, generated_at, file_key
- **Document**: id, student_id, type, file_key, mime_type, size, uploaded_by, created_at

### 3.9 Audit

- **AuditLog**: id, user_id, action, entity, entity_id, before, after, ip, created_at

---

## 4. API Design (NestJS)

### 4.1 Auth & RBAC

- `POST /auth/login` → access/refresh tokens
- `POST /auth/refresh` → new access token
- `POST /auth/logout`
- `POST /auth/2fa/setup`

RBAC enforced via `@Roles()` decorators and guards.

### 4.2 Students

- `GET /students` (search, filter)
- `POST /students`
- `GET /students/:id`
- `PATCH /students/:id`
- `POST /students/:id/guardians`

### 4.3 Enrollment

- `POST /enrollments`
- `GET /enrollments?schoolYearId=&gradeLevelId=`
- `PATCH /enrollments/:id/status`

### 4.4 Curriculum & Scheduling

- `GET /subjects` / `POST /subjects`
- `POST /sections` / `PATCH /sections/:id`
- `POST /offerings` / `PATCH /offerings/:id`
- `POST /schedules`

### 4.5 Attendance

- `POST /attendance/sessions`
- `POST /attendance/entries`
- `GET /attendance/sections/:sectionId`

### 4.6 Grading

- `POST /grading/items`
- `POST /grading/entries`
- `GET /grading/offerings/:id/summary`
- `POST /grading/offerings/:id/approve`

### 4.7 Documents

- `POST /documents` → upload + metadata
- `GET /documents/:id` → signed URL
- `DELETE /documents/:id`

### 4.8 Reports

- `POST /reports/report-card` → generate PDF
- `GET /reports/report-card/:id`

### 4.9 Audit

- `GET /audit?entity=&userId=`

---

## 5. RBAC Model

**Roles**

- System Administrator
- School Administrator / Principal
- Registrar / Records Officer
- Teacher
- Student
- Parent / Guardian
- Optional: Guidance Counselor, Cashier/Finance

**Example Permission Matrix (excerpt)**

| Module | Admin | Principal | Registrar | Teacher | Student | Parent |
|---|---|---|---|---|---|---|
| Students | CRUD | R | CRUD | R (own class) | R (self) | R (child) |
| Enrollment | CRUD | R | CRUD | R | R (self) | R (child) |
| Grades | CRUD | R | R | CRUD (own class) | R (self) | R (child) |
| Attendance | CRUD | R | R | CRUD (own class) | R (self) | R (child) |
| Documents | CRUD | R | CRUD | R (own class) | R (self) | R (child) |
| Audit Logs | R | R | R | - | - | - |

**Implementation Notes**

- Store roles/permissions in PostgreSQL (`Role`, `Permission`, `UserRole`).
- Embed role and scope in JWT claims: `roles`, `school_id`, `school_year_id`.
- NestJS guard checks `@Roles()` decorator plus scope validation.

---

## 6. Key Workflows

### 6.1 Admission → Enrollment → Sectioning

1. Registrar creates student record and uploads required documents.
2. Enrollment entry created for the active school year.
3. Registrar assigns grade level and section (capacity validation).
4. Adviser and teacher load updated.

### 6.2 Teacher Grade Encoding & Approval

1. Teacher creates grade items per quarter.
2. Teacher enters scores; system computes transmuted grades.
3. Adviser/department head reviews and approves.
4. Registrar locks grades and generates report card.

### 6.3 Report Card Generation

1. Registrar or principal selects student + period.
2. System generates PDF aligned with Form 138.
3. Document stored in S3; metadata saved in PostgreSQL.

### 6.4 Document Upload & Retrieval

1. Authorized user uploads document.
2. Document stored in S3 with metadata record.
3. Accessed via signed URL with audit log entry.

### 6.5 Student/Parent Portal

1. User logs in, roles resolved from JWT.
2. UI hides unauthorized modules.
3. Data fetched via React Query with role-scoped APIs.

---

## 7. Security & Audit Strategy

- **Auth**: JWT access + refresh tokens; refresh stored in HTTP-only cookies.
- **Validation**: NestJS DTOs with `class-validator` + `class-transformer`.
- **Encryption**: TLS in transit; DB at rest via disk encryption; S3 server-side encryption.
- **Audit Logs**: capture login events, grade changes, enrollment edits, document access.
- **Rate Limiting**: NestJS throttler for login endpoints.

---

## 8. Step-by-Step Implementation Roadmap

### Phase 0 — Foundations
1. Initialize monorepo with `apps/web` (Next.js) and `apps/api` (NestJS).
2. Configure Prisma schema and migrations for identity + school core.
3. Implement base auth (JWT, refresh tokens, RBAC scaffolding).

### Phase 1 — Student & Enrollment Core (MVP)
1. Student CRUD + Guardian management.
2. School year, grade level, section CRUD.
3. Enrollment flows and status tracking.

### Phase 2 — Curriculum & Scheduling
1. Subject CRUD + offerings.
2. Teacher assignments.
3. Scheduling and conflict detection.

### Phase 3 — Attendance & Grading
1. Attendance sessions + entry UI.
2. Gradebook entry + computation.
3. Approval workflow + locking.

### Phase 4 — Reports & Documents
1. Report card generation (PDF).
2. Document upload/download with signed URLs.

### Phase 5 — Advanced & Compliance Enhancements
1. Audit log search and export.
2. DepEd form exports (CSV/Excel).
3. Optional offline sync for poor connectivity.

---

## 9. MVP Scope (Explicit Build Definition)

**Goal**: Ship a production-ready core that supports DepEd-aligned student records, enrollment, and grading with role-based access control and audit trails. This establishes the minimum operational functionality for a school’s academic cycle.

**Included Modules**

1. **Auth & RBAC (required)**
   - Login, refresh, logout, password reset, role assignment.
   - Scoped roles per school year and section.

2. **School & Academic Setup (required)**
   - School year, grade level, section CRUD.
   - Teacher and adviser assignment to sections.

3. **Student Information & Guardians (required)**
   - Student master data CRUD.
   - Guardian/emergency contact management.

4. **Enrollment (required)**
   - Enrollment records with status workflow.
   - Transfer-in/out and basic historical tracking.

5. **Grading (required)**
   - Grading policy setup (weights/config per subject/level).
   - Grade entry, computation, and final ratings.
   - Approval/locking workflow.

6. **Reports (required)**
   - Report card generation (Form 138-style PDF).

7. **Audit Logs (required)**
   - User login events, record edits, grade approval/locks.

**Explicitly Deferred (Post-MVP)**

- Full attendance module (can be stubbed to store placeholders).
- Document management with S3 integration.
- Advanced scheduling and room conflict detection.
- Parent/student portals beyond read-only report cards.
- Advanced compliance exports (CSV/Excel for DepEd forms).
- Offline-first sync features.

---

## 10. Suggested Directory Structure

### NestJS (`apps/api`)
```
apps/api
  src
    modules
      auth
      users
      schools
      students
      enrollment
      curriculum
      attendance
      grading
      documents
      reports
      audit
    common
      guards
      decorators
      interceptors
      pipes
```

### Next.js (`apps/web`)
```
apps/web
  src
    app
      (auth)
      dashboard
      students
      enrollment
      attendance
      grading
      reports
    components
    hooks
    services
    state
```

---

## 11. Deployment Topology (Dockerized)

- **Nginx** reverse proxy for HTTPS termination.
- **API** service (NestJS) behind the proxy.
- **Web** service (Next.js) behind the proxy.
- **PostgreSQL** in a persistent volume.
- **Redis** (optional) for caching/session.
- **S3** (MinIO for on-prem; AWS S3 for cloud).

---

## 12. Compliance Notes (DepEd + Data Privacy)

- Align grading computations with DepEd policy but keep **grading weights configurable** per subject/level.
- Ensure data minimization and access control as per Philippine Data Privacy Act (RA 10173).
- Provide audit trails for all sensitive actions.

---

**This document is implementation-oriented and can be used as a blueprint for development and execution.**
