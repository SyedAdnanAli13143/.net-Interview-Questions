# C# & .NET Core Fundamentals
## AKSiQ Interview Prep — Interviewer: Mirza M. (13+ yrs .NET, Azure Certified)

---

## ONE-LINER DEFINITIONS (Read This First)

| Term | Definition |
|------|-----------|
| **Dependency Injection** | Don't create dependencies inside a class — pass them from outside so you can swap and test easily |
| **Middleware** | Code that runs on EVERY request before it reaches your controller — like airport security checkpoints |
| **async/await** | Release the thread while waiting for slow operations (DB/API calls) so it can serve other requests |
| **LINQ** | Write database-style queries (filter, sort, group) directly in C# instead of loops |
| **Generics** | Write one class/method that works with ANY type — decided at compile time |
| **Extension Method** | Add new methods to existing types without modifying them |
| **Delegate** | A variable that holds a reference to a method — like a function pointer |
| **IDisposable** | A pattern to clean up resources (DB connections, file handles) when you're done using them |
| **Value Type** | Lives on the stack, copied when assigned (int, bool, struct) |
| **Reference Type** | Lives on the heap, shared when assigned (class, string, array) |
| **Task\<T\>** | A promise to return a value of type T later — `await` unwraps it to get actual T |
| **Garbage Collection** | .NET auto-frees memory you're no longer using — you don't manually free objects |
| **Abstract Class** | A base class with shared code + state — child classes MUST implement abstract methods |
| **Interface** | A contract — defines WHAT methods a class must have, not HOW |
| **Struct** | Small value type on the stack — for simple data like Point, Money, Color |
| **Record** | Immutable data class — once created, can't change. Perfect for DTOs |
| **Enum** | Named constants instead of magic numbers — `OrderStatus.Shipped` instead of `2` |

---

## Q1: What is .NET Core vs .NET Framework?

| Feature | .NET Framework | .NET Core / .NET 8+ |
|---------|---------------|---------------------|
| Platform | Windows only | Cross-platform (Windows, Linux, Mac) |
| Performance | Slower | Much faster (Kestrel server) |
| Deployment | Machine-wide install | Self-contained or framework-dependent |
| Open source | No | Yes |
| Future | No new versions | Active development (.NET 8, 9) |

**Your answer:** "All my recent work is on .NET 8. At CodeForce, we run .NET microservices on Linux containers in AKS, which is only possible because of .NET Core's cross-platform support."

---

## Q2: Explain Dependency Injection in .NET Core

**DI = Don't create your own dependencies. Let the framework give them to you.**

Think of it like ordering food: instead of cooking (creating) your own meal, a waiter (framework) brings it to your table. Tomorrow the restaurant can change the chef (swap implementation) and you wouldn't even know.

```csharp
// Step 1: Define an interface
public interface IOrderRepository
{
    Task<Order> GetByIdAsync(int id);
}

// Step 2: Implement it
public class SqlOrderRepository : IOrderRepository
{
    private readonly AppDbContext _context;
    public SqlOrderRepository(AppDbContext context) => _context = context;

    public async Task<Order> GetByIdAsync(int id)
        => await _context.Orders.FindAsync(id);
}

// Step 3: Register in Program.cs
builder.Services.AddScoped<IOrderRepository, SqlOrderRepository>();

// Step 4: Inject in controller — .NET gives it automatically
public class OrderController : ControllerBase
{
    private readonly IOrderRepository _repo;
    public OrderController(IOrderRepository repo) => _repo = repo;
}
```

### Three Lifetimes — When to Use Which

| Lifetime | Behavior | Use For |
|----------|----------|---------|
| **Transient** | New instance every time it's requested | Lightweight, stateless services |
| **Scoped** | One instance per HTTP request | DbContext, repositories, unit of work |
| **Singleton** | One instance for entire app lifetime | Caching, logging, configuration |

