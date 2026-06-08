# Performance, Debugging & Optimization
## AKSiQ Interview Prep — JD: "Debug, Troubleshoot, Optimize, RCA, MTTR"

---

## ONE-LINER DEFINITIONS

| Term | Definition |
|------|-----------|
| **Profiling** | Measuring where your app spends time and memory |
| **Tracing** | Following a request through your system step by step |
| **Logging** | Recording what happened (errors, events, actions) for later review |
| **RCA** | Root Cause Analysis — finding WHY a problem happened, not just WHAT happened |
| **MTTR** | Mean Time To Recovery — average time from failure to fix |
| **Latency** | Time between request sent and response received |
| **Throughput** | Number of requests your system handles per second |
| **Memory Leak** | App keeps using more memory without releasing it — eventually crashes |
| **CPU Spike** | A sudden jump in CPU usage — usually a bad loop or unoptimized query |

---

## Q1: How do you debug a slow API endpoint?

**Step-by-step approach:**

```
1. REPRODUCE → Call the endpoint, confirm it's slow
2. MEASURE   → Check: is it the database? Network? Code?
3. IDENTIFY  → Find the exact bottleneck
4. FIX       → Apply targeted fix
5. VERIFY    → Confirm improvement with numbers
```

```csharp
// Step 1: Add timing to find where time is spent
public async Task<OrderDto> GetOrderAsync(int id)
{
    var sw = Stopwatch.StartNew();

    var order = await _repo.GetByIdAsync(id);
    _logger.LogInformation("DB query took {Elapsed}ms", sw.ElapsedMilliseconds);

    sw.Restart();
    var dto = _mapper.Map<OrderDto>(order);
    _logger.LogInformation("Mapping took {Elapsed}ms", sw.ElapsedMilliseconds);

    return dto;
}
```

**Common causes and fixes:**

| Cause | How to Detect | Fix |
|-------|--------------|-----|
| Slow SQL query | Query takes > 100ms in logs | Add index, rewrite query, use projection |
| N+1 query problem | 100 DB calls for 100 records | Use Include() or Select() projection |
| No caching | Same data fetched repeatedly | Add Redis cache |
| Large response payload | Response is > 1MB | Paginate, use Select() to return less data |
| Sync blocking | Thread blocked waiting | Use async/await |
| Memory leak | Memory grows over time | Find undisposed objects, use `using` |

---

## Q2: Logging with Serilog

```csharp
// Program.cs — Setup structured logging
builder.Host.UseSerilog((context, config) =>
{
    config
        .MinimumLevel.Information()
        .MinimumLevel.Override("Microsoft", LogEventLevel.Warning)
        .WriteTo.Console()
        .WriteTo.File("logs/app-.log", rollingInterval: RollingInterval.Day)
        .WriteTo.Seq("http://localhost:5341"); // Centralized log server
});

// Usage in service
public class OrderService
{
    private readonly ILogger<OrderService> _logger;

    public async Task<Order> CreateOrderAsync(CreateOrderRequest request)
    {
        _logger.LogInformation("Creating order for customer {CustomerId}", request.CustomerId);

        try
        {
            var order = await _repo.AddAsync(MapToOrder(request));
            _logger.LogInformation("Order {OrderId} created successfully", order.Id);
            return order;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to create order for customer {CustomerId}", request.CustomerId);
            throw;
        }
    }
}
```

### Log Levels

