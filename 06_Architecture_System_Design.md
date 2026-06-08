# Architecture & System Design (HLD/LLD)
## AKSiQ Interview Prep — JD: "Translate business requirements into HLD/LLD"

---

## ONE-LINER DEFINITIONS

| Term | Definition |
|------|-----------|
| **HLD** | High-Level Design — big picture: what components exist and how they talk to each other |
| **LLD** | Low-Level Design — the details: classes, methods, database schema, API contracts |
| **Microservices** | Split your app into small independent services — each deploys and scales on its own |
| **Monolith** | One big application with everything inside — simpler but harder to scale parts independently |
| **Event-Driven** | Services communicate by publishing events — no direct calls between services |
| **CQRS** | Separate your read operations from write operations (different models/databases) |
| **Saga Pattern** | Handle multi-service transactions — each step has an undo if something fails |
| **Circuit Breaker** | Stop calling a failing service to prevent cascade failure — try again later |
| **API Gateway** | Single entry point for all clients — handles auth, rate limiting, routing |
| **CAP Theorem** | In distributed systems, pick 2 of 3: Consistency, Availability, Partition Tolerance |

---

## Q1: What is HLD (High-Level Design)?

**HLD = Big picture: what boxes exist and how they connect. No code details.**

```
Example: Order Management System HLD

┌──────────┐     ┌─────────────┐     ┌──────────────┐
│  Client   │────→│ API Gateway  │────→│ Order Service │
│ (Angular) │     │  (Auth/Rate  │     │  (.NET Core)  │
└──────────┘     │   Limiting)  │     └──────┬───────┘
                  └─────────────┘            │
                                    ┌────────┼────────┐
                              ┌─────▼───┐  ┌─▼────┐  ┌▼──────────┐
                              │ SQL     │  │Redis │  │ RabbitMQ   │
                              │ Server  │  │Cache │  │ (events)   │
                              └─────────┘  └──────┘  └─────┬──────┘
                                                           │
                                                    ┌──────▼──────┐
                                                    │ Email Service│
                                                    │ Notification │
                                                    └─────────────┘
```

**HLD includes:**
- System components (services, databases, caches, queues)
- Communication between them (REST, gRPC, message queues)
- Data flow (how a request moves through the system)
- Technology choices (SQL Server, Redis, RabbitMQ)

---

## Q2: What is LLD (Low-Level Design)?

**What:** Detailed design — class diagrams, database schema, API contracts, method signatures.

```
LLD for Order Service:

Classes:
├── Controllers/
│   └── OrdersController (REST endpoints)
├── Services/
│   ├── IOrderService (interface)
│   └── OrderService (business logic)
├── Repositories/
│   ├── IOrderRepository (interface)
│   └── SqlOrderRepository (data access)
├── Models/
│   ├── Order (entity)
│   ├── OrderItem (entity)
│   └── OrderStatus (enum)
├── DTOs/
│   ├── CreateOrderRequest
│   ├── UpdateOrderRequest
│   └── OrderResponse
└── Validators/
    └── CreateOrderValidator (FluentValidation)

API Contracts:
  GET    /api/orders              → List<OrderResponse>
  GET    /api/orders/{id}         → OrderResponse
  POST   /api/orders              → OrderResponse (201)
  PUT    /api/orders/{id}         → NoContent (204)
  DELETE /api/orders/{id}         → NoContent (204)

Database Schema:
  Orders (Id, OrderNumber, CustomerId, Total, Status, CreatedDate)
  OrderItems (Id, OrderId, ProductId, Quantity, UnitPrice)
```

---

## Q3: Microservices vs Monolith

| Feature | Monolith | Microservices |
|---------|----------|--------------|
| Deployment | One app, one deploy | Each service deploys independently |
| Scaling | Scale entire app | Scale only the busy service |
| Team | One team works on everything | Each team owns a service |
| Complexity | Simple to start | Complex (networking, observability) |
| Data | One shared database | Each service has its own database |

**When to choose:**
- **Monolith:** Small team, new product, need to move fast, < 5 developers
- **Microservices:** Large team, different scaling needs, independent deployments needed

**Your answer:** "At CodeForce, we used microservices because different services had different scaling needs — the order processing service handled 10x more traffic than the reporting service. Each service had its own database and communicated through Dapr."

---

## Q4: Layered Architecture (Most Common)

```
┌────────────────────────────┐
│   Presentation Layer        │  Controllers, API endpoints
├────────────────────────────┤
│   Application Layer         │  Services, business logic, DTOs
├────────────────────────────┤
│   Domain Layer              │  Entities, interfaces, business rules
├────────────────────────────┤
│   Infrastructure Layer      │  Database, external services, caching
└────────────────────────────┘

Rule: Each layer only talks to the layer BELOW it.
Controller → Service → Repository → Database (never skip layers)
```