```csharp
builder.Services.AddTransient<IEmailSender, SmtpEmailSender>();   // new every time
builder.Services.AddScoped<IOrderRepository, SqlOrderRepository>(); // one per request
builder.Services.AddSingleton<ICacheService, RedisCacheService>();  // one for app
```

**Danger:** Never inject a Scoped service into a Singleton — the scoped service will act like a singleton and may cause bugs (stale DbContext).

---

## Q3: What is Middleware in ASP.NET Core?

**What:** Code that runs on every request/response — like security checkpoints at an airport.

```
Request → [Exception Handler] → [HTTPS Redirect] → [Authentication] → [Authorization] → [CORS] → [Your Controller]
Response ← [Exception Handler] ← [HTTPS Redirect] ← [Authentication] ← [Authorization] ← [CORS] ← [Your Controller]
```

```csharp
// Program.cs — ORDER MATTERS!
var app = builder.Build();

app.UseExceptionHandler("/error");  // 1. Catch all errors
app.UseHttpsRedirection();          // 2. Force HTTPS
app.UseAuthentication();            // 3. WHO are you?
app.UseAuthorization();             // 4. WHAT can you do?
app.UseCors("AllowFrontend");       // 5. Allow cross-origin
app.MapControllers();               // 6. Route to controller
```

### Custom Middleware Example

```csharp
public class RequestTimingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RequestTimingMiddleware> _logger;

    public RequestTimingMiddleware(RequestDelegate next, ILogger<RequestTimingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        var stopwatch = Stopwatch.StartNew();

        await _next(context); // Call next middleware

        stopwatch.Stop();
        _logger.LogInformation("Request {Method} {Path} took {Elapsed}ms",
            context.Request.Method, context.Request.Path, stopwatch.ElapsedMilliseconds);
    }
}

// Register it
app.UseMiddleware<RequestTimingMiddleware>();
```

---

## Q4: Explain async/await in C#

**What:** Don't block the thread while waiting for slow operations (DB calls, API calls, file I/O).

**Analogy:** A waiter who takes multiple tables' orders while food is cooking (async) vs a waiter who stands at the kitchen window waiting for one order (sync).

```csharp
// BAD — blocks thread, wastes server resources
public User GetUser(int id)
{
    var user = _db.Users.Find(id); // Thread sits idle waiting
    return user;
}

// GOOD — thread is released while waiting
public async Task<User> GetUserAsync(int id)
{
    var user = await _db.Users.FindAsync(id); // Thread free to handle other requests
    return user;
}
```

### Common Mistakes

```csharp
// MISTAKE 1: Using .Result or .Wait() — causes DEADLOCKS
var user = GetUserAsync(1).Result; // NEVER DO THIS

// MISTAKE 2: async void — can't catch exceptions
async void DoSomething() { } // ONLY for event handlers
async Task DoSomething() { }  // CORRECT

// MISTAKE 3: Not using ConfigureAwait in library code
await _httpClient.GetAsync(url).ConfigureAwait(false); // In libraries
```

### Parallel vs Concurrent

```csharp
// CONCURRENT — start multiple tasks, await all (I/O bound)
var userTask = GetUserAsync(1);
var ordersTask = GetOrdersAsync(1);
var reviewsTask = GetReviewsAsync(1);
await Task.WhenAll(userTask, ordersTask, reviewsTask); // All run together

// PARALLEL — CPU-bound work across multiple cores
Parallel.ForEach(items, item =>
{
    ProcessItem(item); // Runs on different CPU cores
});
```

**Rule:** I/O-bound (DB, API, file) → `async/await`. CPU-bound (calculations, compression) → `Parallel` or `Task.Run`.

---

## Q5: What is LINQ? Give examples.

**What:** Language Integrated Query — query collections using C# syntax instead of loops.

