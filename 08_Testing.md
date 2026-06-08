# Testing — Unit, Integration & TDD
## AKSiQ Interview Prep — JD: "Write unit, integration tests"

---

## Q1: Testing Pyramid

```
         /  E2E Tests  \        ← Few, slow, expensive (Selenium, Playwright)
        / Integration    \      ← Some, medium speed (test with DB, APIs)
       /   Unit Tests      \    ← Many, fast, cheap (test one function)
```

| Type | What It Tests | Speed | Tools |
|------|-------------|-------|-------|
| **Unit** | One method/class in isolation | Fast (ms) | xUnit, NUnit, Moq |
| **Integration** | Multiple components together (API + DB) | Medium (seconds) | WebApplicationFactory, TestContainers |
| **E2E** | Full user flow through the app | Slow (minutes) | Selenium, Playwright |

**Rule:** 70% unit, 20% integration, 10% E2E.

---

## Q2: Unit Testing with xUnit and Moq

### Arrange → Act → Assert (AAA Pattern)

```csharp
public class OrderServiceTests
{
    private readonly Mock<IOrderRepository> _mockRepo;
    private readonly Mock<IEmailService> _mockEmail;
    private readonly OrderService _service;

    public OrderServiceTests()
    {
        _mockRepo = new Mock<IOrderRepository>();
        _mockEmail = new Mock<IEmailService>();
        _service = new OrderService(_mockRepo.Object, _mockEmail.Object);
    }

    [Fact]
    public async Task GetOrder_ReturnsOrder_WhenExists()
    {
        // ARRANGE — set up test data and mocks
        var expectedOrder = new Order { Id = 1, OrderNumber = "ORD-001", Total = 99.99m };
        _mockRepo.Setup(r => r.GetByIdAsync(1)).ReturnsAsync(expectedOrder);

        // ACT — call the method being tested
        var result = await _service.GetOrderAsync(1);

        // ASSERT — verify the result
        Assert.NotNull(result);
        Assert.Equal("ORD-001", result.OrderNumber);
        Assert.Equal(99.99m, result.Total);
    }

    [Fact]
    public async Task GetOrder_ReturnsNull_WhenNotFound()
    {
        // Arrange
        _mockRepo.Setup(r => r.GetByIdAsync(999)).ReturnsAsync((Order)null);

        // Act
        var result = await _service.GetOrderAsync(999);

        // Assert
        Assert.Null(result);
    }

    [Fact]
    public async Task CreateOrder_SendsEmail_WhenSuccessful()
    {
        // Arrange
        var request = new CreateOrderRequest { CustomerName = "Adnan", Total = 150m };
        _mockRepo.Setup(r => r.AddAsync(It.IsAny<Order>()))
            .ReturnsAsync(new Order { Id = 1, OrderNumber = "ORD-001" });

        // Act
        var result = await _service.CreateOrderAsync(request);

        // Assert — verify email was sent
        _mockEmail.Verify(e => e.SendConfirmationAsync(It.IsAny<Order>()), Times.Once);
    }

    [Theory]
    [InlineData(0)]
    [InlineData(-1)]
    [InlineData(-100)]
    public async Task CreateOrder_ThrowsException_WhenTotalIsInvalid(decimal invalidTotal)
    {
        // Arrange
        var request = new CreateOrderRequest { Total = invalidTotal };

        // Act & Assert
        await Assert.ThrowsAsync<ArgumentException>(
            () => _service.CreateOrderAsync(request));
    }
}
```

### Key xUnit Attributes

| Attribute | What It Does |
|-----------|-------------|
| `[Fact]` | A test with no parameters |
| `[Theory]` | A parameterized test — runs multiple times with different data |
| `[InlineData]` | Provides data for a Theory |
| `[ClassData]` | Provides data from a class |

---

## Q3: Mocking with Moq — Common Patterns

```csharp
// Setup a method to return a value
_mockRepo.Setup(r => r.GetByIdAsync(1)).ReturnsAsync(new Order { Id = 1 });

// Setup with any parameter
_mockRepo.Setup(r => r.GetByIdAsync(It.IsAny<int>())).ReturnsAsync(new Order());

// Setup to throw an exception
_mockRepo.Setup(r => r.GetByIdAsync(-1)).ThrowsAsync(new ArgumentException("Invalid ID"));

// Verify a method was called
_mockEmail.Verify(e => e.SendAsync(It.IsAny<string>(), It.IsAny<string>()), Times.Once);

// Verify method was NEVER called
_mockEmail.Verify(e => e.SendAsync(It.IsAny<string>(), It.IsAny<string>()), Times.Never);

// Callback — capture what was passed to a mock
Order capturedOrder = null;
_mockRepo.Setup(r => r.AddAsync(It.IsAny<Order>()))
    .Callback<Order>(o => capturedOrder = o)
    .ReturnsAsync(new Order { Id = 1 });

// After calling the service, check what was saved
Assert.Equal("Adnan", capturedOrder.CustomerName);
```

