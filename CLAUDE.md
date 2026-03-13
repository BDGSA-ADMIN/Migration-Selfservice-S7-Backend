# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **migration project** to rebuild the SelfService-S7 API backend using .NET 8.0 with **Hexagonal Architecture** (Ports & Adapters). The project migrates authentication and authorization functionality from a legacy .NET API to a modern, maintainable architecture while maintaining 100% backward compatibility with the React Native mobile frontend.

**Key Constraint**: The existing SQL Server database and stored procedures **MUST NOT be modified**. All database interactions use existing stored procedures.

## Architecture

### Hexagonal Architecture (Ports & Adapters)

```
Presentation (API) → Application (Use Cases) → Domain (Business Logic) ← Infrastructure (Data Access)
```

**Dependency Flow**: Presentation → Application → Domain ← Infrastructure

**Core Principles**:
- Domain layer has ZERO external dependencies
- Infrastructure implements interfaces (ports) defined in Domain
- Application orchestrates use cases using domain entities and ports
- Presentation (API controllers) depends only on Application

### Project Structure

```
SelfService-S7-API/
├── src/
│   ├── SelfService.Api/              # Controllers, DTOs, Middleware
│   ├── SelfService.Application/      # Use Cases, Services, Application DTOs
│   ├── SelfService.Domain/           # Entities, Value Objects, Interfaces (Ports)
│   └── SelfService.Infrastructure/   # EF Core, Repositories, External Services
└── tests/
    ├── SelfService.UnitTests/
    └── SelfService.IntegrationTests/
```

### Layer Dependencies