```csharp
var orders = new List<Order>();

// Method syntax (more common in production)
var expensiveOrders = orders
    .Where(o => o.Total > 1000)
    .OrderByDescending(o => o.CreatedDate)
    .Select(o => new { o.Id, o.Total, o.CustomerName })
    .ToList();

// Query syntax (like SQL)
var result = from o in orders
             where o.Total > 1000
             orderby o.CreatedDate descending
             select new { o.Id, o.Total, o.CustomerName };
```

### Common LINQ Operations

```csharp
// Filtering
var active = users.Where(u => u.IsActive);

// Projection
var names = users.Select(u => u.FullName);

// Aggregation
var total = orders.Sum(o => o.Amount);
var avg = orders.Average(o => o.Amount);
var count = orders.Count(o => o.Status == "Completed");

// Grouping
var byCountry = users.GroupBy(u => u.Country)
    .Select(g => new { Country = g.Key, Count = g.Count() });

// First/Single
var user = users.FirstOrDefault(u => u.Email == "adnan@email.com");
// FirstOrDefault returns null if not found
// SingleOrDefault throws if MORE than one found

// Any/All
bool hasAdmin = users.Any(u => u.Role == "Admin");
bool allActive = users.All(u => u.IsActive);

// Join
var orderDetails = orders
    .Join(customers,
        o => o.CustomerId,
        c => c.Id,
        (o, c) => new { o.Id, c.Name, o.Total });
```

### LINQ Performance Tips

| Tip | Why |
|-----|-----|
| Use `AsNoTracking()` for read-only queries | EF doesn't track changes = faster |
| Put `Where` before `Select` | Filter early, project late |
| Use `Any()` instead of `Count() > 0` | `Any()` stops at first match |
| Avoid `ToList()` in the middle of a chain | Materializes entire collection into memory |

---

## Q6: What are Generics in C#?

**What:** Write code that works with ANY type, decided at compile time.

```csharp
// Without generics — you'd write separate classes for each type
public class IntList { ... }
public class StringList { ... }

// With generics — one class works for ALL types
public class Repository<T> where T : class
{
    private readonly DbContext _context;

    public async Task<T> GetByIdAsync(int id)
        => await _context.Set<T>().FindAsync(id);

    public async Task<List<T>> GetAllAsync()
        => await _context.Set<T>().ToListAsync();

    public async Task AddAsync(T entity)
    {
        await _context.Set<T>().AddAsync(entity);
        await _context.SaveChangesAsync();
    }
}

// Usage — works for any entity
var userRepo = new Repository<User>(context);
var orderRepo = new Repository<Order>(context);
```

### Generic Constraints

```csharp
where T : class         // T must be a reference type
where T : struct        // T must be a value type
where T : new()         // T must have parameterless constructor
where T : IEntity       // T must implement IEntity interface
where T : BaseEntity    // T must inherit from BaseEntity
```

---

## Q7: Value Types vs Reference Types

| Feature | Value Type | Reference Type |
|---------|-----------|---------------|
| Stored in | Stack (fast) | Heap (slower) |
| Contains | Actual data | Reference (pointer) to data |
| Copy behavior | Copies the VALUE | Copies the REFERENCE (both point to same data) |
| Examples | int, double, bool, struct, enum | string, class, array, interface |
| Default | 0, false | null |

```csharp
// Value type — copy creates independent data
int a = 5;
int b = a;  // b is a COPY
b = 10;     // a is still 5

// Reference type — copy shares same object
var list1 = new List<int> { 1, 2, 3 };
var list2 = list1;  // Both point to SAME list
list2.Add(4);       // list1 also has 4 now!
```

---

## Q8: What are Delegates, Events, and Lambda Expressions?

