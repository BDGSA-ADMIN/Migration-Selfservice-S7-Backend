# Hexagonal Architecture Guide

This document provides detailed guidance on implementing Hexagonal Architecture (Ports & Adapters) for the SelfService-S7-API project.

## Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [Layer Responsibilities](#layer-responsibilities)
3. [Dependency Rules](#dependency-rules)
4. [Project Structure](#project-structure)
5. [Dependency Injection](#dependency-injection)
6. [Common Patterns](#common-patterns)

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────────┐
│                    PRESENTATION (API)                     │
│  Controllers, Middlewares, Filters, DTOs                 │
└───────────────────────┬──────────────────────────────────┘
                        │ depends on
┌───────────────────────▼──────────────────────────────────┐
│                   APPLICATION LAYER                       │
│  Use Cases, Application Services, Application DTOs       │
└───────────────────────┬──────────────────────────────────┘
                        │ depends on
┌───────────────────────▼──────────────────────────────────┐
│                     DOMAIN LAYER                          │
│  Entities, Value Objects, Domain Services, Interfaces    │
└───────────────────────┬──────────────────────────────────┘
                        │ implemented by
┌───────────────────────▼──────────────────────────────────┐
│                 INFRASTRUCTURE LAYER                      │
│  EF Core, Repositories, External Services, Security      │
└──────────────────────────────────────────────────────────┘
```

**Key Principle**: Dependencies point INWARD. Outer layers depend on inner layers, NEVER the reverse.

---

## Layer Responsibilities

### Domain Layer (`SelfService.Domain`)
**What it contains**:
- Entities with business logic (`User`, `UserToken`)
- Value Objects (`Email`, `Password`)
- Domain exceptions (`DomainException`, `InvalidCredentialsException`)
- Interfaces (Ports) for repositories and services
- Enums (`AuthenticationMode`, `UserRole`)

**What it DOES NOT contain**:
- ❌ Framework dependencies (EF Core, ASP.NET, etc.)
- ❌ Database configurations
- ❌ HTTP concerns
- ❌ Infrastructure implementations

**Dependencies**: NONE (pure C#)

**Example Entity**:
```csharp
public class User
{
    public int Id { get; private set; }
    public string UserName { get; private set; }
    public Email Email { get; private set; }

    private User() { } // For EF Core

    public static User Create(int id, string userName, Email email, ...)
    {
        return new User { Id = id, UserName = userName, Email = email, ... };
    }

    // Business logic method
    public bool ValidatePassword(string plainPassword, IPasswordEncryptionService service)
    {
        var decrypted = service.Decrypt(EncryptedPassword);
        return plainPassword == decrypted;
    }
}
```

---

### Application Layer (`SelfService.Application`)
**What it contains**:
- Use Cases (orchestrate business workflows)
- Application Services (e.g., `ITokenService`)
- Application DTOs (`AuthenticationResult`, `UserInfo`)
- Validators (FluentValidation rules)
- Application Exceptions

**What it DOES NOT contain**:
- ❌ HTTP request/response DTOs (those go in Presentation)
- ❌ Repository implementations (those go in Infrastructure)
- ❌ Database-specific code

**Dependencies**: Domain layer only

**Example Use Case**:
```csharp
public class LoginUseCase
{
    private readonly IUnitOfWork _unitOfWork;
    private readonly IAuthenticationService _authService;
    private readonly ITokenService _tokenService;
    private readonly IAuditService _auditService;

    public async Task<AuthenticationResult> ExecuteAsync(
        string userName,
        string password,
        string instance,
        CancellationToken cancellationToken)
    {
        await _unitOfWork.BeginTransactionAsync(cancellationToken);
        try
        {
            // 1. Get user authentication data
            var user = await _unitOfWork.Users.GetUserAuthenticationDataAsync(...);

            // 2. Validate credentials
            var isValid = await _authService.ValidateCredentialsAsync(user, password, ...);

            // 3. Generate token
            var token = _tokenService.GenerateToken(user);

            // 4. Save token to DB
            await _unitOfWork.Tokens.SaveTokenAsync(...);

            // 5. Commit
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

---

### Infrastructure Layer (`SelfService.Infrastructure`)
**What it contains**:
- Repository implementations (`UserRepository`, `TokenRepository`)
- EF Core `DbContext` and entity configurations
- External service implementations (`RsaPasswordEncryptionService`)
- Authentication services (`LocalAuthenticationService`)
- Database audit service (`DatabaseAuditService`)
- Unit of Work implementation

**What it DOES NOT contain**:
- ❌ Business logic (belongs in Domain)
- ❌ Use case orchestration (belongs in Application)

**Dependencies**: Domain + Application

**Example Repository**:
```csharp
public class UserRepository : IUserRepository
{
    private readonly SelfServiceDbContext _context;

    public async Task<User?> GetUserAuthenticationDataAsync(
        string userName,
        string application,
        CancellationToken cancellationToken)
    {
        var userNameParam = new SqlParameter("@pUserName", userName);
        var appParam = new SqlParameter("@pApplication", application);
        var statusCodeParam = new SqlParameter("@pStatusCode", SqlDbType.Int)
        {
            Direction = ParameterDirection.Output
        };

        var result = await _context.Users
            .FromSqlRaw(
                "EXEC [Security].[User_GetAuthenticationData] @pUserName, @pApplication, @pStatusCode OUTPUT",
                userNameParam, appParam, statusCodeParam)
            .AsNoTracking()
            .FirstOrDefaultAsync(cancellationToken);

        var statusCode = (int)statusCodeParam.Value;
        return statusCode == 200 ? result : null;
    }
}
```

---

### Presentation Layer (`SelfService.Api`)
**What it contains**:
- Controllers (`SecurityController`, `InstanceController`)
- Request/Response DTOs (`LoginRequest`, `LoginResponse`)
- Middlewares (`ExceptionHandlingMiddleware`, `RequestLoggingMiddleware`)
- Filters (`ValidationFilter`)
- Dependency injection registration (`ServiceCollectionExtensions`)
- Configuration (`Program.cs`, `appsettings.json`)

**What it DOES NOT contain**:
- ❌ Business logic
- ❌ Database access code
- ❌ Direct repository usage

**Dependencies**: Application layer only

**Example Controller**:
```csharp
[ApiController]
[Route("api/[controller]")]
public class SecurityController : ControllerBase
{
    private readonly LoginUseCase _loginUseCase;

    [HttpPost("Login")]
    public async Task<IActionResult> Login([FromBody] LoginRequest request)
    {
        var result = await _loginUseCase.ExecuteAsync(
            request.User,
            request.Password,
            request.Instance,
            HttpContext.RequestAborted);

        if (!result.IsSuccess)
            return Unauthorized(new ErrorResponse { Message = result.ErrorMessage });

        return Ok(new LoginResponse
        {
            Data = new LoginDataResponse
            {
                Token = result.Token,
                Email = result.UserInfo.Email,
                // ...
            }
        });
    }
}
```

---

## Dependency Rules

### ✅ Allowed Dependencies

| From Layer      | Can Depend On       |
|-----------------|---------------------|
| Presentation    | Application         |
| Application     | Domain              |
| Infrastructure  | Domain, Application |
| Domain          | NOTHING (pure C#)   |

### ❌ Forbidden Dependencies

| From Layer      | CANNOT Depend On        |
|-----------------|-------------------------|
| Domain          | Application, Infrastructure, Presentation |
| Application     | Infrastructure, Presentation |
| Infrastructure  | Presentation            |

### Verifying Dependencies

Check project references in `.csproj`:

**SelfService.Domain.csproj**:
```xml
<!-- NO PackageReference except for nullable annotations if needed -->
<ItemGroup>
  <!-- EMPTY - No dependencies allowed -->
</ItemGroup>
```

**SelfService.Application.csproj**:
```xml
<ItemGroup>
  <ProjectReference Include="..\SelfService.Domain\SelfService.Domain.csproj" />
</ItemGroup>
```

**SelfService.Infrastructure.csproj**:
```xml
<ItemGroup>
  <ProjectReference Include="..\SelfService.Domain\SelfService.Domain.csproj" />
  <ProjectReference Include="..\SelfService.Application\SelfService.Application.csproj" />
</ItemGroup>
```

**SelfService.Api.csproj**:
```xml
<ItemGroup>
  <ProjectReference Include="..\SelfService.Application\SelfService.Application.csproj" />
  <!-- NOTE: Infrastructure is referenced for DI registration ONLY -->
  <ProjectReference Include="..\SelfService.Infrastructure\SelfService.Infrastructure.csproj" />
</ItemGroup>
```

---

## Project Structure

```
SelfService-S7-API/
├── src/
│   ├── SelfService.Api/
│   │   ├── Controllers/
│   │   ├── DTOs/
│   │   │   ├── Requests/
│   │   │   └── Responses/
│   │   ├── Middleware/
│   │   ├── Filters/
│   │   ├── Extensions/
│   │   ├── Program.cs
│   │   └── appsettings.json
│   │
│   ├── SelfService.Application/
│   │   ├── UseCases/
│   │   │   ├── Authentication/
│   │   │   │   ├── LoginUseCase.cs
│   │   │   │   └── ValidateTokenUseCase.cs
│   │   │   └── Instance/
│   │   ├── Services/
│   │   │   ├── ITokenService.cs
│   │   │   └── TokenService.cs
│   │   ├── DTOs/
│   │   └── Validators/
│   │
│   ├── SelfService.Domain/
│   │   ├── Entities/
│   │   │   ├── User.cs
│   │   │   └── UserToken.cs
│   │   ├── ValueObjects/
│   │   │   └── Email.cs
│   │   ├── Enums/
│   │   │   └── AuthenticationMode.cs
│   │   ├── Interfaces/
│   │   │   ├── Repositories/
│   │   │   ├── Services/
│   │   │   └── Infrastructure/
│   │   └── Exceptions/
│   │
│   └── SelfService.Infrastructure/
│       ├── Persistence/
│       │   ├── Contexts/
│       │   │   └── SelfServiceDbContext.cs
│       │   ├── Configurations/
│       │   ├── Repositories/
│       │   └── UnitOfWork.cs
│       ├── Services/
│       │   ├── Authentication/
│       │   ├── Encryption/
│       │   └── Audit/
│       └── DependencyInjection.cs
│
└── tests/
    ├── SelfService.UnitTests/
    └── SelfService.IntegrationTests/
```

---

## Dependency Injection

### Registration in Infrastructure
**File**: `SelfService.Infrastructure/DependencyInjection.cs`

```csharp
public static class DependencyInjection
{
    public static IServiceCollection AddInfrastructureServices(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        // DbContext
        services.AddDbContext<SelfServiceDbContext>(options =>
            options.UseSqlServer(connectionString));

        // Unit of Work
        services.AddScoped<IUnitOfWork, UnitOfWork>();

        // Repositories
        services.AddScoped<IUserRepository, UserRepository>();
        services.AddScoped<ITokenRepository, TokenRepository>();

        // Services
        services.AddScoped<IAuthenticationService, LocalAuthenticationService>();
        services.AddScoped<IPasswordEncryptionService, RsaPasswordEncryptionService>();
        services.AddScoped<IAuditService, DatabaseAuditService>();

        return services;
    }
}
```

### Registration in Application
**File**: `SelfService.Application/DependencyInjection.cs`

```csharp
public static class DependencyInjection
{
    public static IServiceCollection AddApplicationServices(
        this IServiceCollection services)
    {
        // Use Cases
        services.AddScoped<LoginUseCase>();
        services.AddScoped<ValidateTokenUseCase>();
        services.AddScoped<GetBaseAddressUseCase>();

        // Application Services
        services.AddSingleton<ITokenService, TokenService>();

        // Validators (if using FluentValidation)
        services.AddValidatorsFromAssemblyContaining<LoginRequestValidator>();

        return services;
    }
}
```

### Registration in API
**File**: `SelfService.Api/Program.cs`

```csharp
// Add services to container
builder.Services.AddApplicationServices();
builder.Services.AddInfrastructureServices(builder.Configuration);

// Add controllers
builder.Services.AddControllers();
```

---

## Common Patterns

### Ports (Interfaces)
Defined in **Domain**, implemented in **Infrastructure**.

```csharp
// Domain/Interfaces/Repositories/IUserRepository.cs
public interface IUserRepository
{
    Task<User?> GetUserAuthenticationDataAsync(string userName, string application, CancellationToken ct);
}

// Infrastructure/Persistence/Repositories/UserRepository.cs
public class UserRepository : IUserRepository
{
    // Implementation using EF Core to call stored procedures
}
```

### Use Case Pattern
Orchestrates business workflows, uses domain entities and repository interfaces.

```csharp
public class [OperationName]UseCase
{
    private readonly IUnitOfWork _unitOfWork;
    private readonly [IDependency] _dependency;

    public async Task<[ResultType]> ExecuteAsync([Parameters], CancellationToken ct)
    {
        await _unitOfWork.BeginTransactionAsync(ct);
        try
        {
            // 1. Retrieve data via repositories
            // 2. Execute business logic via domain entities
            // 3. Save changes via repositories
            await _unitOfWork.CommitTransactionAsync(ct);
            return Result.Success(...);
        }
        catch
        {
            await _unitOfWork.RollbackTransactionAsync(ct);
            throw;
        }
    }
}
```

### Unit of Work Pattern
Coordinates transactions across multiple repositories.

```csharp
public interface IUnitOfWork : IDisposable
{
    IUserRepository Users { get; }
    ITokenRepository Tokens { get; }
    Task<int> SaveChangesAsync(CancellationToken ct);
    Task BeginTransactionAsync(CancellationToken ct);
    Task CommitTransactionAsync(CancellationToken ct);
    Task RollbackTransactionAsync(CancellationToken ct);
}
```

---

## Anti-Patterns to Avoid

### ❌ Controller Directly Calling Repository
```csharp
// WRONG - Controller should NOT use repositories directly
public class SecurityController : ControllerBase
{
    private readonly IUserRepository _userRepository; // ❌

    public async Task<IActionResult> Login()
    {
        var user = await _userRepository.GetByUserNameAsync(...); // ❌
    }
}
```

**Solution**: Use a Use Case instead.

### ❌ Domain Entity with EF Core Attributes
```csharp
// WRONG - Domain should be pure
public class User
{
    [Key] // ❌ EF Core attribute
    public int Id { get; set; }

    [Required] // ❌ Data annotation
    [MaxLength(100)] // ❌ Database concern
    public string UserName { get; set; }
}
```

**Solution**: Use Fluent API in Infrastructure layer for EF configuration.

### ❌ Use Case with Database Logic
```csharp
// WRONG - Use case should NOT have SQL logic
public class LoginUseCase
{
    public async Task ExecuteAsync(...)
    {
        var sql = "SELECT * FROM Users WHERE UserName = @userName"; // ❌
        var user = await _context.Users.FromSqlRaw(sql, ...); // ❌
    }
}
```

**Solution**: Move SQL execution to Repository in Infrastructure layer.

---

## Verification Checklist

Before committing code, verify:
- [ ] Domain project has NO external dependencies
- [ ] Application project depends ONLY on Domain
- [ ] Infrastructure implements interfaces from Domain
- [ ] Controllers use Use Cases (not repositories directly)
- [ ] No EF Core attributes in Domain entities
- [ ] All database operations go through repositories
- [ ] Transaction management is handled in Use Cases

---

**Last Updated**: 2026-03-13
**Related**: `constitution.md`, `patterns.md`, `database.md`
