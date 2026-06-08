# ASP.NET Web API — CRUD & Public API Sample Code
## AKSiQ Interview Prep — Ready-to-run code samples for interviews & practice

---

## SAMPLE 1: SIMPLE CRUD WEB API — Controller Only (No Service Layer)

> Simplest controller-based CRUD — controller talks to DbContext directly. Good for quick demos & small apps.

### Step 1: Create the project

```bash
dotnet new webapi -n CrudDemo
cd CrudDemo
```

### Step 2: The Model

```csharp
// Models/Product.cs
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int Stock { get; set; }
}
```

### Step 3: DbContext

```csharp
// Data/AppDbContext.cs
using Microsoft.EntityFrameworkCore;

public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }
    public DbSet<Product> Products => Set<Product>();
}
```

### Step 4: Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddDbContext<AppDbContext>(opt =>
    opt.UseInMemoryDatabase("ProductsDb"));  // swap with UseSqlServer() for real DB
builder.Services.AddSwaggerGen();

var app = builder.Build();

app.UseSwagger();
app.UseSwaggerUI();
app.MapControllers();
app.Run();
```

### Step 5: The Controller (all CRUD in one file)

```csharp
// Controllers/ProductsController.cs
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;

[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly AppDbContext _db;

    public ProductsController(AppDbContext db) => _db = db;

    // ── GET ALL ──
    [HttpGet]
    public async Task<IActionResult> GetAll()
        => Ok(await _db.Products.ToListAsync());

    // ── GET BY ID ──
    [HttpGet("{id}")]
    public async Task<IActionResult> GetById(int id)
    {
        var product = await _db.Products.FindAsync(id);
        return product is null ? NotFound() : Ok(product);
    }

    // ── CREATE ──
    [HttpPost]
    public async Task<IActionResult> Create(Product product)
    {
        _db.Products.Add(product);
        await _db.SaveChangesAsync();
        return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
    }

    // ── UPDATE ──
    [HttpPut("{id}")]
    public async Task<IActionResult> Update(int id, Product input)
    {
        var product = await _db.Products.FindAsync(id);
        if (product is null) return NotFound();

        product.Name = input.Name;
        product.Price = input.Price;
        product.Stock = input.Stock;
        await _db.SaveChangesAsync();

        return Ok(product);
    }

    // ── DELETE ──
    [HttpDelete("{id}")]
    public async Task<IActionResult> Delete(int id)
    {
        var product = await _db.Products.FindAsync(id);
        if (product is null) return NotFound();

        _db.Products.Remove(product);
        await _db.SaveChangesAsync();
        return NoContent();
    }
}
```

### Test with curl / Swagger

```bash
# Create
curl -X POST https://localhost:5001/api/products \
  -H "Content-Type: application/json" \
  -d '{"name":"Laptop","price":999.99,"stock":10}'

# Get all
curl https://localhost:5001/api/products

# Update
curl -X PUT https://localhost:5001/api/products/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Laptop Pro","price":1299.99,"stock":8}'

# Delete
curl -X DELETE https://localhost:5001/api/products/1
```

---

## SAMPLE 2: SAME CRUD BUT WITH CONTROLLER + SERVICE LAYER

> This is the "proper" pattern they'll expect in interviews — separation of concerns

### Project Structure

```
CrudDemo/
├── Controllers/
│   └── ProductsController.cs
├── Models/
│   └── Product.cs
├── DTOs/
│   ├── CreateProductDto.cs
│   └── UpdateProductDto.cs
├── Services/
│   ├── IProductService.cs
│   └── ProductService.cs
├── Data/
│   └── AppDbContext.cs
└── Program.cs
```

### DTOs

```csharp
// DTOs/CreateProductDto.cs
public class CreateProductDto
{
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int Stock { get; set; }
}

// DTOs/UpdateProductDto.cs
public class UpdateProductDto
{
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int Stock { get; set; }
}
```

### Service Interface + Implementation

```csharp
// Services/IProductService.cs
public interface IProductService
{
    Task<List<Product>> GetAllAsync();
    Task<Product?> GetByIdAsync(int id);
    Task<Product> CreateAsync(CreateProductDto dto);
    Task<Product?> UpdateAsync(int id, UpdateProductDto dto);
    Task<bool> DeleteAsync(int id);
}

// Services/ProductService.cs
public class ProductService : IProductService
{
    private readonly AppDbContext _db;

    public ProductService(AppDbContext db) => _db = db;

    public async Task<List<Product>> GetAllAsync()
        => await _db.Products.ToListAsync();

    public async Task<Product?> GetByIdAsync(int id)
        => await _db.Products.FindAsync(id);

    public async Task<Product> CreateAsync(CreateProductDto dto)
    {
        var product = new Product
        {
            Name = dto.Name,
            Price = dto.Price,
            Stock = dto.Stock
        };
        _db.Products.Add(product);
        await _db.SaveChangesAsync();
        return product;
    }

    public async Task<Product?> UpdateAsync(int id, UpdateProductDto dto)
    {
        var product = await _db.Products.FindAsync(id);
        if (product is null) return null;

        product.Name = dto.Name;
        product.Price = dto.Price;
        product.Stock = dto.Stock;
        await _db.SaveChangesAsync();
        return product;
    }