```csharp
// DELEGATE — a variable that holds a method reference
Func<int, int, int> add = (a, b) => a + b;
int result = add(3, 5); // 8

// Common built-in delegates
Func<int, bool> isEven = x => x % 2 == 0;      // has return value
Action<string> print = msg => Console.WriteLine(msg); // no return value
Predicate<int> isPositive = x => x > 0;          // returns bool

// EVENT — publisher-subscriber pattern
public class OrderService
{
    public event EventHandler<Order> OrderCreated; // Define event

    public void CreateOrder(Order order)
    {
        // ... save order ...
        OrderCreated?.Invoke(this, order); // Fire event
    }
}

// Subscribe to event
orderService.OrderCreated += (sender, order) =>
{
    emailService.SendConfirmation(order);
};
```

---

## Q9: What are Extension Methods?

**What:** Add new methods to existing types WITHOUT modifying them.

```csharp
public static class StringExtensions
{
    public static bool IsNullOrEmpty(this string str)
        => string.IsNullOrEmpty(str);

    public static string ToTitleCase(this string str)
        => CultureInfo.CurrentCulture.TextInfo.ToTitleCase(str.ToLower());
}

// Usage — looks like a native string method
string name = "adnan ali";
bool empty = name.IsNullOrEmpty();    // false
string title = name.ToTitleCase();     // "Adnan Ali"
```

---

## Q10: What is the IDisposable pattern? When do you use `using`?

**What:** Clean up unmanaged resources (database connections, file handles, HTTP clients) when done.

```csharp
// using statement — automatically calls Dispose() when block ends
using var connection = new SqlConnection(connectionString);
await connection.OpenAsync();
// ... use connection ...
// connection.Dispose() called automatically here

// Implementing IDisposable
public class FileProcessor : IDisposable
{
    private StreamReader _reader;

    public FileProcessor(string path)
    {
        _reader = new StreamReader(path);
    }

    public void Dispose()
    {
        _reader?.Dispose(); // Clean up
    }
}
```

---

## Q11: Explain the difference between `IEnumerable`, `ICollection`, `IList`

```
IEnumerable<T>  → Can iterate (foreach). Read-only, forward-only.
    ↑
ICollection<T>  → + Count, Add, Remove, Contains
    ↑
IList<T>        → + Index access (list[0]), Insert, RemoveAt
```

**Rule:** Use the LEAST powerful interface you need. If you only need to loop → `IEnumerable`. If you need count and add → `ICollection`. If you need index access → `IList`.

---

## Q12: Null Safety in Modern C#

```csharp
// Nullable reference types (C# 8+)
string? name = null;    // OK — explicitly nullable
string name2 = null;    // Warning — not supposed to be null

// Null-conditional operator
var length = name?.Length;          // null if name is null
var first = orders?.FirstOrDefault()?.CustomerName;

// Null-coalescing operator
var displayName = name ?? "Unknown";           // "Unknown" if name is null
var displayName2 = name ??= "Default";         // Assigns AND returns

// Pattern matching with null check
if (user is not null)
{
    Console.WriteLine(user.Name);
}
```

---

## Q13: Task, Task<T>, and async Return Types

**Task = a promise that work will complete later. Like ordering food — you get a receipt (Task) and wait for your meal (result).**

```csharp
// Task = async method that returns NOTHING
public async Task SendEmailAsync(string to)
{
    await _emailClient.SendAsync(to, "Hello");
    // Returns Task (no value, just "I'm done")
}

// Task<T> = async method that returns a VALUE
public async Task<Order> GetOrderAsync(int id)
{
    var order = await _db.Orders.FindAsync(id);
    return order; // Returns Task<Order> — "I promise to give you an Order"
}

// Task<List<Order>> = async method that returns a LIST
public async Task<List<Order>> GetAllOrdersAsync()
{
    return await _db.Orders.ToListAsync();
}

// HOW TO CALL:
var order = await GetOrderAsync(1);           // await unwraps Task<Order> → Order
var orders = await GetAllOrdersAsync();        // await unwraps Task<List<Order>> → List<Order>
await SendEmailAsync("adnan@email.com");       // await waits for Task to complete
```

### ValueTask (Performance optimization)

