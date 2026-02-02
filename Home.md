# Helmes Sectors — Technical Documentation

## Overview

Full-stack application for managing sector-based applications with user authentication.

**Repository:** https://github.com/edgsel/helmes-sectors

### Features
- User registration and authentication (JWT)
- Create, view, and edit applications
- Hierarchical sector selection (tree structure)
- Input validation (frontend + backend)

---

## Tech Stack

### Backend

| Technology | Version | Why |
|------------|---------|-----|
| Java | 25 | Latest features, modern syntax, virtual threads ready |
| Spring Boot | 4.x | Industry standard, rapid development, excellent ecosystem |
| PostgreSQL | 18 | Reliable RDBMS, great performance, JSON support |
| Liquibase | 4.x | Database version control, migration management, rollback capabilities |
| JWT (jjwt) | 0.13 | Stateless authentication, scalability, widely adopted |
| Gradle | 9.2 | Faster builds than Maven, flexible configuration |

### Frontend

| Technology | Version | Why |
|------------|---------|-----|
| Angular | 21 | Standalone components, signals, strict typing, full framework |
| TypeScript | ~5.9 | Type safety, better IDE support, fewer runtime errors |


### Infrastructure

| Technology | Why |
|------------|-----|
| Docker Compose | Single command to run entire environment |
| GitHub Actions | CI/CD integrated with repository |
| Testcontainers | Integration testing with real PostgreSQL |

---

## Architecture

### Backend Structure

```
src/main/java/com/helmes/
├── config/            # Configurations (JWT, Request logging, Global exception handler etc.)
├── controller/        # REST API endpoints
├── dto/               # Request/Response objects
├── exception/         # Custom exceptions
├── mapper/            # Entity ↔ DTO conversions
├── model/             # JPA entities
├── projection/        # JPA projections
├── repository/        # Data access layer (Spring Data JPA)
└── service/           # Business logic layer
```

**Why this structure:**
- Clear separation of concerns
- Each layer has single responsibility
- Easy to test in isolation
- Easy to scale and maintain

### Frontend Structure

```
src/app/
├── core/
│   ├── api/           # API services
│   ├── guards/        # Route protection
│   ├── services/      # Auth, notification service
│   ├── interceptors/  # JWT injection, error handling
│   └── services/      # Auth, notification service
├── features/
│   ├── applications/  # Application CRUD components
│   └── auth/          # Login, registration components
└── shared/
    ├── components/    # Reusable UI components
    └── models/        # TypeScript interfaces
```

**Why this structure:**
- Feature-based organization
- Shared components reduce duplication
- Core services are singletons

---

## API Design

### Principles
- RESTful conventions
- API versioning (`/api/v1/`)
- Consistent error responses
- JWT Bearer authentication for protected routes

### Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/api/v1/users/register` | Register new user | No |
| POST | `/api/v1/users/login` | Authenticate user | No |
| GET | `/api/v1/users/applications` | Get all user applications | Yes |
| POST | `/api/v1/users/applications` | Create application | Yes |
| GET | `/api/v1/users/applications/{id}` | Get application by ID | Yes |
| PUT | `/api/v1/users/applications/{id}` | Update application | Yes |
| GET | `/api/v1/sectors/tree` | Get sectors tree | Yes |

### Error Response Format

```json
{
  "code": "VALIDATION_ERROR",
  "description": "Name cannot be empty"
}
```

### Error Codes
- `VALIDATION_ERROR` — Input validation failed
- `INVALID_CREDENTIALS` — Authentication failed
- `APPLICATION_NOT_FOUND` — Application doesn't exist or access denied
- `SECTORS_NOT_FOUND` — One or more sectors don't exist
- `PARENT_SECTOR_SELECTED` — Cannot select non-leaf sectors
- `USER_EXISTS` — Username already taken
- `MALFORMED_REQUEST` — Invalid JSON format

---

## Database Design

### ER Diagram