    public async Task<bool> DeleteAsync(int id)
    {
        var product = await _db.Products.FindAsync(id);
        if (product is null) return false;

        _db.Products.Remove(product);
        await _db.SaveChangesAsync();
        return true;
    }
}
```

### Controller

```csharp
// Controllers/ProductsController.cs
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IProductService _service;

    public ProductsController(IProductService service) => _service = service;

    [HttpGet]
    public async Task<IActionResult> GetAll()
        => Ok(await _service.GetAllAsync());

    [HttpGet("{id}")]
    public async Task<IActionResult> GetById(int id)
    {
        var product = await _service.GetByIdAsync(id);
        return product is null ? NotFound() : Ok(product);
    }

    [HttpPost]
    public async Task<IActionResult> Create(CreateProductDto dto)
    {
        var product = await _service.CreateAsync(dto);
        return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
    }

    [HttpPut("{id}")]
    public async Task<IActionResult> Update(int id, UpdateProductDto dto)
    {
        var product = await _service.UpdateAsync(id, dto);
        return product is null ? NotFound() : Ok(product);
    }

    [HttpDelete("{id}")]
    public async Task<IActionResult> Delete(int id)
    {
        var deleted = await _service.DeleteAsync(id);
        return deleted ? NoContent() : NotFound();
    }
}
```

### Program.cs (Controller version)

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddDbContext<AppDbContext>(opt =>
    opt.UseInMemoryDatabase("ProductsDb"));
builder.Services.AddScoped<IProductService, ProductService>();
builder.Services.AddSwaggerGen();

var app = builder.Build();

app.UseSwagger();
app.UseSwaggerUI();
app.MapControllers();
app.Run();
```

---

## SAMPLE 3: CONSUMING A PUBLIC API (HttpClient)

> Interview question: "How do you call an external API from your .NET app?"

### Using HttpClientFactory (the correct way)

```csharp
// Models/WeatherForecast.cs
public class WeatherResponse
{
    public double Latitude { get; set; }
    public double Longitude { get; set; }
    public CurrentWeather? Current { get; set; }
}

public class CurrentWeather
{
    public double Temperature { get; set; }
    public double Windspeed { get; set; }
}
```

### Typed HttpClient Service

```csharp
// Services/IWeatherService.cs
public interface IWeatherService
{
    Task<WeatherResponse?> GetCurrentWeatherAsync(double lat, double lon);
}

// Services/WeatherService.cs
public class WeatherService : IWeatherService
{
    private readonly HttpClient _httpClient;

    public WeatherService(HttpClient httpClient)
    {
        _httpClient = httpClient;
        _httpClient.BaseAddress = new Uri("https://api.open-meteo.com/");
    }

    public async Task<WeatherResponse?> GetCurrentWeatherAsync(double lat, double lon)
    {
        var response = await _httpClient.GetAsync(
            $"v1/forecast?latitude={lat}&longitude={lon}&current=temperature_2m,wind_speed_10m");

        response.EnsureSuccessStatusCode();

        return await response.Content.ReadFromJsonAsync<WeatherResponse>();
    }
}
```

### Register & Expose via Endpoint

```csharp
// Program.cs
builder.Services.AddHttpClient<IWeatherService, WeatherService>();

// Endpoint
app.MapGet("/api/weather/{lat}/{lon}", async (double lat, double lon, IWeatherService svc) =>
{
    var weather = await svc.GetCurrentWeatherAsync(lat, lon);
    return weather is not null ? Results.Ok(weather) : Results.Problem("API call failed");
});
```

### Test it

```bash
# Get weather for Islamabad
curl https://localhost:5001/api/weather/33.69/73.04
```

---

## SAMPLE 4: PUBLIC API WITH RETRY POLICY (Polly)

> Shows maturity — interviewers love seeing resilience patterns

```bash
dotnet add package Microsoft.Extensions.Http.Polly
```

```csharp
// Program.cs — register with retry policy
builder.Services.AddHttpClient<IWeatherService, WeatherService>()
    .AddTransientHttpErrorPolicy(p =>
        p.WaitAndRetryAsync(3, attempt => TimeSpan.FromSeconds(Math.Pow(2, attempt))));
```

**Interview explanation:** "I use `HttpClientFactory` with Polly for retry + circuit breaker. This avoids socket exhaustion and handles transient failures automatically."

---

## INTERVIEW QUICK-FIRE QUESTIONS

### Q: Why HttpClientFactory instead of `new HttpClient()`?

> `new HttpClient()` causes **socket exhaustion** — it doesn't release connections properly. `HttpClientFactory` manages the handler pool and recycles connections.

### Q: What's the difference between Minimal APIs and Controller-based APIs?

| Aspect | Minimal APIs | Controllers |
|--------|-------------|-------------|
| Boilerplate | Very low | More setup |
| Best for | Microservices, small APIs | Large enterprise apps |
| Filters | Endpoint filters | Action filters, full pipeline |
| Swagger | Works but less auto-doc | Full attribute support |
| Testability | Needs WebApplicationFactory | Standard DI + mocking |

### Q: How do you handle errors in API responses?

```csharp
// Global exception handler middleware
app.UseExceptionHandler(error =>
{
    error.Run(async context =>
    {
        context.Response.StatusCode = 500;
        context.Response.ContentType = "application/json";
        await context.Response.WriteAsJsonAsync(new
        {
            message = "An unexpected error occurred",
            traceId = context.TraceIdentifier
        });
    });
});
```

### Q: What status codes should each CRUD operation return?

| Operation | Success Code | Failure Code |
|-----------|-------------|-------------|
| GET all | 200 OK | - |
| GET by id | 200 OK | 404 Not Found |
| POST | 201 Created | 400 Bad Request |
| PUT | 200 OK | 404 Not Found |
| DELETE | 204 No Content | 404 Not Found |

---

## CHEAT SHEET: Showing in Interview Whiteboard

```
CRUD API Pattern:
  Controller → Service (interface) → Repository/DbContext → Database
                  ↑ registered via DI (AddScoped)

External API Pattern:
  Your API → HttpClientFactory → Typed Service → External API
                ↑ AddHttpClient<T>()    ↑ Polly retry
```