```csharp
// Use ValueTask when the result is OFTEN available immediately (cached)
public ValueTask<Order> GetOrderAsync(int id)
{
    if (_cache.TryGet(id, out var order))
        return new ValueTask<Order>(order);  // No allocation — returns cached result instantly

    return new ValueTask<Order>(GetFromDbAsync(id)); // Falls back to async DB call
}
```

---

## Q14: Garbage Collection (GC)

**GC = .NET automatically frees memory you're no longer using. You don't call `free()` like in C/C++.**

```
You create objects → they live in HEAP memory
When no variable points to an object → GC marks it as garbage
GC runs periodically → frees that memory

You:     var order = new Order();  // Created in heap
Later:   order = null;              // No reference anymore
GC:      "Nobody needs this Order, I'll free the memory"
```

### GC Generations (How GC decides what to clean first)

```
Gen 0: NEW objects (just created) — checked MOST frequently
  ↓ (survives one GC cycle)
Gen 1: Medium-lived objects — checked less often
  ↓ (survives another cycle)
Gen 2: Long-lived objects (singletons, caches) — checked LEAST often

Why? Most objects die young (temp variables, DTOs).
GC checks Gen 0 frequently (fast, small).
GC checks Gen 2 rarely (slow, large).
```

### When GC Can Be a Problem

```csharp
// BAD: Creating thousands of objects in a loop → GC pressure
for (int i = 0; i < 100000; i++)
{
    var temp = new StringBuilder(); // 100K objects created and thrown away
    temp.Append("hello");
}

// GOOD: Reuse objects
var sb = new StringBuilder();
for (int i = 0; i < 100000; i++)
{
    sb.Clear(); // Reuse same object
    sb.Append("hello");
}
```

### IDisposable vs GC

```
GC handles MANAGED memory (C# objects) → automatic
IDisposable handles UNMANAGED resources (DB connections, file handles, network sockets) → YOU must call Dispose()

Rule: If a class implements IDisposable → use "using" statement
      using var connection = new SqlConnection(connStr);
      // Dispose() called automatically at end of scope
```

---

## Q15: Delegates — Explained Simply

**Delegate = a variable that stores a METHOD. Like saving a phone number so you can call it later.**

```csharp
// Think of it as: instead of calling a method directly,
// you store the method in a variable and call it later

// 1. FUNC — stores a method that RETURNS something
Func<int, int, int> add = (a, b) => a + b;
Func<string, bool> isLong = text => text.Length > 10;

int result = add(3, 5);           // 8
bool long = isLong("hello");      // false

// Func<INPUT, INPUT, OUTPUT>
// Last type is always the RETURN type

// 2. ACTION — stores a method that returns NOTHING (void)
Action<string> log = message => Console.WriteLine(message);
log("Hello Adnan");  // Prints: Hello Adnan

// 3. PREDICATE — stores a method that returns BOOL (used in .Where(), .Find())
Predicate<int> isEven = x => x % 2 == 0;
bool result = isEven(4);  // true

// WHERE DELEGATES ARE USED IN REAL CODE:
var activeOrders = orders.Where(o => o.IsActive);      // o => o.IsActive is a Func<Order, bool>
var names = orders.Select(o => o.Name);                 // o => o.Name is a Func<Order, string>
orders.ForEach(o => Console.WriteLine(o.Id));           // Action<Order>
```

### Events (Built on Delegates)

```csharp
// EVENT = "When something happens, notify everyone who cares"
// Like a YouTube subscription: when creator posts → all subscribers get notified

public class PaymentService
{
    // Define the event
    public event Action<Payment> PaymentCompleted;

    public void ProcessPayment(Payment payment)
    {
        // ... process payment ...

        // Notify all subscribers
        PaymentCompleted?.Invoke(payment);
    }
}

// Subscribe (anywhere in your app)
paymentService.PaymentCompleted += payment => emailService.SendReceipt(payment);
paymentService.PaymentCompleted += payment => inventoryService.ShipOrder(payment);
paymentService.PaymentCompleted += payment => analyticsService.Track(payment);

// When ProcessPayment runs → all 3 subscribers are called automatically
```

