# ASP.NET Core Web API
## AKSiQ Interview Prep — Mirza will ask this (his core expertise)

---

## ONE-LINER DEFINITIONS

| Term | Definition |
|------|-----------|
| **Kestrel** | The built-in, cross-platform web server that ASP.NET Core runs on |
| **Model Binding** | Automatically maps HTTP request data (JSON body, query string, URL) to C# parameters |
| **Action Filter** | Code that runs before/after a controller action — for logging, validation, etc. |
| **[ApiController]** | An attribute that enables auto model validation and auto 400 responses |
| **Content Negotiation** | Server returns JSON or XML based on what the client asks for (Accept header) |
| **Minimal APIs** | A lightweight way to define endpoints without controllers — good for small services |
| **FluentValidation** | A library for writing complex validation rules in a clean, readable way |
| **Options Pattern** | Strongly-typed access to appsettings.json configuration values |

---

## Q1: How does the ASP.NET Core request pipeline work?

```
Client sends HTTP request
    ↓
Kestrel (web server) receives it
    ↓
Middleware pipeline processes it (logging → auth → CORS → routing)
    ↓
Routing matches URL to controller/action
    ↓
Model Binding maps request data to action parameters
    ↓
Action Filters run (validation, logging)
    ↓
Controller Action executes
    ↓
Result (JSON/XML) flows back through middleware
    ↓
Response sent to client
```

---

## Q2: Explain Controllers and Routing

```csharp
[ApiController]                    // Enables auto model validation, auto 400 responses
[Route("api/[controller]")]        // URL: /api/orders
public class OrdersController : ControllerBase
{
    private readonly IOrderService _orderService;

    public OrdersController(IOrderService orderService)
        => _orderService = orderService;

    // GET /api/orders
    [HttpGet]
    public async Task<ActionResult<List<OrderDto>>> GetAll()
    {
        var orders = await _orderService.GetAllAsync();
        return Ok(orders);
    }

    // GET /api/orders/5
    [HttpGet("{id}")]
    public async Task<ActionResult<OrderDto>> GetById(int id)
    {
        var order = await _orderService.GetByIdAsync(id);
        if (order is null) return NotFound();
        return Ok(order);
    }

    // POST /api/orders
    [HttpPost]
    public async Task<ActionResult<OrderDto>> Create([FromBody] CreateOrderRequest request)
    {
        var order = await _orderService.CreateAsync(request);
        return CreatedAtAction(nameof(GetById), new { id = order.Id }, order);
    }

    // PUT /api/orders/5
    [HttpPut("{id}")]
    public async Task<IActionResult> Update(int id, [FromBody] UpdateOrderRequest request)
    {
        await _orderService.UpdateAsync(id, request);
        return NoContent(); // 204
    }

    // DELETE /api/orders/5
    [HttpDelete("{id}")]
    public async Task<IActionResult> Delete(int id)
    {
        await _orderService.DeleteAsync(id);
        return NoContent();
    }
}
```

### HTTP Status Codes You Must Know

| Code | Meaning | When to Return |
|------|---------|---------------|
| 200 OK | Success | GET requests, successful operations |
| 201 Created | Resource created | POST — include Location header |
| 204 No Content | Success, no body | PUT, DELETE |
| 400 Bad Request | Client sent invalid data | Validation failures |
| 401 Unauthorized | Not authenticated | Missing or invalid token |
| 403 Forbidden | Authenticated but not allowed | User lacks permission |
| 404 Not Found | Resource doesn't exist | GET with invalid ID |
| 409 Conflict | Duplicate or state conflict | Duplicate email, race condition |
| 500 Internal Server Error | Server crashed | Unhandled exception |

---

## Q3: What is Model Binding and Validation?

**Model Binding:** Automatically maps HTTP request data to C# parameters.

```csharp
// [FromBody]  — JSON body (POST/PUT)
// [FromQuery] — URL query string (?page=1&size=10)
// [FromRoute] — URL path (/api/orders/{id})
// [FromHeader] — HTTP header

[HttpGet]
public async Task<IActionResult> Search(
    [FromQuery] string keyword,         // /api/orders?keyword=laptop
    [FromQuery] int page = 1,           // /api/orders?page=2
    [FromQuery] int pageSize = 10)      // /api/orders?pageSize=20
{
    var results = await _service.SearchAsync(keyword, page, pageSize);
    return Ok(results);
}
```

### Validation with Data Annotations

```csharp
public class CreateOrderRequest
{
    [Required(ErrorMessage = "Customer name is required")]
    [StringLength(100, MinimumLength = 2)]
    public string CustomerName { get; set; }

    [Required]
    [EmailAddress]
    public string Email { get; set; }

    [Range(0.01, 999999.99)]
    public decimal Total { get; set; }

    [MinLength(1, ErrorMessage = "At least one item required")]
    public List<OrderItemDto> Items { get; set; }
}
```

With `[ApiController]`, invalid models automatically return 400 — no manual checking needed.

### FluentValidation (Better for complex rules)

