<h1 align="center">📐 MateX</h1>
<h3 align="center">A full-stack homework management platform for teachers and students</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Spring_Boot-3.5-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white" />
  <img src="https://img.shields.io/badge/Angular-21-DD0031?style=for-the-badge&logo=angular&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/JWT-Auth-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" />
</p>


##  Overview

**MateX** is a full-stack web application designed to streamline the homework workflow between teachers and students. It provides a clean, role-based platform where teachers can create homework, attach exercises (with optional images), assign work to students, and track delivery status — while students can view their assignments, submit answers with text and file uploads, and track their progress.

The platform implements a **scalable role-based authorization model** (OWNER → TEACHER → STUDENT) secured with **JWT authentication**, with no public registration — all accounts are created exclusively by the platform owner.
<p align="center">
  <b>This project is split into two repositories:</b><br>
  <a href="https://github.com/Aris50/matex-api.git">Backend (Spring Boot)</a> &nbsp;|&nbsp;
  <a href="https://github.com/Aris50/matex-fe.git">Frontend (Angular)</a>
</p>


##  Key Features

###  Authentication & Authorization
- **JWT-based stateless authentication** — no sessions, no cookies
- **Role-based access control** with three tiers: `OWNER`, `TEACHER`, `STUDENT`
- **No public registration** — accounts are created exclusively by the OWNER
- **BCrypt password hashing** for secure credential storage
- **Automatic OWNER account seeding** on first startup via Flyway migration
- Protected API endpoints with Spring Security filter chain
- Angular route guards with role-based redirect logic

###  Teacher / Owner Dashboard
- **Real-time dashboard** with sidebar navigation, showing recent homeworks, student list, and quick stats
- **Create Homework** — set title, description, and optional due date (teacher identity inferred from JWT)
- **Add Exercises** — attach ordered exercises to any homework, with optional image upload per exercise
- **Assign Homework** — select a homework and assign it to one or more students via a visual picker
- **View Homeworks** — browse all homeworks with expandable exercise details and image previews
- **Student Tracking** — view all students, click into each to see their assignments with delivery status:
    - ✅ `DELIVERED` — all exercises submitted on time
    - ⚠️ `DELIVERED_LATE` — all exercises submitted, but at least one was past the due date
    - 🔵 `PARTLY_DELIVERED` — some exercises submitted, others still pending
    - 🔴 `UNDELIVERED` — no submissions at all
- **Full Submission Viewer** — expand any assignment to see each exercise, the student's text answers, and uploaded images/files inline
- **Recent Homework Filter** — homework pickers default to showing only recently created homeworks (last 30 minutes), with a "Show all" toggle

###  Student Dashboard
- **Personal dashboard** with assignment stats (total, pending, submitted)
- **Assignment list** — view all assigned homework with status badges and due dates
- **Assignment detail view** — see every exercise in order, with instruction text, teacher-uploaded exercise images, and latest submission per exercise
- **Submission flow** — submit text answers and/or upload files per exercise, with support for multiple attempts
- **Progress tracking** — status automatically updates based on submission activity

###  Owner-Only: Account Management
- **Create accounts** — the OWNER can create `STUDENT` and `TEACHER` accounts with email, password, and full name
- **List all accounts** — view every account on the platform with role badges
- **Delete accounts** — remove any non-OWNER account (OWNER account is protected from deletion)
- **Scalable model** — designed so that in the future, regular teachers cannot create teacher accounts — only the OWNER can

###  File Management
- **Exercise images** — teachers can upload images per exercise, stored on disk with metadata in the database
- **Submission files** — students can upload files (images, PDFs, etc.) alongside text answers
- **Secure file serving** — files are served via a dedicated `/storage/**` endpoint with UUID-based filenames (unguessable)
- **Configurable storage** — storage root directory is configurable via environment variables

---

##  Architecture

