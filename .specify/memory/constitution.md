# SelfService-S7-API Constitution

<!--
  Sync Impact Report:
  - Version: 1.0.1 (Clarification Update)
  - Date: 2026-03-13
  - Previous Version: 1.0.0
  - Changes:
    * Added "Project Evolution Phases" section
    * Clarified Principle II (Database Integrity) applies to Phase 1
    * Clarified Principle III (API Compatibility) applies to Phase 1
    * Future phases MAY add new features (tables, endpoints, queries) when explicitly requested
    * Core principles (Hexagonal Architecture, Domain Purity, Transactions) apply to all phases
  - Templates Status: ✅ All templates compatible
  - Follow-up: None
  - Complementary Files:
    - architecture.md (Hexagonal architecture details)
    - database.md (Database and stored procedure policies)
    - api-contracts.md (API compatibility rules)
    - patterns.md (Domain patterns and use cases)
    - testing.md (Testing strategy and guidelines)
-->

## Core Principles

### I. Hexagonal Architecture (Ports & Adapters)

The project MUST follow Hexagonal Architecture with strict dependency flow:
- **Domain Layer**: ZERO external dependencies (pure C# only)
- **Application Layer**: Orchestrates use cases, depends ONLY on Domain
- **Infrastructure Layer**: Implements ports defined in Domain, depends on Domain + Application
- **Presentation Layer (API)**: Controllers and DTOs, depends ONLY on Application

**Dependency Rule**: Dependencies flow INWARD only (Presentation → Application → Domain ← Infrastructure)

**Rationale**: Ensures testability, maintainability, and independence from frameworks. The domain remains pure business logic without coupling to databases, APIs, or external services.

**See**: `.specify/memory/architecture.md` for detailed layer rules and dependency injection patterns.

---

### II. Database Integrity (Zero Changes Policy - Phase 1)

**FOR PHASE 1 (Current Migration)**: The existing SQL Server database and stored procedures MUST NOT be modified, unless the change is explicitly requested and approved.

**Phase 1 Restrictions**:
- ❌ NO new stored procedures creation
- ❌ NO modifications to existing stored procedures
- ❌ NO database schema changes (tables, columns, constraints)
- ❌ NO EF Core migrations (NEVER run `dotnet ef migrations add` or `dotnet ef database update`)

**All database operations MUST**:
- Execute existing stored procedures via EF Core raw SQL (`FromSqlRaw`, `ExecuteSqlRawAsync`)
- Use output parameters for status codes
- Map results to Domain entities

**Future Phases**: New features MAY use new tables or direct EF Core queries, but ONLY when explicitly requested. Existing database schema remains untouched.

**Rationale**: The database is shared with legacy systems. Phase 1 focuses on transparent migration without disrupting existing applications. Future growth is controlled and intentional.

**See**: `.specify/memory/database.md` for stored procedure execution patterns and EF Core configuration.

---

### III. API Backward Compatibility (Phase 1 - Non-Negotiable)

**FOR PHASE 1 (Current Migration)**: Existing API contracts MUST maintain 100% backward compatibility with the React Native frontend.

**Phase 1 Restrictions**:
- ❌ NO changes to existing endpoint routes
- ❌ NO changes to existing request/response formats
- ❌ NO changes to HTTP status codes
- ❌ NO changes to JWT token structure

**Required Contracts (Phase 1)**:
- `POST /api/SecurityExternalApp/Login` → Exact same response format
- `POST /api/SecurityExternalApp/validateToken` → Same token refresh logic
- `POST /instance/general/baseaddress` → Same instance resolution

**Future Phases**: New endpoints and features MAY be added (e.g., `/api/v2/...`, new authentication methods), but ONLY when explicitly requested. Existing Phase 1 endpoints remain unchanged unless breaking changes are explicitly approved and coordinated with mobile team.

**Rationale**: The mobile frontend is already deployed and depends on exact API contracts. Phase 1 must be transparent. Future growth can add new APIs without breaking existing ones.

**See**: `.specify/memory/api-contracts.md` for complete contract specifications and validation rules.

---

### IV. Domain Purity

Domain entities MUST have NO dependencies on external libraries or frameworks.
- Use private setters and factory methods (`User.Create(...)`)
- Business logic belongs in Domain entities/services
- Value objects enforce validation (e.g., `Email.Create()`)
- Interfaces (ports) are defined in Domain, implemented in Infrastructure

**Prohibited in Domain**:
- ❌ EF Core attributes (`[Required]`, `[Key]`)
- ❌ JSON serialization attributes
- ❌ Framework dependencies (`Microsoft.*`, `System.ComponentModel.*`)
- ❌ Database-specific types

**Rationale**: Pure domain ensures the business logic can be tested in isolation and is not coupled to infrastructure concerns.

**See**: `.specify/memory/patterns.md` for entity patterns, value objects, and domain service examples.

---

### V. Transaction Management

All use cases that modify data MUST use transactions with proper rollback handling.
- Begin transaction at start of use case
- Commit on success
- Rollback on any exception
- Use `IUnitOfWork` pattern for transaction coordination

**Example Pattern**:
```csharp
await _unitOfWork.BeginTransactionAsync(cancellationToken);
try
{
    // 1. Execute stored procedures
    // 2. Perform business logic
    // 3. Save changes
    await _unitOfWork.CommitTransactionAsync(cancellationToken);
}
catch
{
    await _unitOfWork.RollbackTransactionAsync(cancellationToken);
    throw;
}
```

**Rationale**: Ensures data consistency when executing multiple stored procedures or database operations.

---

## Project Evolution Phases

### Phase 1: Transparent Migration (Current)

The current phase focuses on **100% transparent migration** from the legacy .NET Framework API to .NET 8 with Hexagonal Architecture.

**Phase 1 Constraints (STRICT)**:
- ✅ Zero database changes (no new tables, no schema modifications)
- ✅ Zero stored procedure changes (use existing SPs only)
- ✅ 100% API backward compatibility (exact same contracts)
- ✅ No new endpoints (migrate existing ones only)
- ✅ No breaking changes to frontend

**Goal**: Replace legacy backend while frontend remains completely unaware of the change.

---

### Future Phases: Growth & New Features

After Phase 1 is complete and stable, the project will evolve to add new functionality.

**Future phases MAY include** (only when explicitly requested):
- ✅ **New API endpoints** (e.g., `/api/v2/...` or entirely new routes)
- ✅ **New database tables** (for new features, not touching existing schema)
- ✅ **Direct EF Core queries** (without stored procedures for new features)
- ✅ **New authentication methods** (e.g., OAuth, Azure AD)
- ✅ **GraphQL endpoints** (alongside REST)
- ✅ **Microservices split** (if needed for scalability)

**Critical Rule**: ALL changes in future phases MUST be:
1. **Explicitly requested** by the project owner
2. **Documented** in the specification before implementation
3. **Non-breaking** to existing Phase 1 functionality (unless explicitly approved)
4. **Versioned** if they affect existing contracts (e.g., `/api/v2/...`)

**Rationale**: The project starts as a migration but is designed to grow. However, growth is controlled and intentional, never accidental. The constitution principles (Hexagonal Architecture, Domain Purity, Transaction Management) remain valid in all phases.

---

## Technology Stack

### Required Technologies
- **.NET 8.0** (LTS)
- **ASP.NET Core 8** for Web API
- **Entity Framework Core 8** for database access (NO migrations, only SP execution)
- **SQL Server** (existing database, read-only schema)
- **JWT Authentication** with `HmacSha512Signature` algorithm
- **Serilog** for structured logging

### Dependency Injection
- Use native `Microsoft.Extensions.DependencyInjection`
- Register services by interface (`IUserRepository`, `IAuthenticationService`)
- Scoped lifetime for repositories and use cases
- Singleton for configuration-based services (`ITokenService`)

### Configuration
- Environment variables OVERRIDE appsettings.json
- Required env vars: `DB_CONNECTION_STRING`, `JWT_SECRET_KEY`, `RSA_KEY`
- Use `IConfiguration` with fallback: `Environment.GetEnvironmentVariable() ?? configuration["Key"]`

---

## Testing Strategy

### Testing Approach
Tests are **recommended but not mandatory**. Testing is performed until the project owner approves that the functionality works as expected.

### Recommended Tests
- **Use Cases**: Test business logic with mocked repositories
- **API Endpoints**: Integration tests with TestServer for critical endpoints (Login, ValidateToken)
- **Domain Entities**: Unit tests for complex validation logic
- **Stored Procedure Execution**: Integration tests against test database

### Testing Guidelines
- Use xUnit or NUnit
- Mock interfaces from Domain layer (`IUserRepository`, `IAuthenticationService`)
- Use `WebApplicationFactory` for API integration tests
- Test error scenarios (401, 400, 500 responses)

**See**: `.specify/memory/testing.md` for detailed testing patterns and examples.

---

## Security Requirements

### Authentication & Authorization
- JWT tokens signed with `HmacSha512Signature`
- Minimum 256-bit secret key (`JWT_SECRET_KEY`)
- Token expiration: 60 minutes (configurable)
- Refresh token expiration: 120 minutes (configurable)

### Password Encryption
- Passwords stored encrypted in database (RSA)
- Decryption service implements `IPasswordEncryptionService`
- RSA key stored in environment variable (`RSA_KEY`)

### Input Validation
- Validate all user inputs at API layer
- Use FluentValidation or Data Annotations
- Return 400 Bad Request for validation errors
- Sanitize inputs to prevent SQL injection (use parameterized SPs)

### Sensitive Data
- NEVER store secrets in `appsettings.json`
- Use environment variables for: connection strings, JWT keys, encryption keys
- NEVER log sensitive data (passwords, tokens, personal info)

---

## Error Handling

### Global Exception Middleware
- `ExceptionHandlingMiddleware` catches all unhandled exceptions
- Returns consistent JSON error format:
  ```json
  {
    "message": "Error message",
    "error": true,
    "statusCode": 500,
    "details": "Stack trace (Development only)"
  }
  ```

### HTTP Status Codes
- **200**: Success
- **400**: Bad request (validation errors)
- **401**: Unauthorized (invalid credentials or expired token)
- **404**: Not found
- **500**: Internal server error

### Logging
- Use `ILogger<T>` for structured logging
- Log levels: Information (normal flow), Warning (recoverable errors), Error (exceptions)
- Include context: userId, operation, parameters
- Audit log to database via `[dbo].[Bitacora_Insert]` SP

---

## Governance

### Constitution Amendments
- Changes require: documentation of change reason, updated version following semantic versioning
- Version format: `MAJOR.MINOR.PATCH`
  - **MAJOR**: Breaking changes to core principles
  - **MINOR**: New principles or sections added
  - **PATCH**: Clarifications, typos, non-semantic changes
- Update `LAST_AMENDED_DATE` when changes are made

### Code Review Requirements
- All changes must verify compliance with core principles
- Check: dependency flow, no DB changes, API compatibility, domain purity, transaction usage
- Use checklist from `.specify/templates/checklist-template.md`

### Runtime Development Guidance
- Refer to `CLAUDE.md` for day-to-day development guidance
- Refer to complementary files in `.specify/memory/` for specific areas:
  - Architecture details → `architecture.md`
  - Database operations → `database.md`
  - API contracts → `api-contracts.md`
  - Domain patterns → `patterns.md`
  - Testing strategies → `testing.md`
  - Development workflow → `workflow.md` (GitFlow, spec management, branching)

---

**Version**: 1.0.1
**Ratified**: 2026-03-13
**Last Amended**: 2026-03-13
