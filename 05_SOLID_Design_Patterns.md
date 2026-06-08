# SOLID Principles & Design Patterns
## AKSiQ Interview Prep — JD requires: SOLID, Clean Architecture, Design Patterns

---

## ONE-LINER DEFINITIONS

| Term | Definition |
|------|-----------|
| **Single Responsibility** | One class should have only ONE reason to change (one job) |
| **Open/Closed** | Add new behavior by creating new classes — don't modify existing working code |
| **Liskov Substitution** | A child class must work anywhere the parent class works without breaking |
| **Interface Segregation** | Use small, focused interfaces — don't force classes to implement methods they don't need |
| **Dependency Inversion** | Depend on interfaces (abstractions), not on concrete classes |
| **Repository Pattern** | Hides data access behind an interface — your service never knows if it's SQL or Mongo |
| **Factory Pattern** | Creates objects without the caller knowing which exact class is created |
| **Strategy Pattern** | Swap algorithms at runtime by injecting different implementations |
| **Observer Pattern** | When something happens, automatically notify all interested subscribers |
| **Decorator Pattern** | Wrap a class to add behavior (like caching) without changing the original |
| **Mediator (MediatR)** | Classes don't call each other directly — they send messages through a middleman |
| **Clean Architecture** | Layers: Domain → Application → Infrastructure → API (inner never depends on outer) |

---

# SOLID PRINCIPLES

## S — Single Responsibility Principle

**Rule:** One class = one reason to change = one job.

```csharp
// BAD: OrderService does everything
public class OrderService
{
    public void CreateOrder(Order order) { /* save to DB */ }
    public void SendEmail(Order order) { /* send confirmation email */ }
    public byte[] GeneratePdf(Order order) { /* generate invoice PDF */ }
    public void LogActivity(Order order) { /* log to file */ }
}

// GOOD: Each class has ONE job
public class OrderService
{
    public async Task CreateOrder(Order order) { /* only order logic */ }
}

public class EmailService
{
    public async Task SendConfirmation(Order order) { /* only email */ }
}

public class InvoiceService
{
    public byte[] GeneratePdf(Order order) { /* only PDF */ }
}
```

**Why it matters:** If email logic changes, you only touch EmailService. OrderService stays untouched.

---

## O — Open/Closed Principle

**Rule:** Open for EXTENSION, closed for MODIFICATION. Add new behavior without changing existing code.

```csharp
// BAD: Must modify this method every time a new payment type is added
public decimal CalculateDiscount(string customerType, decimal total)
{
    if (customerType == "Regular") return total * 0.05m;
    if (customerType == "Premium") return total * 0.10m;
    if (customerType == "VIP") return total * 0.20m;     // Keep adding here...
    return 0;
}

// GOOD: Add new discount strategy WITHOUT modifying existing code
public interface IDiscountStrategy
{
    decimal Calculate(decimal total);
}

public class RegularDiscount : IDiscountStrategy
{
    public decimal Calculate(decimal total) => total * 0.05m;
}

public class PremiumDiscount : IDiscountStrategy
{
    public decimal Calculate(decimal total) => total * 0.10m;
}

// Adding VIP = just create a new class. No existing code changed.
public class VipDiscount : IDiscountStrategy
{
    public decimal Calculate(decimal total) => total * 0.20m;
}
```

---

## L — Liskov Substitution Principle

**Rule:** Child class should work ANYWHERE parent class works — without breaking anything.

```csharp
// BAD: Square breaks Rectangle's behavior
public class Rectangle
{
    public virtual int Width { get; set; }
    public virtual int Height { get; set; }
    public int Area() => Width * Height;
}

public class Square : Rectangle
{
    public override int Width
    {
        set { base.Width = value; base.Height = value; } // Forces both to be equal
    }
}

// Code that works with Rectangle breaks with Square:
Rectangle r = new Square();
r.Width = 5;
r.Height = 10;
// Expected area: 50, Actual: 100 (both became 10) — BROKEN!

// GOOD: Use a common interface instead
public interface IShape
{
    int Area();
}
public class Rectangle : IShape { /* ... */ }
public class Square : IShape { /* ... */ }
```

---

## I — Interface Segregation Principle

**Rule:** Don't force classes to implement methods they don't need. Use small, focused interfaces.

```csharp
// BAD: One fat interface — Printer doesn't need Scan or Fax
public interface IMachine
{
    void Print();
    void Scan();
    void Fax();
}

// A basic printer is forced to implement Scan and Fax (throws NotImplementedException)

// GOOD: Split into small interfaces
public interface IPrinter { void Print(); }
public interface IScanner { void Scan(); }
public interface IFax { void Fax(); }

public class BasicPrinter : IPrinter
{
    public void Print() { /* only printing */ }
}

public class MultiFunctionPrinter : IPrinter, IScanner, IFax
{
    public void Print() { }
    public void Scan() { }
    public void Fax() { }
}
```

