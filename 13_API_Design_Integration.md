# API Design & Third-Party Integration
## AKSiQ Interview Prep — JD: "RESTful/GraphQL APIs, Payment Gateways, SAP, OKTA"

---

## ONE-LINER DEFINITIONS

| Term | Definition |
|------|-----------|
| **REST API** | Stateless HTTP endpoints that use standard methods (GET, POST, PUT, DELETE) to manage resources |
| **GraphQL** | Client asks for exactly the data it needs in one request — no over-fetching or under-fetching |
| **API Versioning** | Running multiple API versions (v1, v2) so old clients don't break when you change the API |
| **Rate Limiting** | Limiting how many requests a client can make (e.g., 100/minute) to prevent abuse |
| **Idempotency** | Calling the same endpoint twice gives the same result (safe to retry) |
| **Webhook** | A reverse API — instead of you calling them, THEY call YOUR endpoint when something happens |
| **OAuth2** | A protocol that lets users log in with their existing account (Google, OKTA) |
| **API Gateway** | Single entry point for all APIs — handles auth, rate limiting, routing |

---

## Q1: REST API Desi gn Best Practices

```
GOOD API Design:
  GET    /api/orders              → Get all orders (with pagination)
  GET    /api/orders/123          → Get order 123
  POST   /api/orders              → Create a new order
  PUT    /api/orders/123          → Replace order 123
  PATCH  /api/orders/123          → Partially update order 123
  DELETE /api/orders/123          → Delete order 123

  GET    /api/orders/123/items    → Get items of order 123 (nested resource)
  POST   /api/orders/123/items    → Add item to order 123

BAD API Design:
  GET    /api/getOrders           → Don't use verbs in URL
  POST   /api/createOrder         → HTTP method IS the verb
  GET    /api/order               → Use plural nouns (orders, not order)
```

### Pagination, Filtering, Sorting

```
GET /api/orders?page=2&pageSize=20&status=active&sort=createdDate&order=desc

Response:
{
  "data": [...],
  "pagination": {
    "currentPage": 2,
    "pageSize": 20,
    "totalCount": 156,
    "totalPages": 8
  }
}
```

```csharp
[HttpGet]
public async Task<ActionResult<PagedResult<OrderDto>>> GetAll(
    [FromQuery] int page = 1,
    [FromQuery] int pageSize = 20,
    [FromQuery] string? status = null,
    [FromQuery] string sort = "createdDate",
    [FromQuery] string order = "desc")
{
    var result = await _service.GetOrdersAsync(page, pageSize, status, sort, order);
    return Ok(result);
}
```

---

## Q2: REST vs GraphQL

| Feature | REST | GraphQL |
|---------|------|---------|
| Endpoints | Many (/orders, /customers, /products) | ONE (/graphql) |
| Data fetching | Server decides what to return | Client asks for exactly what it needs |
| Over-fetching | Returns all fields even if you need only 2 | Returns only requested fields |
| Under-fetching | Need multiple requests to get related data | One request gets everything |
| Caching | Easy (HTTP caching) | Harder (need special tools) |

```graphql
# GraphQL query — client says exactly what it needs
query {
  order(id: 123) {
    orderNumber
    total
    customer {
      name
      email
    }
    items {
      productName
      quantity
    }
  }
}
```

**When to use which:**
- **REST:** Standard CRUD APIs, public APIs, simple data shapes
- **GraphQL:** Complex nested data, mobile apps (bandwidth matters), dashboard with many data sources

---

## Q3: API Error Handling — Standard Response Format

```csharp
// Consistent error response
public class ApiResponse<T>
{
    public bool Success { get; set; }
    public T? Data { get; set; }
    public string? Message { get; set; }
    public List<string>? Errors { get; set; }
}

// Success: 200
{
    "success": true,
    "data": { "id": 1, "orderNumber": "ORD-001" },
    "message": null,
    "errors": null
}

// Validation Error: 400
{
    "success": false,
    "data": null,
    "message": "Validation failed",
    "errors": ["Customer name is required", "Total must be positive"]
}

// Not Found: 404
{
    "success": false,
    "data": null,
    "message": "Order not found",
    "errors": null
}
```

---

## Q4: Retry & Error Handling with Polly

```csharp
// Polly — resilience library for .NET

// Retry: try 3 times with exponential backoff
builder.Services.AddHttpClient("PaymentGateway")
    .AddTransientHttpErrorPolicy(p =>
        p.WaitAndRetryAsync(3, attempt =>
            TimeSpan.FromSeconds(Math.Pow(2, attempt)))); // 2s, 4s, 8s

// Circuit Breaker: stop calling after 5 failures
builder.Services.AddHttpClient("PaymentGateway")
    .AddTransientHttpErrorPolicy(p =>
        p.CircuitBreakerAsync(5, TimeSpan.FromSeconds(30)));

// Combine both
builder.Services.AddHttpClient("PaymentGateway")
    .AddTransientHttpErrorPolicy(p => p.WaitAndRetryAsync(3,
        attempt => TimeSpan.FromSeconds(Math.Pow(2, attempt))))
    .AddTransientHttpErrorPolicy(p =>
        p.CircuitBreakerAsync(5, TimeSpan.FromSeconds(30)));
```

