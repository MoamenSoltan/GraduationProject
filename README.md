# Graduation Project

A full-stack university management system for handling admissions, academic structure, courses, students, instructors, announcements, quizzes, assignments, file uploads, and AI-assisted PDF/image processing.

The project is split into a React frontend and a Spring Boot REST API backend by MySQL.

## Features

- Student admission and registration workflow
- JWT authentication with access and refresh tokens
- Role-based access for administrators, instructors, and students
- Student profiles, courses, semesters, grades, payments, and announcements
- Instructor profiles, course rosters, announcements, materials, quizzes, tasks, and grading
- Administrator approval/rejection workflows, course and semester management, and student promotion
- File uploads, CSV/PDF exports, email verification, and password reset
- PDF summarization through OpenRouter and image analysis through Gemini
- Swagger/OpenAPI documentation

## Technology Stack

### Frontend

- React 18
- Vite 6
- React Router
- Tailwind CSS
- Material UI
- Axios

### Backend

- Java 17
- Spring Boot 3.4
- Spring Security and JWT
- Spring Data JPA
- Spring WebFlux
- Flyway
- MySQL
- Spring Mail
- OpenAPI / Swagger
- OpenCSV

## Architecture

The frontend communicates with the backend through REST endpoints using Axios. The backend follows a layered structure:

```text
Controller -> Service -> Repository -> MySQL
     |           |
     |           -> External services (SMTP, OpenRouter, Gemini)
     |
     -> DTO / response mapping
```

JPA entities represent students, instructors, courses, semesters, announcements, materials, quizzes, tasks, submissions, and authentication data. JWT filtering and Spring Security enforce role-based access to protected endpoints.

## User Roles

| Role | Main responsibilities |
|---|---|
| Student | Register, complete profile information, view and join courses, submit tasks and quizzes, track results, and access announcements |
| Instructor | Manage course materials and announcements, create tasks and quizzes, review submissions, and assign grades |
| Administrator | Approve or reject registrations, manage students and instructors, create semesters and courses, assign course data, and promote students |

## Typical Workflows

1. A student submits a registration request with personal information and supporting images.
2. An administrator reviews the pending submission and approves or rejects it.
3. The approved user logs in and receives JWT access and refresh tokens.
4. The administrator creates semesters and courses and assigns users to academic structures.
5. Instructors manage course content, quizzes, tasks, and grades.
6. Students view course material, submit work, and access their results.

## Authentication

- Public endpoints include login, registration, password recovery, and Swagger documentation.
- Protected endpoints require a valid access token.
- `/auth/refreshToken` issues a new access token using the refresh-token flow.
- `/auth/me` returns the authenticated user's information.
- Admin, instructor, and student routes are restricted by Spring Security authorities.

The frontend refresh-hook and protected-route components are located in `frontend/hooks/` and `frontend/components/`.

## Project Structure

```text
GraduationProject/
├── backend/
│   ├── src/main/java/org/example/backend/
│   │   ├── config/       # Security, JWT, CORS, and OpenAPI configuration
│   │   ├── controller/   # REST controllers
│   │   ├── dto/          # Request and response models
│   │   ├── entity/       # JPA entities
│   │   ├── exception/    # API exception handling
│   │   ├── mapper/       # Entity and DTO mapping
│   │   ├── repository/   # Spring Data repositories
│   │   ├── service/      # Business logic and integrations
│   │   └── util/         # Shared response and authentication helpers
│   ├── src/main/resources/
│   │   ├── application.properties
│   │   └── db/migration/
│   └── uploads/images/
└── frontend/
    ├── api/              # Axios API clients
    ├── components/       # Shared UI components
    ├── contexts/         # Application context providers
    ├── hooks/            # Authentication and refresh-token hooks
    ├── pages/            # Registration and dashboard pages
    ├── src/              # React entry point and application routes
    └── utils/            # Frontend utilities
```

## Prerequisites

- JDK 17
- Maven or the included Maven Wrapper
- Node.js and npm
- MySQL 8 or compatible MySQL server
- SMTP email account for password recovery
- OpenRouter and/or Gemini API credentials for AI features

## Database Setup

Create a MySQL database:

```sql
CREATE DATABASE graduation_project;
```

The backend is configured with JPA schema mode set to `none`. Migration files are available in `backend/src/main/resources/db/migration/`, while Flyway is currently disabled in `application.properties`. Apply a database backup or migration strategy manually when setting up a fresh environment.

## Backend Configuration

Set the variables referenced by `backend/src/main/resources/application.properties` in the environment running the backend.