```
┌──────────────────────────────────────────────────────────┐
│                    Angular Frontend                       │
│  ┌─────────┐ ┌──────────────┐ ┌────────────────────┐    │
│  │  Login  │ │  Teacher UI  │ │    Student UI       │    │
│  │  Page   │ │  (Dashboard, │ │  (Dashboard,        │    │
│  │         │ │   Homework,  │ │   Assignments,      │    │
│  │         │ │   Exercises, │ │   Submissions)      │    │
│  │         │ │   Students)  │ │                     │    │
│  └─────────┘ └──────────────┘ └────────────────────┘    │
│                      │ HTTP + JWT Bearer Token            │
└──────────────────────┼───────────────────────────────────┘
                       │
┌──────────────────────┼───────────────────────────────────┐
│              Spring Boot Backend                          │
│  ┌─────────────────────────────────────────────────┐     │
│  │              Security Layer                      │     │
│  │  JWT Filter → Role Extraction → Spring Security  │     │
│  └─────────────────────────────────────────────────┘     │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌─────────┐    │
│  │   Auth   │ │  Owner   │ │ Teacher  │ │ Student │    │
│  │Controller│ │Controller│ │Controller│ │Controller│    │
│  └──────────┘ └──────────┘ └──────────┘ └─────────┘    │
│  ┌─────────────────────────────────────────────────┐     │
│  │              Service Layer                       │     │
│  │  AuthService, JwtService, HomeworkService,       │     │
│  │  ExerciseService, AssignmentService,             │     │
│  │  SubmissionService, FileStorageService           │     │
│  └─────────────────────────────────────────────────┘     │
│  ┌─────────────────────────────────────────────────┐     │
│  │              Data Layer (JPA + Flyway)           │     │
│  └─────────────────────────────────────────────────┘     │
└──────────────────────┼───────────────────────────────────┘
                       │
              ┌────────┼────────┐
              │     MySQL 8     │
              │  (Dockerized)   │
              └─────────────────┘
```

---

##  Database Schema

| Table | Purpose |
|-------|---------|
| `users` | All accounts (OWNER, TEACHER, STUDENT) with BCrypt-hashed passwords |
| `homeworks` | Homework definitions with title, description, due date, linked to a teacher |
| `exercises` | Ordered exercises per homework, with optional image metadata |
| `student_assignments` | Many-to-many link between homework and students, with status tracking |
| `exercise_submissions` | Student submissions per exercise, supporting multiple attempts |
| `files` | Metadata for uploaded files (storage key, original name, content type, size) |
| `submission_files` | Links submissions to their uploaded files with ordering |

All tables use **auto-incrementing primary keys**, **foreign key constraints**, and **unique constraints** to enforce data integrity. Indexed for performance on common query patterns.

---

##  Security Model

| Role | Can Do |
|------|--------|
| **OWNER** | Everything — create/delete accounts, create homework, add exercises, assign homework, view all student data |
| **TEACHER** | Create homework, add exercises, assign homework, view student submissions *(cannot create accounts)* |
| **STUDENT** | View own assignments, submit answers, upload files *(cannot access teacher or owner endpoints)* |

**Endpoint protection:**
- `/api/v1/auth/login` — public
- `/api/v1/owner/**` — OWNER only
- `/api/v1/teacher/**` — OWNER + TEACHER
- `/api/v1/student/**` — OWNER + TEACHER + STUDENT
- `/storage/**` — public (UUID filenames are unguessable)

---

##  Tech Stack

### Backend
- **Java 21** with **Spring Boot 3.5**
- **Spring Security** — stateless JWT authentication
- **Spring Data JPA** — database access with Hibernate
- **Flyway** — database migrations (versioned SQL scripts)
- **jjwt** — JWT token generation and validation
- **BCrypt** — password hashing
- **Lombok** — boilerplate reduction
- **MySQL 8** — relational database (Dockerized)

### Frontend
- **Angular 21** — standalone components, reactive forms
- **TypeScript** — type-safe frontend development
- **RxJS** — reactive HTTP calls
- **Angular Router** — role-based route guards
- **CSS** — custom responsive design with glassmorphism and sidebar layout

### Infrastructure
- **Docker Compose** — MySQL container with health checks
- **Environment variables** — all secrets externalized (`.env` file, gitignored)
- **Flyway migrations** — reproducible database state across environments

---

##  Application Flows

### Teacher Workflow
```
Login → Dashboard → Create Homework → Add Exercises (+ images)
                  → Assign to Students
                  → View Students → Expand Assignment → See Submissions
```

### Student Workflow
```
Login → Dashboard (stats overview)
      → View Assignment → See Exercises → Submit Answer (text + files)
      → Track Progress
```

### Owner Workflow
```
Login → Dashboard → Manage Accounts → Create Student/Teacher
                  → (All teacher capabilities)
```

---

##  Getting Started

### Prerequisites
- **Java 21** installed
- **Docker** running (for MySQL)
- **Node.js** (for Angular frontend)

### 1. Start the Database
```bash
cd backend
docker compose up -d
```

### 2. Start the Backend
```bash
cd backend
# Load environment variables and start Spring Boot
set -a && source .env && set +a && ./mvnw spring-boot:run
```
The API will be available at `http://localhost:8080`.

### 3. Start the Frontend
```bash
cd frontend
npm install
npm start
```
The app will be available at `http://localhost:4200`.

### 4. Login
On first startup, an **OWNER account** is automatically created via database migration. Use it to log in and create student/teacher accounts.

---

## 📂 Project Structure