---

## Q5: Third-Party Integration Patterns

### Payment Gateway Integration (Stripe Example)

```csharp
public class StripePaymentService : IPaymentService
{
    private readonly HttpClient _httpClient;

    public async Task<PaymentResult> ChargeAsync(PaymentRequest request)
    {
        try
        {
            var response = await _httpClient.PostAsJsonAsync("/v1/charges", new
            {
                amount = (int)(request.Amount * 100), // Stripe uses cents
                currency = "usd",
                source = request.Token
            });

            if (response.IsSuccessStatusCode)
            {
                var result = await response.Content.ReadFromJsonAsync<StripeCharge>();
                return new PaymentResult { Success = true, TransactionId = result.Id };
            }

            var error = await response.Content.ReadAsStringAsync();
            _logger.LogError("Stripe charge failed: {Error}", error);
            return new PaymentResult { Success = false, Error = error };
        }
        catch (HttpRequestException ex)
        {
            _logger.LogError(ex, "Stripe API connection failed");
            return new PaymentResult { Success = false, Error = "Payment service unavailable" };
        }
    }
}
```

### Webhook Handling

```csharp
// Receive webhook from external service (e.g., payment confirmation)
[HttpPost("webhooks/stripe")]
public async Task<IActionResult> HandleStripeWebhook()
{
    // 1. Read raw body
    var json = await new StreamReader(Request.Body).ReadToEndAsync();

    // 2. Verify signature (CRITICAL — prevent fake webhooks)
    var signature = Request.Headers["Stripe-Signature"];
    var isValid = StripeWebhookHelper.VerifySignature(json, signature, _webhookSecret);
    if (!isValid) return BadRequest("Invalid signature");

    // 3. Process the event
    var stripeEvent = JsonSerializer.Deserialize<StripeEvent>(json);
    switch (stripeEvent.Type)
    {
        case "payment_intent.succeeded":
            await _orderService.MarkAsPaidAsync(stripeEvent.Data.OrderId);
            break;
        case "payment_intent.failed":
            await _orderService.MarkAsFailedAsync(stripeEvent.Data.OrderId);
            break;
    }

    // 4. Always return 200 (otherwise they'll retry)
    return Ok();
}
```

---

## Q6: SAP Integration (AKSiQ JD mentions this)

**What is SAP?** Enterprise software for business processes (finance, HR, supply chain). Many banks use it.

**How to integrate:**
1. **SAP OData APIs** — SAP exposes REST-like APIs. Call them like any HTTP API.
2. **SAP RFC (Remote Function Call)** — Direct function calls using SAP .NET Connector.
3. **Middleware/ESB** — Use a message broker between your app and SAP.

```csharp
// SAP OData API call
public async Task<SapOrder> GetSapOrderAsync(string orderId)
{
    var response = await _httpClient.GetAsync(
        $"https://sap-server/sap/opu/odata/sap/API_SALES_ORDER/A_SalesOrder('{orderId}')");

    response.EnsureSuccessStatusCode();
    return await response.Content.ReadFromJsonAsync<SapOrder>();
}
```

**Your answer:** "I haven't worked directly with SAP, but I've integrated with multiple third-party APIs at CodeForce and Inseyab. The pattern is the same — HTTP client, authentication, error handling, retry logic with Polly, and structured logging of all integration calls."

---

## Q7: Idempotency in APIs

**What:** Calling the same endpoint twice should give the same result — safe to retry.

```
GET  /api/orders/123     → Always returns same order (naturally idempotent)
PUT  /api/orders/123     → Always sets the same values (naturally idempotent)
DELETE /api/orders/123   → First call deletes, second returns 404 (idempotent)

POST /api/orders         → Creates a NEW order each time (NOT idempotent!)
```

**Make POST idempotent with Idempotency Key:**

```csharp
[HttpPost]
public async Task<IActionResult> Create(
    [FromHeader(Name = "Idempotency-Key")] string idempotencyKey,
    [FromBody] CreateOrderRequest request)
{
    // Check if this key was already used
    var existing = await _cache.GetAsync<OrderDto>($"idempotency:{idempotencyKey}");
    if (existing != null)
        return Ok(existing); // Return same result — don't create duplicate

    var order = await _service.CreateAsync(request);

    // Store result with the idempotency key
    await _cache.SetAsync($"idempotency:{idempotencyKey}", order, TimeSpan.FromHours(24));

    return CreatedAtAction(nameof(GetById), new { id = order.Id }, order);
}
```

---

## QUICK REVISION

| Concept | Remember |
|---------|---------|
| REST | Nouns in URL (not verbs), use HTTP methods, proper status codes |
| GraphQL | One endpoint, client picks exactly what data it needs |
| Pagination | page + pageSize + totalCount in response |
| Polly | Retry (exponential backoff) + Circuit Breaker (stop calling failed service) |
| Webhooks | External service calls YOUR endpoint — verify signature, return 200 |
| Idempotency | Same request twice = same result. Use idempotency keys for POST. |
| Error format | Consistent { success, data, message, errors } across all endpoints |