| Variable | Purpose |
|---|---|
| `DATASOURCE_URL` | MySQL JDBC URL |
| `DATASOURCE_USERNAME` | Database username |
| `DATASOURCE_PASSWORD` | Database password |
| `FRONTEND_URLS` | Allowed frontend origins |
| `SERVER_PORT` | Backend server port |
| `SERVER_NAME` | Spring application name |
| `SECURITY_JWT_SECRET` | JWT signing secret |
| `SECURITY_JWT_EXPIRATION` | Access-token lifetime in milliseconds |
| `SECURITY_JWT_REFRESH_EXPIRATION` | Refresh-token lifetime in milliseconds |
| `FILE_UPLOAD_DIR` | Local directory used for uploaded files |
| `FILE_BASE_URL` | Public URL prefix for uploaded files |
| `MAIL_USERNAME` | SMTP account username |
| `MAIL_PASSWORD` | SMTP account password |
| `OPENROUTER_API_URL` | OpenRouter chat-completions endpoint |
| `OPENROUTER_API_KEY` | OpenRouter API key |
| `OPENROUTER_REFERER` | OpenRouter referrer value |
| `GEMINI_API_URL` | Gemini API endpoint |
| `GEMINI_API_KEY` | Gemini API key |
| `FLYWAY_USER` | Optional Flyway database username |
| `FLYWAY_PASSWORD` | Optional Flyway database password |

Example Linux/macOS values:

```bash
export DATASOURCE_URL="jdbc:mysql://localhost:3306/graduation_project"
export DATASOURCE_USERNAME="root"
export DATASOURCE_PASSWORD="your-database-password"
export FRONTEND_URLS="http://localhost:5173"
export SERVER_PORT="8080"
export SERVER_NAME="backend"
export SECURITY_JWT_SECRET="replace-with-a-long-random-secret"
export SECURITY_JWT_EXPIRATION="1800000"
export SECURITY_JWT_REFRESH_EXPIRATION="604800000"
export FILE_UPLOAD_DIR="/absolute/path/to/backend/uploads/images"
export FILE_BASE_URL="http://localhost:8080/api/files/uploads/"
export MAIL_USERNAME="your-email@example.com"
export MAIL_PASSWORD="your-mail-password"
export OPENROUTER_API_URL="https://openrouter.ai/api/v1/chat/completions"
export OPENROUTER_API_KEY="your-openrouter-key"
export OPENROUTER_REFERER="http://localhost:8080"
export GEMINI_API_URL="https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash-exp"
export GEMINI_API_KEY="your-gemini-key"
```

Do not commit real credentials or API keys. Rotate any credentials that have already been checked into version control.

## Run the Backend

```bash
cd backend
./mvnw spring-boot:run
```

On Windows:

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

The API runs on `http://localhost:8080` by default.

- Swagger UI: `http://localhost:8080/swagger-ui.html`
- OpenAPI JSON: `http://localhost:8080/v3/api-docs`

## Run the Frontend

```bash
cd frontend
npm install
npm run dev
```

Vite normally serves the frontend at `http://localhost:5173`.

The Axios base URL is currently set to `http://localhost:8080` in `frontend/api/axios.js`. Update it when the backend runs on a different host or port.

## Frontend Scripts

```bash
npm run dev     # Start the development server
npm run build   # Create a production build
npm run preview # Preview the production build
npm run lint    # Run ESLint
```

## Testing

Run the backend context test:

```bash
cd backend
./mvnw test
```

The frontend does not currently define a dedicated test script. Use `npm run build` and `npm run lint` to verify the React application.

## Docker: Backend

Build and run the Spring Boot image:

```bash
cd backend
docker build -t graduation-backend .
docker run --env-file .env -p 8080:8080 graduation-backend
```

The `.env` file can contain the backend environment variables listed above. Make sure `DATASOURCE_URL` is reachable from inside the container and mount or configure `FILE_UPLOAD_DIR` for persistent uploads.

## Main API Areas

- `/auth/**` - Login, registration, refresh, and current-user endpoints
- `/admin/**` - Approvals, users, semesters, courses, and student promotion
- `/student/**` - Student profiles, courses, semesters, announcements, and instructors
- `/instructor/**` - Instructor profiles, courses, students, and announcements
- `/task/**` - Instructor task management and student submissions
- `/student/quiz/**` and `/instructor/quiz/**` - Quiz workflows
- `/material/**` - Course materials
- `/forgot-password/**` - Password recovery
- `/api/files/**` - Uploaded file access
- `/summarize` and `/analyze` - AI integrations