```
matex/
├── backend/                          # Spring Boot API
│   ├── src/main/java/com/matex/api/
│   │   ├── config/                   # Security, CORS, JWT filter
│   │   ├── controller/
│   │   │   ├── owner/                # Account management (OWNER only)
│   │   │   ├── teacher/              # Homework, exercises, assignments, students
│   │   │   └── student/              # Assignments, submissions
│   │   ├── domain/                   # JPA entities
│   │   ├── mapper/                   # Entity ↔ DTO mappers
│   │   ├── repo/                     # Spring Data repositories
│   │   ├── service/                  # Business logic
│   │   └── web/dto/                  # Request/response DTOs
│   └── src/main/resources/
│       ├── application.yml           # Configuration (env var references only)
│       └── db/migration/             # Flyway SQL migrations
│
├── frontend/                         # Angular SPA
│   └── src/app/
│       ├── auth/                     # AuthService, JWT interceptor, route guards
│       ├── pages/
│       │   ├── landing/              # Teacher dashboard (sidebar + stats)
│       │   ├── login/                # Login page
│       │   ├── owner-accounts/       # Account management
│       │   ├── student-dashboard/    # Student dashboard (sidebar + stats)
│       │   ├── student-assignments/  # Student assignment list
│       │   ├── student-assignment-details/  # Exercise view + submission UI
│       │   ├── teacher-create-homework/
│       │   ├── teacher-add-exercise/
│       │   ├── teacher-assign-homework/
│       │   ├── teacher-view-homeworks/
│       │   ├── teacher-students/     # Student list
│       │   └── teacher-student-detail/  # Per-student assignment + submission viewer
│       └── api.service.ts            # Centralized API client
│
└── docs/                             # Documentation (gitignored)
```

---

##  API Endpoints

### Authentication
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| `POST` | `/api/v1/auth/login` | Public | Login with email/password, returns JWT |
| `GET` | `/api/v1/auth/me` | Authenticated | Get current user info from JWT |

### Owner
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| `POST` | `/api/v1/owner/accounts` | OWNER | Create a STUDENT or TEACHER account |
| `GET` | `/api/v1/owner/accounts` | OWNER | List all accounts |
| `DELETE` | `/api/v1/owner/accounts/{id}` | OWNER | Delete an account (not OWNER) |

### Teacher
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| `POST` | `/api/v1/teacher/homeworks` | OWNER, TEACHER | Create homework |
| `GET` | `/api/v1/teacher/homeworks` | OWNER, TEACHER | List homeworks (supports `?recentOnly=true`) |
| `POST` | `/api/v1/teacher/homeworks/{id}/exercises` | OWNER, TEACHER | Add exercise (multipart, optional image) |
| `GET` | `/api/v1/teacher/homeworks/{id}/exercises` | OWNER, TEACHER | List exercises for a homework |
| `POST` | `/api/v1/teacher/homeworks/{id}/assignments` | OWNER, TEACHER | Assign homework to students |
| `GET` | `/api/v1/teacher/students` | OWNER, TEACHER | List all students |
| `GET` | `/api/v1/teacher/students/{id}/assignments` | OWNER, TEACHER | Get student's assignments with delivery status |
| `GET` | `/api/v1/teacher/students/{id}/assignments/{aid}` | OWNER, TEACHER | Full assignment details with submissions |

### Student
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| `GET` | `/api/v1/student/assignments` | STUDENT | List my assignments |
| `GET` | `/api/v1/student/assignments/{id}` | STUDENT | Assignment details with exercises and submissions |
| `POST` | `/api/v1/student/assignments/{id}/exercises/{eid}/submissions` | STUDENT | Submit answer (multipart: text + files) |

---

##  Design Decisions

1. **No public registration** — This is an intentional security choice. In an educational platform, the teacher (OWNER) must control who has access.

2. **JWT over sessions** — Enables stateless backend scaling and clean Angular integration via HTTP interceptors.

3. **Role hierarchy (OWNER > TEACHER > STUDENT)** — Designed to scale. Currently OWNER and STUDENT are actively used, but the TEACHER role is fully wired and ready.

4. **Teacher identity from JWT** — The frontend never sends `teacherId` — it's extracted from the JWT token server-side. This prevents impersonation.

5. **Flyway migrations** — Every database change is versioned. The schema is reproducible from scratch on any environment.

6. **Environment variables for secrets** — No credentials in source code. All secrets live in `.env` (gitignored).

7. **File storage on disk with DB metadata** — Files are stored on disk with UUID names (unguessable). Metadata (original name, content type, size) lives in the database for querying.

---

##  Future Improvements

- [ ] Grading system — teachers can grade individual exercises and leave feedback
- [ ] Real-time notifications — WebSocket-based alerts for new assignments and submissions
- [ ] Student analytics — charts and statistics on submission patterns and performance
- [ ] Bulk operations — import students from CSV, bulk assign homework
- [ ] Rich text editor — Markdown or WYSIWYG for exercise instructions
- [ ] Deployment — Docker multi-stage build for production, CI/CD pipeline

---

