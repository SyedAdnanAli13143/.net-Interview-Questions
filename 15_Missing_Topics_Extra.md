# Extra Topics — Gaps from JD Cross-Check
## AKSiQ Interview Prep — Topics not covered in Files 01-14

---

## 1. AZURE DATA STORAGE (JD mentions this, Mirza is Azure certified)

| Service | What It Is | When to Use |
|---------|-----------|-------------|
| **Azure Blob Storage** | Store files (images, PDFs, backups) in the cloud | File uploads, document storage, backups |
| **Azure Cosmos DB** | Globally-distributed NoSQL database by Microsoft | Multi-region apps, flexible schema, low-latency reads |
| **Azure Table Storage** | Simple key-value store, cheap | Config data, logs, simple lookups |
| **Azure SQL Database** | SQL Server as a managed cloud service | Same as SQL Server but no infrastructure management |

```csharp
// Azure Blob Storage — upload a file
var blobClient = new BlobClient(connectionString, "documents", "invoice.pdf");
await blobClient.UploadAsync(fileStream, overwrite: true);

// Download
var downloadResult = await blobClient.DownloadContentAsync();
```

---

## 2. COSMOS DB / MONGODB (NoSQL)

**Cosmos DB = Azure's globally-distributed NoSQL database. JSON documents instead of rows.**

```csharp
// Cosmos DB with .NET
var container = cosmosClient.GetContainer("MyDatabase", "Orders");

// Create document
var order = new { id = "order-001", customer = "Adnan", total = 99.99, items = new[] { ... } };
await container.CreateItemAsync(order, new PartitionKey(order.customer));

// Query — SQL-like syntax on JSON documents
var query = new QueryDefinition("SELECT * FROM c WHERE c.customer = @name")
    .WithParameter("@name", "Adnan");
var iterator = container.GetItemQueryIterator<Order>(query);
```

### SQL Server vs Cosmos DB vs MongoDB

| Feature | SQL Server | Cosmos DB | MongoDB |
|---------|-----------|-----------|---------|
| Data model | Tables, rows, columns | JSON documents | JSON documents |
| Schema | Fixed (must define columns) | Flexible (any JSON) | Flexible |
| Relationships | JOINs | No JOINs (denormalize) | No JOINs |
| Scaling | Vertical (bigger server) | Horizontal (auto-scales globally) | Horizontal (sharding) |
| Best for | Complex relationships, transactions | Global apps, low latency | Flexible schema, rapid development |
| Cost | Predictable | Pay per request unit | Self-hosted or Atlas (cloud) |

**Your answer:** "I primarily use SQL Server for relational data with EF Core. For document storage or flexible schemas, I'd use Cosmos DB since AKSiQ is on Azure. My interviewer Mirza has Cosmos DB experience, so I should mention I understand the partition key strategy and consistency levels."

---

## 3. CONCURRENCY PATTERNS (Beyond async/await)

```csharp
// LOCK — prevent two threads from accessing shared data at the same time
private static readonly object _lock = new object();
private int _counter = 0;

public void Increment()
{
    lock (_lock)
    {
        _counter++; // Only one thread at a time
    }
}

// SEMAPHORE — allow N threads at a time (like a parking lot with N spots)
private static readonly SemaphoreSlim _semaphore = new SemaphoreSlim(5); // 5 at a time

public async Task ProcessAsync()
{
    await _semaphore.WaitAsync(); // Wait for a spot
    try
    {
        await DoWorkAsync();
    }
    finally
    {
        _semaphore.Release(); // Free the spot
    }
}

// CONCURRENT COLLECTIONS — thread-safe collections
var dict = new ConcurrentDictionary<string, int>();
dict.TryAdd("key", 1);
dict.AddOrUpdate("key", 1, (k, old) => old + 1);

var queue = new ConcurrentQueue<Order>();
queue.Enqueue(order);
queue.TryDequeue(out var item);

// CHANNELS — producer-consumer pattern (modern .NET)
var channel = Channel.CreateBounded<Order>(100);

// Producer
await channel.Writer.WriteAsync(order);

// Consumer
await foreach (var item in channel.Reader.ReadAllAsync())
{
    await ProcessOrderAsync(item);
}
```

### Concurrency vs Parallelism

| Concept | What | Example |
|---------|------|---------|
| **Concurrency** | Handle multiple tasks by switching between them (one core) | A waiter serving 5 tables — switches between them |
| **Parallelism** | Do multiple tasks at the SAME TIME (multiple cores) | 5 waiters each serving 1 table simultaneously |

---

## 4. CODE QUALITY — Code Smells, Cyclomatic Complexity, Linters

### Common Code Smells

| Smell | What It Is | Fix |
|-------|-----------|-----|
| **Long method** | Method > 30 lines | Extract into smaller methods |
| **God class** | One class does everything | Split by responsibility (SRP) |
| **Duplicate code** | Same logic in multiple places | Extract to shared method/service |
| **Magic numbers** | `if (status == 3)` — what is 3? | Use constants or enums: `if (status == OrderStatus.Completed)` |
| **Deep nesting** | 4+ levels of if/else | Use guard clauses (return early) |
| **Long parameter list** | Method takes 6+ parameters | Use a request/options object |

### Guard Clauses (Fix Deep Nesting)