---

## Q16: Why Do We Use Delegates?

**Short answer:** Delegates let you pass methods as parameters, enabling flexible, reusable, and decoupled code.

### 5 Reasons We Use Delegates

**1. Callback Methods — "Call me back when you're done"**
```csharp
// Without delegate: hard-coded notification method
public void ProcessOrder(Order order)
{
    // ... process ...
    SendEmail(order); // What if you want SMS instead? You'd have to change this class.
}

// With delegate: caller decides what happens after processing
public void ProcessOrder(Order order, Action<Order> onCompleted)
{
    // ... process ...
    onCompleted(order); // Caller chooses: email, SMS, log — anything
}

// Usage — caller decides the behavior
ProcessOrder(order, o => emailService.Send(o));   // send email
ProcessOrder(order, o => smsService.Notify(o));    // send SMS
ProcessOrder(order, o => logger.Log(o));           // just log
```

**2. LINQ — Every `.Where()`, `.Select()`, `.OrderBy()` uses delegates**
```csharp
// The lambda you pass IS a delegate (Func<T, bool>)
var expensiveOrders = orders.Where(o => o.Total > 1000);   // Func<Order, bool>
var names = orders.Select(o => o.CustomerName);             // Func<Order, string>
var sorted = orders.OrderBy(o => o.CreatedDate);            // Func<Order, DateTime>

// Without delegates, you'd write separate loops for each filter — no reusability
```

**3. Event-Driven Programming — Loose coupling between components**
```csharp
// Events are built on delegates
// Publisher doesn't know or care WHO is listening
public event Action<Order> OrderShipped;

// Any part of the app can subscribe
OrderShipped += order => emailService.SendTrackingInfo(order);
OrderShipped += order => analyticsService.TrackShipment(order);
// Adding new subscribers requires ZERO changes to the publisher
```

**4. Strategy Pattern — Swap algorithms at runtime**
```csharp
// Different discount strategies passed as delegates
public decimal CalculatePrice(decimal price, Func<decimal, decimal> discountStrategy)
{
    return discountStrategy(price);
}

Func<decimal, decimal> noDiscount = p => p;
Func<decimal, decimal> twentyPercent = p => p * 0.80m;
Func<decimal, decimal> buyOneGetHalf = p => p * 0.50m;

var finalPrice = CalculatePrice(100m, twentyPercent); // 80
```

**5. Asynchronous Callbacks and Middleware**
```csharp
// ASP.NET middleware uses RequestDelegate (a delegate)
app.Use(async (context, next) =>
{
    // Do something before
    await next(context);  // next is a delegate — calls the next middleware
    // Do something after
});
```

### Summary — Why Delegates Matter

| Without Delegates | With Delegates |
|-------------------|---------------|
| Hard-coded method calls | Pass any method as a parameter |
| Tight coupling — changing behavior means changing class | Loose coupling — caller decides behavior |
| Separate code for each variation | One reusable method, many behaviors |
| No LINQ | LINQ works because of `Func<T, TResult>` |
| No events | Events enable publisher-subscriber pattern |

**Interview answer:** "We use delegates because they allow us to treat methods as data — we can pass them as parameters, store them in variables, and return them from methods. This enables callback patterns, LINQ, events, and the strategy pattern. In my projects, I use them every day through LINQ queries and event-driven architecture in our microservices."

---

## Q17: Abstract Class vs Interface

