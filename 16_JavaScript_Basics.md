# JavaScript Basics
## AKSiQ Interview Prep — "JavaScript basics (promises, async/await)"

---

## ONE-LINER DEFINITIONS

| Term | Definition |
|------|-----------|
| **var** | Old way to declare variables — function-scoped, avoid using it |
| **let** | Block-scoped variable — can be reassigned |
| **const** | Block-scoped variable — cannot be reassigned |
| **Hoisting** | JavaScript moves variable/function declarations to top of scope before execution |
| **Closure** | A function that remembers variables from its outer scope even after that scope is gone |
| **Callback** | A function passed to another function — called when work is done |
| **Promise** | An object that represents "I'll give you a result later" — pending, fulfilled, or rejected |
| **async/await** | Cleaner syntax for Promises — makes async code look like sync code |
| **Event Loop** | How JavaScript handles async work — single-threaded but non-blocking |
| **==** | Loose equality — converts types before comparing (`"5" == 5` is true) |
| **===** | Strict equality — no type conversion (`"5" === 5` is false). ALWAYS use this. |
| **Spread (...)** | Expands array/object into individual elements |
| **Destructuring** | Unpack values from arrays/objects into separate variables |
| **Arrow Function** | Short function syntax: `(a, b) => a + b` |

---

## Q1: var vs let vs const

```javascript
// var — function-scoped, hoisted, can cause bugs. DON'T USE.
var x = 10;
if (true) {
    var x = 20;  // SAME variable! Overwrites outer x
}
console.log(x); // 20 (unexpected!)

// let — block-scoped, safe
let y = 10;
if (true) {
    let y = 20;  // DIFFERENT variable (block scope)
}
console.log(y); // 10 (correct!)

// const — block-scoped, can't reassign
const name = "Adnan";
// name = "Ali"; // ERROR!

// BUT: const objects/arrays CAN be modified (the reference is constant, not the content)
const arr = [1, 2, 3];
arr.push(4);  // OK — array itself is modified, but arr still points to same array
```

**Rule:** Use `const` by default. Use `let` only when you need to reassign. Never use `var`.

---

## Q2: Promises

**Promise = "I'll give you a result later." Like ordering food — you get a receipt (promise) and wait.**

```javascript
// A Promise has 3 states:
// PENDING   → waiting for result
// FULFILLED → got result (resolved)
// REJECTED  → failed (error)

// Creating a Promise
function fetchUser(id) {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            if (id > 0) {
                resolve({ id: id, name: "Adnan" });  // Success
            } else {
                reject("Invalid ID");                  // Failure
            }
        }, 1000);
    });
}

// Using a Promise with .then/.catch
fetchUser(1)
    .then(user => console.log(user.name))   // "Adnan"
    .catch(error => console.log(error))       // Only runs if rejected
    .finally(() => console.log("Done"));      // Always runs

// Promise.all — run multiple promises in parallel, wait for ALL
const [users, orders, products] = await Promise.all([
    fetchUsers(),
    fetchOrders(),
    fetchProducts()
]);
// All 3 run at the same time. Fails if ANY one fails.

// Promise.race — returns the FIRST one to complete
const fastest = await Promise.race([fetchFromServer1(), fetchFromServer2()]);
```

---

## Q3: async/await (Cleaner way to use Promises)

```javascript
// WITH .then() — messy with multiple calls (callback hell)
fetchUser(1)
    .then(user => fetchOrders(user.id))
    .then(orders => fetchDetails(orders[0].id))
    .then(details => console.log(details))
    .catch(error => console.log(error));

// WITH async/await — clean, reads like normal code
async function getUserOrderDetails() {
    try {
        const user = await fetchUser(1);            // Wait for user
        const orders = await fetchOrders(user.id);  // Then get orders
        const details = await fetchDetails(orders[0].id); // Then get details
        console.log(details);
    } catch (error) {
        console.log(error);  // Catches any error from above
    }
}

// PARALLEL with async/await
async function loadDashboard() {
    // BAD — sequential (slow)
    const users = await fetchUsers();      // Wait 1 second
    const orders = await fetchOrders();    // Wait another 1 second (total: 2s)

    // GOOD — parallel (fast)
    const [users, orders] = await Promise.all([
        fetchUsers(),    // Both start at same time
        fetchOrders()    // Total: 1 second (whichever is slower)
    ]);
}
```