---

## Q4: Integration Testing with WebApplicationFactory

**What:** Tests your actual API endpoints with a real HTTP client — but uses a test database.

```csharp
public class OrdersApiTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;

    public OrdersApiTests(WebApplicationFactory<Program> factory)
    {
        _client = factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                // Replace real DB with in-memory DB for testing
                var descriptor = services.SingleOrDefault(
                    d => d.ServiceType == typeof(DbContextOptions<AppDbContext>));
                if (descriptor != null) services.Remove(descriptor);

                services.AddDbContext<AppDbContext>(options =>
                    options.UseInMemoryDatabase("TestDb"));
            });
        }).CreateClient();
    }

    [Fact]
    public async Task GetOrders_ReturnsOk()
    {
        // Act
        var response = await _client.GetAsync("/api/orders");

        // Assert
        response.EnsureSuccessStatusCode(); // 200 OK
        var content = await response.Content.ReadAsStringAsync();
        var orders = JsonSerializer.Deserialize<List<OrderDto>>(content);
        Assert.NotNull(orders);
    }

    [Fact]
    public async Task CreateOrder_Returns201()
    {
        // Arrange
        var request = new { CustomerName = "Adnan", Total = 99.99 };
        var json = new StringContent(
            JsonSerializer.Serialize(request), Encoding.UTF8, "application/json");

        // Act
        var response = await _client.PostAsync("/api/orders", json);

        // Assert
        Assert.Equal(HttpStatusCode.Created, response.StatusCode);
    }

    [Fact]
    public async Task CreateOrder_Returns400_WhenInvalid()
    {
        // Arrange — missing required fields
        var request = new { Total = -1 };
        var json = new StringContent(
            JsonSerializer.Serialize(request), Encoding.UTF8, "application/json");

        // Act
        var response = await _client.PostAsync("/api/orders", json);

        // Assert
        Assert.Equal(HttpStatusCode.BadRequest, response.StatusCode);
    }
}
```

---

## Q5: What Makes a Good Unit Test?

| Principle | Meaning |
|-----------|---------|
| **Fast** | Runs in milliseconds — no database, no network |
| **Isolated** | Tests ONE thing. Failure points to exactly one problem. |
| **Repeatable** | Same result every time. No dependency on time, date, or external state. |
| **Self-validating** | Pass or fail — no manual inspection needed. |
| **Timely** | Written close to the code. Ideally before or during development. |

### Test Naming Convention

```csharp
// Pattern: MethodName_ExpectedResult_WhenCondition
[Fact]
public async Task GetOrderById_ReturnsOrder_WhenOrderExists() { }

[Fact]
public async Task GetOrderById_ReturnsNull_WhenOrderDoesNotExist() { }

[Fact]
public async Task CreateOrder_ThrowsException_WhenTotalIsNegative() { }
```

---

## Q6: Code Coverage

**What:** Percentage of code that is executed by tests.

| Coverage | Meaning |
|----------|---------|
| 80%+ | Good — industry standard target |
| 100% | Overkill — diminishing returns, tests become brittle |
| < 50% | Not enough — critical paths untested |

**What to test:**
- Business logic (calculations, rules, validations)
- Edge cases (null, empty, negative, boundary values)
- Error handling paths

**What NOT to test:**
- Framework code (ASP.NET internals)
- Simple getters/setters
- Third-party libraries

---

## Q7: TDD (Test-Driven Development)

```
1. RED    — Write a failing test first
2. GREEN  — Write minimum code to make it pass
3. REFACTOR — Clean up the code while keeping tests green
```

```csharp
// Step 1: RED — Write test that fails
[Fact]
public void CalculateDiscount_Returns10Percent_ForPremiumCustomer()
{
    var service = new DiscountService();
    var result = service.Calculate("Premium", 100m);
    Assert.Equal(10m, result); // Fails — method doesn't exist yet
}

// Step 2: GREEN — Write simplest code to pass
public decimal Calculate(string type, decimal amount)
{
    if (type == "Premium") return amount * 0.10m;
    return 0;
}

// Step 3: REFACTOR — Improve without breaking test
```

---

## QUICK REVISION

| Concept | Remember |
|---------|---------|
| AAA Pattern | Arrange (setup) → Act (call method) → Assert (verify) |
| [Fact] | Test with no parameters |
| [Theory] + [InlineData] | Same test, different inputs |
| Moq Setup | `_mock.Setup(x => x.Method()).ReturnsAsync(value)` |
| Moq Verify | `_mock.Verify(x => x.Method(), Times.Once)` |
| Integration test | WebApplicationFactory + in-memory database |
| Coverage target | 80% — focus on business logic and edge cases |
| TDD cycle | Red → Green → Refactor |