| Feature | Abstract Class | Interface |
|---------|---------------|-----------|
| Can have implemented methods? | Yes | Yes (C# 8+ default methods) |
| Can have fields/state? | Yes | No |
| Can have constructor? | Yes | No |
| Multiple inheritance? | No (one class only) | Yes (many interfaces) |
| When to use | Shared base behavior + state | Define a contract/capability |

```csharp
// Abstract class — shared behavior + state
public abstract class BaseEntity
{
    public int Id { get; set; }
    public DateTime CreatedDate { get; set; } = DateTime.UtcNow;

    public abstract void Validate(); // Child MUST implement this

    public string GetInfo() => $"Entity {Id} created at {CreatedDate}"; // Shared method
}

// Interface — just a contract
public interface IExportable
{
    byte[] ExportToPdf();
    string ExportToCsv();
}

// A class can inherit ONE abstract class + MANY interfaces
public class Order : BaseEntity, IExportable
{
    public override void Validate() { /* order validation */ }
    public byte[] ExportToPdf() { /* generate PDF */ }
    public string ExportToCsv() { /* generate CSV */ }
}
```

---

## Q18: Struct vs Class

| Feature | Struct | Class |
|---------|--------|-------|
| Type | Value type (stack) | Reference type (heap) |
| Copy | Copies ALL data | Copies reference (points to same object) |
| Inheritance | Cannot inherit | Can inherit |
| Default | Cannot be null (unless nullable) | Can be null |
| GC | No GC needed (stack) | GC manages it (heap) |
| Use when | Small, simple data (Point, Color, Money) | Complex objects (Order, User, Service) |

```csharp
// Struct — small, simple, value type
public struct Money
{
    public decimal Amount { get; }
    public string Currency { get; }
    public Money(decimal amount, string currency)
    { Amount = amount; Currency = currency; }
}

var price1 = new Money(99.99m, "USD");
var price2 = price1;   // COPY — independent data
```

---

## Q19: Enum

```csharp
public enum OrderStatus
{
    Pending = 0,
    Processing = 1,
    Shipped = 2,
    Delivered = 3,
    Cancelled = 4
}

// Usage — much cleaner than magic numbers
if (order.Status == OrderStatus.Shipped) { /* ... */ }

// Instead of: if (order.Status == 2) — what is 2? Nobody knows!
```

---

## Q20: Record (C# 9+)

**Record = immutable data class. Once created, can't be changed. Perfect for DTOs.**

```csharp
// Record — one line instead of 20 lines of class code
public record OrderDto(int Id, string OrderNumber, decimal Total, string CustomerName);

// Auto-generates: constructor, properties, Equals, GetHashCode, ToString
var dto = new OrderDto(1, "ORD-001", 99.99m, "Adnan");

// Immutable — can't change after creation
// dto.Total = 200; // ERROR!

// Create modified copy with "with"
var updated = dto with { Total = 200m }; // New object with changed Total
```

---

## QUICK REVISION TABLE

| Concept | One-Line Summary |
|---------|-----------------|
| Task<T> | A promise to return T later — use await to get the actual value |
| GC | Auto-frees unused memory. Gen 0 (new, frequent), Gen 1, Gen 2 (old, rare) |
| IDisposable | For unmanaged resources (connections, files) — use `using` to auto-dispose |
| Delegate | A variable that stores a method (Func=returns value, Action=void, Predicate=bool) |
| Event | Delegate-based notification system — "when X happens, notify A, B, C" |
| DI Lifetimes | Transient=new each time, Scoped=per request, Singleton=one for app |
| async/await | Release thread during I/O, use Task.WhenAll for parallel I/O |
| Middleware | Request pipeline, order matters, each can inspect/modify/short-circuit |
| LINQ | Query collections with C#, use Where→OrderBy→Select, avoid premature ToList |
| Generics | One class/method works for any type, constrain with `where T :` |
| Value vs Reference | Value=stack+copied, Reference=heap+shared |
| Abstract vs Interface | Abstract=shared behavior+state (one). Interface=contract (many) |
| Struct vs Class | Struct=small value type (stack). Class=complex reference type (heap) |
| Record | Immutable data class — perfect for DTOs, one-line definition |
| Enum | Named constants instead of magic numbers |