---

## Q4: Event Loop — How JavaScript Handles Async

**JavaScript is SINGLE-THREADED but NON-BLOCKING. How?**

```
1. Call Stack:    Executes code one line at a time
2. Web APIs:     Browser handles async work (setTimeout, fetch, DOM events)
3. Callback Queue: Completed async callbacks wait here
4. Event Loop:   Moves callbacks from queue → call stack (when stack is empty)

Example:
  console.log("1");              // → Call stack → prints "1"
  setTimeout(() => console.log("2"), 0);  // → Goes to Web API → callback queue
  console.log("3");              // → Call stack → prints "3"

  // Output: 1, 3, 2
  // Why? setTimeout goes to queue, "3" runs first because stack wasn't empty yet
```

---

## Q5: Closures

**Closure = A function that remembers variables from its outer scope, even after the outer function is done.**

```javascript
function createCounter() {
    let count = 0;  // This variable is "closed over"

    return {
        increment: () => ++count,
        getCount: () => count
    };
}

const counter = createCounter();
counter.increment(); // 1
counter.increment(); // 2
counter.getCount();  // 2
// count variable is private — can't access it from outside
// But the returned functions still remember it (closure!)
```

---

## Q6: Array Methods (VERY commonly asked)

```javascript
const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// MAP — transform each element (like Select in C# LINQ)
const doubled = numbers.map(n => n * 2);
// [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]

// FILTER — keep elements that match condition (like Where in LINQ)
const evens = numbers.filter(n => n % 2 === 0);
// [2, 4, 6, 8, 10]

// REDUCE — combine all elements into one value (like Aggregate in LINQ)
const sum = numbers.reduce((total, n) => total + n, 0);
// 55

// FIND — first element matching condition (like FirstOrDefault in LINQ)
const found = numbers.find(n => n > 5);
// 6

// SOME — does ANY element match? (like Any in LINQ)
const hasEven = numbers.some(n => n % 2 === 0);  // true

// EVERY — do ALL elements match? (like All in LINQ)
const allPositive = numbers.every(n => n > 0);     // true

// FOREACH — loop (like ForEach in C#)
numbers.forEach(n => console.log(n));

// SORT
const sorted = [...numbers].sort((a, b) => b - a); // Descending
// [10, 9, 8, 7, 6, 5, 4, 3, 2, 1]

// CHAINING (like LINQ chains)
const result = numbers
    .filter(n => n % 2 === 0)   // Keep evens: [2, 4, 6, 8, 10]
    .map(n => n * 10)           // Multiply: [20, 40, 60, 80, 100]
    .reduce((sum, n) => sum + n, 0);  // Sum: 300
```

---

## Q7: Spread & Destructuring

```javascript
// SPREAD (...) — expand array/object
const arr1 = [1, 2, 3];
const arr2 = [...arr1, 4, 5];  // [1, 2, 3, 4, 5]

const obj1 = { name: "Adnan", age: 28 };
const obj2 = { ...obj1, city: "Karachi" }; // { name: "Adnan", age: 28, city: "Karachi" }

// DESTRUCTURING — unpack values
const [first, second, ...rest] = [1, 2, 3, 4, 5];
// first = 1, second = 2, rest = [3, 4, 5]

const { name, age, city = "Unknown" } = { name: "Adnan", age: 28 };
// name = "Adnan", age = 28, city = "Unknown" (default value)

// Function parameter destructuring
function printUser({ name, email }) {
    console.log(`${name} - ${email}`);
}
printUser({ name: "Adnan", email: "adnan@test.com" });
```

---

## Q8: this Keyword

