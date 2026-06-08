# Coding Questions — Arrays, Strings & LINQ
## AKSiQ Interview Prep — "Coding questions on arrays, strings, and LINQ"

---

## LINQ CODING QUESTIONS

### Q1: Get top 5 highest-paying customers

```csharp
var topCustomers = orders
    .GroupBy(o => o.CustomerId)
    .Select(g => new
    {
        CustomerId = g.Key,
        TotalSpend = g.Sum(o => o.Total)
    })
    .OrderByDescending(x => x.TotalSpend)
    .Take(5)
    .ToList();
```

### Q2: Find customers who ordered more than 3 times this month

```csharp
var frequentBuyers = orders
    .Where(o => o.CreatedDate.Month == DateTime.Now.Month
             && o.CreatedDate.Year == DateTime.Now.Year)
    .GroupBy(o => o.CustomerId)
    .Where(g => g.Count() > 3)
    .Select(g => new { CustomerId = g.Key, OrderCount = g.Count() })
    .ToList();
```

### Q3: Find duplicate emails in a list

```csharp
var duplicateEmails = users
    .GroupBy(u => u.Email.ToLower())
    .Where(g => g.Count() > 1)
    .Select(g => g.Key)
    .ToList();
```

### Q4: Flatten a list of lists

```csharp
var allItems = orders
    .SelectMany(o => o.Items)  // Flatten: List<List<Item>> → List<Item>
    .ToList();

// With parent info
var itemsWithOrder = orders
    .SelectMany(o => o.Items, (order, item) => new
    {
        OrderNumber = order.OrderNumber,
        ProductName = item.ProductName,
        Quantity = item.Quantity
    })
    .ToList();
```

### Q5: Join two lists (LINQ Join)

```csharp
// Join orders with customers
var result = orders
    .Join(customers,
        o => o.CustomerId,      // Key from orders
        c => c.Id,              // Key from customers
        (order, customer) => new // Result
        {
            order.OrderNumber,
            customer.Name,
            order.Total
        })
    .ToList();

// Left Join (include orders without customers)
var leftJoin = orders
    .GroupJoin(customers,
        o => o.CustomerId,
        c => c.Id,
        (order, customerGroup) => new
        {
            order.OrderNumber,
            CustomerName = customerGroup.FirstOrDefault()?.Name ?? "No Customer"
        })
    .ToList();
```

### Q6: Pagination with LINQ

```csharp
public PagedResult<OrderDto> GetOrders(int page, int pageSize, string? status)
{
    var query = _context.Orders.AsQueryable();

    // Filter
    if (!string.IsNullOrEmpty(status))
        query = query.Where(o => o.Status == status);

    // Count before pagination
    var totalCount = query.Count();

    // Sort + Paginate
    var items = query
        .OrderByDescending(o => o.CreatedDate)
        .Skip((page - 1) * pageSize)
        .Take(pageSize)
        .Select(o => new OrderDto
        {
            Id = o.Id,
            OrderNumber = o.OrderNumber,
            Total = o.Total
        })
        .ToList();

    return new PagedResult<OrderDto>
    {
        Items = items,
        TotalCount = totalCount,
        Page = page,
        PageSize = pageSize
    };
}
```

### Q7: Group by multiple columns

```csharp
var salesByRegionAndMonth = orders
    .GroupBy(o => new { o.Region, Month = o.CreatedDate.Month })
    .Select(g => new
    {
        g.Key.Region,
        g.Key.Month,
        TotalSales = g.Sum(o => o.Total),
        OrderCount = g.Count()
    })
    .OrderBy(x => x.Region)
    .ThenBy(x => x.Month)
    .ToList();
```

### Q8: Find the second highest salary

```csharp
var secondHighest = employees
    .Select(e => e.Salary)
    .Distinct()
    .OrderByDescending(s => s)
    .Skip(1)
    .FirstOrDefault();
```

---

## C# STRING CODING QUESTIONS

### Reverse a string

```csharp
string Reverse(string s) => new string(s.Reverse().ToArray());
// "hello" → "olleh"
```

### Check if palindrome

```csharp
bool IsPalindrome(string s)
{
    var cleaned = new string(s.ToLower().Where(char.IsLetterOrDigit).ToArray());
    return cleaned == new string(cleaned.Reverse().ToArray());
}
// "racecar" → true
// "A man, a plan, a canal: Panama" → true
```

