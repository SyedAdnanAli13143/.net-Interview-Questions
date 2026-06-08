# SQL Server — Schema Design, Indexing & Optimization
## AKSiQ Interview Prep — JD requires: SQL Server, Query Optimization

---

## ONE-LINER DEFINITIONS

| Term | Definition |
|------|-----------|
| **Clustered Index** | Table is physically sorted by this column — only ONE per table (usually the Primary Key) |
| **Non-Clustered Index** | A separate lookup structure pointing to rows — like an index at the back of a book |
| **Covering Index** | An index that includes all columns a query needs — no need to look at the actual table |
| **Normalization** | Organizing tables to remove duplicate data (1NF → 2NF → 3NF) |
| **Denormalization** | Intentionally adding redundancy for faster reads (used in reporting/dashboards) |
| **CTE** | Common Table Expression — a temporary named result set that makes complex queries readable |
| **Window Function** | Functions like ROW_NUMBER, RANK that calculate across a set of rows without grouping |
| **Transaction** | A group of operations that all succeed or all fail (ACID) |
| **Deadlock** | Two transactions waiting for each other forever — SQL Server kills one |
| **Execution Plan** | SQL Server's step-by-step plan for running your query — shows where time is spent |

---

## Q1: How do you design a database schema?

**Steps:**
1. Identify entities (Users, Orders, Products)
2. Define relationships (one-to-many, many-to-many)
3. Normalize to 3NF (remove redundancy)
4. Add indexes for common queries
5. Denormalize WHERE performance demands it

### Example: E-Commerce Schema

```sql
-- Customers table
CREATE TABLE Customers (
    Id INT IDENTITY(1,1) PRIMARY KEY,
    FullName NVARCHAR(100) NOT NULL,
    Email NVARCHAR(255) NOT NULL,
    CreatedDate DATETIME2 DEFAULT GETUTCDATE(),

    CONSTRAINT UQ_Customer_Email UNIQUE (Email)
);

-- Orders table (one customer → many orders)
CREATE TABLE Orders (
    Id INT IDENTITY(1,1) PRIMARY KEY,
    OrderNumber NVARCHAR(50) NOT NULL,
    CustomerId INT NOT NULL,
    Total DECIMAL(18,2) NOT NULL,
    Status NVARCHAR(20) DEFAULT 'Pending',
    CreatedDate DATETIME2 DEFAULT GETUTCDATE(),

    CONSTRAINT FK_Order_Customer FOREIGN KEY (CustomerId)
        REFERENCES Customers(Id) ON DELETE RESTRICT,
    CONSTRAINT UQ_OrderNumber UNIQUE (OrderNumber)
);

-- Order Items (one order → many items)
CREATE TABLE OrderItems (
    Id INT IDENTITY(1,1) PRIMARY KEY,
    OrderId INT NOT NULL,
    ProductId INT NOT NULL,
    Quantity INT NOT NULL CHECK (Quantity > 0),
    UnitPrice DECIMAL(18,2) NOT NULL,

    CONSTRAINT FK_OrderItem_Order FOREIGN KEY (OrderId)
        REFERENCES Orders(Id) ON DELETE CASCADE,
    CONSTRAINT FK_OrderItem_Product FOREIGN KEY (ProductId)
        REFERENCES Products(Id) ON DELETE RESTRICT
);
```

---

## Q2: What is Normalization?

**What:** Organizing data to reduce redundancy.

| Normal Form | Rule | Example |
|-------------|------|---------|
| **1NF** | No repeating groups, each cell has ONE value | Don't store "item1,item2,item3" in one column |
| **2NF** | 1NF + every non-key column depends on the WHOLE primary key | Split into separate tables if partial dependency |
| **3NF** | 2NF + no column depends on another non-key column | Move City → State lookup to a separate table |

**When to denormalize:** Reporting tables, read-heavy dashboards, when JOINs become too expensive.

---

## Q3: Indexing — The Most Important Performance Topic

**What:** An index is like a book's table of contents — instead of reading every page, jump directly to what you need.

### Types of Indexes

