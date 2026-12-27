# JobBridge – Online Job Portal & College Recruitment Management System

Java 17 + Spring Boot 3 + Spring Security + Spring Data JPA (Hibernate) + H2 / MySQL.
The 3D website (HTML, CSS, JavaScript, Three.js, GSAP) is served by Spring Boot from
`src/main/resources/static/index.html` and talks to the backend through REST APIs.

## Run it (5 minutes)
1. Install JDK 17 or newer and Maven 3.9+. Check with `java -version` and `mvn -v`.
2. In this folder run:  `mvn spring-boot:run`
3. Open http://localhost:8080
4. Click Login, choose a role and sign in with a demo account (password for all: `Test@1234`):
   - Applicant: `applicant@jobbridge.test`  (Fresher)
   - HR: `hr@jobbridge.test`
   - Admin: `admin@jobbridge.test`

By default the app uses an in-memory H2 database, so data resets on every restart.

## Use MySQL instead
1. Install MySQL 8. Set environment variables `DB_USER` and `DB_PASSWORD`.
2. Run: `mvn spring-boot:run -Dspring-boot.run.profiles=mysql`
   The `jobbridge` database is created automatically. Tables are created by Hibernate.
3. For anything beyond local testing set `jobbridge.seed-demo-data=false`.

## Project layout
- `model/` – JPA entities (AppUser, Job, JobApplication, AuditLog)
- `repo/` – Spring Data repositories
- `service/` – business rules (duplicate-application block, eligibility, who may set which status)
- `web/` – REST controllers and DTOs
- `config/` – SecurityConfig (BCrypt, roles) and demo data seeder
- `security/` – loads users from the database for login

## REST API (all need login except register and login)
| Method | URL | Who |
|---|---|---|
| POST | /api/auth/register | anyone (applicant) |
| POST | /api/auth/login (form: username, password) | anyone |
| GET | /api/auth/me | logged in |
| GET | /api/jobs | logged in (applicants see open only) |
| POST, PATCH | /api/jobs, /api/jobs/{id}/toggle | admin |
| POST | /api/applications/{jobId} | applicant |
| GET | /api/applications/mine | applicant |
| PATCH | /api/applications/{id}/withdraw | applicant |
| GET | /api/applications | HR, admin |
| PATCH | /api/applications/{id}/status | HR (not "Selected"), admin |
| GET | /api/audit-logs | admin |
| PUT | /api/profile (skills, years) | applicant |
| POST | /api/resume (multipart file) | applicant |
| GET | /api/resume/{userId}/download | HR, admin |
| POST | /api/ai/match | HR, admin |

## AI recruiter assistant (backend part)
HR and admin can ask: "Java professor needs Java, Spring Boot, data structures, Ph.D., 3+ years".
`POST /api/ai/match` reads skills, qualification, experience and the text of uploaded resumes,
scores every active application and returns a ranked list with the matched and missing skills.

Example (after logging in as HR, with the session cookie):
```
POST /api/ai/match
{"requirements":"Java, Spring Boot, Hibernate, Ph.D., 3+ years","jobId":null,"category":null,"limit":10}
```
Scoring: skills 60%, experience 25%, qualification 15%. A skill in the profile counts fully,
a skill found only in the resume counts 70%. Every result explains its score.
The matching logic is in `ai/` and has no Spring dependency, so it is easy to unit test.
Next step: a chat screen in the HR dashboard, and Claude API for natural conversation and explanations.

Resumes: `POST /api/resume` (applicant, PDF or DOCX, max 5 MB, content checked, stored outside the web folder under a random name).
HR downloads through `GET /api/resume/{userId}/download`, which is written to the audit log.

## Done so far vs next
Real (database + security): registration, login, roles, jobs, applying, application tracking,
HR status changes, admin vacancies and approval, audit log.

Still demo-only in the browser: HR accounts, departments, interviews, college branding.

## Security TODO before any real deployment
- Turn CSRF protection on (cookie token) and send the token from the frontend.
- Secure resume upload with type and size checks, stored outside the web folder.
- HTTPS, strong admin password, seed data off, secrets from environment variables.