### Count word frequency

```csharp
var wordCount = text
    .Split(' ', StringSplitOptions.RemoveEmptyEntries)
    .GroupBy(w => w.ToLower())
    .ToDictionary(g => g.Key, g => g.Count());
```

### Find first non-repeating character

```csharp
char? FirstNonRepeating(string s)
{
    return s.GroupBy(c => c)
            .FirstOrDefault(g => g.Count() == 1)?.Key;
}
// "aabbc" → 'c'
```

### Check if two strings are anagrams

```csharp
bool AreAnagrams(string a, string b)
{
    return a.ToLower().OrderBy(c => c).SequenceEqual(
           b.ToLower().OrderBy(c => c));
}
// "listen", "silent" → true
```

---

## C# ARRAY CODING QUESTIONS

### Find duplicates in array

```csharp
var duplicates = numbers
    .GroupBy(n => n)
    .Where(g => g.Count() > 1)
    .Select(g => g.Key)
    .ToList();
```

### Remove duplicates

```csharp
var unique = numbers.Distinct().ToList();
```

### Two Sum — find pair that adds to target

```csharp
(int, int)? TwoSum(int[] nums, int target)
{
    var map = new Dictionary<int, int>();
    for (int i = 0; i < nums.Length; i++)
    {
        int complement = target - nums[i];
        if (map.ContainsKey(complement))
            return (map[complement], i);
        map[nums[i]] = i;
    }
    return null;
}
// TwoSum([2, 7, 11, 15], 9) → (0, 1)
```

### Find missing number in 1 to N

```csharp
int FindMissing(int[] nums, int n)
{
    int expectedSum = n * (n + 1) / 2;
    int actualSum = nums.Sum();
    return expectedSum - actualSum;
}
// [1, 2, 4, 5] n=5 → 3
```

### Max subarray sum (Kadane's Algorithm)

```csharp
int MaxSubarraySum(int[] nums)
{
    int maxSum = nums[0];
    int currentSum = nums[0];

    for (int i = 1; i < nums.Length; i++)
    {
        currentSum = Math.Max(nums[i], currentSum + nums[i]);
        maxSum = Math.Max(maxSum, currentSum);
    }
    return maxSum;
}
// [-2, 1, -3, 4, -1, 2, 1, -5, 4] → 6 (subarray: [4, -1, 2, 1])
```

### Rotate array by K positions

```csharp
void Rotate(int[] nums, int k)
{
    k = k % nums.Length;
    Array.Reverse(nums);
    Array.Reverse(nums, 0, k);
    Array.Reverse(nums, k, nums.Length - k);
}
// [1,2,3,4,5] k=2 → [4,5,1,2,3]
```

---

## QUICK REFERENCE — LINQ Methods

| LINQ Method | What It Does | SQL Equivalent |
|-------------|-------------|---------------|
| `.Where()` | Filter rows | WHERE |
| `.Select()` | Pick columns / transform | SELECT |
| `.OrderBy()` | Sort ascending | ORDER BY ASC |
| `.OrderByDescending()` | Sort descending | ORDER BY DESC |
| `.GroupBy()` | Group rows | GROUP BY |
| `.Join()` | Inner join two collections | INNER JOIN |
| `.GroupJoin()` | Left join | LEFT JOIN |
| `.SelectMany()` | Flatten nested collections | CROSS APPLY |
| `.First()` | First element (throws if empty) | TOP 1 |
| `.FirstOrDefault()` | First or null/default | TOP 1 (nullable) |
| `.Single()` | Exactly one (throws if 0 or 2+) | — |
| `.Any()` | Does any match? (bool) | EXISTS |
| `.All()` | Do all match? (bool) | — |
| `.Count()` | Count elements | COUNT(*) |
| `.Sum()` | Sum values | SUM() |
| `.Average()` | Average values | AVG() |
| `.Min()` / `.Max()` | Min/max value | MIN() / MAX() |
| `.Distinct()` | Remove duplicates | DISTINCT |
| `.Skip()` / `.Take()` | Pagination | OFFSET / FETCH |
| `.ToList()` | Execute query, materialize results | — |