```
┌──────────────┐       ┌──────────────────────┐       ┌──────────────┐
│    users     │       │    applications      │       │   sectors    │
├──────────────┤       ├──────────────────────┤       ├──────────────┤
│ id (PK)      │───┐   │ id (PK, UUID)        │   ┌───│ id (PK)      │
│ username     │   │   │ user_id (FK)         │───┘   │ parent_id(FK)│──┐
│ password_hash│   └──►│ applicant_name       │       │ name         │  │
│ created_at   │       │ agreed_to_terms      │       │ sector_level │  │
│ updated_at   │       │ created_at           │       │ created_at   │  │
└──────────────┘       │ updated_at           │       │ updated_at   │◄─┘
                       └──────────────────────┘       └──────────────┘
                                 │                           │
                                 │    ┌───────────────────┐  │
                                 └───►│application_sectors│◄─┘
                                      ├───────────────────┤
                                      │ application_id(FK)│
                                      │ sector_id (FK)    │
                                      └───────────────────┘
```

### Key Decisions

| Decision | Reasoning |
|----------|-----------|
| UUID for applications | Security (non-guessable), distributed-friendly |
| Self-referencing sectors | Natural tree structure, single table, efficient queries |
| Many-to-many for sectors | User can select multiple sectors per application |
| `sector_level` column | Optimize tree building, avoid recursive queries |

---

## Security

### Authentication
- **Password hashing:** BCrypt with salt
- **JWT tokens:** Signed with HS256, 1 hour expiration
- **Token storage:** LocalStorage (frontend)

### Authorization
- Protected routes require valid JWT
- Users can only access their own applications
- JWT validated on every request via filter

### Input Validation

| Layer | What | How |
|-------|------|-----|
| Frontend | Form validation | Angular Reactive Forms, Validators |
| Backend | DTO validation | Jakarta Validation (`@Valid`, `@Size`, `@Pattern`) |
| Backend | Business rules | Service layer checks |

### Protection Against

| Threat | Protection |
|--------|------------|
| SQL Injection | Parameterized queries (Spring Data JPA) |
| Invalid sectors | Validate sector IDs exist and are leaf nodes |
| Unauthorized access | JWT verification, user-scoped queries |
| Malformed requests | Global exception handler |

---

## Testing Strategy

### Test Types

| Type | Location | Tools | Purpose |
|------|----------|-------|---------|
| Unit | `src/test/` | JUnit 5, Mockito, AssertJ | Test services, mappers in isolation |
| Integration | `src/integrationTest/` | Testcontainers, WebTestClient | Test full request flow with real DB |

### Coverage

**Unit Tests:**
- `UserServiceTest` — registration, authentication logic
- `ApplicationServiceTest` — CRUD operations, validation
- `SectorServiceTest` — tree building
- `JwtServiceTest` — token generation, parsing

**Integration Tests:**
- `UserControllerIT` — register, login endpoints
- `ApplicationControllerIT` — full CRUD flow
- `SectorControllerIT` — tree endpoint

### Running Tests

```bash
# Unit tests only
./gradlew test

# Integration tests only
./gradlew integrationTest

# All tests
./gradlew check
```

---

## Trade-offs

| Decision | Pros | Cons | Why I Chose It |
|----------|------|------|----------------|
| JWT without refresh token | Simpler implementation | User must re-login after 1 hour | Sufficient for test assignment scope |
| Only leaf sectors selectable | Simpler logic, fewer edge cases | Less flexible | Not specified in requirements, KISS principle |
| No pagination | Simpler API | Won't scale for large datasets | Test assignment unlikely to have many records |
| LocalStorage for JWT | Simple, persists across tabs | XSS vulnerable | Acceptable for demo, would use httpOnly cookies in production |
| Singleton Testcontainer | Fast tests, stable connections | Shared state between tests | Cleanup in `@BeforeEach` handles isolation |

---

## What I Would Improve

Given more time or production requirements:

### Backend
- [ ] Refresh tokens for JWT
- [ ] Redis caching for sectors (rarely change)
- [ ] Pagination and sorting for applications list
- [ ] Rate limiting for auth endpoints
- [ ] Logging (more info, auditing)
- [ ] DTO auto-generation based on OpenAPI spec

### Frontend
- [ ] E2E tests with Playwright
- [ ] i18n support

### Infrastructure
- [ ] ELK stack for logging
- [ ] Separate environments (dev, staging, prod)

### Security
- [ ] HTTPS everywhere
- [ ] httpOnly cookies for JWT
- [ ] CSRF protection
- [ ] CORS configuration (Currently handled via Angular proxy in development. For production, would configure allowed origins on backend)
- [ ] Content Security Policy headers
- [ ] Dependency vulnerability scanning