```csharp
public class CreateOrderValidator : AbstractValidator<CreateOrderRequest>
{
    public CreateOrderValidator()
    {
        RuleFor(x => x.CustomerName)
            .NotEmpty().WithMessage("Customer name is required")
            .MaximumLength(100);

        RuleFor(x => x.Email)
            .NotEmpty()
            .EmailAddress();

        RuleFor(x => x.Total)
            .GreaterThan(0).WithMessage("Total must be positive");

        RuleFor(x => x.Items)
            .NotEmpty().WithMessage("Order must have at least one item");
    }
}
```

---

## Q4: What are Action Filters?

**What:** Code that runs BEFORE or AFTER a controller action — like middleware but for specific actions.

```csharp
// Custom filter: Log every request
public class LogActionFilter : IAsyncActionFilter
{
    private readonly ILogger<LogActionFilter> _logger;

    public LogActionFilter(ILogger<LogActionFilter> logger) => _logger = logger;

    public async Task OnActionExecutionAsync(
        ActionExecutingContext context,
        ActionExecutionDelegate next)
    {
        _logger.LogInformation("Executing: {Action}", context.ActionDescriptor.DisplayName);

        var result = await next(); // Execute the action

        _logger.LogInformation("Executed: {Action}, Status: {Status}",
            context.ActionDescriptor.DisplayName,
            result.Exception != null ? "Failed" : "Success");
    }
}

// Apply globally
builder.Services.AddControllers(options =>
{
    options.Filters.Add<LogActionFilter>();
});

// Or apply to specific controller/action
[ServiceFilter(typeof(LogActionFilter))]
public class OrdersController : ControllerBase { }
```

### Filter Types (Execution Order)

```
1. Authorization Filters  → Check if user is allowed
2. Resource Filters        → Caching, short-circuiting
3. Action Filters          → Before/after action execution
4. Exception Filters       → Handle unhandled exceptions
5. Result Filters          → Before/after result execution
```

---

## Q5: Global Error Handling

**Never let raw exceptions leak to client.**

```csharp
// Approach 1: Exception Handling Middleware (Recommended)
app.UseExceptionHandler(errorApp =>
{
    errorApp.Run(async context =>
    {
        context.Response.StatusCode = 500;
        context.Response.ContentType = "application/json";

        var error = context.Features.Get<IExceptionHandlerFeature>();
        if (error != null)
        {
            var response = new
            {
                StatusCode = 500,
                Message = "An internal error occurred",
                // NEVER expose error.Error.Message in production!
            };
            await context.Response.WriteAsJsonAsync(response);
        }
    });
});

// Approach 2: Custom Exception Middleware
public class GlobalExceptionMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<GlobalExceptionMiddleware> _logger;

    public GlobalExceptionMiddleware(RequestDelegate next, ILogger<GlobalExceptionMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (NotFoundException ex)
        {
            context.Response.StatusCode = 404;
            await context.Response.WriteAsJsonAsync(new { Message = ex.Message });
        }
        catch (ValidationException ex)
        {
            context.Response.StatusCode = 400;
            await context.Response.WriteAsJsonAsync(new { Message = ex.Message, Errors = ex.Errors });
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Unhandled exception");
            context.Response.StatusCode = 500;
            await context.Response.WriteAsJsonAsync(new { Message = "Something went wrong" });
        }
    }
}
```

---

## Q6: What is Content Negotiation?

**What:** The server returns data in the format the client asks for (JSON, XML, etc.).

```
Client sends:  Accept: application/json  → Server returns JSON
Client sends:  Accept: application/xml   → Server returns XML
```

```csharp
builder.Services.AddControllers()
    .AddJsonOptions(options =>
    {
        options.JsonSerializerOptions.PropertyNamingPolicy = JsonNamingPolicy.CamelCase;
        options.JsonSerializerOptions.DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull;
    })
    .AddXmlSerializerFormatters(); // Enable XML if needed
```

---

## Q7: What is the Options Pattern?

**What:** Strongly-typed access to configuration (appsettings.json).

```json
// appsettings.json
{
  "EmailSettings": {
    "SmtpServer": "smtp.gmail.com",
    "Port": 587,
    "SenderEmail": "noreply@aksiq.com"
  }
}
```

```csharp
// Strongly-typed class
public class EmailSettings
{
    public string SmtpServer { get; set; }
    public int Port { get; set; }
    public string SenderEmail { get; set; }
}

// Register in Program.cs
builder.Services.Configure<EmailSettings>(
    builder.Configuration.GetSection("EmailSettings"));

// Inject and use
public class EmailService
{
    private readonly EmailSettings _settings;
    public EmailService(IOptions<EmailSettings> options)
    {
        _settings = options.Value;
    }
}
```

---

## Q8: What is ASP.NET Core Identity?

**What:** Built-in system for user management — registration, login, passwords, roles, claims.

