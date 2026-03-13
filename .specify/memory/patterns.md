# Domain Patterns & Implementation Guide

This document provides detailed patterns for implementing domain entities, value objects, use cases, and other core patterns in the SelfService-S7-API project.

## Table of Contents
1. [Domain Entity Pattern](#domain-entity-pattern)
2. [Value Object Pattern](#value-object-pattern)
3. [Factory Method Pattern](#factory-method-pattern)
4. [Repository Pattern](#repository-pattern)
5. [Use Case Pattern](#use-case-pattern)
6. [Domain Service Pattern](#domain-service-pattern)
7. [Result Pattern](#result-pattern)

---

## Domain Entity Pattern

### Definition
Domain entities represent core business concepts with unique identity and lifecycle.

### Characteristics
- Have unique identifier (Id)
- Encapsulate business logic
- Use private setters
- Expose behavior through methods
- NO framework dependencies

### Template
```csharp
public class [EntityName]
{
    // Primary Key
    public int Id { get; private set; }

    // Properties with private setters
    public string Property1 { get; private set; }
    public ValueObject Property2 { get; private set; }

    // Private constructor for EF Core
    private [EntityName]() { }

    // Factory method for creation
    public static [EntityName] Create(
        int id,
        string property1,
        ValueObject property2,
        ...)
    {
        // Validation
        if (string.IsNullOrWhiteSpace(property1))
            throw new DomainException("Property1 cannot be empty");

        return new [EntityName]
        {
            Id = id,
            Property1 = property1,
            Property2 = property2,
            // ...
        };
    }

    // Business logic methods
    public void DoSomething()
    {
        // Business logic here
    }

    public bool ValidateSomething(IDomainService service)
    {
        // Use domain service for complex validation
        return service.Validate(this);
    }
}
```

### Example: User Entity
```csharp
namespace SelfService.Domain.Entities;

public class User
{
    public int Id { get; private set; }
    public string UserName { get; private set; }
    public int EmployeeId { get; private set; }
    public string FullName { get; private set; }
    public Email Email { get; private set; } // Value Object
    public string? Logo { get; private set; }
    public string Role { get; private set; }
    public int RoleId { get; private set; }
    public double UploadLimitSize { get; private set; }
    public string EncryptedPassword { get; private set; }
    public AuthenticationMode AuthenticationMode { get; private set; }
    public AuthenticationMode GlobalAuthenticationMode { get; private set; }

    // Private constructor for EF Core
    private User() { }

    // Factory method
    public static User Create(
        int id,
        string userName,
        int employeeId,
        Email email,
        string encryptedPassword,
        AuthenticationMode authMode,
        AuthenticationMode globalAuthMode)
    {
        if (string.IsNullOrWhiteSpace(userName))
            throw new DomainException("UserName cannot be empty");

        if (encryptedPassword == null)
            throw new DomainException("Password is required");

        return new User
        {
            Id = id,
            UserName = userName,
            EmployeeId = employeeId,
            Email = email,
            EncryptedPassword = encryptedPassword,
            AuthenticationMode = authMode,
            GlobalAuthenticationMode = globalAuthMode,
            FullName = string.Empty, // Will be loaded later
            Role = string.Empty,
            RoleId = 0,
            UploadLimitSize = 0
        };
    }

    // Business logic: Validate password
    public bool ValidatePassword(string plainPassword, IPasswordEncryptionService encryptionService)
    {
        if (string.IsNullOrWhiteSpace(plainPassword))
            return false;

        try
        {
            var decryptedPassword = encryptionService.Decrypt(EncryptedPassword);
            return plainPassword == decryptedPassword;
        }
        catch
        {
            return false;
        }
    }

    // Business logic: Update user profile
    public void UpdateSharedData(
        string fullName,
        string email,
        string? logo,
        string role,
        int roleId,
        double uploadLimitSize)
    {
        FullName = fullName ?? throw new DomainException("FullName is required");
        Email = Email.Create(email);
        Logo = logo;
        Role = role ?? throw new DomainException("Role is required");
        RoleId = roleId;
        UploadLimitSize = uploadLimitSize;
    }

    // Business logic: Check if local authentication
    public bool IsLocalAuthentication()
    {
        return (GlobalAuthenticationMode == AuthenticationMode.Local &&
                (AuthenticationMode == AuthenticationMode.Local ||
                 AuthenticationMode == AuthenticationMode.Standard))
               ||
               (GlobalAuthenticationMode == AuthenticationMode.ActiveDirectoryIntegrated &&
                AuthenticationMode == AuthenticationMode.Local);
    }
}
```

**Key Points**:
- ✅ Private setters protect invariants
- ✅ Factory method enforces validation
- ✅ Business logic in entity methods
- ✅ Domain services injected when needed
- ✅ NO EF Core attributes
- ✅ Private parameterless constructor for EF Core

---

## Value Object Pattern

### Definition
Value objects represent descriptive aspects without identity. Two value objects are equal if all properties are equal.

### Characteristics
- Immutable (readonly/init properties)
- No identity (no Id)
- Equality based on values
- Self-validating

### Template
```csharp
public sealed class [ValueObjectName] : ValueObject
{
    public [Type] Value { get; private init; }

    private [ValueObjectName]([Type] value)
    {
        Value = value;
    }

    public static [ValueObjectName] Create([Type] value)
    {
        // Validation
        if (/* invalid */)
            throw new DomainException("Invalid value");

        return new [ValueObjectName](value);
    }

    protected override IEnumerable<object> GetEqualityComponents()
    {
        yield return Value;
    }
}
```

### Base Class
```csharp
public abstract class ValueObject
{
    protected static bool EqualOperator(ValueObject left, ValueObject right)
    {
        if (left is null ^ right is null)
            return false;

        return left?.Equals(right) != false;
    }

    protected static bool NotEqualOperator(ValueObject left, ValueObject right)
    {
        return !EqualOperator(left, right);
    }

    protected abstract IEnumerable<object> GetEqualityComponents();

    public override bool Equals(object? obj)
    {
        if (obj == null || obj.GetType() != GetType())
            return false;

        var other = (ValueObject)obj;
        return GetEqualityComponents().SequenceEqual(other.GetEqualityComponents());
    }

    public override int GetHashCode()
    {
        return GetEqualityComponents()
            .Select(x => x?.GetHashCode() ?? 0)
            .Aggregate((x, y) => x ^ y);
    }
}
```

### Example: Email Value Object
```csharp
namespace SelfService.Domain.ValueObjects;

public sealed class Email : ValueObject
{
    public string Value { get; private init; }

    private Email(string value)
    {
        Value = value;
    }

    public static Email Create(string email)
    {
        if (string.IsNullOrWhiteSpace(email))
            throw new DomainException("Email cannot be empty");

        if (!email.Contains("@"))
            throw new DomainException("Email must contain @");

        // More robust validation
        var trimmed = email.Trim().ToLowerInvariant();
        if (!IsValidEmailFormat(trimmed))
            throw new DomainException("Invalid email format");

        return new Email(trimmed);
    }

    private static bool IsValidEmailFormat(string email)
    {
        try
        {
            var addr = new System.Net.Mail.MailAddress(email);
            return addr.Address == email;
        }
        catch
        {
            return false;
        }
    }

    protected override IEnumerable<object> GetEqualityComponents()
    {
        yield return Value;
    }

    public override string ToString() => Value;

    // Implicit conversion for convenience
    public static implicit operator string(Email email) => email.Value;
}
```

### Example: Password Value Object
```csharp
public sealed class Password : ValueObject
{
    public string Value { get; private init; }

    private Password(string value)
    {
        Value = value;
    }

    public static Password Create(string password)
    {
        if (string.IsNullOrWhiteSpace(password))
            throw new DomainException("Password cannot be empty");

        if (password.Length < 8)
            throw new DomainException("Password must be at least 8 characters");

        return new Password(password);
    }

    protected override IEnumerable<object> GetEqualityComponents()
    {
        yield return Value;
    }
}
```

**Key Points**:
- ✅ Immutable (private init)
- ✅ Self-validating factory method
- ✅ Value-based equality
- ✅ No setters
- ✅ Use in entities as properties

---

## Factory Method Pattern

### When to Use
- Complex object creation
- Multi-step initialization
- Validation during creation

### Template
```csharp
public class [EntityName]
{
    // ... properties ...

    private [EntityName]() { } // EF Core

    // Simple factory
    public static [EntityName] Create(params)
    {
        // Validation
        // Creation
        return new [EntityName] { ... };
    }

    // Factory with complex logic
    public static [EntityName] CreateFrom[Source](SourceData data, IDependency dep)
    {
        // Transform source data
        // Perform validations
        // Use dependency if needed
        return new [EntityName] { ... };
    }

    // Factory for specific state
    public static [EntityName] CreateEmpty()
    {
        return new [EntityName]
        {
            // Initialize with default/empty values
        };
    }
}
```

### Example: UserToken Factory
```csharp
public class UserToken
{
    public int Id { get; private set; }
    public int UserId { get; private set; }
    public string Application { get; private set; }
    public string Token { get; private set; }
    public DateTime CreationDate { get; private set; }
    public DateTime ExpirationDate { get; private set; }

    private UserToken() { }

    // Primary factory method
    public static UserToken Create(
        int userId,
        string application,
        string token,
        DateTime creationDate,
        DateTime expirationDate)
    {
        if (userId <= 0)
            throw new DomainException("UserId must be greater than 0");

        if (string.IsNullOrWhiteSpace(application))
            throw new DomainException("Application is required");

        if (string.IsNullOrWhiteSpace(token))
            throw new DomainException("Token is required");

        if (expirationDate <= creationDate)
            throw new DomainException("ExpirationDate must be after CreationDate");

        return new UserToken
        {
            UserId = userId,
            Application = application,
            Token = token,
            CreationDate = creationDate,
            ExpirationDate = expirationDate
        };
    }

    // Convenience factory with calculated expiration
    public static UserToken CreateWithDuration(
        int userId,
        string application,
        string token,
        int expirationMinutes)
    {
        var now = DateTime.UtcNow;
        return Create(
            userId,
            application,
            token,
            now,
            now.AddMinutes(expirationMinutes));
    }

    // Business logic
    public bool IsExpired() => DateTime.UtcNow > ExpirationDate;

    public bool IsExpiringSoon(int minutesThreshold = 5)
        => DateTime.UtcNow.AddMinutes(minutesThreshold) > ExpirationDate;
}
```

---

## Repository Pattern

### Interface Definition (in Domain)
```csharp
namespace SelfService.Domain.Interfaces.Repositories;

public interface I[Entity]Repository
{
    // Query methods
    Task<[Entity]?> GetByIdAsync(int id, CancellationToken ct = default);
    Task<[Entity]?> GetByPropertyAsync(string property, CancellationToken ct = default);
    Task<IEnumerable<[Entity]>> GetAllAsync(CancellationToken ct = default);

    // Command methods
    Task AddAsync([Entity] entity, CancellationToken ct = default);
    Task UpdateAsync([Entity] entity, CancellationToken ct = default);
    Task DeleteAsync(int id, CancellationToken ct = default);

    // Stored procedure specific methods
    Task<[Entity]?> ExecuteSpGetEntityAsync(params, CancellationToken ct = default);
}
```

### Implementation (in Infrastructure)
```csharp
namespace SelfService.Infrastructure.Persistence.Repositories;

public class [Entity]Repository : I[Entity]Repository
{
    private readonly SelfServiceDbContext _context;

    public [Entity]Repository(SelfServiceDbContext context)
    {
        _context = context;
    }

    public async Task<[Entity]?> GetByIdAsync(int id, CancellationToken ct = default)
    {
        return await _context.[Entities]
            .FirstOrDefaultAsync(e => e.Id == id, ct);
    }

    public async Task<[Entity]?> ExecuteSpGetEntityAsync(
        string param1,
        string param2,
        CancellationToken ct = default)
    {
        var param1Sql = new SqlParameter("@pParam1", param1);
        var param2Sql = new SqlParameter("@pParam2", param2);
        var statusCodeParam = new SqlParameter("@pStatusCode", SqlDbType.Int)
        {
            Direction = ParameterDirection.Output
        };

        var result = await _context.[Entities]
            .FromSqlRaw(
                "EXEC [Schema].[SP_Name] @pParam1, @pParam2, @pStatusCode OUTPUT",
                param1Sql,
                param2Sql,
                statusCodeParam)
            .AsNoTracking()
            .FirstOrDefaultAsync(ct);

        var statusCode = (int)statusCodeParam.Value;
        return statusCode == 200 ? result : null;
    }

    public async Task AddAsync([Entity] entity, CancellationToken ct = default)
    {
        await _context.[Entities].AddAsync(entity, ct);
    }

    public async Task UpdateAsync([Entity] entity, CancellationToken ct = default)
    {
        _context.[Entities].Update(entity);
    }

    public async Task DeleteAsync(int id, CancellationToken ct = default)
    {
        var entity = await GetByIdAsync(id, ct);
        if (entity != null)
            _context.[Entities].Remove(entity);
    }
}
```

**Key Points**:
- ✅ Interface in Domain
- ✅ Implementation in Infrastructure
- ✅ Use `AsNoTracking()` for read-only queries
- ✅ Return nullables for "Get" methods
- ✅ Use CancellationToken

---

## Use Case Pattern

### Structure
```csharp
namespace SelfService.Application.UseCases.[Feature];

public class [Action]UseCase
{
    private readonly IUnitOfWork _unitOfWork;
    private readonly [IDependency] _dependency;
    private readonly ILogger<[Action]UseCase> _logger;

    public [Action]UseCase(
        IUnitOfWork unitOfWork,
        [IDependency] dependency,
        ILogger<[Action]UseCase> logger)
    {
        _unitOfWork = unitOfWork;
        _dependency = dependency;
        _logger = logger;
    }

    public async Task<[Result]> ExecuteAsync(
        [InputParams],
        CancellationToken cancellationToken = default)
    {
        await _unitOfWork.BeginTransactionAsync(cancellationToken);

        try
        {
            // 1. Retrieve data via repositories
            // 2. Execute business logic via domain entities
            // 3. Call domain services if needed
            // 4. Save changes via repositories
            // 5. Commit transaction

            await _unitOfWork.CommitTransactionAsync(cancellationToken);

            return [Result].Success(...);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error in [Action]UseCase");
            await _unitOfWork.RollbackTransactionAsync(cancellationToken);
            throw;
        }
    }
}
```

### Example: LoginUseCase
```csharp
namespace SelfService.Application.UseCases.Authentication;

public class LoginUseCase
{
    private readonly IUnitOfWork _unitOfWork;
    private readonly IAuthenticationService _authService;
    private readonly ITokenService _tokenService;
    private readonly IAuditService _auditService;
    private readonly ILogger<LoginUseCase> _logger;

    public LoginUseCase(
        IUnitOfWork unitOfWork,
        IAuthenticationService authService,
        ITokenService tokenService,
        IAuditService auditService,
        ILogger<LoginUseCase> logger)
    {
        _unitOfWork = unitOfWork;
        _authService = authService;
        _tokenService = tokenService;
        _auditService = auditService;
        _logger = logger;
    }

    public async Task<AuthenticationResult> ExecuteAsync(
        string userName,
        string password,
        string instance,
        CancellationToken cancellationToken = default)
    {
        const string application = "SelfService";

        await _unitOfWork.BeginTransactionAsync(cancellationToken);

        try
        {
            // 1. Get user authentication data (SP call)
            var user = await _unitOfWork.Users.GetUserAuthenticationDataAsync(
                userName,
                application,
                cancellationToken);

            if (user == null)
            {
                await LogFailedLoginAsync(0, "User not found", userName);
                return AuthenticationResult.Failure("Invalid username or password");
            }

            // 2. Validate credentials (domain logic)
            var isValid = await _authService.ValidateCredentialsAsync(
                user,
                password,
                cancellationToken);

            if (!isValid)
            {
                await LogFailedLoginAsync(user.Id, "Invalid password", userName);
                return AuthenticationResult.Failure("Invalid username or password");
            }

            // 3. Load user shared data (SP call)
            await _unitOfWork.Users.UpdateUserSharedDataAsync(user, cancellationToken);

            // 4. Generate JWT token (application service)
            var token = _tokenService.GenerateToken(user);

            // 5. Save token to database (SP call)
            var userToken = UserToken.Create(
                user.Id,
                application,
                token,
                DateTime.UtcNow,
                DateTime.UtcNow.AddMinutes(_tokenService.GetExpirationMinutes()));

            await _unitOfWork.Tokens.SaveTokenAsync(userToken, cancellationToken);

            // 6. Commit transaction
            await _unitOfWork.CommitTransactionAsync(cancellationToken);

            // 7. Audit log (fire-and-forget, outside transaction)
            await LogSuccessfulLoginAsync(user.Id, userName);

            // 8. Return result
            return AuthenticationResult.Success(
                token,
                new UserInfo(
                    user.Id,
                    user.FullName,
                    user.Email.Value,
                    user.Logo,
                    user.Role,
                    user.RoleId,
                    user.UploadLimitSize));
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error during login for user {UserName}", userName);
            await _unitOfWork.RollbackTransactionAsync(cancellationToken);
            throw;
        }
    }

    private async Task LogSuccessfulLoginAsync(int userId, string userName)
    {
        await _auditService.LogLoginAttemptAsync(
            200,
            userId,
            "Login",
            new[] { "Login successful", userName });
    }

    private async Task LogFailedLoginAsync(int userId, string reason, string userName)
    {
        await _auditService.LogLoginAttemptAsync(
            401,
            userId,
            "Login",
            new[] { $"Login failed: {reason}", userName });
    }
}
```

**Key Points**:
- ✅ Orchestrates workflow
- ✅ Uses repositories through UnitOfWork
- ✅ Calls domain services for business logic
- ✅ Manages transactions
- ✅ Logs important events
- ✅ Returns result objects (not primitives)

---

## Domain Service Pattern

### When to Use
- Business logic that doesn't belong to a single entity
- Operations involving multiple entities
- External dependencies needed for business logic

### Interface (in Domain)
```csharp
namespace SelfService.Domain.Interfaces.Services;

public interface I[Service]Service
{
    Task<bool> PerformBusinessLogicAsync([Entity] entity, params, CancellationToken ct);
}
```

### Implementation (in Infrastructure)
```csharp
namespace SelfService.Infrastructure.Services;

public class [Service]Service : I[Service]Service
{
    private readonly [IDependency] _dependency;

    public [Service]Service([IDependency] dependency)
    {
        _dependency = dependency;
    }

    public async Task<bool> PerformBusinessLogicAsync(
        [Entity] entity,
        params,
        CancellationToken ct = default)
    {
        // Business logic using entity and dependencies
        return true;
    }
}
```

### Example: AuthenticationService
```csharp
// Domain interface
namespace SelfService.Domain.Interfaces.Services;

public interface IAuthenticationService
{
    Task<bool> ValidateCredentialsAsync(
        User user,
        string password,
        CancellationToken cancellationToken = default);
}

// Infrastructure implementation
namespace SelfService.Infrastructure.Services.Authentication;

public class LocalAuthenticationService : IAuthenticationService
{
    private readonly IPasswordEncryptionService _encryptionService;

    public LocalAuthenticationService(IPasswordEncryptionService encryptionService)
    {
        _encryptionService = encryptionService;
    }

    public Task<bool> ValidateCredentialsAsync(
        User user,
        string password,
        CancellationToken cancellationToken = default)
    {
        // Check if user uses local authentication
        if (!IsLocalAuthentication(user))
            return Task.FromResult(false);

        // Use domain entity method
        var isValid = user.ValidatePassword(password, _encryptionService);

        return Task.FromResult(isValid);
    }

    private bool IsLocalAuthentication(User user)
    {
        return (user.GlobalAuthenticationMode == AuthenticationMode.Local &&
                (user.AuthenticationMode == AuthenticationMode.Local ||
                 user.AuthenticationMode == AuthenticationMode.Standard))
               ||
               (user.GlobalAuthenticationMode == AuthenticationMode.ActiveDirectoryIntegrated &&
                user.AuthenticationMode == AuthenticationMode.Local);
    }
}
```

---

## Result Pattern

### Why Use Result Pattern
- Avoid exceptions for expected failures
- Return success/failure with details
- Better performance than exceptions

### Template
```csharp
public class [Operation]Result
{
    public bool IsSuccess { get; private set; }
    public [Data]? Data { get; private set; }
    public string? ErrorMessage { get; private set; }

    private [Operation]Result() { }

    public static [Operation]Result Success([Data] data)
    {
        return new [Operation]Result
        {
            IsSuccess = true,
            Data = data
        };
    }

    public static [Operation]Result Failure(string errorMessage)
    {
        return new [Operation]Result
        {
            IsSuccess = false,
            ErrorMessage = errorMessage
        };
    }
}
```

### Example: AuthenticationResult
```csharp
namespace SelfService.Application.DTOs;

public class AuthenticationResult
{
    public bool IsSuccess { get; private set; }
    public string? Token { get; private set; }
    public UserInfo? UserInfo { get; private set; }
    public string? ErrorMessage { get; private set; }

    private AuthenticationResult() { }

    public static AuthenticationResult Success(string token, UserInfo? userInfo)
    {
        return new AuthenticationResult
        {
            IsSuccess = true,
            Token = token,
            UserInfo = userInfo
        };
    }

    public static AuthenticationResult Failure(string errorMessage)
    {
        return new AuthenticationResult
        {
            IsSuccess = false,
            ErrorMessage = errorMessage
        };
    }
}

public record UserInfo(
    int Id,
    string FullName,
    string Email,
    string? Logo,
    string Role,
    int RoleId,
    double UploadLimitSize);
```

**Usage in Use Case**:
```csharp
public async Task<AuthenticationResult> ExecuteAsync(...)
{
    // ...
    if (user == null)
        return AuthenticationResult.Failure("User not found");

    if (!isValid)
        return AuthenticationResult.Failure("Invalid credentials");

    return AuthenticationResult.Success(token, userInfo);
}
```

**Usage in Controller**:
```csharp
public async Task<IActionResult> Login([FromBody] LoginRequest request)
{
    var result = await _loginUseCase.ExecuteAsync(...);

    if (!result.IsSuccess)
        return Unauthorized(new ErrorResponse { Message = result.ErrorMessage });

    return Ok(new LoginResponse
    {
        Data = new LoginDataResponse { Token = result.Token, ... }
    });
}
```

---

## Verification Checklist

Before committing domain code:
- [ ] Entities use private setters
- [ ] Entities have factory methods with validation
- [ ] Value objects are immutable
- [ ] Value objects implement equality comparison
- [ ] NO framework dependencies in Domain
- [ ] Repositories defined as interfaces in Domain
- [ ] Use cases orchestrate via repositories
- [ ] Use cases manage transactions
- [ ] Domain services for cross-entity logic
- [ ] Result pattern for expected failures

---

**Last Updated**: 2026-03-13
**Related**: `constitution.md`, `architecture.md`, `database.md`
