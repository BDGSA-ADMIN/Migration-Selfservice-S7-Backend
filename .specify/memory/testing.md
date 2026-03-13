# Testing Strategy & Guidelines

This document outlines the testing approach for the SelfService-S7-API project.

## Table of Contents
1. [Testing Philosophy](#testing-philosophy)
2. [Testing Pyramid](#testing-pyramid)
3. [Unit Testing](#unit-testing)
4. [Integration Testing](#integration-testing)
5. [API Testing](#api-testing)
6. [Test Organization](#test-organization)
7. [Common Test Patterns](#common-test-patterns)

---

## Testing Philosophy

### Pragmatic Approach
Tests are **recommended but not mandatory**. Testing is performed until the project owner approves that the functionality works as expected.

**Guiding Principles**:
- Focus on testing critical business logic
- Prioritize integration tests for API endpoints
- Unit test complex domain logic
- Skip trivial code (getters, setters, simple DTOs)
- Tests should provide value, not just coverage

### When to Write Tests
✅ **High Priority**:
- Login and authentication flows
- JWT token generation and validation
- Stored procedure execution and mapping
- Domain entity business logic
- Critical use cases

⚠️ **Medium Priority**:
- Repository implementations
- Domain services
- Error handling logic
- Value object validation

❌ **Low Priority / Skip**:
- Simple DTOs (no logic)
- Configuration classes
- Auto-generated code
- Trivial getters/setters

---

## Testing Pyramid

```
        /\
       /  \      E2E Tests (Minimal)
      /____\     - End-to-end API flows
     /      \
    /________\   Integration Tests (Focus Here)
   /          \  - API endpoints with TestServer
  /____________\ - Repository with test database
 /              \
/________________\ Unit Tests (Domain Logic)
                   - Entities, Value Objects
                   - Use Cases (mocked deps)
```

**Focus Areas**:
1. **Integration Tests**: 60% of effort
   - API endpoints
   - Database operations
   - Stored procedure calls

2. **Unit Tests**: 30% of effort
   - Domain entities
   - Value objects
   - Complex business logic

3. **E2E Tests**: 10% of effort
   - Critical user flows only
   - Manual testing acceptable

---

## Unit Testing

### What to Unit Test
- Domain entities with business logic
- Value objects with validation
- Use cases with mocked dependencies
- Domain services

### Framework & Tools
- **xUnit** or **NUnit** (prefer xUnit for .NET 8)
- **FluentAssertions** for readable assertions
- **Moq** for mocking interfaces
- **AutoFixture** for test data generation (optional)

### Domain Entity Tests

**Example: User Entity**
```csharp
namespace SelfService.UnitTests.Domain.Entities;

public class UserTests
{
    [Fact]
    public void Create_WithValidData_ShouldReturnUser()
    {
        // Arrange
        var email = Email.Create("test@example.com");

        // Act
        var user = User.Create(
            id: 1,
            userName: "testuser",
            employeeId: 100,
            email: email,
            encryptedPassword: "encrypted123",
            authMode: AuthenticationMode.Local,
            globalAuthMode: AuthenticationMode.Local);

        // Assert
        user.Should().NotBeNull();
        user.Id.Should().Be(1);
        user.UserName.Should().Be("testuser");
        user.Email.Should().Be(email);
    }

    [Fact]
    public void Create_WithEmptyUserName_ShouldThrowDomainException()
    {
        // Arrange
        var email = Email.Create("test@example.com");

        // Act
        Action act = () => User.Create(
            id: 1,
            userName: "",  // Empty username
            employeeId: 100,
            email: email,
            encryptedPassword: "encrypted123",
            authMode: AuthenticationMode.Local,
            globalAuthMode: AuthenticationMode.Local);

        // Assert
        act.Should().Throw<DomainException>()
            .WithMessage("UserName cannot be empty");
    }

    [Fact]
    public void ValidatePassword_WithCorrectPassword_ShouldReturnTrue()
    {
        // Arrange
        var mockEncryption = new Mock<IPasswordEncryptionService>();
        mockEncryption.Setup(x => x.Decrypt("encrypted123"))
            .Returns("plainPassword");

        var email = Email.Create("test@example.com");
        var user = User.Create(1, "testuser", 100, email, "encrypted123",
            AuthenticationMode.Local, AuthenticationMode.Local);

        // Act
        var result = user.ValidatePassword("plainPassword", mockEncryption.Object);

        // Assert
        result.Should().BeTrue();
    }

    [Fact]
    public void ValidatePassword_WithIncorrectPassword_ShouldReturnFalse()
    {
        // Arrange
        var mockEncryption = new Mock<IPasswordEncryptionService>();
        mockEncryption.Setup(x => x.Decrypt("encrypted123"))
            .Returns("plainPassword");

        var email = Email.Create("test@example.com");
        var user = User.Create(1, "testuser", 100, email, "encrypted123",
            AuthenticationMode.Local, AuthenticationMode.Local);

        // Act
        var result = user.ValidatePassword("wrongPassword", mockEncryption.Object);

        // Assert
        result.Should().BeFalse();
    }
}
```

### Value Object Tests

**Example: Email Value Object**
```csharp
namespace SelfService.UnitTests.Domain.ValueObjects;

public class EmailTests
{
    [Theory]
    [InlineData("test@example.com")]
    [InlineData("user.name@company.co.uk")]
    [InlineData("first+last@domain.com")]
    public void Create_WithValidEmail_ShouldReturnEmail(string validEmail)
    {
        // Act
        var email = Email.Create(validEmail);

        // Assert
        email.Should().NotBeNull();
        email.Value.Should().Be(validEmail.Trim().ToLowerInvariant());
    }

    [Theory]
    [InlineData("")]
    [InlineData(" ")]
    [InlineData(null)]
    public void Create_WithEmptyEmail_ShouldThrowDomainException(string? emptyEmail)
    {
        // Act
        Action act = () => Email.Create(emptyEmail!);

        // Assert
        act.Should().Throw<DomainException>()
            .WithMessage("Email cannot be empty");
    }

    [Theory]
    [InlineData("notanemail")]
    [InlineData("missing@domain")]
    [InlineData("@nodomain.com")]
    public void Create_WithInvalidEmail_ShouldThrowDomainException(string invalidEmail)
    {
        // Act
        Action act = () => Email.Create(invalidEmail);

        // Assert
        act.Should().Throw<DomainException>();
    }

    [Fact]
    public void TwoEmails_WithSameValue_ShouldBeEqual()
    {
        // Arrange
        var email1 = Email.Create("test@example.com");
        var email2 = Email.Create("test@example.com");

        // Act & Assert
        email1.Should().Be(email2);
        (email1 == email2).Should().BeTrue();
    }
}
```

### Use Case Tests (with Mocking)

**Example: LoginUseCase**
```csharp
namespace SelfService.UnitTests.Application.UseCases;

public class LoginUseCaseTests
{
    private readonly Mock<IUnitOfWork> _mockUnitOfWork;
    private readonly Mock<IAuthenticationService> _mockAuthService;
    private readonly Mock<ITokenService> _mockTokenService;
    private readonly Mock<IAuditService> _mockAuditService;
    private readonly Mock<ILogger<LoginUseCase>> _mockLogger;
    private readonly LoginUseCase _sut;

    public LoginUseCaseTests()
    {
        _mockUnitOfWork = new Mock<IUnitOfWork>();
        _mockAuthService = new Mock<IAuthenticationService>();
        _mockTokenService = new Mock<ITokenService>();
        _mockAuditService = new Mock<IAuditService>();
        _mockLogger = new Mock<ILogger<LoginUseCase>>();

        _sut = new LoginUseCase(
            _mockUnitOfWork.Object,
            _mockAuthService.Object,
            _mockTokenService.Object,
            _mockAuditService.Object,
            _mockLogger.Object);
    }

    [Fact]
    public async Task ExecuteAsync_WithValidCredentials_ShouldReturnSuccessResult()
    {
        // Arrange
        var email = Email.Create("test@example.com");
        var user = User.Create(1, "testuser", 100, email, "encrypted",
            AuthenticationMode.Local, AuthenticationMode.Local);

        var mockUserRepo = new Mock<IUserRepository>();
        mockUserRepo.Setup(x => x.GetUserAuthenticationDataAsync(
                It.IsAny<string>(), It.IsAny<string>(), It.IsAny<CancellationToken>()))
            .ReturnsAsync(user);

        _mockUnitOfWork.Setup(x => x.Users).Returns(mockUserRepo.Object);
        _mockAuthService.Setup(x => x.ValidateCredentialsAsync(
                It.IsAny<User>(), It.IsAny<string>(), It.IsAny<CancellationToken>()))
            .ReturnsAsync(true);
        _mockTokenService.Setup(x => x.GenerateToken(It.IsAny<User>()))
            .Returns("fake-jwt-token");
        _mockTokenService.Setup(x => x.GetExpirationMinutes()).Returns(60);

        // Act
        var result = await _sut.ExecuteAsync("testuser", "password", "BDG-QA");

        // Assert
        result.Should().NotBeNull();
        result.IsSuccess.Should().BeTrue();
        result.Token.Should().Be("fake-jwt-token");
        result.UserInfo.Should().NotBeNull();

        // Verify transaction was committed
        _mockUnitOfWork.Verify(x => x.CommitTransactionAsync(It.IsAny<CancellationToken>()), Times.Once);
    }

    [Fact]
    public async Task ExecuteAsync_WithInvalidCredentials_ShouldReturnFailureResult()
    {
        // Arrange
        var email = Email.Create("test@example.com");
        var user = User.Create(1, "testuser", 100, email, "encrypted",
            AuthenticationMode.Local, AuthenticationMode.Local);

        var mockUserRepo = new Mock<IUserRepository>();
        mockUserRepo.Setup(x => x.GetUserAuthenticationDataAsync(
                It.IsAny<string>(), It.IsAny<string>(), It.IsAny<CancellationToken>()))
            .ReturnsAsync(user);

        _mockUnitOfWork.Setup(x => x.Users).Returns(mockUserRepo.Object);
        _mockAuthService.Setup(x => x.ValidateCredentialsAsync(
                It.IsAny<User>(), It.IsAny<string>(), It.IsAny<CancellationToken>()))
            .ReturnsAsync(false);  // Invalid credentials

        // Act
        var result = await _sut.ExecuteAsync("testuser", "wrongpassword", "BDG-QA");

        // Assert
        result.Should().NotBeNull();
        result.IsSuccess.Should().BeFalse();
        result.ErrorMessage.Should().Be("Invalid username or password");

        // Verify transaction was rolled back
        _mockUnitOfWork.Verify(x => x.RollbackTransactionAsync(It.IsAny<CancellationToken>()), Times.Once);
    }
}
```

---

## Integration Testing

### What to Integration Test
- API endpoints (controllers)
- Repository stored procedure execution
- End-to-end use case flows
- Database operations

### Framework & Tools
- **WebApplicationFactory** for API testing
- **Testcontainers** or **LocalDB** for test database (optional)
- **xUnit** with IClassFixture for setup/teardown

### API Integration Tests

**Setup: Test Fixture**
```csharp
namespace SelfService.IntegrationTests;

public class ApiWebApplicationFactory : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureServices(services =>
        {
            // Remove production DbContext
            var descriptor = services.SingleOrDefault(
                d => d.ServiceType == typeof(DbContextOptions<SelfServiceDbContext>));
            if (descriptor != null)
                services.Remove(descriptor);

            // Add test database (in-memory or test SQL Server)
            services.AddDbContext<SelfServiceDbContext>(options =>
            {
                options.UseInMemoryDatabase("TestDb");
                // OR use test SQL Server connection string
            });

            // Override configuration
            builder.ConfigureAppConfiguration((context, config) =>
            {
                config.AddInMemoryCollection(new Dictionary<string, string>
                {
                    ["Jwt:SecretKey"] = "TestSecretKeyForJWT_MustBe256BitsOrMore_ThisIsForTesting!",
                    ["Jwt:ExpirationMinutes"] = "60"
                });
            });
        });
    }
}
```

**Example: Login Endpoint Test**
```csharp
namespace SelfService.IntegrationTests.Controllers;

public class SecurityControllerTests : IClassFixture<ApiWebApplicationFactory>
{
    private readonly HttpClient _client;
    private readonly ApiWebApplicationFactory _factory;

    public SecurityControllerTests(ApiWebApplicationFactory factory)
    {
        _factory = factory;
        _client = factory.CreateClient();
    }

    [Fact]
    public async Task Login_WithValidCredentials_ShouldReturn200AndToken()
    {
        // Arrange
        var request = new LoginRequest
        {
            User = "testuser@example.com",
            Password = "password123",
            Instance = "BDG-QA",
            BaseAddress = "https://api.test.com"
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
    }

    [Fact]
    public async Task Login_WithInvalidCredentials_ShouldReturn401()
    {
        // Arrange
        var request = new LoginRequest
        {
            User = "invalid@example.com",
            Password = "wrongpassword",
            Instance = "BDG-QA",
            BaseAddress = "https://api.test.com"
        };

        // Act
        var response = await _client.PostAsJsonAsync("/api/SecurityExternalApp/Login", request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Unauthorized);

        var content = await response.Content.ReadFromJsonAsync<ErrorResponse>();
        content.Should().NotBeNull();
        content!.Error.Should().BeTrue();
        content.Message.Should().NotBeNullOrEmpty();
    }

    [Fact]
    public async Task Login_WithMissingFields_ShouldReturn400()
    {
        // Arrange
        var request = new LoginRequest
        {
            User = "",  // Missing
            Password = "password",
            Instance = "BDG-QA",
            BaseAddress = "https://api.test.com"
        };

        // Act
        var response = await _client.PostAsJsonAsync("/api/SecurityExternalApp/Login", request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
    }

    [Fact]
    public async Task ValidateToken_WithValidToken_ShouldReturn200AndNewToken()
    {
        // Arrange - First login to get a token
        var loginRequest = new LoginRequest
        {
            User = "testuser@example.com",
            Password = "password123",
            Instance = "BDG-QA",
            BaseAddress = "https://api.test.com"
        };

        var loginResponse = await _client.PostAsJsonAsync("/api/SecurityExternalApp/Login", loginRequest);
        var loginContent = await loginResponse.Content.ReadFromJsonAsync<LoginResponse>();
        var token = loginContent!.Data.Token;

        // Add token to header
        _client.DefaultRequestHeaders.Add("token", token);

        // Act
        var response = await _client.PostAsync("/api/SecurityExternalApp/validateToken", null);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.OK);

        var content = await response.Content.ReadFromJsonAsync<TokenValidationResponse>();
        content.Should().NotBeNull();
        content!.Error.Should().BeFalse();
        content.Data.Token.Should().NotBeNullOrEmpty();
        content.Data.Token.Should().NotBe(token); // New token should be different
    }
}
```

### Repository Integration Tests

**Example: UserRepository Test**
```csharp
namespace SelfService.IntegrationTests.Repositories;

public class UserRepositoryTests : IClassFixture<DatabaseFixture>
{
    private readonly DatabaseFixture _fixture;
    private readonly UserRepository _sut;

    public UserRepositoryTests(DatabaseFixture fixture)
    {
        _fixture = fixture;
        _sut = new UserRepository(_fixture.Context);
    }

    [Fact]
    public async Task GetUserAuthenticationDataAsync_WithValidUser_ShouldReturnUser()
    {
        // Arrange
        var userName = "testuser@example.com";
        var application = "SelfService";

        // Act
        var result = await _sut.GetUserAuthenticationDataAsync(userName, application);

        // Assert
        result.Should().NotBeNull();
        result!.UserName.Should().Be(userName);
        result.EncryptedPassword.Should().NotBeNullOrEmpty();
    }

    [Fact]
    public async Task GetUserAuthenticationDataAsync_WithInvalidUser_ShouldReturnNull()
    {
        // Arrange
        var userName = "nonexistent@example.com";
        var application = "SelfService";

        // Act
        var result = await _sut.GetUserAuthenticationDataAsync(userName, application);

        // Assert
        result.Should().BeNull();
    }
}

// Database Fixture for integration tests
public class DatabaseFixture : IDisposable
{
    public SelfServiceDbContext Context { get; }

    public DatabaseFixture()
    {
        var options = new DbContextOptionsBuilder<SelfServiceDbContext>()
            .UseSqlServer("Server=localhost;Database=Sigma7_Test;...") // Test DB
            .Options;

        Context = new SelfServiceDbContext(options);
        Context.Database.EnsureCreated();
    }

    public void Dispose()
    {
        Context.Database.EnsureDeleted();
        Context.Dispose();
    }
}
```

---

## API Testing

### Manual Testing with Swagger
1. Run the application: `dotnet run --environment Development`
2. Navigate to: `https://localhost:7054/swagger`
3. Test endpoints manually with Swagger UI

### Postman Collection
Create a Postman collection for common scenarios:

**Collection: SelfService-S7-API**

**Request 1: Get Base Address**
```http
POST https://api.sigma7.com/instance/general/baseaddress
Content-Type: application/json

{
  "instance": "BDG-QA"
}
```

**Request 2: Login**
```http
POST {{baseAddress}}/api/SecurityExternalApp/Login
Content-Type: application/json

{
  "baseAddress": "{{baseAddress}}",
  "instance": "BDG-QA",
  "user": "usuario@example.com",
  "password": "password123"
}
```

**Request 3: Validate Token**
```http
POST {{baseAddress}}/api/SecurityExternalApp/validateToken
Content-Type: application/json
token: {{jwt_token}}
```

---

## Test Organization

### Project Structure
```
tests/
├── SelfService.UnitTests/
│   ├── Domain/
│   │   ├── Entities/
│   │   │   ├── UserTests.cs
│   │   │   └── UserTokenTests.cs
│   │   └── ValueObjects/
│   │       └── EmailTests.cs
│   ├── Application/
│   │   └── UseCases/
│   │       └── LoginUseCaseTests.cs
│   └── SelfService.UnitTests.csproj
│
└── SelfService.IntegrationTests/
    ├── Controllers/
    │   └── SecurityControllerTests.cs
    ├── Repositories/
    │   └── UserRepositoryTests.cs
    ├── Fixtures/
    │   ├── ApiWebApplicationFactory.cs
    │   └── DatabaseFixture.cs
    └── SelfService.IntegrationTests.csproj
```

### Naming Conventions
- **Test Class**: `[ClassName]Tests`
- **Test Method**: `[MethodName]_[Scenario]_[ExpectedResult]`
- **Examples**:
  - `Create_WithValidData_ShouldReturnUser`
  - `ValidatePassword_WithIncorrectPassword_ShouldReturnFalse`
  - `Login_WithInvalidCredentials_ShouldReturn401`

---

## Common Test Patterns

### AAA Pattern (Arrange-Act-Assert)
```csharp
[Fact]
public void Method_Scenario_ExpectedResult()
{
    // Arrange: Set up test data and dependencies
    var input = "test data";
    var expected = "expected result";

    // Act: Execute the method under test
    var actual = _sut.Method(input);

    // Assert: Verify the result
    actual.Should().Be(expected);
}
```

### Theory with InlineData
```csharp
[Theory]
[InlineData("valid@email.com", true)]
[InlineData("invalid", false)]
[InlineData("", false)]
public void Validate_Email_ReturnsExpectedResult(string email, bool expected)
{
    // Act
    var result = EmailValidator.Validate(email);

    // Assert
    result.Should().Be(expected);
}
```

### Mocking with Moq
```csharp
[Fact]
public async Task Method_CallsDependency()
{
    // Arrange
    var mockDependency = new Mock<IDependency>();
    mockDependency.Setup(x => x.MethodAsync(It.IsAny<string>()))
        .ReturnsAsync("mocked result");

    var sut = new ClassUnderTest(mockDependency.Object);

    // Act
    var result = await sut.MethodAsync("input");

    // Assert
    mockDependency.Verify(x => x.MethodAsync("input"), Times.Once);
    result.Should().Be("mocked result");
}
```

---

## Test Execution

### Run All Tests
```bash
dotnet test
```

### Run Specific Project
```bash
dotnet test tests/SelfService.UnitTests
dotnet test tests/SelfService.IntegrationTests
```

### Run with Coverage
```bash
dotnet test /p:CollectCoverage=true /p:CoverageReportsDirectory=./coverage
```

### Run in Watch Mode
```bash
dotnet watch test --project tests/SelfService.UnitTests
```

---

## Verification Checklist

Before committing:
- [ ] Critical endpoints have integration tests
- [ ] Complex domain logic has unit tests
- [ ] All tests pass locally
- [ ] Test names follow naming convention
- [ ] Tests use AAA pattern
- [ ] No hardcoded values (use constants or configuration)
- [ ] Tests are independent (no shared state)
- [ ] Mocks verify behavior, not just return values

---

**Last Updated**: 2026-03-13
**Related**: `constitution.md`, `architecture.md`, `api-contracts.md`