```csharp
// Program.cs setup
builder.Services.AddIdentity<ApplicationUser, IdentityRole>(options =>
{
    options.Password.RequireDigit = true;
    options.Password.RequiredLength = 8;
    options.Lockout.MaxFailedAccessAttempts = 5;
    options.Lockout.DefaultLockoutTimeSpan = TimeSpan.FromMinutes(15);
})
.AddEntityFrameworkStores<AppDbContext>()
.AddDefaultTokenProviders();
```

### Identity in Controller — Pure Example

```csharp
[ApiController]
[Route("api/[controller]")]
public class AuthController : ControllerBase
{
    private readonly UserManager<ApplicationUser> _userManager;
    private readonly SignInManager<ApplicationUser> _signInManager;

    public AuthController(UserManager<ApplicationUser> userManager,
                          SignInManager<ApplicationUser> signInManager)
    {
        _userManager = userManager;
        _signInManager = signInManager;
    }

    // Register
    [HttpPost("register")]
    public async Task<IActionResult> Register([FromBody] RegisterRequest req)
    {
        var user = new ApplicationUser { UserName = req.Email, Email = req.Email };
        var result = await _userManager.CreateAsync(user, req.Password);

        if (!result.Succeeded) return BadRequest(result.Errors);

        await _userManager.AddToRoleAsync(user, "User");
        return Ok("Registered");
    }

    // Login
    [HttpPost("login")]
    public async Task<IActionResult> Login([FromBody] LoginRequest req)
    {
        var result = await _signInManager.PasswordSignInAsync(
            req.Email, req.Password, isPersistent: false, lockoutOnFailure: true);

        if (result.IsLockedOut) return StatusCode(423, "Account locked");
        if (!result.Succeeded) return Unauthorized("Invalid credentials");

        return Ok("Logged in");
    }

    // Logout
    [HttpPost("logout")]
    public async Task<IActionResult> Logout()
    {
        await _signInManager.SignOutAsync();
        return Ok("Logged out");
    }

    // Protected — any logged-in user
    [Authorize]
    [HttpGet("profile")]
    public async Task<IActionResult> Profile()
    {
        var user = await _userManager.GetUserAsync(User);
        return Ok(new { user.Email, Roles = await _userManager.GetRolesAsync(user) });
    }

    // Protected — admin only
    [Authorize(Roles = "Admin")]
    [HttpDelete("users/{id}")]
    public async Task<IActionResult> Delete(string id)
    {
        var user = await _userManager.FindByIdAsync(id);
        if (user == null) return NotFound();
        await _userManager.DeleteAsync(user);
        return NoContent();
    }
}
```

| Class | What it does |
|-------|-------------|
| `UserManager<T>` | Create, find, delete users + manage roles |
| `SignInManager<T>` | Login (cookie-based), logout, password check |
| `[Authorize]` | Must be logged in |
| `[Authorize(Roles = "Admin")]` | Must have Admin role |

**Your answer:** "At CodeForce, we used ASP.NET Identity for user management with JWT tokens for API authentication. The identity service was a separate microservice handling registration, login, and role-based access."

---

## Q9: Minimal APIs vs Controller-based APIs

```csharp
// Minimal API (new in .NET 6+) — less boilerplate
var app = builder.Build();

app.MapGet("/api/orders", async (IOrderService service) =>
    Results.Ok(await service.GetAllAsync()));

app.MapGet("/api/orders/{id}", async (int id, IOrderService service) =>
{
    var order = await service.GetByIdAsync(id);
    return order is not null ? Results.Ok(order) : Results.NotFound();
});

app.MapPost("/api/orders", async (CreateOrderRequest req, IOrderService service) =>
{
    var order = await service.CreateAsync(req);
    return Results.Created($"/api/orders/{order.Id}", order);
});
```

| Feature | Controllers | Minimal APIs |
|---------|------------|-------------|
| Boilerplate | More | Less |
| Filters | Full support | Limited |
| Model validation | Automatic with [ApiController] | Manual |
| Best for | Large apps, complex APIs | Small apps, microservices |

---

## Q10: How do you handle API Versioning?

```csharp
// Install: Asp.Versioning.Http

builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(1, 0);
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.ReportApiVersions = true;
    options.ApiVersionReader = ApiVersionReader.Combine(
        new UrlSegmentApiVersionReader(),
        new HeaderApiVersionReader("X-Api-Version")
    );
});

// URL versioning: /api/v1/orders and /api/v2/orders
[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("1.0")]
public class OrdersController : ControllerBase { }

[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("2.0")]
public class OrdersV2Controller : ControllerBase { }
```

---

## QUICK REVISION

| Concept | Remember |
|---------|---------|
| Pipeline | Kestrel → Middleware → Routing → Model Binding → Filters → Action → Response |
| [ApiController] | Auto validation, auto 400, auto model binding |
| Model Binding | FromBody (JSON), FromQuery (?key=val), FromRoute ({id}), FromHeader |
| Filters | Auth → Resource → Action → Exception → Result |
| Error handling | Global middleware catches all, return proper status codes, never expose internal errors |
| Versioning | URL segment (/v1/) or header (X-Api-Version) |