---

## D — Dependency Inversion Principle

**Rule:** Depend on ABSTRACTIONS (interfaces), not on concrete classes.

```csharp
// BAD: Directly depends on SqlDatabase — can't switch to MongoDB
public class OrderService
{
    private readonly SqlDatabase _db = new SqlDatabase();
}

// GOOD: Depends on interface — can inject SQL, Mongo, or mock for testing
public class OrderService
{
    private readonly IOrderRepository _repo;
    public OrderService(IOrderRepository repo) => _repo = repo;
}

// In production: inject SqlOrderRepository
// In tests: inject MockOrderRepository
// Tomorrow: inject MongoOrderRepository — OrderService doesn't change!
```

---

# DESIGN PATTERNS

## 1. Repository Pattern

**What:** Abstracts data access. Controller never talks to database directly.

```
Controller → Service → Repository → Database
```

Already covered in File 03 (EF Core). Key point: separates business logic from data access.

---

## 2. Factory Pattern

**What:** Creates objects without exposing creation logic. Useful when you don't know which class to create until runtime.

```csharp
public interface INotification
{
    Task SendAsync(string to, string message);
}

public class EmailNotification : INotification
{
    public async Task SendAsync(string to, string message) { /* send email */ }
}

public class SmsNotification : INotification
{
    public async Task SendAsync(string to, string message) { /* send SMS */ }
}

public class PushNotification : INotification
{
    public async Task SendAsync(string to, string message) { /* push to app */ }
}

// Factory
public class NotificationFactory
{
    public INotification Create(string type) => type switch
    {
        "email" => new EmailNotification(),
        "sms" => new SmsNotification(),
        "push" => new PushNotification(),
        _ => throw new ArgumentException($"Unknown notification type: {type}")
    };
}

// Usage
var factory = new NotificationFactory();
var notification = factory.Create("email");
await notification.SendAsync("adnan@email.com", "Your order is ready!");
```

---

## 3. Strategy Pattern

**What:** Swap algorithms at runtime. Same as Open/Closed example above.

```csharp
// Different pricing strategies
public interface IPricingStrategy
{
    decimal CalculatePrice(decimal basePrice, int quantity);
}

public class StandardPricing : IPricingStrategy
{
    public decimal CalculatePrice(decimal basePrice, int quantity)
        => basePrice * quantity;
}

public class BulkPricing : IPricingStrategy
{
    public decimal CalculatePrice(decimal basePrice, int quantity)
        => quantity > 100 ? basePrice * quantity * 0.8m : basePrice * quantity;
}

// Service uses whatever strategy is injected
public class OrderService
{
    private readonly IPricingStrategy _pricing;
    public OrderService(IPricingStrategy pricing) => _pricing = pricing;

    public decimal GetTotal(decimal price, int qty) => _pricing.CalculatePrice(price, qty);
}
```

**Real-world at AKSiQ:** Different AML rules for different countries — each country gets a strategy.

---

## 4. Observer Pattern (Event-Driven)

**What:** When something happens, notify all interested parties automatically.

```csharp
// Using C# events (simple observer)
public class OrderService
{
    public event Action<Order> OrderCreated;

    public async Task CreateOrder(Order order)
    {
        // Save order...
        OrderCreated?.Invoke(order); // Notify all subscribers
    }
}

// Subscribers
orderService.OrderCreated += order => emailService.SendConfirmation(order);
orderService.OrderCreated += order => inventoryService.DeductStock(order);
orderService.OrderCreated += order => analyticsService.TrackOrder(order);

// Using MediatR (better for production)
public class OrderCreatedEvent : INotification
{
    public Order Order { get; set; }
}

public class SendEmailHandler : INotificationHandler<OrderCreatedEvent>
{
    public async Task Handle(OrderCreatedEvent e, CancellationToken ct)
    {
        await _emailService.SendConfirmation(e.Order);
    }
}

public class DeductStockHandler : INotificationHandler<OrderCreatedEvent>
{
    public async Task Handle(OrderCreatedEvent e, CancellationToken ct)
    {
        await _inventory.Deduct(e.Order);
    }
}
```

---

## 5. Decorator Pattern

**What:** Add behavior to an object WITHOUT modifying its code. Like wrapping a gift box with ribbon.