- **SelfService.Api** → references Application
- **SelfService.Application** → references Domain
- **SelfService.Infrastructure** → references Domain + Application
- **SelfService.Domain** → NO external references (pure C#)

## Common Commands

### Building and Running

```bash
# Restore dependencies
dotnet restore

# Build the solution
dotnet build

# Run the API (Development)
cd src/SelfService.Api
dotnet run --environment Development

# Run with watch (auto-reload)
dotnet watch run --environment Development

# Build for Release
dotnet build -c Release

# Publish
dotnet publish -c Release -o ./publish
```

### Testing

```bash
# Run all tests
dotnet test

# Run tests with coverage
dotnet test /p:CollectCoverage=true /p:CoverageReportsDirectory=./coverage

# Run specific test project
dotnet test tests/SelfService.UnitTests

# Run tests in watch mode
dotnet watch test --project tests/SelfService.UnitTests
```

### Database Operations

**CRITICAL**: Do NOT create or run EF Core migrations. The database already exists.

```bash
# Verify database connectivity (create a simple test)
# NO migrations: dotnet ef migrations add ...  ❌
# NO database updates: dotnet ef database update  ❌
```

## Key Implementation Patterns

### 1. Stored Procedure Execution

All database operations use existing stored procedures. Use EF Core's raw SQL execution:

```csharp
// UserRepository.cs example
var userNameParam = new SqlParameter("@pUserName", userName);
var statusCodeParam = new SqlParameter("@pStatusCode", SqlDbType.Int)
{
    Direction = ParameterDirection.Output
};

var result = await _context.Users
    .FromSqlRaw(
        "EXEC [Security].[User_GetAuthenticationData] @pUserName, @pApplication, @pStatusCode OUTPUT",
        userNameParam,
        applicationParam,
        statusCodeParam)
    .AsNoTracking()
    .FirstOrDefaultAsync(cancellationToken);
```

### 2. Use Case Pattern

Each business operation is a separate use case class:

```csharp
// LoginUseCase.cs structure
public class LoginUseCase
{
    private readonly IUnitOfWork _unitOfWork;
    private readonly IAuthenticationService _authService;
    private readonly ITokenService _tokenService;

    public async Task<AuthenticationResult> ExecuteAsync(
        string userName,
        string password,
        string instance,
        CancellationToken cancellationToken)
    {
        await _unitOfWork.BeginTransactionAsync(cancellationToken);
        try
        {
            // 1. Get user authentication data (SP call)
            // 2. Validate credentials
            // 3. Generate JWT token
            // 4. Save token to database (SP call)
            // 5. Audit login (SP call)
            await _unitOfWork.CommitTransactionAsync(cancellationToken);
            return AuthenticationResult.Success(token, userInfo);
        }
        catch
        {
            await _unitOfWork.RollbackTransactionAsync(cancellationToken);
            throw;
        }
    }
}
```

### 3. Domain Entities

Entities use private setters and factory methods:

```csharp
public class User
{
    public int Id { get; private set; }
    public string UserName { get; private set; }

    private User() { } // For EF Core

    public static User Create(int id, string userName, ...)
    {
        return new User { Id = id, UserName = userName, ... };
    }

    // Business logic methods
    public bool ValidatePassword(string plainPassword, IPasswordEncryptionService service)
    {
        var decrypted = service.Decrypt(EncryptedPassword);
        return plainPassword == decrypted;
    }
}
```

### 4. Repository Implementation

Repositories implement domain interfaces and handle SP calls:

```csharp
// Domain/Interfaces/Repositories/IUserRepository.cs
public interface IUserRepository
{
    Task<User?> GetUserAuthenticationDataAsync(string userName, string application, CancellationToken ct);
}

// Infrastructure/Persistence/Repositories/UserRepository.cs
public class UserRepository : IUserRepository
{
    private readonly SelfServiceDbContext _context;

    public async Task<User?> GetUserAuthenticationDataAsync(...)
    {
        // Execute [Security].[User_GetAuthenticationData] SP
        // Map results to User entity
    }
}
```

## Critical Stored Procedures

| Stored Procedure | Schema | Purpose |
|-----------------|--------|---------|
| `User_GetAuthenticationData` | Security | Get user credentials and auth mode |
| `User_SharedData_Get` | dbo | Get user profile data (name, email, role) |
| `User_Token_Set` | Security | Save JWT token to database |
| `Bitacora_Insert` | dbo | Audit log insertion |

**These SPs MUST NOT be modified**. If SP behavior needs to change, coordinate with DBA team.

## Environment Configuration

### Required Environment Variables

```bash
# Database
DB_CONNECTION_STRING="Server=localhost;Database=Sigma7;User Id=sa;Password=***;TrustServerCertificate=True;"

# JWT
JWT_SECRET_KEY="YourSecretKey256BitsMinimum"  # Min 256 bits
JWT_EXPIRATION_MINUTES="60"
JWT_REFRESH_EXPIRATION_MINUTES="120"

# Encryption (for password decryption)
RSA_KEY="<RSAKeyValue>...</RSAKeyValue>"

# Environment
ASPNETCORE_ENVIRONMENT="Development|Staging|Production"
```

### Configuration Hierarchy

1. Environment variables (highest priority)
2. appsettings.{Environment}.json
3. appsettings.json (lowest priority)

Always check for environment variables first:
```csharp
var secretKey = Environment.GetEnvironmentVariable("JWT_SECRET_KEY")
    ?? configuration["Jwt:SecretKey"]
    ?? throw new InvalidOperationException("JWT Secret Key not configured");
```

## API Contracts (DO NOT BREAK)

The React Native frontend depends on these exact contracts. **DO NOT modify** response formats:

### Login Endpoint
```http
POST /api/SecurityExternalApp/Login
Content-Type: application/json

{
  "baseAddress": "https://api.example.com",
  "instance": "BDG-QA",
  "user": "usuario@example.com",
  "password": "password"
}

Response:
{
  "data": {
    "token": "eyJhbGci...",
    "email": "usuario@example.com",
    "fullName": "Juan Pérez",
    "logo": "https://...",
    "role": "Administrador",
    "roleCode": "ADMIN",
    "uploadLSize": 5242880
  },
  "message": "Autenticación exitosa",
  "error": false
}
```

### Validate Token Endpoint
```http
POST /api/SecurityExternalApp/validateToken
token: {JWT_TOKEN}  # Header

Response:
{
  "data": {
    "token": "new_refreshed_token"
  },
  "message": "Token válido",
  "error": false
}
```

## JWT Token Structure

**Algorithm**: HmacSha512Signature

**Claims**:
```csharp
new Claim(JwtRegisteredClaimNames.NameId, user.Id.ToString())
new Claim(JwtRegisteredClaimNames.UniqueName, user.UserName)
new Claim(ClaimTypes.Email, user.Email.Value)
new Claim(ClaimTypes.Role, user.Role)
```

## Common Pitfalls to Avoid

### ❌ DO NOT
- Create or run EF Core migrations (`dotnet ef migrations add/update`)
- Modify existing stored procedures
- Change API response formats (breaks frontend)
- Add dependencies to Domain project
- Store sensitive config in appsettings.json (use env vars)
- Use `services.AddScoped<ConcreteType>()` for repositories (use interfaces)

### ✅ DO
- Use interfaces (ports) defined in Domain
- Implement repositories in Infrastructure
- Call stored procedures for ALL database operations
- Validate environment variables on startup
- Use `ILogger<T>` for logging
- Return proper HTTP status codes (200, 401, 400, 500)
- Include transaction management in use cases
- Use CancellationToken in async methods

## Authentication Flow

1. **Get Base Address**: `POST /instance/general/baseaddress` → Returns API URL for instance
2. **Login**: `POST {baseAddress}/api/SecurityExternalApp/Login` → Returns JWT token
3. **Subsequent Requests**: Include `Authorization: Bearer {token}` header

The frontend calls these in sequence. BaseAddress is instance-specific (BDG-QA, BDG-PROD, etc.).

## Logging and Auditing

### Serilog Configuration
- Console logging (Development)
- File logging: `Logs/selfservice-api-{Date}.log`
- Structured logging with JSON format
- Retention: 30 days

### Database Auditing
All login attempts logged via `[dbo].[Bitacora_Insert]` SP:
```csharp
await _auditService.LogLoginAttemptAsync(
    statusCode: 200,
    userId: user.Id,
    action: "Login",
    details: new[] { "Login exitoso", userName }
);
```

## Error Handling

### Global Exception Middleware
`ExceptionHandlingMiddleware` catches all unhandled exceptions and returns:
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

## Testing Strategy

### Unit Tests
- Test domain entities and value objects
- Test use cases with mocked repositories
- Test business logic in isolation

### Integration Tests
- Test API endpoints end-to-end
- Use TestServer and WebApplicationFactory
- Mock external dependencies but use real database (test DB)

## Future Phases (Not Yet Implemented)

The following are documented but NOT part of Phase 1:
- ❌ Biometric authentication (`/auth/biometric`)
- ❌ Device management endpoints
- ❌ Azure AD / Active Directory authentication
- ❌ Other controllers (Catalogs, CustomerOperations, etc.)

When implementing these, follow the same hexagonal architecture pattern.

## Troubleshooting

### Connection String Issues
If database connection fails:
1. Verify `DB_CONNECTION_STRING` environment variable
2. Check SQL Server is running and accessible
3. Verify user has permissions to execute stored procedures
4. Test with `sqlcmd` or SSMS

### Token Generation Issues
If JWT tokens fail:
1. Verify `JWT_SECRET_KEY` is set and at least 256 bits
2. Check token expiration settings
3. Verify claims are being added correctly
4. Use jwt.io to decode and inspect tokens

### Stored Procedure Errors
If SP execution fails:
1. Verify SP exists in correct schema (Security vs dbo)
2. Check parameter names match exactly (case-sensitive)
3. Verify output parameters have Direction = Output
4. Check SP permissions for API database user

## Migration Checklist

When adding new functionality:
- [ ] Define domain entities and interfaces in Domain layer
- [ ] Implement use case in Application layer
- [ ] Implement repository in Infrastructure layer
- [ ] Create controller in Api layer
- [ ] Add DTOs for request/response
- [ ] Register services in DI container
- [ ] Add integration tests
- [ ] Update Swagger documentation
- [ ] Verify frontend compatibility

## References

- **Architecture Documentation**: `documentation/MIGRATION_SPEC_SelfService-S7-API.md`
- **Frontend Login Flow**: `documentation/ANALISIS_FLUJO_LOGIN.md`
- **Hexagonal Architecture**: https://alistair.cockburn.us/hexagonal-architecture/
- **.NET 8 Documentation**: https://learn.microsoft.com/en-us/aspnet/core/
- **EF Core 8**: https://learn.microsoft.com/en-us/ef/core/