---

## Q5: Event-Driven Architecture

**What:** Services communicate by publishing events. No direct calls.

```
Order Created → Publish "OrderCreated" event to message bus
                    ↓
    ┌───────────────┼──────────────────┐
    ↓               ↓                  ↓
Inventory       Email Service     Analytics
Service         sends             records
deducts stock   confirmation      the sale
```

**Benefits:**
- Services are DECOUPLED (Order Service doesn't know about Email Service)
- If Email Service is down, order still works (message waits in queue)
- Easy to add new subscribers (just listen to the event)

**Your experience:** "At CodeForce, we used event-driven architecture with Dapr's pub/sub component. When an order was placed, we published an event that triggered inventory update, email notification, and analytics — all independently."

---

## Q6: CQRS (Command Query Responsibility Segregation)

**What:** Separate your READ model from your WRITE model.

```
WRITE side (Command):                READ side (Query):
User → API → Command Handler         User → API → Query Handler
         → Validate                           → Read from optimized view/cache
         → Business logic                     → Return DTO
         → Save to write DB                   → Fast, denormalized data
         → Publish event
```

**When to use:** When reads and writes have very different requirements. Like a bank: writing a transaction needs ACID, but viewing your balance just needs a fast read.

### CQRS Code Example (.NET)

```csharp
// ===== COMMAND SIDE (Write) =====

// Command — a request to change something
public record CreateOrderCommand(string CustomerId, List<OrderItemDto> Items);

// Command Handler — validates and writes to the WRITE database
public class CreateOrderHandler : IRequestHandler<CreateOrderCommand, Guid>
{
    private readonly WriteDbContext _writeDb;
    private readonly IEventBus _eventBus;

    public CreateOrderHandler(WriteDbContext writeDb, IEventBus eventBus)
    {
        _writeDb = writeDb;
        _eventBus = eventBus;
    }

    public async Task<Guid> Handle(CreateOrderCommand cmd, CancellationToken ct)
    {
        // Business logic & validation
        var order = new Order
        {
            Id = Guid.NewGuid(),
            CustomerId = cmd.CustomerId,
            Status = OrderStatus.Created,
            Items = cmd.Items.Select(i => new OrderItem
            {
                ProductId = i.ProductId,
                Quantity = i.Quantity,
                UnitPrice = i.UnitPrice
            }).ToList(),
            Total = cmd.Items.Sum(i => i.Quantity * i.UnitPrice),
            CreatedDate = DateTime.UtcNow
        };

        _writeDb.Orders.Add(order);
        await _writeDb.SaveChangesAsync(ct);

        // Publish event so the READ side can update its denormalized view
        await _eventBus.PublishAsync(new OrderCreatedEvent(order.Id, order.CustomerId, order.Total));

        return order.Id;
    }
}

// ===== QUERY SIDE (Read) =====

// Query — a request to read something
public record GetOrdersByCustomerQuery(string CustomerId);

// Query Handler — reads from the READ database (denormalized, fast)
public class GetOrdersByCustomerHandler : IRequestHandler<GetOrdersByCustomerQuery, List<OrderSummaryDto>>
{
    private readonly ReadDbContext _readDb; // Separate DB or read-optimized view

    public GetOrdersByCustomerHandler(ReadDbContext readDb)
    {
        _readDb = readDb;
    }

    public async Task<List<OrderSummaryDto>> Handle(GetOrdersByCustomerQuery query, CancellationToken ct)
    {
        // No joins, no complex queries — data is already denormalized for fast reads
        return await _readDb.OrderSummaries
            .Where(o => o.CustomerId == query.CustomerId)
            .OrderByDescending(o => o.CreatedDate)
            .ToListAsync(ct);
    }
}

// Event Handler — keeps the READ database in sync with the WRITE database
public class OrderCreatedEventHandler : IEventHandler<OrderCreatedEvent>
{
    private readonly ReadDbContext _readDb;

    public async Task Handle(OrderCreatedEvent evt)
    {
        // Update the denormalized read model
        _readDb.OrderSummaries.Add(new OrderSummaryDto
        {
            OrderId = evt.OrderId,
            CustomerId = evt.CustomerId,
            Total = evt.Total,
            Status = "Created",
            CreatedDate = DateTime.UtcNow
        });
        await _readDb.SaveChangesAsync();
    }
}

// ===== CONTROLLER — routes commands vs queries =====
[ApiController]
[Route("api/orders")]
public class OrdersController : ControllerBase
{
    private readonly IMediator _mediator; // MediatR library

    public OrdersController(IMediator mediator) => _mediator = mediator;

    [HttpPost]  // COMMAND — write side
    public async Task<IActionResult> Create(CreateOrderCommand cmd)
    {
        var orderId = await _mediator.Send(cmd);
        return CreatedAtAction(nameof(GetByCustomer), new { id = orderId }, null);
    }

    [HttpGet("customer/{customerId}")]  // QUERY — read side
    public async Task<IActionResult> GetByCustomer(string customerId)
    {
        var orders = await _mediator.Send(new GetOrdersByCustomerQuery(customerId));
        return Ok(orders);
    }
}
```

**Key takeaway:** Write side has full validation & business logic → saves to normalized DB → publishes event. Read side listens to events → updates a denormalized/flat table → serves fast queries. They can even use **different databases** (SQL for writes, Redis/Elasticsearch for reads).

---

## Q7: API Gateway Pattern

**What:** Single entry point for all clients. Handles cross-cutting concerns.

```
Mobile App  ─┐
              ├──→ [API Gateway] ──→ Order Service
Web App    ──┤     - Authentication   User Service
              │     - Rate Limiting    Payment Service
3rd Party  ──┘     - Load Balancing   Notification Service
                   - Logging
                   - SSL Termination
```

**Tools:** Azure API Management, Kong, Ocelot (.NET), YARP (.NET).

---

## Q8: CAP Theorem

**What:** In a distributed system, you can only guarantee 2 of 3:

| Letter | Meaning | Example |
|--------|---------|---------|
| **C** — Consistency | Every read gets the latest write | Bank balance always correct |
| **A** — Availability | System always responds (even if not latest data) | Facebook shows posts even if one server is down |
| **P** — Partition Tolerance | System works even if network between nodes fails | Must have this in any distributed system |

**Real choice:** Since P is mandatory in distributed systems:
- **CP** (Consistency + Partition): Banking — always correct, might be temporarily unavailable
- **AP** (Availability + Partition): Social media — always available, might show slightly stale data

---

## Q9: Circuit Breaker Pattern

**What:** If a service keeps failing, STOP calling it for a while instead of wasting resources.

```
States:
[CLOSED]  → Normal, requests pass through
     ↓ (failures exceed threshold)
[OPEN]    → All requests immediately fail (don't call the broken service)
     ↓ (after timeout period)
[HALF-OPEN] → Let ONE request through to test
     ↓ (if succeeds → CLOSED, if fails → OPEN again)
```

```csharp
// Using Polly in .NET
builder.Services.AddHttpClient("PaymentService")
    .AddTransientHttpErrorPolicy(p =>
        p.CircuitBreakerAsync(
            handledEventsAllowedBeforeBreaking: 5,   // After 5 failures
            durationOfBreak: TimeSpan.FromSeconds(30) // Stop calling for 30s
        ));
```

---

## Q10: Saga Pattern (Distributed Transactions)

**What:** When a transaction spans multiple services, each step has an UNDO.

```
Create Order → Deduct Inventory → Charge Payment → Send Confirmation
                                        ↓
                                   Payment FAILS!
                                        ↓
               Undo: Restore Inventory ← Undo: Cancel Order

Each step has a compensating action (undo).
```

**Two types:**
- **Choreography:** Each service listens to events and reacts (simpler, harder to track)
- **Orchestration:** A central coordinator tells each service what to do (easier to track)

### Saga Code Example — Orchestration (.NET)

```csharp
// ===== SAGA ORCHESTRATOR — the central coordinator =====
public class OrderSagaOrchestrator
{
    private readonly IOrderService _orderService;
    private readonly IInventoryService _inventoryService;
    private readonly IPaymentService _paymentService;
    private readonly INotificationService _notificationService;

    public OrderSagaOrchestrator(
        IOrderService orderService,
        IInventoryService inventoryService,
        IPaymentService paymentService,
        INotificationService notificationService)
    {
        _orderService = orderService;
        _inventoryService = inventoryService;
        _paymentService = paymentService;
        _notificationService = notificationService;
    }

    public async Task<SagaResult> ExecuteOrderSaga(CreateOrderRequest request)
    {
        Guid? orderId = null;
        bool inventoryReserved = false;
        string? paymentId = null;

        try
        {
            // Step 1: Create Order
            orderId = await _orderService.CreateOrderAsync(request);

            // Step 2: Reserve Inventory
            inventoryReserved = await _inventoryService.ReserveStockAsync(orderId.Value, request.Items);

            // Step 3: Charge Payment
            paymentId = await _paymentService.ChargeAsync(orderId.Value, request.Total);

            // Step 4: Send Confirmation (no undo needed for notifications)
            await _notificationService.SendOrderConfirmationAsync(orderId.Value);

            return SagaResult.Success(orderId.Value);
        }
        catch (Exception ex)
        {
            // ===== COMPENSATING ACTIONS (undo in reverse order) =====

            // Undo Step 3: Refund payment if it was charged
            if (paymentId != null)
                await _paymentService.RefundAsync(paymentId);

            // Undo Step 2: Release inventory if it was reserved
            if (inventoryReserved)
                await _inventoryService.ReleaseStockAsync(orderId!.Value, request.Items);

            // Undo Step 1: Cancel the order if it was created
            if (orderId != null)
                await _orderService.CancelOrderAsync(orderId.Value, reason: ex.Message);

            return SagaResult.Failed(ex.Message);
        }
    }
}

// ===== EACH SERVICE has a DO and an UNDO =====

public interface IInventoryService
{
    Task<bool> ReserveStockAsync(Guid orderId, List<OrderItem> items);  // DO
    Task ReleaseStockAsync(Guid orderId, List<OrderItem> items);        // UNDO (compensate)
}

public interface IPaymentService
{
    Task<string> ChargeAsync(Guid orderId, decimal amount);  // DO
    Task RefundAsync(string paymentId);                       // UNDO (compensate)
}

public interface IOrderService
{
    Task<Guid> CreateOrderAsync(CreateOrderRequest request);          // DO
    Task CancelOrderAsync(Guid orderId, string reason);               // UNDO (compensate)
}

// ===== SAGA RESULT =====
public class SagaResult
{
    public bool IsSuccess { get; init; }
    public Guid? OrderId { get; init; }
    public string? Error { get; init; }

    public static SagaResult Success(Guid orderId) => new() { IsSuccess = true, OrderId = orderId };
    public static SagaResult Failed(string error) => new() { IsSuccess = false, Error = error };
}

// ===== USAGE IN CONTROLLER =====
[HttpPost("api/orders")]
public async Task<IActionResult> PlaceOrder(CreateOrderRequest request)
{
    var result = await _sagaOrchestrator.ExecuteOrderSaga(request);

    if (result.IsSuccess)
        return Ok(new { OrderId = result.OrderId });

    return BadRequest(new { Error = result.Error });
    // All partial work has already been rolled back by compensating actions
}
```

**Key takeaway:** Each saga step has a matching **compensating action** (undo). If step 3 fails, steps 2 and 1 are undone in reverse order. The orchestrator coordinates everything — unlike choreography where each service reacts to events independently.

---

## Q11: System Design Interview Template

When Mirza asks "Design X":

```
Step 1: CLARIFY (2 min)
  - How many users? What scale?
  - What features are in scope?
  - Any specific requirements (real-time, consistency)?

Step 2: HIGH-LEVEL DESIGN (5 min)
  - Draw boxes: Client → API → Service → Database
  - Identify main components

Step 3: DATABASE DESIGN (3 min)
  - Key tables, columns, relationships
  - SQL vs NoSQL decision

Step 4: API DESIGN (3 min)
  - Key endpoints with HTTP methods
  - Request/response shapes

Step 5: DEEP DIVE (5 min)
  - Pick 1-2 hard parts and go deep
  - Caching strategy, scaling, edge cases

Step 6: TRADE-OFFS (2 min)
  - "I chose X because... but the trade-off is..."
```

### Example: "Design an AML Transaction Monitoring System" (AKSiQ relevant!)

> **AML = Anti-Money Laundering** — regulations and systems that detect and prevent money laundering, terrorist financing, and financial fraud.

```
Components:
[Bank Systems] → [Event Ingestion (Kafka)] → [Rule Engine Service]
                                                      ↓
                                              [Alert Service] → [SQL Server]
                                                      ↓
                                              [Dashboard (Angular)] ← [API (.NET)]

Key decisions:
- Kafka for real-time transaction streaming (millions per day)
- Rule Engine evaluates each transaction against AML rules
- Alerts stored in SQL Server with full audit trail
- Redis cache for customer risk profiles (fast lookups)
- Angular dashboard for compliance officers to review alerts
```

---

## QUICK REVISION

| Concept | Remember |
|---------|---------|
| HLD | Big picture: components, communication, technology choices |
| LLD | Details: classes, methods, database schema, API contracts |
| Microservices | Independent services, own databases, communicate via API/events |
| Layered | Presentation → Application → Domain → Infrastructure |
| Event-Driven | Services communicate via events (decoupled) |
| CQRS | Separate read and write models |
| CAP | CP (banking) or AP (social media) — can't have all 3 |
| Circuit Breaker | Stop calling failing service, try again later |
| Saga | Distributed transaction with undo steps |