```csharp
public interface IOrderRepository
{
    Task<Order> GetByIdAsync(int id);
}

// Base implementation
public class SqlOrderRepository : IOrderRepository
{
    public async Task<Order> GetByIdAsync(int id)
        => await _context.Orders.FindAsync(id);
}

// Decorator: Add caching
public class CachedOrderRepository : IOrderRepository
{
    private readonly IOrderRepository _inner;
    private readonly ICacheService _cache;

    public CachedOrderRepository(IOrderRepository inner, ICacheService cache)
    {
        _inner = inner;
        _cache = cache;
    }

    public async Task<Order> GetByIdAsync(int id)
    {
        var cached = await _cache.GetAsync<Order>($"order:{id}");
        if (cached != null) return cached;

        var order = await _inner.GetByIdAsync(id); // Call original
        await _cache.SetAsync($"order:{id}", order, TimeSpan.FromMinutes(10));
        return order;
    }
}

// Register: wrap SQL repo with cached decorator
builder.Services.AddScoped<SqlOrderRepository>();
builder.Services.AddScoped<IOrderRepository>(sp =>
    new CachedOrderRepository(
        sp.GetRequiredService<SqlOrderRepository>(),
        sp.GetRequiredService<ICacheService>()
    ));
```

---

## 6. Mediator Pattern (MediatR / CQRS)

**What:** Instead of classes calling each other directly, they send messages through a mediator.

```csharp
// Command (write operation)
public class CreateOrderCommand : IRequest<int>
{
    public string CustomerName { get; set; }
    public decimal Total { get; set; }
}

// Handler
public class CreateOrderHandler : IRequestHandler<CreateOrderCommand, int>
{
    private readonly AppDbContext _context;

    public async Task<int> Handle(CreateOrderCommand request, CancellationToken ct)
    {
        var order = new Order
        {
            CustomerName = request.CustomerName,
            Total = request.Total
        };
        _context.Orders.Add(order);
        await _context.SaveChangesAsync(ct);
        return order.Id;
    }
}

// Query (read operation)
public class GetOrderQuery : IRequest<OrderDto>
{
    public int Id { get; set; }
}

// Controller — just sends commands/queries through mediator
[HttpPost]
public async Task<IActionResult> Create(CreateOrderCommand command)
{
    var id = await _mediator.Send(command);
    return CreatedAtAction(nameof(GetById), new { id }, null);
}
```

---

## 7. Singleton Pattern

**What:** Only ONE instance of a class exists for the entire application.

```csharp
// In .NET Core — just register as Singleton
builder.Services.AddSingleton<ICacheService, RedisCacheService>();

// Manual implementation (rare in .NET Core — DI handles it)
public class Logger
{
    private static readonly Lazy<Logger> _instance = new(() => new Logger());
    public static Logger Instance => _instance.Value;
    private Logger() { } // Private constructor

    public void Log(string message) { /* ... */ }
}
```

---

## CLEAN ARCHITECTURE (Mirza will likely ask this)

```
Layers (inner to outer):
┌─────────────────────────────────────┐
│          Domain (Entities)           │  ← Business rules, entities, no dependencies
│  Order, Customer, IOrderRepository   │
├─────────────────────────────────────┤
│      Application (Use Cases)         │  ← Business logic, commands, queries
│  CreateOrderCommand, OrderService    │
├─────────────────────────────────────┤
│       Infrastructure (Data)          │  ← EF Core, SQL, email, external APIs
│  SqlOrderRepository, EmailService    │
├─────────────────────────────────────┤
│         Presentation (API)           │  ← Controllers, middleware, UI
│  OrdersController, Program.cs        │
└─────────────────────────────────────┘

RULE: Inner layers NEVER depend on outer layers.
      Domain doesn't know about SQL or EF Core.
      Application doesn't know about controllers.
```

**Your answer:** "I follow Clean Architecture in my projects. Domain layer has pure C# entities and interfaces. Application layer has business logic and use cases. Infrastructure implements data access with EF Core. API layer is thin controllers that delegate to application services."

---

## QUICK REVISION

| Pattern | One-Line Summary |
|---------|-----------------|
| SOLID-S | One class = one job |
| SOLID-O | Add behavior by creating new classes, not modifying old ones |
| SOLID-L | Child works anywhere parent works |
| SOLID-I | Small, focused interfaces — not one fat interface |
| SOLID-D | Depend on interfaces, not concrete classes |
| Repository | Abstract data access behind interface |
| Factory | Create objects without knowing exact type |
| Strategy | Swap algorithms at runtime via interface |
| Observer | When X happens, automatically notify A, B, C |
| Decorator | Wrap class to add behavior (caching, logging) |
| Mediator | Classes communicate through a middleman (MediatR) |
| Clean Architecture | Domain → Application → Infrastructure → API (inner never depends on outer) |