```csharp
// BAD: Deep nesting
public void Process(Order order)
{
    if (order != null)
    {
        if (order.Items.Count > 0)
        {
            if (order.Status == "Active")
            {
                // actual logic buried 3 levels deep
            }
        }
    }
}

// GOOD: Guard clauses — return early
public void Process(Order order)
{
    if (order is null) return;
    if (order.Items.Count == 0) return;
    if (order.Status != "Active") return;

    // actual logic at top level — clean and readable
}
```

### Cyclomatic Complexity

**What:** Number of independent paths through your code. More if/else/switch = higher complexity.

| Complexity | Rating | Action |
|-----------|--------|--------|
| 1-10 | Low (good) | No action |
| 11-20 | Moderate | Consider refactoring |
| 21-50 | High | Must refactor |
| 50+ | Very high | Definitely refactor |

### Static Analysis Tools

| Tool | What It Does |
|------|-------------|
| **SonarQube** | Full code quality platform — bugs, smells, coverage, vulnerabilities |
| **StyleCop** | Enforces C# coding conventions |
| **Roslyn Analyzers** | Built into .NET, warns at compile time |
| **dotnet format** | Auto-formats code to match .editorconfig |
| **ESLint** | JavaScript/TypeScript linting (for Angular) |

---

## 5. GRAPHQL (Practical Implementation in .NET)

```csharp
// Using HotChocolate (popular .NET GraphQL library)

// Define query type
public class Query
{
    public IQueryable<Order> GetOrders([Service] AppDbContext context)
        => context.Orders;

    public async Task<Order?> GetOrder(int id, [Service] AppDbContext context)
        => await context.Orders.FindAsync(id);
}

// Define mutation (write operations)
public class Mutation
{
    public async Task<Order> CreateOrder(CreateOrderInput input, [Service] AppDbContext context)
    {
        var order = new Order { CustomerName = input.CustomerName, Total = input.Total };
        context.Orders.Add(order);
        await context.SaveChangesAsync();
        return order;
    }
}

// Program.cs
builder.Services.AddGraphQLServer()
    .AddQueryType<Query>()
    .AddMutationType<Mutation>()
    .AddProjections()
    .AddFiltering()
    .AddSorting();

app.MapGraphQL(); // Endpoint: /graphql
```

```graphql
# Client query — only get what you need
query {
  orders(where: { status: { eq: "Active" } }, order: { createdDate: DESC }) {
    id
    orderNumber
    total
    customer {
      name
    }
  }
}
```

---

## 6. TECHNICAL DESIGN DOCUMENT (How to Write One)

```markdown
# Technical Design Document: [Feature Name]

## 1. Overview
What are we building and why?

## 2. Requirements
- Functional: What must it do?
- Non-functional: Performance, security, scalability

## 3. High-Level Design
- Architecture diagram
- Component list and responsibilities
- Data flow

## 4. Low-Level Design
- Class/interface diagrams
- Database schema changes
- API endpoints

## 5. Trade-offs & Alternatives
- Why did we choose this approach?
- What alternatives were considered?

## 6. Testing Strategy
- What will be unit tested?
- What needs integration tests?

## 7. Deployment Plan
- Migration steps
- Rollback plan
- Feature flags needed?

## 8. Open Questions
- Anything unresolved?
```

---

## 7. jQuery, Node, NPM (Brief — JD mentions these)

| Tool | What You Say |
|------|-------------|
| **jQuery** | "I've used jQuery in legacy projects for DOM manipulation and AJAX calls. In modern Angular projects, we don't need it — Angular handles everything jQuery used to do." |
| **Node.js** | "I use Node.js as the runtime for Angular CLI, build tools, and npm package management. I've also worked with it for tooling scripts." |
| **NPM** | "NPM is the package manager I use for frontend dependencies — installing Angular packages, managing versions, running build scripts with `npm run build`." |

---

## 8. POWER AUTOMATE (Mirza knows this)

**What:** Microsoft's no-code/low-code automation tool — connects apps and automates workflows.

**Example:** When a new order is created in your system → Power Automate sends a Teams notification + updates a SharePoint list + sends an email.

**Your answer:** "I haven't built Power Automate flows directly, but I understand the concept — it's like Azure Logic Apps with a visual designer. I've built similar automation through code with message queues and event-driven patterns."

---

## 9. POC (Proof of Concept) / Technical Spike

**What they mean:**
- **POC:** Build a small working prototype to prove an approach works before committing
- **Technical Spike:** Time-boxed research to answer a specific technical question

**Your answer:** "Before implementing the RAG pipeline at Inseyab, I did a POC comparing Pinecone vs FAISS for vector storage. I tested both with our actual data, measured query speed and accuracy, and presented results to the team. Based on the POC, we chose FAISS for development and Pinecone for production."

---

## QUICK REVISION

| Topic | One-Liner |
|-------|----------|
| Blob Storage | Azure file storage — for documents, images, backups |
| Cosmos DB | Azure NoSQL — globally distributed, JSON documents, auto-scales |
| lock/Semaphore | Control how many threads access shared resources at once |
| ConcurrentDictionary | Thread-safe dictionary — safe to read/write from multiple threads |
| Code smells | Signs of bad code: long methods, deep nesting, duplicate code, magic numbers |
| Cyclomatic complexity | Number of paths through code — keep under 10 |
| SonarQube | Code quality scanner — finds bugs, smells, vulnerabilities |
| GraphQL | One endpoint, client asks for exactly the fields it needs |
| HotChocolate | Popular .NET GraphQL library |
| Technical design doc | Overview → Requirements → HLD → LLD → Trade-offs → Testing → Deployment |
| POC | Small prototype to prove an approach works before full implementation |
