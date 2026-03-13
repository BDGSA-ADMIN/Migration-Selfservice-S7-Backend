# Especificaciones de Migración: SelfService-S7-API (.NET Core 8)

## 📋 Índice

1. [Visión General](#visión-general)
2. [Arquitectura Hexagonal](#arquitectura-hexagonal)
3. [Estructura del Proyecto](#estructura-del-proyecto)
4. [Configuración del Proyecto](#configuración-del-proyecto)
5. [Especificaciones de Autenticación y Login](#especificaciones-de-autenticación-y-login)
6. [Endpoints a Implementar](#endpoints-a-implementar)
7. [Modelos y DTOs](#modelos-y-dtos)
8. [Capa de Dominio](#capa-de-dominio)
9. [Capa de Aplicación](#capa-de-aplicación)
10. [Capa de Infraestructura](#capa-de-infraestructura)
11. [Entity Framework Core](#entity-framework-core)
12. [JWT Configuration](#jwt-configuration)
13. [CORS Configuration](#cors-configuration)
14. [Swagger/OpenAPI](#swagger-openapi)
15. [Variables de Entorno](#variables-de-entorno)
16. [Manejo de Errores](#manejo-de-errores)
17. [Logging y Auditoría](#logging-y-auditoría)
18. [Guía de Implementación](#guía-de-implementación)

---

## 1. Visión General

### 1.1 Objetivo

Migrar la funcionalidad de **Login y Logout** del proyecto `Mobile.WebApi` a un nuevo proyecto llamado **SelfService-S7-API** en **.NET Core 8**, utilizando una arquitectura hexagonal moderna que priorice la mantenibilidad y seguridad.

### 1.2 Requisitos Clave

- ✅ **Framework**: .NET 8.0
- ✅ **Arquitectura**: Hexagonal (Ports & Adapters)
- ✅ **ORM**: Entity Framework Core 8.x
- ✅ **Base de Datos**: SQL Server (sin cambios en BD)
- ✅ **Autenticación**: JWT (misma implementación actual)
- ✅ **Compatibilidad Frontend**: Transparente para React (mismos contratos)
- ✅ **Stored Procedures**: Mantener exactamente los mismos
- ✅ **Configuración**: Variables de entorno
- ✅ **Documentación API**: Swagger/OpenAPI

### 1.3 Alcance Funcional

**Endpoints a Migrar:**

1. ✅ `POST /api/securityexternalapp/Login` - Autenticación estándar
2. ✅ `POST /api/securityexternalapp/validateToken` - Validar/Refrescar token
3. ⚠️ ~~Autenticación biométrica~~ (NO INCLUIDO EN FASE 1)
4. ⚠️ ~~Gestión de dispositivos~~ (NO INCLUIDO EN FASE 1)

**Flujo de Autenticación Actual (a mantener):**

```
Frontend React
    │
    ├─► POST /instance/general/baseaddress
    │   Request: { instance: "BDG-QA" }
    │   Response: { data: { baseAddress: "https://api.example.com" } }
    │
    └─► POST {baseAddress}/api/SecurityExternalApp/Login
        Request: { baseAddress, instance, user, password }
        Response: {
          data: {
            token: "eyJhbG...",
            email, fullName, logo, role, roleCode, uploadLSize
          }
        }
```

---

## 2. Arquitectura Hexagonal

### 2.1 Principios

```
┌──────────────────────────────────────────────────────────┐
│                    PRESENTACIÓN (API)                     │
│  Controllers, Middlewares, Filters, DTOs                 │
└───────────────────────┬──────────────────────────────────┘
                        │ (Usa puertos)
┌───────────────────────▼──────────────────────────────────┐
│                   CAPA DE APLICACIÓN                      │
│  Use Cases, Services, Application DTOs                   │
└───────────────────────┬──────────────────────────────────┘
                        │ (Usa puertos)
┌───────────────────────▼──────────────────────────────────┐
│                    CAPA DE DOMINIO                        │
│  Entities, Value Objects, Domain Services, Interfaces    │
└───────────────────────┬──────────────────────────────────┘
                        │ (Implementan puertos)
┌───────────────────────▼──────────────────────────────────┐
│                 CAPA DE INFRAESTRUCTURA                   │
│  EF Core, Repositories, External Services, Security      │
└──────────────────────────────────────────────────────────┘
```

### 2.2 Capas

| Capa | Responsabilidad | Dependencias |
|------|----------------|--------------|
| **Presentation** | Controllers, DTOs de entrada/salida, Validación | Application |
| **Application** | Orquestación de casos de uso, lógica de aplicación | Domain |
| **Domain** | Entidades, reglas de negocio, interfaces (puertos) | Ninguna |
| **Infrastructure** | Implementación de puertos (repositorios, servicios externos) | Domain, Application |

### 2.3 Ventajas

✅ **Independencia de frameworks**: El dominio no depende de EF Core, ASP.NET, etc.
✅ **Testabilidad**: Fácil de mockear puertos
✅ **Mantenibilidad**: Cambios aislados por capa
✅ **Seguridad**: Separación clara de responsabilidades

---

## 3. Estructura del Proyecto

### 3.1 Solución (.sln)

```
SelfService-S7-API/
├── src/
│   ├── SelfService.Api/                    # Presentación (Web API)
│   ├── SelfService.Application/            # Casos de uso
│   ├── SelfService.Domain/                 # Dominio
│   └── SelfService.Infrastructure/         # Infraestructura
├── tests/
│   ├── SelfService.UnitTests/
│   └── SelfService.IntegrationTests/
├── docs/
│   └── API_Documentation.md
├── SelfService-S7-API.sln
└── README.md
```

### 3.2 SelfService.Api (Presentación)

```
SelfService.Api/
├── Controllers/
│   ├── SecurityController.cs              # Login, ValidateToken
│   └── InstanceController.cs              # BaseAddress
├── Middleware/
│   ├── ExceptionHandlingMiddleware.cs     # Manejo global de excepciones
│   └── RequestLoggingMiddleware.cs        # Logging de requests
├── Filters/
│   └── ValidationFilter.cs                # Validación de modelos
├── DTOs/
│   ├── Requests/
│   │   ├── LoginRequest.cs
│   │   ├── ValidateTokenRequest.cs
│   │   └── BaseAddressRequest.cs
│   └── Responses/
│       ├── LoginResponse.cs
│       ├── TokenResponse.cs
│       └── BaseAddressResponse.cs
├── Extensions/
│   ├── ServiceCollectionExtensions.cs     # Registro DI
│   └── ApplicationBuilderExtensions.cs    # Middleware pipeline
├── appsettings.json
├── appsettings.Development.json
├── appsettings.Staging.json
├── appsettings.Production.json
├── Program.cs
└── SelfService.Api.csproj
```

### 3.3 SelfService.Application (Casos de Uso)

```
SelfService.Application/
├── UseCases/
│   ├── Authentication/
│   │   ├── LoginUseCase.cs
│   │   ├── ValidateTokenUseCase.cs
│   │   └── RefreshTokenUseCase.cs
│   └── Instance/
│       └── GetBaseAddressUseCase.cs
├── Services/
│   ├── ITokenService.cs                   # Interface
│   └── TokenService.cs                    # Implementación
├── DTOs/
│   ├── AuthenticationResult.cs
│   └── UserInfo.cs
├── Validators/
│   ├── LoginRequestValidator.cs           # FluentValidation
│   └── TokenValidator.cs
├── Exceptions/
│   ├── AuthenticationException.cs
│   └── ValidationException.cs
└── SelfService.Application.csproj
```

### 3.4 SelfService.Domain (Dominio)

```
SelfService.Domain/
├── Entities/
│   ├── User.cs                            # Usuario del sistema
│   └── UserToken.cs                       # Token asociado a usuario
├── ValueObjects/
│   ├── Email.cs
│   └── Password.cs
├── Enums/
│   ├── AuthenticationMode.cs              # Local, AzureAD, ActiveDirectory
│   └── UserRole.cs
├── Interfaces/                            # Puertos
│   ├── Repositories/
│   │   ├── IUserRepository.cs
│   │   └── ITokenRepository.cs
│   ├── Services/
│   │   ├── IAuthenticationService.cs
│   │   ├── IPasswordEncryptionService.cs
│   │   └── IAuditService.cs
│   └── Infrastructure/
│       └── IUnitOfWork.cs
├── Exceptions/
│   ├── DomainException.cs
│   └── InvalidCredentialsException.cs
└── SelfService.Domain.csproj
```

### 3.5 SelfService.Infrastructure (Infraestructura)

```
SelfService.Infrastructure/
├── Persistence/
│   ├── Contexts/
│   │   └── SelfServiceDbContext.cs        # EF Core DbContext
│   ├── Configurations/
│   │   ├── UserConfiguration.cs           # Fluent API
│   │   └── UserTokenConfiguration.cs
│   ├── Repositories/
│   │   ├── UserRepository.cs
│   │   └── TokenRepository.cs
│   ├── StoredProcedures/
│   │   ├── SpExecutor.cs                  # Helper para SPs
│   │   └── SecurityStoredProcedures.cs    # Ejecución de SPs específicos
│   └── UnitOfWork.cs
├── Services/
│   ├── Authentication/
│   │   ├── AuthenticationService.cs
│   │   └── LocalAuthenticationService.cs  # Solo Local por ahora
│   ├── Encryption/
│   │   └── RsaPasswordEncryptionService.cs
│   └── Audit/
│       └── DatabaseAuditService.cs
├── ExternalServices/
│   └── InstanceApiClient.cs               # Cliente HTTP para BaseAddress
└── SelfService.Infrastructure.csproj
```

---

## 4. Configuración del Proyecto

### 4.1 Dependencias NuGet

**SelfService.Api:**
```xml
<ItemGroup>
  <PackageReference Include="Microsoft.AspNetCore.Authentication.JwtBearer" Version="8.0.*" />
  <PackageReference Include="Swashbuckle.AspNetCore" Version="6.5.*" />
  <PackageReference Include="FluentValidation.AspNetCore" Version="11.3.*" />
  <PackageReference Include="Serilog.AspNetCore" Version="8.0.*" />
  <PackageReference Include="Serilog.Sinks.File" Version="5.0.*" />
</ItemGroup>
```

**SelfService.Application:**
```xml
<ItemGroup>
  <PackageReference Include="FluentValidation" Version="11.9.*" />
  <PackageReference Include="Microsoft.Extensions.Configuration.Abstractions" Version="8.0.*" />
</ItemGroup>
```

**SelfService.Domain:**
```xml
<!-- Sin dependencias externas - Pure domain -->
```

**SelfService.Infrastructure:**
```xml
<ItemGroup>
  <PackageReference Include="Microsoft.EntityFrameworkCore" Version="8.0.*" />
  <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="8.0.*" />
  <PackageReference Include="Microsoft.EntityFrameworkCore.Tools" Version="8.0.*" />
  <PackageReference Include="System.IdentityModel.Tokens.Jwt" Version="7.3.*" />
  <PackageReference Include="Microsoft.Data.SqlClient" Version="5.2.*" />
</ItemGroup>
```

### 4.2 Program.cs

```csharp
using SelfService.Api.Extensions;
using SelfService.Api.Middleware;
using SelfService.Application;
using SelfService.Infrastructure;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;
using System.Text;
using Serilog;

var builder = WebApplication.CreateBuilder(args);

// ===== CONFIGURACIÓN DE LOGGING =====
Log.Logger = new LoggerConfiguration()
    .ReadFrom.Configuration(builder.Configuration)
    .CreateLogger();

builder.Host.UseSerilog();

// ===== CONFIGURACIÓN DE SERVICIOS =====

// Capas de la aplicación
builder.Services.AddApplicationServices();      // Application layer
builder.Services.AddInfrastructureServices(builder.Configuration); // Infrastructure layer

// Controllers
builder.Services.AddControllers();

// CORS
builder.Services.AddCors(options =>
{
    var allowedOrigins = builder.Configuration.GetSection("Cors:AllowedOrigins").Get<string[]>()
        ?? Array.Empty<string>();

    options.AddPolicy("DefaultPolicy", policy =>
    {
        policy.WithOrigins(allowedOrigins)
              .AllowAnyMethod()
              .AllowAnyHeader()
              .AllowCredentials();
    });
});

// JWT Authentication
var jwtKey = Environment.GetEnvironmentVariable("JWT_SECRET_KEY")
    ?? builder.Configuration["Jwt:SecretKey"];

if (string.IsNullOrEmpty(jwtKey))
    throw new InvalidOperationException("JWT Secret Key no configurada");

builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(jwtKey)),
            ValidateIssuer = false,
            ValidateAudience = false,
            ClockSkew = TimeSpan.Zero
        };
    });

// Swagger
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen(c =>
{
    c.SwaggerDoc("v1", new()
    {
        Title = "SelfService S7 API",
        Version = "v1",
        Description = "API de autenticación para aplicaciones SelfService"
    });

    // JWT Bearer en Swagger
    c.AddSecurityDefinition("Bearer", new()
    {
        Name = "Authorization",
        Type = SecuritySchemeType.Http,
        Scheme = "bearer",
        BearerFormat = "JWT",
        In = ParameterLocation.Header,
        Description = "JWT Authorization header usando Bearer scheme. Ejemplo: 'Bearer {token}'"
    });

    c.AddSecurityRequirement(new()
    {
        {
            new()
            {
                Reference = new OpenApiReference
                {
                    Type = ReferenceType.SecurityScheme,
                    Id = "Bearer"
                }
            },
            Array.Empty<string>()
        }
    });
});

var app = builder.Build();

// ===== MIDDLEWARE PIPELINE =====

// Manejo de excepciones global
app.UseMiddleware<ExceptionHandlingMiddleware>();

// Swagger (Development)
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI(c =>
    {
        c.SwaggerEndpoint("/swagger/v1/swagger.json", "SelfService S7 API v1");
        c.RoutePrefix = string.Empty; // Swagger en raíz
    });
}

// HTTPS Redirection
app.UseHttpsRedirection();

// CORS
app.UseCors("DefaultPolicy");

// Authentication & Authorization
app.UseAuthentication();
app.UseAuthorization();

// Request Logging (opcional)
app.UseMiddleware<RequestLoggingMiddleware>();

// Controllers
app.MapControllers();

app.Run();
```

---

## 5. Especificaciones de Autenticación y Login

### 5.1 Flujo de Login (Análisis del Código Actual)

**Archivo Original:** `C:\Users\BDGSA\source\repos\Sigma7.Net\S7.Net\5.WebApiLayer\Mobile.WebApi\Controllers\SecurityExternalAppController.cs`

**Método:** `Login` (Líneas 68-89)

**Flujo Actual:**

```
1. Culture_SetByContext(HttpContext)
   └─ Establece cultura según header Accept-Language

2. ApiBLSecurity.Login_Model_Validation(pRequest)
   └─ Valida que User y Password no sean vacíos

3. ApiBLSecurity.Login(...)
   ├─ BeginTransactionAsync()                          # Inicia transacción BD
   │
   ├─ DLExternalApp.User_GetAuthenticationData(User, Application)
   │   └─ SP: [Security].[User_GetAuthenticationData]
   │       Input: @pUserName, @pApplication
   │       Output: @pStatusCode, AuthMode, GlobalAuthMode, Password, UserId, Token
   │
   ├─ BLLocalAuth.Validate(User, Password)             # Autenticación LOCAL
   │   ├─ IsThisAuthenticationType()                   # ¿Es modo Local?
   │   └─ Password_IsValid()
   │       └─ Desencripta contraseña BD y compara con enviada
   │
   ├─ DLUser.User_SharedData_Get(UserId)
   │   └─ SP: [dbo].[User_SharedData_Get]
   │       Input: @pUserId
   │       Output: @pStatusCode, FullName, Email, Logo, Role, RoleId, uploadLSize
   │
   ├─ ITokenService.Token_Get(AppUser, expirationTime)
   │   ├─ Claims: NameId (UserId), UniqueName (UserName)
   │   ├─ Algoritmo: HmacSha512Signature
   │   └─ Expiration: DateTime.UtcNow.AddMinutes(expirationTime)
   │
   ├─ DLExternalApp.UserToken_Set(UserId, Application, Token, CreationDate)
   │   └─ SP: [Security].[User_Token_Set]
   │       Input: @pUserId, @pApplication, @pToken, @pCreationDate
   │       Output: @pStatusCode
   │
   ├─ CommitTransactionAsync()                         # Confirma transacción
   └─ CompleteTransactionAsync()                       # Cierra conexión

4. GetUserInfoFromToken(token)
   └─ Extrae UserId y UserName de los claims JWT

5. BitacoraAdd(statusCode, userId, MenuAccess, message)
   └─ SP: [dbo].[Bitacora_Insert]
       Registra auditoría del login

6. StatusCode(statusCode, response)
   └─ HTTP 200 (OK) o 401 (Unauthorized)
```

### 5.2 Stored Procedures Requeridos

| SP | Schema | Parámetros Entrada | Parámetros Salida | Descripción |
|----|--------|-------------------|-------------------|-------------|
| **User_GetAuthenticationData** | Security | `@pUserName`, `@pApplication` | `@pStatusCode`, Dataset (AuthMode, GlobalAuthMode, Password, UserId, Token) | Obtiene datos de autenticación del usuario |
| **User_SharedData_Get** | dbo | `@pUserId` | `@pStatusCode`, Dataset (FullName, Email, Logo, Role, RoleId, uploadLSize) | Obtiene información compartida del usuario |
| **User_Token_Set** | Security | `@pUserId`, `@pApplication`, `@pToken`, `@pCreationDate` | `@pStatusCode` | Almacena token en BD |
| **Bitacora_Insert** | dbo | `@pStatusCode`, `@pUserId`, `@pMenuAccess`, `@pLog` | - | Registra auditoría |

**Nota Importante:** ❗ **NO SE MODIFICAN LOS STORED PROCEDURES EXISTENTES**

### 5.3 Modelo de Datos (Entidades del Dominio)

#### User (Entidad de Dominio)

```csharp
// SelfService.Domain/Entities/User.cs
namespace SelfService.Domain.Entities;

public class User
{
    public int Id { get; private set; }
    public string UserName { get; private set; }
    public int EmployeeId { get; private set; }
    public string FullName { get; private set; }
    public Email Email { get; private set; }
    public string? Logo { get; private set; }
    public string Role { get; private set; }
    public int RoleId { get; private set; }
    public double UploadLimitSize { get; private set; }
    public string EncryptedPassword { get; private set; }
    public AuthenticationMode AuthenticationMode { get; private set; }
    public AuthenticationMode GlobalAuthenticationMode { get; private set; }

    private User() { } // EF Core

    public static User Create(
        int id,
        string userName,
        int employeeId,
        string fullName,
        Email email,
        string encryptedPassword,
        AuthenticationMode authMode,
        AuthenticationMode globalAuthMode)
    {
        return new User
        {
            Id = id,
            UserName = userName,
            EmployeeId = employeeId,
            FullName = fullName,
            Email = email,
            EncryptedPassword = encryptedPassword,
            AuthenticationMode = authMode,
            GlobalAuthenticationMode = globalAuthMode
        };
    }

    public bool ValidatePassword(string plainPassword, IPasswordEncryptionService encryptionService)
    {
        var decryptedPassword = encryptionService.Decrypt(EncryptedPassword);
        return plainPassword == decryptedPassword;
    }

    public void UpdateSharedData(
        string fullName,
        string email,
        string? logo,
        string role,
        int roleId,
        double uploadLimitSize)
    {
        FullName = fullName;
        Email = Email.Create(email);
        Logo = logo;
        Role = role;
        RoleId = roleId;
        UploadLimitSize = uploadLimitSize;
    }
}
```

#### UserToken (Entidad de Dominio)

```csharp
// SelfService.Domain/Entities/UserToken.cs
namespace SelfService.Domain.Entities;

public class UserToken
{
    public int Id { get; private set; }
    public int UserId { get; private set; }
    public string Application { get; private set; }
    public string Token { get; private set; }
    public DateTime CreationDate { get; private set; }
    public DateTime ExpirationDate { get; private set; }

    private UserToken() { }

    public static UserToken Create(
        int userId,
        string application,
        string token,
        DateTime creationDate,
        DateTime expirationDate)
    {
        return new UserToken
        {
            UserId = userId,
            Application = application,
            Token = token,
            CreationDate = creationDate,
            ExpirationDate = expirationDate
        };
    }

    public bool IsExpired() => DateTime.UtcNow > ExpirationDate;
}
```

#### Email (Value Object)

```csharp
// SelfService.Domain/ValueObjects/Email.cs
namespace SelfService.Domain.ValueObjects;

public sealed class Email : ValueObject
{
    public string Value { get; private set; }

    private Email(string value)
    {
        Value = value;
    }

    public static Email Create(string email)
    {
        if (string.IsNullOrWhiteSpace(email))
            throw new DomainException("Email no puede estar vacío");

        if (!email.Contains("@"))
            throw new DomainException("Email inválido");

        return new Email(email);
    }

    protected override IEnumerable<object> GetEqualityComponents()
    {
        yield return Value;
    }
}
```

#### AuthenticationMode (Enum)

```csharp
// SelfService.Domain/Enums/AuthenticationMode.cs
namespace SelfService.Domain.Enums;

public enum AuthenticationMode
{
    Local = 0,
    Standard = 1,
    ActiveDirectoryIntegrated = 2,
    ActiveDirectoryCredentials = 3
}
```

---

## 6. Endpoints a Implementar

### 6.1 Login Endpoint

**Controller:** `SecurityController.cs`

```csharp
// SelfService.Api/Controllers/SecurityController.cs
using Microsoft.AspNetCore.Mvc;
using SelfService.Application.UseCases.Authentication;
using SelfService.Api.DTOs.Requests;
using SelfService.Api.DTOs.Responses;

namespace SelfService.Api.Controllers;

[ApiController]
[Route("api/[controller]")]
public class SecurityController : ControllerBase
{
    private readonly LoginUseCase _loginUseCase;
    private readonly ValidateTokenUseCase _validateTokenUseCase;
    private readonly ILogger<SecurityController> _logger;

    public SecurityController(
        LoginUseCase loginUseCase,
        ValidateTokenUseCase validateTokenUseCase,
        ILogger<SecurityController> logger)
    {
        _loginUseCase = loginUseCase;
        _validateTokenUseCase = validateTokenUseCase;
        _logger = logger;
    }

    /// <summary>
    /// Autentica un usuario y retorna un JWT token
    /// </summary>
    /// <param name="request">Credenciales de usuario</param>
    /// <returns>Token JWT y datos del usuario</returns>
    /// <response code="200">Login exitoso</response>
    /// <response code="401">Credenciales inválidas</response>
    /// <response code="400">Request inválido</response>
    [HttpPost("Login")]
    [ProducesResponseType(typeof(LoginResponse), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status401Unauthorized)]
    [ProducesResponseType(typeof(ValidationErrorResponse), StatusCodes.Status400BadRequest)]
    public async Task<IActionResult> Login([FromBody] LoginRequest request)
    {
        try
        {
            var result = await _loginUseCase.ExecuteAsync(
                request.User,
                request.Password,
                request.Instance,
                HttpContext.RequestAborted);

            if (!result.IsSuccess)
            {
                return Unauthorized(new ErrorResponse
                {
                    Message = result.ErrorMessage ?? "Credenciales inválidas",
                    Error = true
                });
            }

            return Ok(new LoginResponse
            {
                Data = new LoginDataResponse
                {
                    Token = result.Token!,
                    FullName = result.UserInfo!.FullName,
                    Email = result.UserInfo.Email,
                    Logo = result.UserInfo.Logo,
                    Role = result.UserInfo.Role,
                    RoleCode = result.UserInfo.RoleId,
                    UploadLSize = result.UserInfo.UploadLimitSize
                },
                Message = "Autenticación exitosa",
                Error = false
            });
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error en Login para usuario {User}", request.User);
            throw; // El middleware global lo manejará
        }
    }

    /// <summary>
    /// Valida un token JWT y opcionalmente lo refresca
    /// </summary>
    /// <param name="token">Token JWT a validar</param>
    /// <returns>Token refrescado</returns>
    /// <response code="200">Token válido y refrescado</response>
    /// <response code="401">Token inválido o expirado</response>
    [HttpPost("validateToken")]
    [ProducesResponseType(typeof(TokenValidationResponse), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status401Unauthorized)]
    public async Task<IActionResult> ValidateToken([FromHeader(Name = "token")] string token)
    {
        try
        {
            var result = await _validateTokenUseCase.ExecuteAsync(token, HttpContext.RequestAborted);

            if (!result.IsSuccess)
            {
                return Unauthorized(new ErrorResponse
                {
                    Message = result.ErrorMessage ?? "Token inválido",
                    Error = true
                });
            }

            return Ok(new TokenValidationResponse
            {
                Data = new TokenDataResponse
                {
                    Token = result.NewToken!
                },
                Message = "Token válido",
                Error = false
            });
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error validando token");
            throw;
        }
    }
}
```

### 6.2 Instance Controller (BaseAddress)

```csharp
// SelfService.Api/Controllers/InstanceController.cs
using Microsoft.AspNetCore.Mvc;
using SelfService.Application.UseCases.Instance;
using SelfService.Api.DTOs.Requests;
using SelfService.Api.DTOs.Responses;

namespace SelfService.Api.Controllers;

[ApiController]
[Route("instance/general")]
public class InstanceController : ControllerBase
{
    private readonly GetBaseAddressUseCase _getBaseAddressUseCase;
    private readonly ILogger<InstanceController> _logger;

    public InstanceController(
        GetBaseAddressUseCase getBaseAddressUseCase,
        ILogger<InstanceController> logger)
    {
        _getBaseAddressUseCase = getBaseAddressUseCase;
        _logger = logger;
    }

    /// <summary>
    /// Obtiene la URL base de una instancia específica
    /// </summary>
    /// <param name="request">Código de instancia</param>
    /// <returns>URL base de la API para la instancia</returns>
    /// <response code="200">BaseAddress obtenido exitosamente</response>
    /// <response code="404">Instancia no encontrada</response>
    [HttpPost("baseaddress")]
    [ProducesResponseType(typeof(BaseAddressResponse), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status404NotFound)]
    public async Task<IActionResult> GetBaseAddress([FromBody] BaseAddressRequest request)
    {
        try
        {
            var result = await _getBaseAddressUseCase.ExecuteAsync(
                request.Instance,
                HttpContext.RequestAborted);

            if (result == null)
            {
                return NotFound(new ErrorResponse
                {
                    Message = "Instancia no encontrada",
                    Error = true
                });
            }

            return Ok(new BaseAddressResponse
            {
                Data = new BaseAddressDataResponse
                {
                    BaseAddress = result
                },
                Error = null
            });
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error obteniendo BaseAddress para instancia {Instance}", request.Instance);
            throw;
        }
    }
}
```

---

## 7. Modelos y DTOs

### 7.1 Requests

```csharp
// SelfService.Api/DTOs/Requests/LoginRequest.cs
namespace SelfService.Api.DTOs.Requests;

public record LoginRequest
{
    public string User { get; init; } = string.Empty;
    public string Password { get; init; } = string.Empty;
    public string Instance { get; init; } = string.Empty;
    public string BaseAddress { get; init; } = string.Empty;
}

// SelfService.Api/DTOs/Requests/BaseAddressRequest.cs
public record BaseAddressRequest
{
    public string Instance { get; init; } = string.Empty;
}
```

### 7.2 Responses

```csharp
// SelfService.Api/DTOs/Responses/LoginResponse.cs
namespace SelfService.Api.DTOs.Responses;

public record LoginResponse
{
    public LoginDataResponse Data { get; init; } = new();
    public string Message { get; init; } = string.Empty;
    public bool Error { get; init; }
}

public record LoginDataResponse
{
    public string Token { get; init; } = string.Empty;
    public string FullName { get; init; } = string.Empty;
    public string Email { get; init; } = string.Empty;
    public string? Logo { get; init; }
    public string Role { get; init; } = string.Empty;
    public int RoleCode { get; init; }
    public double UploadLSize { get; init; }
}

// SelfService.Api/DTOs/Responses/TokenValidationResponse.cs
public record TokenValidationResponse
{
    public TokenDataResponse Data { get; init; } = new();
    public string Message { get; init; } = string.Empty;
    public bool Error { get; init; }
}

public record TokenDataResponse
{
    public string Token { get; init; } = string.Empty;
}

// SelfService.Api/DTOs/Responses/BaseAddressResponse.cs
public record BaseAddressResponse
{
    public BaseAddressDataResponse Data { get; init; } = new();
    public object? Error { get; init; }
}

public record BaseAddressDataResponse
{
    public string BaseAddress { get; init; } = string.Empty;
}

// SelfService.Api/DTOs/Responses/ErrorResponse.cs
public record ErrorResponse
{
    public string Message { get; init; } = string.Empty;
    public bool Error { get; init; } = true;
}
```

---

## 8. Capa de Dominio

### 8.1 Interfaces (Puertos)

```csharp
// SelfService.Domain/Interfaces/Repositories/IUserRepository.cs
namespace SelfService.Domain.Interfaces.Repositories;

public interface IUserRepository
{
    Task<User?> GetByUserNameAsync(string userName, string application, CancellationToken cancellationToken = default);
    Task<User?> GetByIdAsync(int userId, CancellationToken cancellationToken = default);
    Task<User?> GetUserAuthenticationDataAsync(string userName, string application, CancellationToken cancellationToken = default);
    Task UpdateUserSharedDataAsync(User user, CancellationToken cancellationToken = default);
}

// SelfService.Domain/Interfaces/Repositories/ITokenRepository.cs
public interface ITokenRepository
{
    Task SaveTokenAsync(UserToken token, CancellationToken cancellationToken = default);
    Task<UserToken?> GetTokenAsync(int userId, string application, CancellationToken cancellationToken = default);
    Task<bool> ValidateTokenAsync(string token, string application, CancellationToken cancellationToken = default);
}

// SelfService.Domain/Interfaces/Services/IAuthenticationService.cs
public interface IAuthenticationService
{
    Task<bool> ValidateCredentialsAsync(User user, string password, CancellationToken cancellationToken = default);
}

// SelfService.Domain/Interfaces/Services/IPasswordEncryptionService.cs
public interface IPasswordEncryptionService
{
    string Decrypt(string encryptedPassword);
    string Encrypt(string plainPassword);
}

// SelfService.Domain/Interfaces/Services/IAuditService.cs
public interface IAuditService
{
    Task LogLoginAttemptAsync(
        int statusCode,
        int userId,
        string action,
        string[] details,
        CancellationToken cancellationToken = default);
}

// SelfService.Domain/Interfaces/Infrastructure/IUnitOfWork.cs
public interface IUnitOfWork : IDisposable
{
    IUserRepository Users { get; }
    ITokenRepository Tokens { get; }
    Task<int> SaveChangesAsync(CancellationToken cancellationToken = default);
    Task BeginTransactionAsync(CancellationToken cancellationToken = default);
    Task CommitTransactionAsync(CancellationToken cancellationToken = default);
    Task RollbackTransactionAsync(CancellationToken cancellationToken = default);
}
```

---

## 9. Capa de Aplicación

### 9.1 LoginUseCase

```csharp
// SelfService.Application/UseCases/Authentication/LoginUseCase.cs
using SelfService.Domain.Entities;
using SelfService.Domain.Interfaces.Infrastructure;
using SelfService.Domain.Interfaces.Services;
using SelfService.Application.Services;
using SelfService.Application.DTOs;

namespace SelfService.Application.UseCases.Authentication;

public class LoginUseCase
{
    private readonly IUnitOfWork _unitOfWork;
    private readonly IAuthenticationService _authenticationService;
    private readonly ITokenService _tokenService;
    private readonly IAuditService _auditService;
    private readonly ILogger<LoginUseCase> _logger;

    public LoginUseCase(
        IUnitOfWork unitOfWork,
        IAuthenticationService authenticationService,
        ITokenService tokenService,
        IAuditService auditService,
        ILogger<LoginUseCase> logger)
    {
        _unitOfWork = unitOfWork;
        _authenticationService = authenticationService;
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
        const string application = "SelfService"; // O configurar desde appsettings

        try
        {
            await _unitOfWork.BeginTransactionAsync(cancellationToken);

            // 1. Obtener datos de autenticación del usuario
            var user = await _unitOfWork.Users.GetUserAuthenticationDataAsync(
                userName,
                application,
                cancellationToken);

            if (user == null)
            {
                await LogFailedLoginAsync(0, "Usuario no encontrado", userName);
                return AuthenticationResult.Failure("Usuario o contraseña incorrectos");
            }

            // 2. Validar credenciales (desencriptar y comparar)
            var isValid = await _authenticationService.ValidateCredentialsAsync(
                user,
                password,
                cancellationToken);

            if (!isValid)
            {
                await LogFailedLoginAsync(user.Id, "Contraseña incorrecta", userName);
                return AuthenticationResult.Failure("Usuario o contraseña incorrectos");
            }

            // 3. Obtener datos compartidos del usuario (FullName, Email, etc.)
            await LoadUserSharedDataAsync(user, cancellationToken);

            // 4. Generar JWT Token
            var token = _tokenService.GenerateToken(user);

            // 5. Guardar token en BD
            var userToken = UserToken.Create(
                user.Id,
                application,
                token,
                DateTime.UtcNow,
                DateTime.UtcNow.AddMinutes(_tokenService.GetExpirationMinutes()));

            await _unitOfWork.Tokens.SaveTokenAsync(userToken, cancellationToken);

            // 6. Commit transacción
            await _unitOfWork.CommitTransactionAsync(cancellationToken);

            // 7. Auditoría
            await LogSuccessfulLoginAsync(user.Id, userName);

            // 8. Retornar resultado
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
            _logger.LogError(ex, "Error en LoginUseCase para usuario {UserName}", userName);
            await _unitOfWork.RollbackTransactionAsync(cancellationToken);
            throw;
        }
    }

    private async Task LoadUserSharedDataAsync(User user, CancellationToken cancellationToken)
    {
        // Llama al SP User_SharedData_Get y actualiza el user
        await _unitOfWork.Users.UpdateUserSharedDataAsync(user, cancellationToken);
    }

    private async Task LogSuccessfulLoginAsync(int userId, string userName)
    {
        await _auditService.LogLoginAttemptAsync(
            200,
            userId,
            "Login",
            new[] { "Login exitoso", userName });
    }

    private async Task LogFailedLoginAsync(int userId, string reason, string userName)
    {
        await _auditService.LogLoginAttemptAsync(
            401,
            userId,
            "Login",
            new[] { $"Login fallido: {reason}", userName });
    }
}
```

### 9.2 ValidateTokenUseCase

```csharp
// SelfService.Application/UseCases/Authentication/ValidateTokenUseCase.cs
namespace SelfService.Application.UseCases.Authentication;

public class ValidateTokenUseCase
{
    private readonly IUnitOfWork _unitOfWork;
    private readonly ITokenService _tokenService;
    private readonly ILogger<ValidateTokenUseCase> _logger;

    public ValidateTokenUseCase(
        IUnitOfWork unitOfWork,
        ITokenService tokenService,
        ILogger<ValidateTokenUseCase> logger)
    {
        _unitOfWork = unitOfWork;
        _tokenService = tokenService;
        _logger = logger;
    }

    public async Task<AuthenticationResult> ExecuteAsync(
        string token,
        CancellationToken cancellationToken = default)
    {
        try
        {
            // 1. Validar token JWT (firma, expiración)
            var principal = _tokenService.ValidateToken(token);
            if (principal == null)
            {
                return AuthenticationResult.Failure("Token inválido");
            }

            // 2. Extraer userId del claim
            var userIdClaim = principal.FindFirst(System.Security.Claims.ClaimTypes.NameIdentifier);
            if (userIdClaim == null || !int.TryParse(userIdClaim.Value, out var userId))
            {
                return AuthenticationResult.Failure("Token inválido");
            }

            // 3. Obtener usuario
            var user = await _unitOfWork.Users.GetByIdAsync(userId, cancellationToken);
            if (user == null)
            {
                return AuthenticationResult.Failure("Usuario no encontrado");
            }

            // 4. Generar nuevo token (refresh)
            var newToken = _tokenService.RefreshToken(user);

            // 5. Guardar nuevo token
            var userToken = UserToken.Create(
                user.Id,
                "SelfService",
                newToken,
                DateTime.UtcNow,
                DateTime.UtcNow.AddMinutes(_tokenService.GetRefreshExpirationMinutes()));

            await _unitOfWork.Tokens.SaveTokenAsync(userToken, cancellationToken);
            await _unitOfWork.SaveChangesAsync(cancellationToken);

            return AuthenticationResult.Success(newToken, null);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error validando token");
            return AuthenticationResult.Failure("Error validando token");
        }
    }
}
```

### 9.3 TokenService

```csharp
// SelfService.Application/Services/TokenService.cs
using System.IdentityModel.Tokens.Jwt;
using System.Security.Claims;
using System.Text;
using Microsoft.Extensions.Configuration;
using Microsoft.IdentityModel.Tokens;
using SelfService.Domain.Entities;

namespace SelfService.Application.Services;

public interface ITokenService
{
    string GenerateToken(User user);
    string RefreshToken(User user);
    ClaimsPrincipal? ValidateToken(string token);
    int GetExpirationMinutes();
    int GetRefreshExpirationMinutes();
}

public class TokenService : ITokenService
{
    private readonly SymmetricSecurityKey _key;
    private readonly int _tokenExpirationMinutes;
    private readonly int _refreshTokenExpirationMinutes;

    public TokenService(IConfiguration configuration)
    {
        var secretKey = Environment.GetEnvironmentVariable("JWT_SECRET_KEY")
            ?? configuration["Jwt:SecretKey"]
            ?? throw new InvalidOperationException("JWT Secret Key no configurada");

        _key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(secretKey));

        _tokenExpirationMinutes = int.TryParse(
            configuration["Jwt:ExpirationMinutes"],
            out var exp) ? exp : 60;

        _refreshTokenExpirationMinutes = int.TryParse(
            configuration["Jwt:RefreshExpirationMinutes"],
            out var refresh) ? refresh : 120;
    }

    public string GenerateToken(User user)
    {
        var claims = new List<Claim>
        {
            new(JwtRegisteredClaimNames.NameId, user.Id.ToString()),
            new(JwtRegisteredClaimNames.UniqueName, user.UserName),
            new(ClaimTypes.Email, user.Email.Value),
            new(ClaimTypes.Role, user.Role)
        };

        var credentials = new SigningCredentials(_key, SecurityAlgorithms.HmacSha512Signature);

        var tokenDescriptor = new SecurityTokenDescriptor
        {
            Subject = new ClaimsIdentity(claims),
            Expires = DateTime.UtcNow.AddMinutes(_tokenExpirationMinutes),
            SigningCredentials = credentials
        };

        var tokenHandler = new JwtSecurityTokenHandler();
        var token = tokenHandler.CreateToken(tokenDescriptor);

        return tokenHandler.WriteToken(token);
    }

    public string RefreshToken(User user)
    {
        var claims = new List<Claim>
        {
            new(JwtRegisteredClaimNames.NameId, user.Id.ToString()),
            new(JwtRegisteredClaimNames.UniqueName, user.UserName)
        };

        var credentials = new SigningCredentials(_key, SecurityAlgorithms.HmacSha512Signature);

        var tokenDescriptor = new SecurityTokenDescriptor
        {
            Subject = new ClaimsIdentity(claims),
            Expires = DateTime.UtcNow.AddMinutes(_refreshTokenExpirationMinutes),
            SigningCredentials = credentials
        };

        var tokenHandler = new JwtSecurityTokenHandler();
        var token = tokenHandler.CreateToken(tokenDescriptor);

        return tokenHandler.WriteToken(token);
    }

    public ClaimsPrincipal? ValidateToken(string token)
    {
        try
        {
            var tokenHandler = new JwtSecurityTokenHandler();
            var validationParameters = new TokenValidationParameters
            {
                ValidateIssuerSigningKey = true,
                IssuerSigningKey = _key,
                ValidateIssuer = false,
                ValidateAudience = false,
                ClockSkew = TimeSpan.Zero
            };

            var principal = tokenHandler.ValidateToken(token, validationParameters, out _);
            return principal;
        }
        catch
        {
            return null;
        }
    }

    public int GetExpirationMinutes() => _tokenExpirationMinutes;
    public int GetRefreshExpirationMinutes() => _refreshTokenExpirationMinutes;
}
```

### 9.4 AuthenticationResult (DTO)

```csharp
// SelfService.Application/DTOs/AuthenticationResult.cs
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

---

## 10. Capa de Infraestructura

### 10.1 DbContext

```csharp
// SelfService.Infrastructure/Persistence/Contexts/SelfServiceDbContext.cs
using Microsoft.EntityFrameworkCore;
using SelfService.Domain.Entities;
using SelfService.Infrastructure.Persistence.Configurations;

namespace SelfService.Infrastructure.Persistence.Contexts;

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

        // Aplicar configuraciones
        modelBuilder.ApplyConfiguration(new UserConfiguration());
        modelBuilder.ApplyConfiguration(new UserTokenConfiguration());
    }
}
```

### 10.2 Entity Configurations

```csharp
// SelfService.Infrastructure/Persistence/Configurations/UserConfiguration.cs
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;
using SelfService.Domain.Entities;

namespace SelfService.Infrastructure.Persistence.Configurations;

public class UserConfiguration : IEntityTypeConfiguration<User>
{
    public void Configure(EntityTypeBuilder<User> builder)
    {
        // Tabla existente (NO crear nueva)
        builder.ToTable("User", "dbo");

        builder.HasKey(u => u.Id);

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

        builder.Property(u => u.AuthenticationMode)
            .HasColumnName("AuthenticationMode")
            .HasConversion<int>();

        builder.Property(u => u.GlobalAuthenticationMode)
            .HasColumnName("GlobalAuthenticationMode")
            .HasConversion<int>();

        // Ignorar propiedades calculadas
        builder.Ignore(u => u.DomainEvents);
    }
}
```

### 10.3 Repository Implementation

```csharp
// SelfService.Infrastructure/Persistence/Repositories/UserRepository.cs
using Microsoft.EntityFrameworkCore;
using Microsoft.Data.SqlClient;
using System.Data;
using SelfService.Domain.Entities;
using SelfService.Domain.Interfaces.Repositories;
using SelfService.Infrastructure.Persistence.Contexts;

namespace SelfService.Infrastructure.Persistence.Repositories;

public class UserRepository : IUserRepository
{
    private readonly SelfServiceDbContext _context;

    public UserRepository(SelfServiceDbContext context)
    {
        _context = context;
    }

    public async Task<User?> GetUserAuthenticationDataAsync(
        string userName,
        string application,
        CancellationToken cancellationToken = default)
    {
        // Llamar al SP: [Security].[User_GetAuthenticationData]
        var userNameParam = new SqlParameter("@pUserName", userName);
        var applicationParam = new SqlParameter("@pApplication", application);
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

        var statusCode = (int)statusCodeParam.Value;

        if (statusCode != 200 || result == null)
            return null;

        return result;
    }

    public async Task UpdateUserSharedDataAsync(
        User user,
        CancellationToken cancellationToken = default)
    {
        // Llamar al SP: [dbo].[User_SharedData_Get]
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

            user.UpdateSharedData(fullName, email, logo, role, roleId, uploadLimitSize);
        }
    }

    public async Task<User?> GetByIdAsync(int userId, CancellationToken cancellationToken = default)
    {
        return await _context.Users
            .FirstOrDefaultAsync(u => u.Id == userId, cancellationToken);
    }

    public async Task<User?> GetByUserNameAsync(
        string userName,
        string application,
        CancellationToken cancellationToken = default)
    {
        return await _context.Users
            .FirstOrDefaultAsync(u => u.UserName == userName, cancellationToken);
    }
}
```

### 10.4 TokenRepository

```csharp
// SelfService.Infrastructure/Persistence/Repositories/TokenRepository.cs
using Microsoft.Data.SqlClient;
using System.Data;
using SelfService.Domain.Entities;
using SelfService.Domain.Interfaces.Repositories;
using SelfService.Infrastructure.Persistence.Contexts;

namespace SelfService.Infrastructure.Persistence.Repositories;

public class TokenRepository : ITokenRepository
{
    private readonly SelfServiceDbContext _context;

    public TokenRepository(SelfServiceDbContext context)
    {
        _context = context;
    }

    public async Task SaveTokenAsync(UserToken token, CancellationToken cancellationToken = default)
    {
        // Llamar al SP: [Security].[User_Token_Set]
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
            throw new Exception($"Error guardando token. StatusCode: {statusCode}");
    }

    public async Task<UserToken?> GetTokenAsync(
        int userId,
        string application,
        CancellationToken cancellationToken = default)
    {
        // Implementar según necesidad
        throw new NotImplementedException();
    }

    public async Task<bool> ValidateTokenAsync(
        string token,
        string application,
        CancellationToken cancellationToken = default)
    {
        // Implementar según necesidad
        throw new NotImplementedException();
    }
}
```

### 10.5 UnitOfWork

```csharp
// SelfService.Infrastructure/Persistence/UnitOfWork.cs
using Microsoft.EntityFrameworkCore.Storage;
using SelfService.Domain.Interfaces.Infrastructure;
using SelfService.Domain.Interfaces.Repositories;
using SelfService.Infrastructure.Persistence.Contexts;
using SelfService.Infrastructure.Persistence.Repositories;

namespace SelfService.Infrastructure.Persistence;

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

### 10.6 Authentication Service

```csharp
// SelfService.Infrastructure/Services/Authentication/LocalAuthenticationService.cs
using SelfService.Domain.Entities;
using SelfService.Domain.Interfaces.Services;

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
        // Validar que el modo de autenticación sea Local
        if (!IsLocalAuthentication(user))
            return Task.FromResult(false);

        // Desencriptar contraseña almacenada y comparar
        var isValid = user.ValidatePassword(password, _encryptionService);

        return Task.FromResult(isValid);
    }

    private bool IsLocalAuthentication(User user)
    {
        // Modo global: Local
        // Modo usuario: Local o Standard
        // O
        // Modo global: ActiveDirectory
        // Modo usuario: Local
        return (user.GlobalAuthenticationMode == Domain.Enums.AuthenticationMode.Local &&
                (user.AuthenticationMode == Domain.Enums.AuthenticationMode.Local ||
                 user.AuthenticationMode == Domain.Enums.AuthenticationMode.Standard))
               ||
               (user.GlobalAuthenticationMode == Domain.Enums.AuthenticationMode.ActiveDirectoryIntegrated &&
                user.AuthenticationMode == Domain.Enums.AuthenticationMode.Local);
    }
}
```

### 10.7 Encryption Service

```csharp
// SelfService.Infrastructure/Services/Encryption/RsaPasswordEncryptionService.cs
using System.Security.Cryptography;
using System.Text;
using SelfService.Domain.Interfaces.Services;
using Microsoft.Extensions.Configuration;

namespace SelfService.Infrastructure.Services.Encryption;

public class RsaPasswordEncryptionService : IPasswordEncryptionService
{
    private readonly RSA _rsa;

    public RsaPasswordEncryptionService(IConfiguration configuration)
    {
        var rsaKey = Environment.GetEnvironmentVariable("RSA_KEY")
            ?? configuration["Encryption:RsaKey"]
            ?? throw new InvalidOperationException("RSA Key no configurada");

        _rsa = RSA.Create();
        _rsa.FromXmlString(rsaKey);
    }

    public string Decrypt(string encryptedPassword)
    {
        try
        {
            var encryptedBytes = Convert.FromBase64String(encryptedPassword);
            var decryptedBytes = _rsa.Decrypt(encryptedBytes, RSAEncryptionPadding.Pkcs1);
            return Encoding.UTF8.GetString(decryptedBytes);
        }
        catch (Exception ex)
        {
            throw new InvalidOperationException("Error desencriptando contraseña", ex);
        }
    }

    public string Encrypt(string plainPassword)
    {
        try
        {
            var plainBytes = Encoding.UTF8.GetBytes(plainPassword);
            var encryptedBytes = _rsa.Encrypt(plainBytes, RSAEncryptionPadding.Pkcs1);
            return Convert.ToBase64String(encryptedBytes);
        }
        catch (Exception ex)
        {
            throw new InvalidOperationException("Error encriptando contraseña", ex);
        }
    }
}
```

### 10.8 Audit Service

```csharp
// SelfService.Infrastructure/Services/Audit/DatabaseAuditService.cs
using Microsoft.Data.SqlClient;
using System.Data;
using SelfService.Domain.Interfaces.Services;
using SelfService.Infrastructure.Persistence.Contexts;

namespace SelfService.Infrastructure.Services.Audit;

public class DatabaseAuditService : IAuditService
{
    private readonly SelfServiceDbContext _context;

    public DatabaseAuditService(SelfServiceDbContext context)
    {
        _context = context;
    }

    public async Task LogLoginAttemptAsync(
        int statusCode,
        int userId,
        string action,
        string[] details,
        CancellationToken cancellationToken = default)
    {
        // Llamar al SP: [dbo].[Bitacora_Insert]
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
}
```

---

## 11. Entity Framework Core

### 11.1 Configuración en Infrastructure

```csharp
// SelfService.Infrastructure/DependencyInjection.cs
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using SelfService.Domain.Interfaces.Infrastructure;
using SelfService.Domain.Interfaces.Repositories;
using SelfService.Domain.Interfaces.Services;
using SelfService.Infrastructure.Persistence;
using SelfService.Infrastructure.Persistence.Contexts;
using SelfService.Infrastructure.Persistence.Repositories;
using SelfService.Infrastructure.Services.Authentication;
using SelfService.Infrastructure.Services.Audit;
using SelfService.Infrastructure.Services.Encryption;

namespace SelfService.Infrastructure;

public static class DependencyInjection
{
    public static IServiceCollection AddInfrastructureServices(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        // DbContext
        var connectionString = Environment.GetEnvironmentVariable("DB_CONNECTION_STRING")
            ?? configuration.GetConnectionString("DefaultConnection")
            ?? throw new InvalidOperationException("Connection string no configurada");

        services.AddDbContext<SelfServiceDbContext>(options =>
        {
            options.UseSqlServer(connectionString, sqlOptions =>
            {
                sqlOptions.EnableRetryOnFailure(
                    maxRetryCount: 3,
                    maxRetryDelay: TimeSpan.FromSeconds(5),
                    errorNumbersToAdd: null);
                sqlOptions.CommandTimeout(60);
            });
        });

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

### 11.2 Estrategia de Migraciones

**IMPORTANTE:** ❗ **NO CREAR MIGRACIONES DE EF CORE**

- La base de datos ya existe
- EF Core se usa SOLO para:
  - Ejecutar stored procedures
  - Mapear resultados a entidades
  - Gestionar transacciones

**Configuración en DbContext:**

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    base.OnModelCreating(modelBuilder);

    // Mapear a tablas existentes (NO crear nuevas)
    modelBuilder.Entity<User>().ToTable("User", "dbo");
    modelBuilder.Entity<UserToken>().ToTable("UserToken", "Security");

    // Aplicar configuraciones
    modelBuilder.ApplyConfigurationsFromAssembly(typeof(SelfServiceDbContext).Assembly);
}
```

---

## 12. JWT Configuration

### 12.1 appsettings.json

```json
{
  "Jwt": {
    "SecretKey": "THIS_WILL_BE_OVERRIDDEN_BY_ENV_VAR",
    "ExpirationMinutes": 60,
    "RefreshExpirationMinutes": 120
  }
}
```

### 12.2 Estructura del Token

**Claims generados:**

```csharp
new Claim(JwtRegisteredClaimNames.NameId, user.Id.ToString())           // UserId
new Claim(JwtRegisteredClaimNames.UniqueName, user.UserName)            // UserName
new Claim(ClaimTypes.Email, user.Email.Value)                           // Email
new Claim(ClaimTypes.Role, user.Role)                                   // Role
```

**Algoritmo de Firma:** `HmacSha512Signature`

**Formato del Token:**

```
eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.
eyJuYW1laWQiOiIxMjMiLCJ1bmlxdWVfbmFtZSI6ImFkbWluIiwiZW1haWwiOiJhZG1pbkBleGFtcGxlLmNvbSIsInJvbGUiOiJBZG1pbiIsIm5iZiI6MTcwMDAwMDAwMCwiZXhwIjoxNzAwMDAzNjAwLCJpYXQiOjE3MDAwMDAwMDB9.
[Signature]
```

---

## 13. CORS Configuration

### 13.1 appsettings.json

```json
{
  "Cors": {
    "AllowedOrigins": [
      "http://localhost:3000",
      "http://localhost:5173",
      "https://app.sigma7.com",
      "https://selfservice.sigma7.com"
    ]
  }
}
```

### 13.2 Configuración en Program.cs

```csharp
builder.Services.AddCors(options =>
{
    var allowedOrigins = builder.Configuration.GetSection("Cors:AllowedOrigins").Get<string[]>()
        ?? Array.Empty<string>();

    options.AddPolicy("DefaultPolicy", policy =>
    {
        policy.WithOrigins(allowedOrigins)
              .AllowAnyMethod()
              .AllowAnyHeader()
              .AllowCredentials();
    });
});

// ...

app.UseCors("DefaultPolicy");
```

---

## 14. Swagger/OpenAPI

### 14.1 Configuración

```csharp
builder.Services.AddSwaggerGen(c =>
{
    c.SwaggerDoc("v1", new OpenApiInfo
    {
        Title = "SelfService S7 API",
        Version = "v1",
        Description = "API de autenticación y gestión para aplicaciones SelfService de Sigma7",
        Contact = new OpenApiContact
        {
            Name = "Sigma7 Development Team",
            Email = "dev@sigma7.com"
        }
    });

    // JWT Bearer Authentication
    c.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
    {
        Name = "Authorization",
        Type = SecuritySchemeType.Http,
        Scheme = "bearer",
        BearerFormat = "JWT",
        In = ParameterLocation.Header,
        Description = "Ingrese el token JWT en el formato: Bearer {token}"
    });

    c.AddSecurityRequirement(new OpenApiSecurityRequirement
    {
        {
            new OpenApiSecurityScheme
            {
                Reference = new OpenApiReference
                {
                    Type = ReferenceType.SecurityScheme,
                    Id = "Bearer"
                }
            },
            Array.Empty<string>()
        }
    });

    // XML Comments (opcional)
    var xmlFile = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
    var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);
    if (File.Exists(xmlPath))
        c.IncludeXmlComments(xmlPath);
});
```

### 14.2 Documentación de Endpoints

**Usar atributos XML:**

```csharp
/// <summary>
/// Autentica un usuario y retorna un JWT token
/// </summary>
/// <param name="request">Credenciales del usuario (User, Password, Instance)</param>
/// <returns>Token JWT y datos del usuario autenticado</returns>
/// <response code="200">Login exitoso</response>
/// <response code="401">Credenciales inválidas o usuario no encontrado</response>
/// <response code="400">Request inválido o campos requeridos faltantes</response>
/// <response code="500">Error interno del servidor</response>
[HttpPost("Login")]
[ProducesResponseType(typeof(LoginResponse), StatusCodes.Status200OK)]
[ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status401Unauthorized)]
[ProducesResponseType(typeof(ValidationErrorResponse), StatusCodes.Status400BadRequest)]
public async Task<IActionResult> Login([FromBody] LoginRequest request)
{
    // ...
}
```

---

## 15. Variables de Entorno

### 15.1 Configuración Requerida

**Variables de Entorno (.env o configuración del servidor):**

| Variable | Descripción | Ejemplo |
|----------|-------------|---------|
| `DB_CONNECTION_STRING` | Cadena de conexión a SQL Server | `Server=localhost;Database=Sigma7;User Id=sa;Password=***;TrustServerCertificate=True;` |
| `JWT_SECRET_KEY` | Clave secreta para firma JWT (mínimo 256 bits) | `MyVerySecretKey123!@#SuperSecure2024` |
| `RSA_KEY` | Clave RSA para encriptar/desencriptar contraseñas | `<RSAKeyValue>...</RSAKeyValue>` |
| `ASPNETCORE_ENVIRONMENT` | Ambiente de ejecución | `Development`, `Staging`, `Production` |

### 15.2 Archivo .env.example

```bash
# Database Connection
DB_CONNECTION_STRING=Server=localhost;Database=Sigma7;User Id=sa;Password=YourPassword;TrustServerCertificate=True;Encrypt=False;

# JWT Configuration
JWT_SECRET_KEY=YourSuperSecretKeyForJWT_MustBe256BitsOrMore_ChangeThisInProduction!

# RSA Encryption Key (para contraseñas)
RSA_KEY=<RSAKeyValue><Modulus>...</Modulus><Exponent>AQAB</Exponent>...</RSAKeyValue>

# Environment
ASPNETCORE_ENVIRONMENT=Development

# CORS (opcional, se puede configurar en appsettings también)
CORS_ALLOWED_ORIGINS=http://localhost:3000,http://localhost:5173

# Logging
LOG_LEVEL=Information
```

### 15.3 Lectura de Variables de Entorno

```csharp
// En cualquier servicio
var secretKey = Environment.GetEnvironmentVariable("JWT_SECRET_KEY")
    ?? configuration["Jwt:SecretKey"]
    ?? throw new InvalidOperationException("JWT Secret Key no configurada");
```

---

## 16. Manejo de Errores

### 16.1 ExceptionHandlingMiddleware

```csharp
// SelfService.Api/Middleware/ExceptionHandlingMiddleware.cs
using System.Net;
using System.Text.Json;

namespace SelfService.Api.Middleware;

public class ExceptionHandlingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<ExceptionHandlingMiddleware> _logger;
    private readonly IHostEnvironment _environment;

    public ExceptionHandlingMiddleware(
        RequestDelegate next,
        ILogger<ExceptionHandlingMiddleware> logger,
        IHostEnvironment environment)
    {
        _next = next;
        _logger = logger;
        _environment = environment;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Excepción no manejada: {Message}", ex.Message);
            await HandleExceptionAsync(context, ex);
        }
    }

    private async Task HandleExceptionAsync(HttpContext context, Exception exception)
    {
        context.Response.ContentType = "application/json";

        var (statusCode, message) = exception switch
        {
            InvalidCredentialsException => (HttpStatusCode.Unauthorized, "Credenciales inválidas"),
            ValidationException => (HttpStatusCode.BadRequest, exception.Message),
            UnauthorizedAccessException => (HttpStatusCode.Unauthorized, "No autorizado"),
            KeyNotFoundException => (HttpStatusCode.NotFound, "Recurso no encontrado"),
            _ => (HttpStatusCode.InternalServerError, "Error interno del servidor")
        };

        context.Response.StatusCode = (int)statusCode;

        var response = new
        {
            Message = message,
            Error = true,
            StatusCode = (int)statusCode,
            Details = _environment.IsDevelopment() ? exception.ToString() : null
        };

        var json = JsonSerializer.Serialize(response, new JsonSerializerOptions
        {
            PropertyNamingPolicy = JsonNamingPolicy.CamelCase
        });

        await context.Response.WriteAsync(json);
    }
}
```

### 16.2 Custom Exceptions

```csharp
// SelfService.Domain/Exceptions/InvalidCredentialsException.cs
namespace SelfService.Domain.Exceptions;

public class InvalidCredentialsException : Exception
{
    public InvalidCredentialsException()
        : base("Usuario o contraseña incorrectos")
    {
    }

    public InvalidCredentialsException(string message)
        : base(message)
    {
    }
}

// SelfService.Application/Exceptions/ValidationException.cs
public class ValidationException : Exception
{
    public ValidationException(string message)
        : base(message)
    {
    }
}
```

---

## 17. Logging y Auditoría

### 17.1 Serilog Configuration

**appsettings.json:**

```json
{
  "Serilog": {
    "Using": [ "Serilog.Sinks.File", "Serilog.Sinks.Console" ],
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "Microsoft.EntityFrameworkCore": "Warning",
        "System": "Warning"
      }
    },
    "WriteTo": [
      {
        "Name": "Console",
        "Args": {
          "outputTemplate": "[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj}{NewLine}{Exception}"
        }
      },
      {
        "Name": "File",
        "Args": {
          "path": "Logs/selfservice-api-.log",
          "rollingInterval": "Day",
          "outputTemplate": "{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {Message:lj}{NewLine}{Exception}",
          "retainedFileCountLimit": 30
        }
      }
    ],
    "Enrich": [ "FromLogContext", "WithMachineName", "WithThreadId" ]
  }
}
```

**Program.cs:**

```csharp
using Serilog;

Log.Logger = new LoggerConfiguration()
    .ReadFrom.Configuration(builder.Configuration)
    .CreateLogger();

builder.Host.UseSerilog();

// Al final
try
{
    Log.Information("Iniciando SelfService S7 API");
    app.Run();
}
catch (Exception ex)
{
    Log.Fatal(ex, "La aplicación falló al iniciar");
}
finally
{
    Log.CloseAndFlush();
}
```

### 17.2 Auditoría en Base de Datos

**Implementado en:**
- `IAuditService` (Domain)
- `DatabaseAuditService` (Infrastructure)
- Llamado en `LoginUseCase` después de cada intento de login

**Stored Procedure:**
- `[dbo].[Bitacora_Insert]`
- Parámetros: `@pStatusCode`, `@pUserId`, `@pMenuAccess`, `@pLog`

---

## 18. Guía de Implementación

### 18.1 Orden de Implementación

#### Fase 1: Configuración Base (Semana 1)

1. ✅ Crear solución y proyectos
   ```bash
   dotnet new sln -n SelfService-S7-API
   dotnet new webapi -n SelfService.Api
   dotnet new classlib -n SelfService.Application
   dotnet new classlib -n SelfService.Domain
   dotnet new classlib -n SelfService.Infrastructure
   ```

2. ✅ Agregar referencias entre proyectos
   ```bash
   dotnet add SelfService.Api reference SelfService.Application
   dotnet add SelfService.Application reference SelfService.Domain
   dotnet add SelfService.Infrastructure reference SelfService.Domain
   dotnet add SelfService.Infrastructure reference SelfService.Application
   ```

3. ✅ Instalar paquetes NuGet (ver sección 4.1)

4. ✅ Configurar `appsettings.json` y variables de entorno

#### Fase 2: Capa de Dominio (Semana 1)

1. ✅ Crear entidades: `User`, `UserToken`
2. ✅ Crear value objects: `Email`
3. ✅ Crear enums: `AuthenticationMode`
4. ✅ Crear interfaces (puertos):
   - `IUserRepository`
   - `ITokenRepository`
   - `IAuthenticationService`
   - `IPasswordEncryptionService`
   - `IAuditService`
   - `IUnitOfWork`

#### Fase 3: Capa de Infraestructura (Semana 2)

1. ✅ Configurar `SelfServiceDbContext`
2. ✅ Crear Entity Configurations (mapeo a tablas existentes)
3. ✅ Implementar repositorios:
   - `UserRepository` con SPs
   - `TokenRepository` con SPs
4. ✅ Implementar `UnitOfWork`
5. ✅ Implementar servicios:
   - `LocalAuthenticationService`
   - `RsaPasswordEncryptionService`
   - `DatabaseAuditService`
6. ✅ Registrar servicios en `DependencyInjection.cs`

#### Fase 4: Capa de Aplicación (Semana 2-3)

1. ✅ Crear `ITokenService` y `TokenService`
2. ✅ Crear DTOs: `AuthenticationResult`, `UserInfo`
3. ✅ Implementar Use Cases:
   - `LoginUseCase`
   - `ValidateTokenUseCase`
   - `GetBaseAddressUseCase`
4. ✅ Registrar servicios en `DependencyInjection.cs`

#### Fase 5: Capa de Presentación (Semana 3)

1. ✅ Crear DTOs de Request/Response
2. ✅ Crear Controllers:
   - `SecurityController` (Login, ValidateToken)
   - `InstanceController` (BaseAddress)
3. ✅ Configurar middlewares:
   - `ExceptionHandlingMiddleware`
   - `RequestLoggingMiddleware`
4. ✅ Configurar JWT Authentication en `Program.cs`
5. ✅ Configurar CORS
6. ✅ Configurar Swagger

#### Fase 6: Testing y Validación (Semana 4)

1. ✅ Probar con Postman/Swagger:
   - `POST /instance/general/baseaddress`
   - `POST /api/security/Login`
   - `POST /api/security/validateToken`
2. ✅ Validar compatibilidad con frontend React
3. ✅ Verificar auditoría en BD
4. ✅ Verificar logs

### 18.2 Comandos Útiles

**Crear migración (NO USAR en este proyecto):**
```bash
# NO ejecutar, solo referencia
dotnet ef migrations add InitialCreate --project SelfService.Infrastructure --startup-project SelfService.Api
```

**Ejecutar aplicación:**
```bash
cd SelfService.Api
dotnet run --environment Development
```

**Publicar aplicación:**
```bash
dotnet publish -c Release -o ./publish
```

### 18.3 Checklist de Validación

**Antes de considerar completada la migración:**

- [ ] Los endpoints responden con el mismo formato que la API original
- [ ] El frontend React puede consumir los endpoints sin cambios
- [ ] Los tokens JWT se generan correctamente con los mismos claims
- [ ] La autenticación local funciona (desencriptación de contraseñas)
- [ ] Los stored procedures se ejecutan correctamente
- [ ] Las transacciones se manejan adecuadamente
- [ ] La auditoría se registra en la tabla Bitacora
- [ ] Los logs se escriben correctamente
- [ ] CORS está configurado correctamente
- [ ] Swagger documenta todos los endpoints
- [ ] Variables de entorno están configuradas
- [ ] El manejo de errores es robusto

---

## 19. Comparación: Sistema Actual vs Sistema Nuevo

### 19.1 Arquitectura

| Aspecto | Sistema Actual | Sistema Nuevo |
|---------|---------------|---------------|
| **Framework** | .NET 8.0 (ya migrado) | .NET 8.0 |
| **Arquitectura** | Capas tradicionales | Hexagonal (Ports & Adapters) |
| **IoC Container** | Lamar | Microsoft.Extensions.DependencyInjection (nativo) |
| **Data Access** | ADO.NET + Stored Procedures | EF Core + Stored Procedures |
| **Token Generation** | `TokenService` custom | `TokenService` con ITokenService interface |
| **Validation** | Manual en BL | FluentValidation (opcional) |

### 19.2 Flujo de Login

**Sistema Actual:**
```
SecurityExternalAppController.Login()
  └─> ApiBLSecurity.Login()
      └─> DLExternalApp.User_GetAuthenticationData()
      └─> BLLocalAuth.Validate()
      └─> DLUser.User_SharedData_Get()
      └─> ITokenService.Token_Get()
      └─> DLExternalApp.UserToken_Set()
      └─> BLBitacora.Add()
```

**Sistema Nuevo:**
```
SecurityController.Login()
  └─> LoginUseCase.ExecuteAsync()
      └─> IUserRepository.GetUserAuthenticationDataAsync() [SP: User_GetAuthenticationData]
      └─> IAuthenticationService.ValidateCredentialsAsync()
      └─> IUserRepository.UpdateUserSharedDataAsync() [SP: User_SharedData_Get]
      └─> ITokenService.GenerateToken()
      └─> ITokenRepository.SaveTokenAsync() [SP: User_Token_Set]
      └─> IAuditService.LogLoginAttemptAsync() [SP: Bitacora_Insert]
```

### 19.3 Ventajas del Sistema Nuevo

✅ **Mantenibilidad**: Separación clara de responsabilidades
✅ **Testabilidad**: Interfaces facilitan mocking
✅ **Independencia**: Dominio no depende de frameworks
✅ **Escalabilidad**: Fácil agregar nuevas funcionalidades
✅ **Seguridad**: Mejor control de acceso y validaciones
✅ **Documentación**: Swagger automático

---

## 20. Notas Finales

### 20.1 Compatibilidad con Frontend React

**El frontend NO necesita cambios** si se mantienen:

1. ✅ Las mismas rutas de endpoints
2. ✅ El mismo formato de Request/Response
3. ✅ Los mismos códigos de estado HTTP
4. ✅ La misma estructura de JWT token

### 20.2 Migraciones Futuras

**NO incluidas en esta fase:**

- ❌ Autenticación biométrica
- ❌ Gestión de dispositivos
- ❌ Azure AD / Active Directory
- ❌ Otros controladores (Catalogs, CustomerOperations, etc.)

**Para agregar en el futuro:**

- Autenticación biométrica: Implementar `BiometricAuthenticationService`
- Azure AD: Implementar `AzureAuthenticationService`
- Active Directory: Implementar `ActiveDirectoryAuthenticationService`

### 20.3 Contacto y Soporte

**Documentación adicional:**
- Swagger UI: `https://localhost:7054/swagger`
- Logs: `./Logs/selfservice-api-{Date}.log`

**Para dudas o problemas:**
- Revisar logs en tiempo real
- Validar variables de entorno
- Verificar conexión a base de datos
- Consultar Swagger para estructura de requests

---

## 📚 Referencias

- [ASP.NET Core 8.0 Documentation](https://learn.microsoft.com/en-us/aspnet/core/)
- [Entity Framework Core](https://learn.microsoft.com/en-us/ef/core/)
- [Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/)
- [JWT Best Practices](https://datatracker.ietf.org/doc/html/rfc8725)
- [Serilog Documentation](https://serilog.net/)

---

**Documento creado:** 2024
**Versión:** 1.0
**Proyecto:** SelfService-S7-API Migration to .NET Core 8
**Autor:** Equipo de Desarrollo Sigma7
