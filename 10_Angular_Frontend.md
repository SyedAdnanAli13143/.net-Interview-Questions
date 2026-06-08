# Angular & Frontend Basics
## AKSiQ Interview Prep — JD: HTML5, CSS, SCSS, Angular, jQuery, Node, NPM

---

## Q1: Angular Basics — What You Need to Know

**What:** A TypeScript-based frontend framework by Google for building single-page applications (SPAs).

### Core Building Blocks

| Concept | What It Is | Analogy |
|---------|-----------|---------|
| **Component** | A reusable UI piece (HTML + CSS + TypeScript) | A LEGO brick |
| **Module** | A group of related components/services | A LEGO set |
| **Service** | Business logic and API calls (shared across components) | A shared tool in a workshop |
| **Template** | The HTML view of a component | The visible part of the LEGO brick |
| **Directive** | Adds behavior to HTML elements | A sticker that changes how a LEGO brick works |

---

## Q2: Component Example

```typescript
// order-list.component.ts
import { Component, OnInit } from '@angular/core';
import { OrderService } from '../services/order.service';

@Component({
  selector: 'app-order-list',
  templateUrl: './order-list.component.html',
  styleUrls: ['./order-list.component.scss']
})
export class OrderListComponent implements OnInit {
  orders: Order[] = [];
  loading = false;
  error = '';

  constructor(private orderService: OrderService) {}

  ngOnInit(): void {
    this.loadOrders();
  }

  loadOrders(): void {
    this.loading = true;
    this.orderService.getAll().subscribe({
      next: (data) => {
        this.orders = data;
        this.loading = false;
      },
      error: (err) => {
        this.error = 'Failed to load orders';
        this.loading = false;
      }
    });
  }

  deleteOrder(id: number): void {
    if (confirm('Are you sure?')) {
      this.orderService.delete(id).subscribe(() => {
        this.orders = this.orders.filter(o => o.id !== id);
      });
    }
  }
}
```

```html
<!-- order-list.component.html -->
<div *ngIf="loading">Loading...</div>
<div *ngIf="error" class="error">{{ error }}</div>

<table *ngIf="!loading && orders.length > 0">
  <thead>
    <tr>
      <th>Order #</th>
      <th>Customer</th>
      <th>Total</th>
      <th>Actions</th>
    </tr>
  </thead>
  <tbody>
    <tr *ngFor="let order of orders">
      <td>{{ order.orderNumber }}</td>
      <td>{{ order.customerName }}</td>
      <td>{{ order.total | currency }}</td>
      <td>
        <button (click)="deleteOrder(order.id)">Delete</button>
      </td>
    </tr>
  </tbody>
</table>
```

---

## Q3: Services and HTTP Calls

```typescript
// order.service.ts
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

@Injectable({
  providedIn: 'root'  // Available everywhere
})
export class OrderService {
  private apiUrl = '/api/orders';

  constructor(private http: HttpClient) {}

  getAll(): Observable<Order[]> {
    return this.http.get<Order[]>(this.apiUrl);
  }

  getById(id: number): Observable<Order> {
    return this.http.get<Order>(`${this.apiUrl}/${id}`);
  }

  create(order: CreateOrderRequest): Observable<Order> {
    return this.http.post<Order>(this.apiUrl, order);
  }

  update(id: number, order: UpdateOrderRequest): Observable<void> {
    return this.http.put<void>(`${this.apiUrl}/${id}`, order);
  }

  delete(id: number): Observable<void> {
    return this.http.delete<void>(`${this.apiUrl}/${id}`);
  }
}
```

---

## Q4: Angular Routing

```typescript
// app-routing.module.ts
const routes: Routes = [
  { path: '', redirectTo: '/dashboard', pathMatch: 'full' },
  { path: 'dashboard', component: DashboardComponent },
  { path: 'orders', component: OrderListComponent },
  { path: 'orders/:id', component: OrderDetailComponent },
  { path: 'admin', component: AdminComponent, canActivate: [AuthGuard] }, // Protected route
  { path: '**', component: NotFoundComponent }  // 404 page
];
```

---

## Q5: Angular Key Concepts (Quick Reference)

### Data Binding

```html
<!-- Interpolation (component → view) -->
<p>{{ order.customerName }}</p>

<!-- Property binding (component → element property) -->
<input [value]="order.total">
<button [disabled]="isLoading">Submit</button>

<!-- Event binding (view → component) -->
<button (click)="submitOrder()">Submit</button>

<!-- Two-way binding (both directions) -->
<input [(ngModel)]="searchQuery">
```

### Directives

