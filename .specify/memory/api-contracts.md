# API Contracts & Backward Compatibility

This document defines the exact API contracts that MUST be maintained for backward compatibility with the React Native mobile frontend.

## Table of Contents
1. [Compatibility Policy](#compatibility-policy)
2. [Endpoint Contracts](#endpoint-contracts)
3. [DTO Definitions](#dto-definitions)
4. [Error Response Format](#error-response-format)
5. [JWT Token Structure](#jwt-token-structure)
6. [HTTP Status Codes](#http-status-codes)
7. [Validation Rules](#validation-rules)

---

## Compatibility Policy

> **Note**: This policy applies to **Phase 1 (Transparent Migration)** existing endpoints. Future phases MAY add new endpoints, but ONLY when explicitly requested. See `constitution.md` for phase details.

### Non-Negotiable Rules (Phase 1 Endpoints)
- ✅ **Exact endpoint routes** must be preserved
- ✅ **Request formats** (JSON structure, field names, types) must match exactly
- ✅ **Response formats** (JSON structure, field names, types) must match exactly
- ✅ **HTTP status codes** must match expected values
- ✅ **JWT token structure** (algorithm, claims) must be identical
- ✅ **Header requirements** must be preserved

### Why This Matters
The React Native mobile app is already deployed and actively used. Breaking changes to Phase 1 endpoints would:
- Force mobile app updates for all users
- Require App Store / Play Store approval process
- Create compatibility issues during transition period
- Break existing user sessions

### Future Phases
New functionality in future phases MAY:
- Add new endpoints (e.g., `/api/v2/...` or entirely new routes)
- Use different response formats for new features
- Implement new authentication methods
- Add GraphQL or other API paradigms

**Critical Rule**: Existing Phase 1 endpoints remain unchanged unless breaking changes are explicitly approved and coordinated with mobile team. New features use new endpoints to avoid breaking existing functionality.

---

## Endpoint Contracts

### 1. Get Base Address
**Purpose**: Get the API base URL for a specific instance

**Route**: `POST /instance/general/baseaddress`

**Request Headers**:
```http
Content-Type: application/json; charset=UTF-8
Authorization: {SHA256_HASH}
```

**Authorization Calculation**:
```javascript
SHA256(SECRET_KEY_VALUE + instance).toString()
```

**Request Body**:
```json
{
  "instance": "BDG-QA"
}
```

**Success Response (200)**:
```json
{
  "data": {
    "baseAddress": "https://api.sigma7.example.com"
  },
  "error": null
}
```

**Error Response (400/404/500)**:
```json
{
  "message": "Error message",
  "error": true
}
```

**Field Specifications**:
| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `instance` | String | ✅ | Min length: 1 |
| `baseAddress` | String | ✅ | Valid URL format |

---

### 2. Login (Username & Password)
**Purpose**: Authenticate user with credentials and return JWT token

**Route**: `POST {baseAddress}/api/SecurityExternalApp/Login`

**Request Headers**:
```http
Content-Type: application/json; charset=UTF-8
Accept: application/json
Accept-Language: es-GT
```

**Request Body**:
```json
{
  "baseAddress": "https://api.sigma7.example.com",
  "instance": "BDG-QA",
  "user": "usuario@example.com",
  "password": "Bdgsa.2024"
}
```

**Success Response (200)**:
```json
{
  "data": {
    "token": "eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9...",
    "email": "usuario@example.com",
    "fullName": "Juan Pérez González",
    "logo": "https://api.sigma7.example.com/logos/company-logo.png",
    "role": "Administrador",
    "roleCode": "ADMIN",
    "uploadLSize": 5242880
  },
  "message": "Autenticación exitosa",
  "error": false
}
```

**Error Response (401)**:
```json
{
  "message": "Usuario o contraseña incorrectos",
  "error": true
}
```

**Field Specifications**:

**Request**:
| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `baseAddress` | String | ✅ | Valid URL |
| `instance` | String | ✅ | Min length: 1 |
| `user` | String | ✅ | Min length: 1 |
| `password` | String | ✅ | Min length: 1 |

**Response (data object)**:
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `token` | String | ✅ | JWT token (HmacSha512Signature) |
| `email` | String | ✅ | User email address |
| `fullName` | String | ✅ | User's full name |
| `logo` | String | ❌ | Company/instance logo URL (can be null) |
| `role` | String | ✅ | Role name (e.g., "Administrador", "Usuario") |
| `roleCode` | String | ✅ | Role code (e.g., "ADMIN", "USER") |
| `uploadLSize` | Number | ✅ | Upload limit size in bytes |

**Important Notes**:
- `logo` can be `null` or empty string
- `uploadLSize` is always a number (double/float), commonly 5242880 (5MB)
- `roleCode` should match `role` conceptually but may differ in format

---

### 3. Validate Token
**Purpose**: Validate existing JWT token and optionally refresh it

**Route**: `POST {baseAddress}/api/SecurityExternalApp/validateToken`

**Request Headers**:
```http
Content-Type: application/json; charset=UTF-8
Accept: application/json
token: {JWT_TOKEN}
```

**IMPORTANT**: Token is sent as a HEADER named `token`, NOT in the request body and NOT as `Authorization: Bearer ...`

**Request Body**: Empty (`{}` or no body)

**Success Response (200)**:
```json
{
  "data": {
    "token": "eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9..."
  },
  "message": "Token válido",
  "error": false
}
```

**Error Response (401)**:
```json
{
  "message": "Token inválido o expirado",
  "error": true
}
```

**Field Specifications**:

**Response (data object)**:
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `token` | String | ✅ | New refreshed JWT token |

**Token Refresh Logic**:
- If token is valid but nearing expiration → return new token
- If token is invalid or expired → return 401
- New token has extended expiration time

---

## DTO Definitions

### LoginRequest
```csharp
public record LoginRequest
{
    public string User { get; init; } = string.Empty;
    public string Password { get; init; } = string.Empty;
    public string Instance { get; init; } = string.Empty;
    public string BaseAddress { get; init; } = string.Empty;
}
```

### LoginResponse
```csharp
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
```

**CRITICAL**: Property names MUST match exactly (case-sensitive in JSON):
- ✅ `Token` (capital T)
- ❌ `token` (wrong)

### TokenValidationResponse
```csharp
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
```

### BaseAddressRequest
```csharp
public record BaseAddressRequest
{
    public string Instance { get; init; } = string.Empty;
}
```

### BaseAddressResponse
```csharp
public record BaseAddressResponse
{
    public BaseAddressDataResponse Data { get; init; } = new();
    public object? Error { get; init; }
}

public record BaseAddressDataResponse
{
    public string BaseAddress { get; init; } = string.Empty;
}
```

**Note**: `Error` property is `null` on success, not a boolean.

### ErrorResponse
```csharp
public record ErrorResponse
{
    public string Message { get; init; } = string.Empty;
    public bool Error { get; init; } = true;
}
```

---

## Error Response Format

### Standard Error Format
All error responses MUST follow this format:

```json
{
  "message": "Human-readable error message",
  "error": true
}
```

**OR** (for detailed errors in development):

```json
{
  "message": "Human-readable error message",
  "error": true,
  "statusCode": 500,
  "details": "Stack trace or additional info (Development only)"
}
```

### Error Messages (Localized)

The mobile app expects messages in Spanish (`es-GT`) or English (`en-US`) based on the `Accept-Language` header.

**Common Error Messages**:

| Scenario | Spanish (es-GT) | English (en-US) |
|----------|-----------------|-----------------|
| Invalid credentials | "Usuario o contraseña incorrectos" | "Invalid username or password" |
| Token expired | "Token inválido o expirado" | "Invalid or expired token" |
| Missing fields | "Todos los campos son requeridos" | "All fields are required" |
| Server error | "Error interno del servidor" | "Internal server error" |
| No connection | "No se pudo conectar al servidor" | "Could not connect to server" |

**Implementation**:
```csharp
// ExceptionHandlingMiddleware.cs
var language = httpContext.Request.Headers["Accept-Language"].ToString();
var isSpanish = language.StartsWith("es");

var message = exception switch
{
    InvalidCredentialsException => isSpanish
        ? "Usuario o contraseña incorrectos"
        : "Invalid username or password",
    // ...
};
```

---

## JWT Token Structure

### Algorithm
- **Signature Algorithm**: `HmacSha512Signature` (HS512)
- **Secret Key**: Minimum 256 bits (stored in `JWT_SECRET_KEY` env var)

### Token Claims
```csharp
new Claim(JwtRegisteredClaimNames.NameId, user.Id.ToString())           // User ID
new Claim(JwtRegisteredClaimNames.UniqueName, user.UserName)            // Username
new Claim(ClaimTypes.Email, user.Email.Value)                           // Email
new Claim(ClaimTypes.Role, user.Role)                                   // Role name
```

**Claim Names in JWT**:
| Claim | JWT Key | Value Example |
|-------|---------|---------------|
| NameId | `nameid` | `"123"` |
| UniqueName | `unique_name` | `"usuario@example.com"` |
| Email | `email` | `"usuario@example.com"` |
| Role | `role` | `"Administrador"` |

### Token Expiration
- **Initial Token**: 60 minutes (configurable via `JWT_EXPIRATION_MINUTES`)
- **Refresh Token**: 120 minutes (configurable via `JWT_REFRESH_EXPIRATION_MINUTES`)

### Token Format
```
Header: {
  "alg": "HS512",
  "typ": "JWT"
}

Payload: {
  "nameid": "123",
  "unique_name": "usuario@example.com",
  "email": "usuario@example.com",
  "role": "Administrador",
  "nbf": 1700000000,
  "exp": 1700003600,
  "iat": 1700000000
}

Signature: HMAC-SHA512(base64UrlEncode(header) + "." + base64UrlEncode(payload), secret)
```

**Decoded Token Example**:
```
eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.
eyJuYW1laWQiOiIxMjMiLCJ1bmlxdWVfbmFtZSI6InVzdWFyaW9AZXhhbXBsZS5jb20iLCJlbWFpbCI6InVzdWFyaW9AZXhhbXBsZS5jb20iLCJyb2xlIjoiQWRtaW5pc3RyYWRvciIsIm5iZiI6MTcwMDAwMDAwMCwiZXhwIjoxNzAwMDAzNjAwLCJpYXQiOjE3MDAwMDAwMDB9.
[Signature]
```

### Token Validation Parameters
```csharp
new TokenValidationParameters
{
    ValidateIssuerSigningKey = true,
    IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(secretKey)),
    ValidateIssuer = false,        // No issuer validation
    ValidateAudience = false,      // No audience validation
    ClockSkew = TimeSpan.Zero      // No clock skew tolerance
};
```

---

## HTTP Status Codes

### Success Codes
| Code | Scenario | Response Format |
|------|----------|-----------------|
| 200 OK | Login successful, Token valid, BaseAddress retrieved | Success response with `data` object |

### Client Error Codes
| Code | Scenario | Response Format |
|------|----------|-----------------|
| 400 Bad Request | Missing required fields, Invalid input format | `{ "message": "...", "error": true }` |
| 401 Unauthorized | Invalid credentials, Expired token | `{ "message": "...", "error": true }` |
| 404 Not Found | Instance not found, User not found | `{ "message": "...", "error": true }` |

### Server Error Codes
| Code | Scenario | Response Format |
|------|----------|-----------------|
| 500 Internal Server Error | Unhandled exception, Database error, SP error | `{ "message": "...", "error": true, "statusCode": 500 }` |

**IMPORTANT**: The mobile app checks for specific status codes:
- 401 → Logout user and redirect to login
- 500 → Show generic error message
- Others → Show message from response

---

## Validation Rules

### Request Validation
All endpoints MUST validate inputs before processing.

**Login Request**:
```csharp
public class LoginRequestValidator : AbstractValidator<LoginRequest>
{
    public LoginRequestValidator()
    {
        RuleFor(x => x.User)
            .NotEmpty().WithMessage("User is required")
            .MinimumLength(1);

        RuleFor(x => x.Password)
            .NotEmpty().WithMessage("Password is required")
            .MinimumLength(1);

        RuleFor(x => x.Instance)
            .NotEmpty().WithMessage("Instance is required")
            .MinimumLength(1);

        RuleFor(x => x.BaseAddress)
            .NotEmpty().WithMessage("BaseAddress is required")
            .Must(BeAValidUrl).WithMessage("BaseAddress must be a valid URL");
    }

    private bool BeAValidUrl(string url)
    {
        return Uri.TryCreate(url, UriKind.Absolute, out _);
    }
}
```

**Validation Error Response** (400):
```json
{
  "message": "Validation failed",
  "error": true,
  "errors": [
    {
      "field": "User",
      "message": "User is required"
    },
    {
      "field": "Password",
      "message": "Password is required"
    }
  ]
}
```

---

## Testing Contracts

### Contract Validation Checklist
Before deploying, verify:
- [ ] Endpoint routes match exactly (case-sensitive)
- [ ] Request JSON field names match (case-sensitive)
- [ ] Response JSON field names match (case-sensitive)
- [ ] Response data types match (string, number, boolean, null)
- [ ] HTTP status codes match expected values
- [ ] Error messages are localized (es-GT / en-US)
- [ ] JWT token uses HS512 algorithm
- [ ] JWT claims include: nameid, unique_name, email, role
- [ ] Token expiration times match configuration

### Integration Tests
```csharp
[Fact]
public async Task Login_WithValidCredentials_ReturnsExpectedFormat()
{
    // Arrange
    var request = new LoginRequest
    {
        User = "usuario@example.com",
        Password = "password",
        Instance = "BDG-QA",
        BaseAddress = "https://api.example.com"
    };

    // Act
    var response = await _client.PostAsJsonAsync("/api/SecurityExternalApp/Login", request);

    // Assert
    response.StatusCode.Should().Be(HttpStatusCode.OK);

    var content = await response.Content.ReadFromJsonAsync<LoginResponse>();
    content.Should().NotBeNull();
    content!.Error.Should().BeFalse();
    content.Data.Should().NotBeNull();
    content.Data.Token.Should().NotBeNullOrEmpty();
    content.Data.Email.Should().NotBeNullOrEmpty();
    content.Data.FullName.Should().NotBeNullOrEmpty();
    content.Data.Role.Should().NotBeNullOrEmpty();
    content.Data.UploadLSize.Should().BeGreaterThan(0);

    // Verify JWT token structure
    var token = new JwtSecurityTokenHandler().ReadJwtToken(content.Data.Token);
    token.SignatureAlgorithm.Should().Be("HS512");
    token.Claims.Should().Contain(c => c.Type == "nameid");
    token.Claims.Should().Contain(c => c.Type == "unique_name");
    token.Claims.Should().Contain(c => c.Type == "email");
    token.Claims.Should().Contain(c => c.Type == "role");
}
```

---

## Breaking Change Procedure

**If a breaking change is absolutely necessary**:

1. **Version the API**: Create `/api/v2/SecurityExternalApp/Login`
2. **Maintain v1**: Keep existing `/api/SecurityExternalApp/Login` unchanged
3. **Document Changes**: Create migration guide for mobile team
4. **Coordinate Deployment**:
   - Deploy v2 API first
   - Update mobile app to use v2
   - Release mobile app update
   - Monitor adoption rate
   - Deprecate v1 after 90%+ adoption
5. **Sunset v1**: Only after ALL users have updated mobile app

**Recommended approach**: AVOID breaking changes. Use additive changes only (new optional fields, new endpoints).

---

## Verification Checklist

Before committing API changes:
- [ ] No changes to existing endpoint routes
- [ ] No changes to request DTO property names
- [ ] No changes to response DTO property names
- [ ] No changes to response data types
- [ ] HTTP status codes remain unchanged
- [ ] Error message format preserved
- [ ] JWT algorithm and claims unchanged
- [ ] Integration tests pass
- [ ] Postman/Swagger tests verify exact format
- [ ] Mobile team notified if any changes (even non-breaking)

---

**Last Updated**: 2026-03-13
**Related**: `constitution.md`, `architecture.md`, `testing.md`