| Level | When to Use |
|-------|------------|
| **Debug** | Detailed developer info (only in dev) |
| **Information** | Normal flow events (order created, user logged in) |
| **Warning** | Something unexpected but handled (retry, fallback used) |
| **Error** | Something failed (exception caught, operation failed) |
| **Critical** | App is about to crash (out of memory, can't connect to DB) |

---

## Q3: Application Performance Monitoring (APM)

| Tool | What It Does |
|------|-------------|
| **Application Insights** (Azure) | Auto-tracks requests, dependencies, exceptions, performance |
| **OpenTelemetry** | Vendor-neutral tracing/metrics collection |
| **Prometheus + Grafana** | Collect metrics (Prometheus) + visualize dashboards (Grafana) |

```csharp
// Application Insights setup
builder.Services.AddApplicationInsightsTelemetry();

// Now it automatically tracks:
// - Every HTTP request (URL, duration, status code)
// - Every SQL query (query text, duration)
// - Every HTTP call to external APIs
// - All exceptions
// - Custom events you log
```

---

## Q4: Common Performance Optimizations

### Database Optimization

```csharp
// 1. Use AsNoTracking for read-only queries
var orders = await _context.Orders.AsNoTracking().ToListAsync();

// 2. Projection — only load needed columns
var summaries = await _context.Orders
    .Select(o => new { o.Id, o.Total }) // Don't load entire entity
    .ToListAsync();

// 3. Pagination — never load all records
var page = await _context.Orders
    .OrderBy(o => o.Id)
    .Skip((pageNumber - 1) * pageSize)
    .Take(pageSize)
    .ToListAsync();
```

### Caching with Redis

```csharp
public class CachedOrderService : IOrderService
{
    private readonly IOrderRepository _repo;
    private readonly IDistributedCache _cache;

    public async Task<OrderDto> GetOrderAsync(int id)
    {
        var cacheKey = $"order:{id}";

        // Try cache first
        var cached = await _cache.GetStringAsync(cacheKey);
        if (cached != null)
            return JsonSerializer.Deserialize<OrderDto>(cached);

        // Cache miss — get from DB
        var order = await _repo.GetByIdAsync(id);
        var dto = MapToDto(order);

        // Store in cache for 10 minutes
        await _cache.SetStringAsync(cacheKey,
            JsonSerializer.Serialize(dto),
            new DistributedCacheEntryOptions
            {
                AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10)
            });

        return dto;
    }
}
```

### Response Compression

```csharp
builder.Services.AddResponseCompression(options =>
{
    options.EnableForHttps = true;
    options.Providers.Add<GzipCompressionProvider>();
});

app.UseResponseCompression();
```

---

## Q5: How do you do Root Cause Analysis (RCA)?

```
1. TIMELINE    → When did the issue start? What changed recently?
2. SYMPTOMS    → What exactly is happening? Error messages, logs, metrics.
3. REPRODUCE   → Can you reproduce it? Under what conditions?
4. ISOLATE     → Is it the code, database, network, or infrastructure?
5. ROOT CAUSE  → WHY did it happen? (not just what happened)
6. FIX         → Apply the fix
7. PREVENT     → Add tests, monitoring, alerts to prevent recurrence
8. DOCUMENT    → Write RCA report for the team

RCA Report format:
- Summary: What happened
- Impact: Who was affected, for how long
- Timeline: When it started, when detected, when fixed
- Root Cause: Why it happened
- Fix: What was done
- Prevention: How to avoid in future
```

---

## Q6: Incident Management

```
Severity Levels:
  SEV1 (Critical):  System is down, no workaround → Fix IMMEDIATELY
  SEV2 (Major):     Major feature broken, workaround exists → Fix within hours
  SEV3 (Minor):     Minor issue, doesn't block users → Fix within days
  SEV4 (Low):       Cosmetic, nice-to-have → Fix in next sprint

On-Call Response:
  1. ALERT fires (PagerDuty, Azure Monitor)
  2. Acknowledge within 5 minutes
  3. Assess severity
  4. Communicate to stakeholders (Slack channel, status page)
  5. Fix or rollback
  6. Post-mortem (RCA) within 48 hours
```

---

## Q7: Production Debugging — Tools & Techniques

### Centralized Logging (You can't SSH into production and read log files)

```
Your Services → [Serilog] → [Seq / ELK Stack / Azure Log Analytics]
                                       ↓
                              Search, filter, correlate logs across ALL services
```

```csharp
// Serilog → send logs to Seq (centralized log viewer)
Log.Logger = new LoggerConfiguration()
    .WriteTo.Seq("http://seq-server:5341")  // Centralized log server
    .Enrich.WithProperty("ServiceName", "OrderService")
    .Enrich.WithProperty("Environment", "Production")
    .CreateLogger();

// Now you can search in Seq:
// "Show me all errors from OrderService in the last 1 hour"
// "Find all logs for CorrelationId = abc-123"
```

### Distributed Tracing (Track a request across multiple services)

```
User request → API Gateway → Order Service → Payment Service → Email Service
                  ↓               ↓                ↓               ↓
              TraceId: abc    TraceId: abc     TraceId: abc    TraceId: abc

All services share the SAME TraceId.
In Application Insights: search by TraceId → see entire request journey.
```

```csharp
// OpenTelemetry setup in .NET
builder.Services.AddOpenTelemetry()
    .WithTracing(tracing =>
    {
        tracing
            .AddAspNetCoreInstrumentation()   // Track HTTP requests
            .AddHttpClientInstrumentation()    // Track outgoing HTTP calls
            .AddSqlClientInstrumentation()     // Track SQL queries
            .AddOtlpExporter();                // Export to Jaeger/Zipkin
    });
```

### Health Checks (Is my service alive and healthy?)

```csharp
// Program.cs — Add health checks
builder.Services.AddHealthChecks()
    .AddSqlServer(connectionString, name: "database")
    .AddRedis(redisConnection, name: "redis")
    .AddUrlGroup(new Uri("https://api.payment.com/health"), name: "payment-api");

app.MapHealthChecks("/health");

// GET /health → returns:
// { "status": "Healthy", "checks": [
//     { "name": "database", "status": "Healthy" },
//     { "name": "redis", "status": "Healthy" },
//     { "name": "payment-api", "status": "Degraded" }
// ]}

// Kubernetes uses this to restart unhealthy containers automatically
```

### Production Debugging Checklist

```
When something breaks in production:
  1. Check ALERTS — what triggered? (Azure Monitor, PagerDuty)
  2. Check LOGS — filter by time + error level (Seq, Application Insights)
  3. Check TRACES — find the failing request, trace across services
  4. Check METRICS — CPU, memory, request rate, error rate (Grafana)
  5. Check RECENT DEPLOYMENTS — did someone deploy something new?
  6. Check DATABASE — slow queries? Deadlocks? Connection pool exhausted?
  7. FIX or ROLLBACK — apply hotfix or rollback last deployment
  8. POST-MORTEM — write RCA within 48 hours
```

---

## QUICK REVISION

| Concept | Remember |
|---------|---------|
| Slow API? | Measure → Is it DB/code/network? → Fix the bottleneck |
| N+1 problem | 1 query becomes 100 → use Include() or projection |
| Caching | Redis for repeated reads — cache for 5-10 min |
| Logging | Serilog with structured logs — Debug/Info/Warning/Error/Critical |
| Centralized logs | Seq or ELK or Azure Log Analytics — search logs across all services |
| Distributed tracing | Same TraceId across all services — see full request journey |
| Health checks | /health endpoint — Kubernetes uses it to restart unhealthy containers |
| APM | Application Insights auto-tracks requests, DB calls, exceptions |
| RCA | Timeline → Symptoms → Reproduce → Isolate → Root Cause → Fix → Prevent |
| MTTR | Time from failure to recovery — lower is better |