```html
<!-- *ngIf — show/hide based on condition -->
<div *ngIf="isLoggedIn">Welcome back!</div>

<!-- *ngFor — loop through array -->
<li *ngFor="let item of items; let i = index">{{ i + 1 }}. {{ item.name }}</li>

<!-- [ngClass] — dynamic CSS classes -->
<div [ngClass]="{ 'active': isActive, 'error': hasError }">Content</div>

<!-- [ngStyle] — dynamic inline styles -->
<div [ngStyle]="{ 'color': isError ? 'red' : 'green' }">Status</div>
```

### Pipes (Transform Data in Templates)

```html
{{ order.total | currency }}              <!-- $1,234.56 -->
{{ order.createdDate | date:'medium' }}   <!-- Jun 4, 2026, 10:30:00 AM -->
{{ order.status | uppercase }}            <!-- ACTIVE -->
{{ longText | slice:0:100 }}              <!-- First 100 characters -->
```

---

## Q6: Angular Lifecycle Hooks

| Hook | When It Runs | Use For |
|------|-------------|---------|
| `ngOnInit` | After component is created | Load data, setup |
| `ngOnChanges` | When @Input() value changes | React to input changes |
| `ngOnDestroy` | Before component is destroyed | Unsubscribe, cleanup |
| `ngAfterViewInit` | After view is rendered | DOM manipulation |

```typescript
export class OrderComponent implements OnInit, OnDestroy {
  private subscription: Subscription;

  ngOnInit(): void {
    this.subscription = this.orderService.getAll().subscribe(data => {
      this.orders = data;
    });
  }

  ngOnDestroy(): void {
    this.subscription.unsubscribe(); // Prevent memory leaks!
  }
}
```

---

## Q7: HTML5 & CSS/SCSS Basics

### HTML5 Semantic Tags

```html
<header>Site header, navigation</header>
<nav>Navigation links</nav>
<main>Primary content</main>
<section>Themed grouping of content</section>
<article>Self-contained content</article>
<aside>Sidebar content</aside>
<footer>Site footer</footer>
```

### SCSS vs CSS

```scss
// SCSS: Variables, nesting, mixins (CSS on steroids)

// Variables
$primary-color: #3498db;
$font-stack: 'Segoe UI', Arial, sans-serif;

// Nesting
.order-card {
  padding: 16px;
  border: 1px solid #ddd;

  .order-header {
    font-weight: bold;
    color: $primary-color;
  }

  .order-total {
    font-size: 1.2rem;

    &.high-value {  // & = parent selector → .order-total.high-value
      color: red;
    }
  }
}

// Mixin (reusable styles)
@mixin flex-center {
  display: flex;
  justify-content: center;
  align-items: center;
}

.container {
  @include flex-center;
}
```

### Flexbox (Most Used Layout)

```css
.container {
  display: flex;
  justify-content: space-between; /* horizontal alignment */
  align-items: center;            /* vertical alignment */
  gap: 16px;                      /* space between items */
  flex-wrap: wrap;                 /* wrap to next line if needed */
}
```

---

## Q8: Reactive Forms (Angular)

```typescript
import { FormGroup, FormControl, Validators } from '@angular/forms';

export class CreateOrderComponent implements OnInit {
  orderForm: FormGroup;

  ngOnInit(): void {
    this.orderForm = new FormGroup({
      customerName: new FormControl('', [Validators.required, Validators.minLength(2)]),
      email: new FormControl('', [Validators.required, Validators.email]),
      total: new FormControl(0, [Validators.required, Validators.min(0.01)])
    });
  }

  onSubmit(): void {
    if (this.orderForm.valid) {
      this.orderService.create(this.orderForm.value).subscribe(result => {
        console.log('Order created:', result);
      });
    }
  }
}
```

```html
<form [formGroup]="orderForm" (ngSubmit)="onSubmit()">
  <input formControlName="customerName" placeholder="Customer Name">
  <div *ngIf="orderForm.get('customerName')?.errors?.['required']">
    Name is required
  </div>

  <input formControlName="email" placeholder="Email">
  <input formControlName="total" type="number" placeholder="Total">

  <button type="submit" [disabled]="orderForm.invalid">Create Order</button>
</form>
```

---

## QUICK REVISION

| Concept | Remember |
|---------|---------|
| Component | UI brick = HTML + CSS + TypeScript |
| Service | Shared logic + API calls, injected with DI |
| *ngIf, *ngFor | Show/hide, loop in templates |
| [(ngModel)] | Two-way data binding |
| Observable | Async data stream — .subscribe() to get data |
| ngOnInit | Load data when component starts |
| ngOnDestroy | Unsubscribe to prevent memory leaks |
| SCSS | CSS with variables, nesting, mixins |
| Reactive Forms | FormGroup + FormControl + Validators |