```sql
-- CLUSTERED INDEX: Table physically sorted by this column
-- Only ONE per table. Primary key creates this by default.
-- Like a phone book sorted by last name.
CREATE CLUSTERED INDEX IX_Orders_Id ON Orders(Id);

-- NON-CLUSTERED INDEX: Separate structure pointing to rows
-- Like an index at the back of a book.
CREATE NONCLUSTERED INDEX IX_Orders_CustomerId ON Orders(CustomerId);

-- COMPOSITE INDEX: Multiple columns
-- Useful when you always filter by both columns together
CREATE NONCLUSTERED INDEX IX_Orders_Status_Date
    ON Orders(Status, CreatedDate DESC);

-- COVERING INDEX: Includes extra columns to avoid table lookup
CREATE NONCLUSTERED INDEX IX_Orders_Status_Covering
    ON Orders(Status)
    INCLUDE (OrderNumber, Total, CreatedDate);
-- Now queries filtering by Status that only need OrderNumber, Total, CreatedDate
-- are answered entirely from the index — no table lookup needed!

-- UNIQUE INDEX
CREATE UNIQUE NONCLUSTERED INDEX IX_Customers_Email
    ON Customers(Email);

-- FILTERED INDEX: Only indexes certain rows
CREATE NONCLUSTERED INDEX IX_Orders_Active
    ON Orders(CreatedDate DESC)
    WHERE Status = 'Active';
-- Only indexes active orders — smaller, faster
```

### When to Add an Index

| Scenario | Add Index? |
|----------|-----------|
| Column in WHERE clause used frequently | Yes |
| Column in JOIN condition | Yes |
| Column in ORDER BY | Yes |
| Column used in GROUP BY | Yes |
| Table has few rows (< 1000) | No — full scan is fine |
| Column updated very frequently | Be careful — indexes slow down writes |

---

## Q4: Query Optimization Techniques

### 1. Read the Execution Plan

```sql
-- Show what SQL Server is actually doing
SET STATISTICS IO ON;
SET STATISTICS TIME ON;

-- Or use the execution plan button in SSMS
-- Look for: Table Scans (bad), Index Seeks (good), high cost operations
```

### 2. Avoid SELECT *

```sql
-- BAD: loads all columns, can't use covering indexes
SELECT * FROM Orders WHERE Status = 'Active';

-- GOOD: only load what you need
SELECT Id, OrderNumber, Total FROM Orders WHERE Status = 'Active';
```

### 3. Use EXISTS instead of IN for subqueries

```sql
-- SLOW with large datasets
SELECT * FROM Customers
WHERE Id IN (SELECT CustomerId FROM Orders WHERE Total > 1000);

-- FASTER — EXISTS stops at first match
SELECT * FROM Customers c
WHERE EXISTS (SELECT 1 FROM Orders o WHERE o.CustomerId = c.Id AND o.Total > 1000);
```

### 4. Avoid functions on indexed columns

```sql
-- BAD: function on column = index can't be used
SELECT * FROM Orders WHERE YEAR(CreatedDate) = 2026;

-- GOOD: range query uses index
SELECT * FROM Orders
WHERE CreatedDate >= '2026-01-01' AND CreatedDate < '2027-01-01';
```

### 5. Pagination done right

```sql
-- Old way (slow on large datasets)
SELECT * FROM Orders
ORDER BY Id
OFFSET 10000 ROWS FETCH NEXT 20 ROWS ONLY;

-- Better: Keyset pagination (fast regardless of page number)
SELECT TOP 20 * FROM Orders
WHERE Id > @LastSeenId   -- Pass the last ID from previous page
ORDER BY Id;
```

---

## Q5: JOINs — Types and When to Use

```sql
-- INNER JOIN: Only matching rows from both tables
SELECT o.Id, c.Name
FROM Orders o
INNER JOIN Customers c ON o.CustomerId = c.Id;

-- LEFT JOIN: All rows from left table + matching from right (NULL if no match)
SELECT c.Name, o.OrderNumber
FROM Customers c
LEFT JOIN Orders o ON c.Id = o.CustomerId;
-- Shows ALL customers, even those with no orders

-- RIGHT JOIN: Opposite of LEFT JOIN (rarely used — just swap tables and use LEFT)

-- CROSS JOIN: Every row paired with every other row (Cartesian product)
-- Rarely needed — usually a mistake if you see it in production
```

---

## Q6: Common Table Expressions (CTEs)

**What:** Temporary named result set — makes complex queries readable.

```sql
-- Find customers with more than 5 orders and their total spend
WITH CustomerStats AS (
    SELECT
        CustomerId,
        COUNT(*) as OrderCount,
        SUM(Total) as TotalSpend
    FROM Orders
    WHERE Status = 'Completed'
    GROUP BY CustomerId
    HAVING COUNT(*) > 5
)
SELECT
    c.FullName,
    cs.OrderCount,
    cs.TotalSpend
FROM CustomerStats cs
INNER JOIN Customers c ON cs.CustomerId = c.Id
ORDER BY cs.TotalSpend DESC;
```

### Recursive CTE (for hierarchical data)