```javascript
// In an object method — "this" = the object itself
const user = {
    name: "Adnan",
    greet() {
        console.log(`Hello, ${this.name}`);  // this = user object
    }
};

// Arrow functions DON'T have their own "this" — they inherit from parent
const user2 = {
    name: "Adnan",
    greet: () => {
        console.log(this.name);  // undefined! Arrow function doesn't have "this"
    }
};

// Rule: Use regular functions for object methods, arrow functions for callbacks
```

---

## Q9: == vs ===

```javascript
// == (loose) — converts types before comparing. AVOID.
"5" == 5     // true  (string converted to number)
null == undefined  // true
0 == false   // true
"" == false  // true

// === (strict) — no conversion. ALWAYS USE THIS.
"5" === 5    // false (different types)
null === undefined  // false
0 === false  // false
```

---

## Q10: Fetch API (How to call APIs in JavaScript)

```javascript
// Modern way to make HTTP requests (replaces XMLHttpRequest)
async function getOrders() {
    try {
        const response = await fetch('/api/orders', {
            method: 'GET',
            headers: {
                'Authorization': 'Bearer ' + token,
                'Content-Type': 'application/json'
            }
        });

        if (!response.ok) throw new Error(`HTTP ${response.status}`);

        const orders = await response.json();
        return orders;
    } catch (error) {
        console.error('Failed to fetch orders:', error);
    }
}

// POST request
async function createOrder(order) {
    const response = await fetch('/api/orders', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(order)
    });
    return await response.json();
}
```

---

## CODING QUESTIONS — Arrays & Strings

### Reverse a string
```javascript
const reverse = str => str.split('').reverse().join('');
reverse("hello"); // "olleh"
```

### Find duplicates in array
```javascript
const findDuplicates = arr =>
    arr.filter((item, index) => arr.indexOf(item) !== index);
findDuplicates([1, 2, 3, 2, 4, 3]); // [2, 3]
```

### Remove duplicates
```javascript
const unique = arr => [...new Set(arr)];
unique([1, 2, 2, 3, 3, 4]); // [1, 2, 3, 4]
```

### Check if string is palindrome
```javascript
const isPalindrome = str => {
    const cleaned = str.toLowerCase().replace(/[^a-z0-9]/g, '');
    return cleaned === cleaned.split('').reverse().join('');
};
isPalindrome("racecar"); // true
```

### Find max/min in array
```javascript
const max = arr => Math.max(...arr);
const min = arr => Math.min(...arr);
```

### Flatten nested array
```javascript
const flatten = arr => arr.flat(Infinity);
flatten([1, [2, [3, [4]]]]); // [1, 2, 3, 4]
```

### Count character occurrences
```javascript
const countChars = str =>
    str.split('').reduce((acc, char) => {
        acc[char] = (acc[char] || 0) + 1;
        return acc;
    }, {});
countChars("hello"); // { h: 1, e: 1, l: 2, o: 1 }
```

### Two Sum (classic interview question)
```javascript
function twoSum(nums, target) {
    const map = {};
    for (let i = 0; i < nums.length; i++) {
        const complement = target - nums[i];
        if (map[complement] !== undefined) {
            return [map[complement], i];
        }
        map[nums[i]] = i;
    }
    return [];
}
twoSum([2, 7, 11, 15], 9); // [0, 1] (because 2 + 7 = 9)
```

---

## QUICK REVISION

| JS Concept | C# Equivalent |
|------------|--------------|
| `Promise` | `Task` |
| `async/await` | `async/await` (same!) |
| `.map()` | `.Select()` |
| `.filter()` | `.Where()` |
| `.reduce()` | `.Aggregate()` |
| `.find()` | `.FirstOrDefault()` |
| `.some()` | `.Any()` |
| `.every()` | `.All()` |
| `const/let` | `var` (C#) |
| `===` | `==` (C# is strict by default) |
| `fetch()` | `HttpClient` |
| `JSON.stringify()` | `JsonSerializer.Serialize()` |
| `JSON.parse()` | `JsonSerializer.Deserialize()` |
