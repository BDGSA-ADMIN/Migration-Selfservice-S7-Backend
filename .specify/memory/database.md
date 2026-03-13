# Database & Stored Procedures Guide

This document provides detailed guidance on database access patterns, stored procedure execution, and EF Core configuration for the SelfService-S7-API project.

## Table of Contents
1. [Database Policy](#database-policy)
2. [Critical Stored Procedures](#critical-stored-procedures)
3. [Stored Procedure Execution Patterns](#stored-procedure-execution-patterns)
4. [EF Core Configuration](#ef-core-configuration)
5. [Entity Mapping](#entity-mapping)
6. [Transaction Management](#transaction-management)
7. [Common Issues](#common-issues)

---

## Database Policy

### Zero Changes Policy (CRITICAL - Phase 1)

> **Note**: This policy applies to **Phase 1 (Transparent Migration)**. Future phases MAY introduce new tables or direct EF Core queries for new features, but ONLY when explicitly requested and approved. See `constitution.md` for phase details.

**FOR PHASE 1**: The existing SQL Server database and stored procedures MUST NOT be modified, unless explicitly requested and approved.

#### ❌ NEVER Do This (Phase 1)
- Create new stored procedures
- Modify existing stored procedures
- Change existing database schema (tables, columns, constraints)
- Run EF Core migrations: `dotnet ef migrations add ...`
- Run EF Core database updates: `dotnet ef database update ...`
- Create new tables or views

#### ✅ Always Do This (Phase 1)
- Execute existing stored procedures via EF Core raw SQL
- Map results to Domain entities
- Use output parameters for status codes
- Coordinate with DBA team if SP behavior needs to change

#### 🔮 Future Phases
New features in future phases MAY:
- Add new tables (without touching existing schema)
- Use direct EF Core queries (for new features only)
- Create new stored procedures (if needed)
- Use EF Core migrations (for new tables only)

**All future changes require explicit approval and documentation.**

**Rationale**: The database is shared with legacy .NET Framework systems. Phase 1 focuses on transparent migration without disrupting existing applications. Future growth is controlled and intentional.

---

## Critical Stored Procedures

### 1. User_GetAuthenticationData
**Schema**: `Security`
**Purpose**: Get user credentials and authentication mode

**Signature**:
```sql
EXEC [Security].[User_GetAuthenticationData]
    @pUserName NVARCHAR(100),
    @pApplication NVARCHAR(50),
    @pStatusCode INT OUTPUT
```

**Input Parameters**:
- `@pUserName`: Username or email
- `@pApplication`: Application identifier (e.g., "SelfService")

**Output Parameters**:
- `@pStatusCode`: 200 (success), 404 (user not found), 500 (error)

**Result Set**:
| Column | Type | Description |
|--------|------|-------------|
| UserId | INT | User ID |
| UserName | NVARCHAR(100) | Username |
| Password | NVARCHAR(500) | Encrypted password (RSA) |
| AuthenticationMode | INT | User auth mode (0=Local, 1=Standard, 2=AD Integrated, 3=AD Credentials) |
| GlobalAuthenticationMode | INT | Global auth mode |
| EmployeeId | INT | Employee ID |

**Usage**: Called during login to retrieve user credentials

---

### 2. User_SharedData_Get
**Schema**: `dbo`
**Purpose**: Get user profile information

**Signature**:
```sql
EXEC [dbo].[User_SharedData_Get]
    @pUserId INT,
    @pStatusCode INT OUTPUT
```

**Input Parameters**:
- `@pUserId`: User ID

**Output Parameters**:
- `@pStatusCode`: 200 (success), 404 (user not found), 500 (error)

**Result Set**:
| Column | Type | Description |
|--------|------|-------------|
| FullName | NVARCHAR(200) | User's full name |
| Email | NVARCHAR(200) | User's email |
| Logo | NVARCHAR(500) | Company/instance logo URL |
| Role | NVARCHAR(100) | Role name (e.g., "Administrador") |
| RoleId | INT | Role ID |
| uploadLSize | FLOAT | Upload limit size in bytes |

**Usage**: Called after successful authentication to load user profile data

---

### 3. User_Token_Set
**Schema**: `Security`
**Purpose**: Save JWT token to database

**Signature**:
```sql
EXEC [Security].[User_Token_Set]
    @pUserId INT,
    @pApplication NVARCHAR(50),
    @pToken NVARCHAR(MAX),
    @pCreationDate DATETIME,
    @pStatusCode INT OUTPUT
```

**Input Parameters**:
- `@pUserId`: User ID
- `@pApplication`: Application identifier
- `@pToken`: JWT token string
- `@pCreationDate`: Token creation timestamp (UTC)

**Output Parameters**:
- `@pStatusCode`: 200 (success), 500 (error)

**Usage**: Called after generating JWT token to persist it in the database

---

### 4. Bitacora_Insert
**Schema**: `dbo`
**Purpose**: Insert audit log entry

**Signature**:
```sql
EXEC [dbo].[Bitacora_Insert]
    @pStatusCode INT,
    @pUserId INT,
    @pMenuAccess NVARCHAR(100),
    @pLog NVARCHAR(MAX)
```

**Input Parameters**:
- `@pStatusCode`: HTTP status code (200, 401, 500, etc.)
- `@pUserId`: User ID (0 if user not authenticated)
- `@pMenuAccess`: Menu/action identifier (e.g., "C_USUARIO_EN_LINEA")
- `@pLog`: Log message/details

**Usage**: Called for every login attempt (success or failure) to maintain audit trail

---

## Stored Procedure Execution Patterns

### Pattern 1: Stored Procedure Returning Entity
**Use When**: SP returns a single row that maps to a Domain entity

**Example**: `User_GetAuthenticationData`

```csharp
public async Task<User?> GetUserAuthenticationDataAsync(
    string userName,
    string application,
    CancellationToken cancellationToken = default)
{
    // Create parameters
    var userNameParam = new SqlParameter("@pUserName", userName);
    var applicationParam = new SqlParameter("@pApplication", application);
    var statusCodeParam = new SqlParameter("@pStatusCode", SqlDbType.Int)
    {
        Direction = ParameterDirection.Output
    };

    // Execute stored procedure
    var result = await _context.Users
        .FromSqlRaw(
            "EXEC [Security].[User_GetAuthenticationData] @pUserName, @pApplication, @pStatusCode OUTPUT",
            userNameParam,
            applicationParam,
            statusCodeParam)
        .AsNoTracking()
        .FirstOrDefaultAsync(cancellationToken);

    // Check output parameter
    var statusCode = (int)statusCodeParam.Value;

    if (statusCode != 200 || result == null)
        return null;

    return result;
}
```

**Key Points**:
- Use `FromSqlRaw` with parameterized query
- Add `OUTPUT` keyword for output parameters
- Set `Direction = ParameterDirection.Output`
- Use `AsNoTracking()` for read-only queries
- Check output parameter value before returning

---

### Pattern 2: Stored Procedure with Manual Mapping
**Use When**: SP returns data that doesn't directly map to an entity

**Example**: `User_SharedData_Get`

```csharp
public async Task UpdateUserSharedDataAsync(
    User user,
    CancellationToken cancellationToken = default)
{
    var userIdParam = new SqlParameter("@pUserId", user.Id);
    var statusCodeParam = new SqlParameter("@pStatusCode", SqlDbType.Int)
    {
        Direction = ParameterDirection.Output
    };

    var connection = _context.Database.GetDbConnection();
    await using var command = connection.CreateCommand();
    command.CommandText = "[dbo].[User_SharedData_Get]";
    command.CommandType = CommandType.StoredProcedure;
    command.Parameters.Add(userIdParam);
    command.Parameters.Add(statusCodeParam);

    if (connection.State != ConnectionState.Open)
        await connection.OpenAsync(cancellationToken);

    await using var reader = await command.ExecuteReaderAsync(cancellationToken);

    if (await reader.ReadAsync(cancellationToken))
    {
        var fullName = reader["FullName"]?.ToString() ?? string.Empty;
        var email = reader["Email"]?.ToString() ?? string.Empty;
        var logo = reader["Logo"]?.ToString();
        var role = reader["Role"]?.ToString() ?? string.Empty;
        var roleId = Convert.ToInt32(reader["RoleId"]);
        var uploadLimitSize = Convert.ToDouble(reader["uploadLSize"]);

        // Update domain entity
        user.UpdateSharedData(fullName, email, logo, role, roleId, uploadLimitSize);
    }
}
```

**Key Points**:
- Use `DbConnection` directly for manual mapping
- Set `CommandType = CommandType.StoredProcedure`
- Read values using `DbDataReader`
- Handle nullable columns appropriately
- Call domain entity methods to update state

---

### Pattern 3: Stored Procedure with No Return Value
**Use When**: SP only performs an action (INSERT, UPDATE, DELETE) and returns status via output parameter

**Example**: `User_Token_Set`

```csharp
public async Task SaveTokenAsync(UserToken token, CancellationToken cancellationToken = default)
{
    var userIdParam = new SqlParameter("@pUserId", token.UserId);
    var applicationParam = new SqlParameter("@pApplication", token.Application);
    var tokenParam = new SqlParameter("@pToken", token.Token);
    var creationDateParam = new SqlParameter("@pCreationDate", token.CreationDate);
    var statusCodeParam = new SqlParameter("@pStatusCode", SqlDbType.Int)
    {
        Direction = ParameterDirection.Output
    };

    await _context.Database.ExecuteSqlRawAsync(
        "EXEC [Security].[User_Token_Set] @pUserId, @pApplication, @pToken, @pCreationDate, @pStatusCode OUTPUT",
        cancellationToken,
        userIdParam,
        applicationParam,
        tokenParam,
        creationDateParam,
        statusCodeParam);

    var statusCode = (int)statusCodeParam.Value;

    if (statusCode != 200)
        throw new InvalidOperationException($"Failed to save token. StatusCode: {statusCode}");
}
```

**Key Points**:
- Use `ExecuteSqlRawAsync` for non-query operations
- Pass `CancellationToken` as second parameter
- Check output parameter and throw exception on failure

---

### Pattern 4: Stored Procedure for Auditing
**Use When**: Logging/auditing that doesn't return data

**Example**: `Bitacora_Insert`

```csharp
public async Task LogLoginAttemptAsync(
    int statusCode,
    int userId,
    string action,
    string[] details,
    CancellationToken cancellationToken = default)
{
    var statusCodeParam = new SqlParameter("@pStatusCode", statusCode);
    var userIdParam = new SqlParameter("@pUserId", userId);
    var menuAccessParam = new SqlParameter("@pMenuAccess", "C_USUARIO_EN_LINEA");
    var logParam = new SqlParameter("@pLog", string.Join(" - ", details));

    await _context.Database.ExecuteSqlRawAsync(
        "EXEC [dbo].[Bitacora_Insert] @pStatusCode, @pUserId, @pMenuAccess, @pLog",
        cancellationToken,
        statusCodeParam,
        userIdParam,
        menuAccessParam,
        logParam);
}
```

**Key Points**:
- No output parameters needed
- Fire-and-forget pattern (don't check return value)
- Combine multiple details into single log string

---

## EF Core Configuration

### DbContext Configuration

```csharp
public class SelfServiceDbContext : DbContext
{
    public SelfServiceDbContext(DbContextOptions<SelfServiceDbContext> options)
        : base(options)
    {
    }

    public DbSet<User> Users => Set<User>();
    public DbSet<UserToken> UserTokens => Set<UserToken>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);

        // Apply configurations
        modelBuilder.ApplyConfiguration(new UserConfiguration());
        modelBuilder.ApplyConfiguration(new UserTokenConfiguration());
    }
}
```

### Connection String Configuration

```csharp
// Infrastructure/DependencyInjection.cs
var connectionString = Environment.GetEnvironmentVariable("DB_CONNECTION_STRING")
    ?? configuration.GetConnectionString("DefaultConnection")
    ?? throw new InvalidOperationException("Connection string not configured");

services.AddDbContext<SelfServiceDbContext>(options =>
{
    options.UseSqlServer(connectionString, sqlOptions =>
    {
        // Retry on transient failures
        sqlOptions.EnableRetryOnFailure(
            maxRetryCount: 3,
            maxRetryDelay: TimeSpan.FromSeconds(5),
            errorNumbersToAdd: null);

        // Command timeout
        sqlOptions.CommandTimeout(60);
    });

    // Disable tracking by default (performance)
    options.UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking);
});
```

**Environment Variable Format**:
```
DB_CONNECTION_STRING=Server=localhost;Database=Sigma7;User Id=sa;Password=***;TrustServerCertificate=True;Encrypt=False;
```

---

## Entity Mapping

### User Entity Configuration
**File**: `Infrastructure/Persistence/Configurations/UserConfiguration.cs`

```csharp
public class UserConfiguration : IEntityTypeConfiguration<User>
{
    public void Configure(EntityTypeBuilder<User> builder)
    {
        // Map to existing table (NO new table creation)
        builder.ToTable("User", "dbo");

        builder.HasKey(u => u.Id);

        // Map property names to column names
        builder.Property(u => u.Id)
            .HasColumnName("UserId");

        builder.Property(u => u.UserName)
            .HasColumnName("UserName")
            .HasMaxLength(100)
            .IsRequired();

        builder.Property(u => u.EmployeeId)
            .HasColumnName("EmployeeId");

        builder.Property(u => u.FullName)
            .HasColumnName("FullName")
            .HasMaxLength(200);

        // Value Object mapping
        builder.OwnsOne(u => u.Email, email =>
        {
            email.Property(e => e.Value)
                .HasColumnName("Email")
                .HasMaxLength(200);
        });

        builder.Property(u => u.Logo)
            .HasColumnName("Logo")
            .HasMaxLength(500);

        builder.Property(u => u.Role)
            .HasColumnName("Role")
            .HasMaxLength(100);

        builder.Property(u => u.RoleId)
            .HasColumnName("RoleId");

        builder.Property(u => u.UploadLimitSize)
            .HasColumnName("UploadLimitSize");

        builder.Property(u => u.EncryptedPassword)
            .HasColumnName("Password")
            .HasMaxLength(500);

        // Enum to int conversion
        builder.Property(u => u.AuthenticationMode)
            .HasColumnName("AuthenticationMode")
            .HasConversion<int>();

        builder.Property(u => u.GlobalAuthenticationMode)
            .HasColumnName("GlobalAuthenticationMode")
            .HasConversion<int>();
    }
}
```

**Key Points**:
- Use `ToTable()` to map to existing table
- Use `HasColumnName()` when entity property name differs from column name
- Use `OwnsOne()` for Value Objects
- Use `HasConversion<int>()` for enums
- DO NOT use attributes (`[Column]`, `[Table]`) in Domain entities

---

### UserToken Entity Configuration

```csharp
public class UserTokenConfiguration : IEntityTypeConfiguration<UserToken>
{
    public void Configure(EntityTypeBuilder<UserToken> builder)
    {
        builder.ToTable("UserToken", "Security");

        builder.HasKey(t => t.Id);

        builder.Property(t => t.Id)
            .HasColumnName("UserTokenId");

        builder.Property(t => t.UserId)
            .HasColumnName("UserId")
            .IsRequired();

        builder.Property(t => t.Application)
            .HasColumnName("Application")
            .HasMaxLength(50)
            .IsRequired();

        builder.Property(t => t.Token)
            .HasColumnName("Token")
            .HasMaxLength(2000)
            .IsRequired();

        builder.Property(t => t.CreationDate)
            .HasColumnName("CreationDate")
            .IsRequired();

        builder.Property(t => t.ExpirationDate)
            .HasColumnName("ExpirationDate")
            .IsRequired();
    }
}
```

---

## Transaction Management

### Unit of Work Pattern

```csharp
public class UnitOfWork : IUnitOfWork
{
    private readonly SelfServiceDbContext _context;
    private IDbContextTransaction? _transaction;

    public IUserRepository Users { get; }
    public ITokenRepository Tokens { get; }

    public UnitOfWork(SelfServiceDbContext context)
    {
        _context = context;
        Users = new UserRepository(_context);
        Tokens = new TokenRepository(_context);
    }

    public async Task BeginTransactionAsync(CancellationToken cancellationToken = default)
    {
        _transaction = await _context.Database.BeginTransactionAsync(cancellationToken);
    }

    public async Task CommitTransactionAsync(CancellationToken cancellationToken = default)
    {
        if (_transaction != null)
        {
            await _transaction.CommitAsync(cancellationToken);
            await _transaction.DisposeAsync();
            _transaction = null;
        }
    }

    public async Task RollbackTransactionAsync(CancellationToken cancellationToken = default)
    {
        if (_transaction != null)
        {
            await _transaction.RollbackAsync(cancellationToken);
            await _transaction.DisposeAsync();
            _transaction = null;
        }
    }

    public async Task<int> SaveChangesAsync(CancellationToken cancellationToken = default)
    {
        return await _context.SaveChangesAsync(cancellationToken);
    }

    public void Dispose()
    {
        _transaction?.Dispose();
        _context.Dispose();
    }
}
```

### Transaction Usage in Use Cases

```csharp
public async Task<AuthenticationResult> ExecuteAsync(...)
{
    await _unitOfWork.BeginTransactionAsync(cancellationToken);
    try
    {
        // 1. Execute SP: Get user authentication data
        var user = await _unitOfWork.Users.GetUserAuthenticationDataAsync(...);

        // 2. Validate credentials (in-memory, no DB)
        var isValid = await _authService.ValidateCredentialsAsync(user, password, ...);

        // 3. Execute SP: Get user shared data
        await _unitOfWork.Users.UpdateUserSharedDataAsync(user, ...);

        // 4. Generate token (in-memory, no DB)
        var token = _tokenService.GenerateToken(user);

        // 5. Execute SP: Save token
        await _unitOfWork.Tokens.SaveTokenAsync(...);

        // 6. Commit all changes
        await _unitOfWork.CommitTransactionAsync(cancellationToken);

        return AuthenticationResult.Success(token, userInfo);
    }
    catch
    {
        await _unitOfWork.RollbackTransactionAsync(cancellationToken);
        throw;
    }
}
```

**Why Transactions?**:
- Multiple stored procedures must succeed or fail together
- Ensures data consistency
- If token save fails, user authentication is rolled back
- If audit log fails, the entire operation is rolled back

---

## Common Issues

### Issue 1: "Cannot create database because it already exists"
**Symptom**: Error when running application

**Cause**: Trying to run `dotnet ef database update`

**Solution**: NEVER run migrations. Database already exists.

---

### Issue 2: "Invalid column name 'X'"
**Symptom**: EF Core trying to use wrong column name

**Cause**: Entity property name doesn't match database column name

**Solution**: Use `HasColumnName()` in entity configuration:
```csharp
builder.Property(u => u.Id)
    .HasColumnName("UserId"); // Column name in DB
```

---

### Issue 3: "Stored procedure not found"
**Symptom**: `Could not find stored procedure 'X'`

**Cause**: Missing schema prefix or typo in SP name

**Solution**: Always use schema prefix:
```csharp
"EXEC [Security].[User_GetAuthenticationData] ..." // ✅ Correct
"EXEC User_GetAuthenticationData ..."             // ❌ Wrong
```

---

### Issue 4: "Output parameter returns null"
**Symptom**: Output parameter value is always null

**Cause**: Forgot to set `Direction = ParameterDirection.Output`

**Solution**:
```csharp
var statusCodeParam = new SqlParameter("@pStatusCode", SqlDbType.Int)
{
    Direction = ParameterDirection.Output // ✅ Required
};
```

---

### Issue 5: "Connection string not found"
**Symptom**: Application fails to start with connection string error

**Cause**: Missing environment variable

**Solution**: Set `DB_CONNECTION_STRING` environment variable or add to `appsettings.json`:
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=...;Database=...;User Id=...;Password=...;"
  }
}
```

---

## Verification Checklist

Before committing database-related code:
- [ ] NO `dotnet ef migrations add` commands used
- [ ] NO `dotnet ef database update` commands used
- [ ] All SP calls use schema prefix (`[Schema].[ProcedureName]`)
- [ ] Output parameters have `Direction = ParameterDirection.Output`
- [ ] Entity configurations use `HasColumnName()` for mapping
- [ ] Transactions are used for multi-SP operations
- [ ] Connection string uses environment variable first
- [ ] NO database schema changes

---

**Last Updated**: 2026-03-13
**Related**: `constitution.md`, `architecture.md`, `patterns.md`