```sql
-- Employee hierarchy: find all subordinates of a manager
WITH EmployeeTree AS (
    -- Base: start with the manager
    SELECT Id, Name, ManagerId, 0 as Level
    FROM Employees WHERE Id = @ManagerId

    UNION ALL

    -- Recursive: find their subordinates
    SELECT e.Id, e.Name, e.ManagerId, et.Level + 1
    FROM Employees e
    INNER JOIN EmployeeTree et ON e.ManagerId = et.Id
)
SELECT * FROM EmployeeTree ORDER BY Level;
```

---

## Q7: Stored Procedures

```sql
CREATE PROCEDURE sp_GetOrdersByDateRange
    @StartDate DATETIME2,
    @EndDate DATETIME2,
    @Status NVARCHAR(20) = NULL  -- optional parameter
AS
BEGIN
    SET NOCOUNT ON;

    SELECT o.Id, o.OrderNumber, o.Total, c.FullName as CustomerName
    FROM Orders o
    INNER JOIN Customers c ON o.CustomerId = c.Id
    WHERE o.CreatedDate BETWEEN @StartDate AND @EndDate
      AND (@Status IS NULL OR o.Status = @Status)
    ORDER BY o.CreatedDate DESC;
END
```

---

## Q8: Transactions

**What:** Group multiple operations — all succeed or all fail (ACID).

```sql
BEGIN TRANSACTION;
BEGIN TRY
    -- Deduct inventory
    UPDATE Products SET Stock = Stock - @Quantity WHERE Id = @ProductId;

    -- Create order
    INSERT INTO Orders (CustomerId, Total) VALUES (@CustomerId, @Total);

    -- If both succeed, commit
    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    -- If anything fails, undo everything
    ROLLBACK TRANSACTION;
    THROW; -- Re-throw the error
END CATCH;
```

### ACID Properties

| Property | Meaning | Example |
|----------|---------|---------|
| **Atomicity** | All or nothing | Transfer money: both debit AND credit happen, or neither |
| **Consistency** | Data rules always valid | Account balance never goes negative |
| **Isolation** | Transactions don't interfere | Two people buying last item — only one succeeds |
| **Durability** | Once committed, data survives crashes | Power failure after commit — data is safe |

---

## Q9: Window Functions (Advanced — Mirza may ask)

```sql
-- ROW_NUMBER: Number each row within a partition
SELECT
    OrderNumber,
    CustomerName,
    Total,
    ROW_NUMBER() OVER (PARTITION BY CustomerId ORDER BY CreatedDate DESC) as RowNum
FROM Orders;
-- RowNum = 1 means latest order for each customer

-- Get ONLY the latest order per customer
WITH RankedOrders AS (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY CustomerId ORDER BY CreatedDate DESC) as rn
    FROM Orders
)
SELECT * FROM RankedOrders WHERE rn = 1;

-- RUNNING TOTAL
SELECT
    OrderNumber,
    Total,
    SUM(Total) OVER (ORDER BY CreatedDate) as RunningTotal
FROM Orders;

-- RANK vs DENSE_RANK
-- RANK: 1, 2, 2, 4 (skips 3)
-- DENSE_RANK: 1, 2, 2, 3 (no skip)
```

---

## Q10: Deadlocks and Locking

**What:** Two transactions waiting for each other forever.

```
Transaction A: Lock Row 1 → wants Row 2
Transaction B: Lock Row 2 → wants Row 1
Both waiting forever → DEADLOCK → SQL Server kills one
```

**How to prevent:**
1. Always access tables in the SAME ORDER in all transactions
2. Keep transactions SHORT
3. Use `NOLOCK` hint for read-only queries where dirty reads are acceptable
4. Use optimistic concurrency (rowversion) instead of pessimistic locks

```sql
-- Using NOLOCK for reporting queries (acceptable dirty reads)
SELECT * FROM Orders WITH (NOLOCK) WHERE Status = 'Active';

-- Optimistic concurrency with rowversion
ALTER TABLE Orders ADD RowVersion ROWVERSION;

-- In C# with EF Core
[Timestamp]
public byte[] RowVersion { get; set; }
```

---

## QUICK REVISION

| Concept | Remember |
|---------|---------|
| Clustered index | Table physically sorted by it. ONE per table. PK by default. |
| Covering index | INCLUDE columns → no table lookup needed |
| N+1 in SQL | Use JOINs, not loops |
| Execution plan | Look for Table Scans (bad) and Index Seeks (good) |
| CTE | Temporary named query for readability |
| Window functions | ROW_NUMBER, RANK, SUM OVER for analytics queries |
| Transactions | ACID, BEGIN TRY/CATCH, always ROLLBACK on error |
| Deadlock prevention | Same access order, short transactions, optimistic concurrency |
