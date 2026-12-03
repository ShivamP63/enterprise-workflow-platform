# Enterprise Workflow Management Platform

A production-style full-stack workflow application for organizing projects, tasks, ownership, and delivery status in one authenticated workspace.

**[Open the live demo](https://enterprise-workflow-demo.vercel.app)** · **[View the source](https://github.com/ShivamP63/enterprise-workflow-platform)**

> The hosted frontend is a real React client connected to the Spring Boot API. It is not a localStorage-only mock: authenticated changes are persisted in PostgreSQL and remain available after a refresh.

## What is implemented

### Authenticated workspace

- Account registration with name, email, and password validation
- Secure password hashing with BCrypt
- Stateless JWT authentication with configurable token lifetime
- Bearer-token authentication for protected API routes
- Sign in, sign out, session restoration, and automatic logout on an expired/invalid token
- User records persisted in PostgreSQL

### Project management

- Create and list projects belonging to the signed-in user
- Open an individual project
- Rename a project
- Track project status: `ACTIVE` or `ARCHIVED`
- Project ownership and membership schema with `OWNER`, `EDITOR`, and `VIEWER` roles
- Access checks on project reads and writes; viewer members cannot modify projects

### Task workflow

- Create tasks inside a project
- Edit task title, details, status, priority, and due date through the API
- Status workflow: `TODO` → `IN_PROGRESS` → `DONE`
- Priority levels: `LOW`, `MEDIUM`, and `HIGH`
- Kanban-style React board grouped by task status
- Open, completed, and total task metrics
- Task and project changes are reloaded from the API after mutations

### Persistence, validation, and operations

- PostgreSQL relational model with foreign keys, indexes, constraints, and cascading project deletion
- Flyway versioned migrations for projects, tasks, users, and project memberships
- Spring validation for required fields, email format, password length, and field-size limits
- Stateless REST API with a health endpoint
- Docker Compose stack for PostgreSQL, Spring Boot, and the React frontend
- GitHub Actions for Maven tests, PostgreSQL CRUD smoke tests, frontend builds, Docker smoke tests, and Playwright browser verification
- AWS deployment workflow that builds and publishes an ARM64 backend image to Amazon ECR

## Architecture

```text
React + TypeScript (Vite)
        │
        │ same-origin /api requests in production
        ▼
Spring Boot 3.5 REST API (Java 21)
        │
        ├── JWT security + BCrypt password hashing
        ├── Project and task services
        └── Flyway migrations
                │
                ▼
        PostgreSQL 16
```

The frontend uses `frontend/vercel.json` to rewrite `/api/:path*` to the deployed HTTPS backend. This keeps browser calls on the Vercel origin instead of exposing a direct browser-to-EC2 API URL. Local development uses configurable CORS origins.

## REST API

All routes use the `/api` prefix. Authentication is required except where marked public.

| Method | Endpoint | Auth | Purpose |
|---|---|---:|---|
| GET | `/api/health` | No | Service health check |
| POST | `/api/auth/register` | No | Create an account and return a JWT |
| POST | `/api/auth/login` | No | Authenticate and return a JWT |
| GET | `/api/projects` | Yes | List projects accessible to the user |
| GET | `/api/projects/{id}` | Yes | Get one accessible project |
| POST | `/api/projects` | Yes | Create a project; the user becomes its owner |
| PATCH | `/api/projects/{id}` | Yes | Rename or archive/activate a project |
| GET | `/api/projects/{projectId}/tasks` | Yes | List project tasks |
| POST | `/api/projects/{projectId}/tasks` | Yes | Create a task |
| PATCH | `/api/tasks/{id}` | Yes | Update task fields or status |

Example authenticated request:

```bash
curl http://localhost:8080/api/projects \
  -H "Authorization: Bearer <jwt>"
```

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite, Playwright |
| Backend | Java 21, Spring Boot 3.5, Spring Web, Spring Security, Spring Data JPA |
| Authentication | JWT (JJWT 0.12.7), BCrypt, stateless security |
| Data | PostgreSQL 16, Flyway, Hibernate/JPA |
| Delivery | Docker, Docker Compose, GitHub Actions, Amazon ECR, AWS EC2 |
| Quality | Maven tests, API smoke tests, Docker smoke tests, Playwright end-to-end tests |

## Run locally

### Prerequisites

- Java 21
- Maven
- Node.js
- Docker Desktop

### Start the complete stack

From the repository root:

```bash
docker compose up -d --build
```

Open:

- Frontend: http://localhost:5173
- API health: http://localhost:8080/api/health
- PostgreSQL: localhost:5433 (published to loopback for local development)

Register a user, create a project, add a task, move it through the board, refresh the page, and verify that the data remains persisted in PostgreSQL.

Stop the stack:

```bash
docker compose down
```

The named PostgreSQL volume is retained unless it is explicitly removed.

### Run checks manually

Backend tests:

```bash
cd backend
mvn test
```

Frontend build:

```bash
cd frontend
npm install
npm run build
```

End-to-end browser test (after the Docker stack is running):

```bash
cd frontend
npm install
npx playwright install --with-deps chromium
npm run test:e2e
```

## Configuration

The backend reads these environment variables:

| Variable | Purpose |
|---|---|
| `SPRING_DATASOURCE_URL` | PostgreSQL JDBC URL |
| `SPRING_DATASOURCE_USERNAME` | Database user |
| `SPRING_DATASOURCE_PASSWORD` | Database password |
| `APP_JWT_SECRET` | JWT signing secret; use a strong value of at least 32 characters |
| `APP_JWT_EXPIRATION` | Token lifetime, for example `PT2H` |
| `APP_CORS_ALLOWED_ORIGINS` | Comma-separated local frontend origins |

The Compose defaults are for local development only. Use separate credentials, secrets, database networking, and operational controls for any non-local environment.

## Verification

The repository's CI workflow verifies:

1. Java unit/service tests
2. API startup against PostgreSQL
3. Registration, authenticated project creation, task creation, status update, and task listing
4. Frontend TypeScript/Vite production build
5. Complete Docker Compose startup
6. Browser registration, project creation, task creation, status transition, page reload, and persistence

The deployed API health check is available through the frontend rewrite at `/api/health`.

## Current scope and next improvements

The current release focuses on a complete authenticated project/task workflow. The data model already includes project membership roles, while member invitation and administration are not exposed in the current UI/API.

Potential next iterations:

- Member invitations and role administration
- Task assignment, comments, activity history, and filtering
- Broader integration and authorization coverage
- Observability, audit logging, and production hardening
- Richer deployment automation and infrastructure management

## Repository layout

```text
backend/                 Spring Boot API, security, services, tests
frontend/                React + TypeScript application and Playwright tests
backend/src/main/resources/db/migration/
                         Flyway schema migrations
docs/                    Architecture, API, progress, and roadmap notes
deploy/                  AWS container deployment script
infra/terraform/         Terraform starter configuration
.github/workflows/       CI checks and AWS image publishing workflow
docker-compose.yml       Local PostgreSQL + API + frontend stack
```

## Portfolio context

This project demonstrates backend-first full-stack engineering with Java, Spring Boot, relational data modeling, authentication, API design, automated testing, containerization, and cloud deployment. It is designed as a portfolio implementation of an enterprise workflow domain rather than a production SaaS product.
