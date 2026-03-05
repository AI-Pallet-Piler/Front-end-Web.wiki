# Orders

The **Orders** page provides a comprehensive view of all warehouse orders.  
It allows users to search, filter by status, and view detailed order information including order lines.

---

## Route

`/orders`

Configured in `App.tsx` and rendered inside the global `Layout`.

---

## Purpose

The Orders page is designed to:

- Display all warehouse orders in a searchable table
- Filter orders by status (New, Picking, Packing, Ready, Shipped, Cancelled)
- View order details including line items
- Track high-priority orders requiring immediate attention
- Monitor order progress through the fulfillment workflow

**Accessible to:** Admins, Managers, and Pickers (protected by `ProtectedRoute`)

---

# Main Features

## 1. Statistics Cards

Four KPI cards at the top provide quick order metrics.

| Card | Description | Calculation |
|------|-------------|-------------|
| Total Orders | Count of all orders | `orders.length` |
| New Orders | Orders with `NEW` status | Filter by `OrderStatus.NEW` |
| In Progress | Orders currently being processed (`READY`, `PICKING`, `PACKING`) | Sum of three statuses |
| High Priority | Orders with priority ≥ 3 | Filter by priority |

---

## 2. High Priority Alert

A warning banner appears when high-priority orders exist.

### Logic

```ts
const highPriority = orders.filter((o) => o.priority >= 3).length;
```

---

## 3. Search Functionality

Real-time search across **order number** and **customer name**.

### Logic

```ts
const filteredOrders = orders.filter(
  (o) =>
    o.order_number.toLowerCase().includes(q) ||
    o.customer_name?.toLowerCase().includes(q)
);
```

---

## 4. Status Filter Tabs

Filter buttons for each order status:

- All
- New
- Picking
- Packing
- Ready
- Shipped
- Cancelled

---

## 5. Orders Table

Displays order data in multiple columns.

| Column | Description |
|------|------|
| Order Number | Unique order identifier (monospace font) |
| Customer | Customer name |
| Status | Color-coded status badge |
| Priority | Priority badge (Normal / Medium / High) |
| Created At | Order creation timestamp |
| Ship Date | Promised shipping date |
| Actions | View details button |

---

## 6. Order Details Modal

Clicking the **eye icon** opens a modal containing:

- Order information (number, customer, status, priority, dates)
- Order lines table (product name, SKU, quantity ordered, quantity picked)
- Progress indicator showing picked vs ordered quantities

---

# Components Used

```
Orders (Page)
├── Statistics Cards (4)
│   ├── Total Orders
│   ├── New Orders
│   ├── In Progress
│   └── High Priority
├── High Priority Alert (conditional)
├── Table Card
│   ├── Search Input
│   ├── Status Filter Tabs
│   └── Orders Table
│       └── Table Rows
├── OrderDetailsModal
│   ├── Order Information Grid
│   └── Order Lines Table
├── StatusBadge (helper component)
├── PriorityBadge (helper component)
└── Loading Spinner
```

---

# Data Flow

```mermaid
graph TD
    A[Orders Page Mounts] -->|useEffect| B[Fetch Orders from API]

    B --> C{API Success?}

    C -->|Yes| D[Set Orders State]
    C -->|No| E[Use Mock Data Fallback]

    E --> D

    D --> F[Calculate Stats]
    F --> G[Render Statistics Cards]

    D --> H[Apply Filters]

    H -->|Status Filter| I[Filter by Status]
    H -->|Search Query| J[Filter by Text]

    I --> K[Filtered Orders]
    J --> K

    K --> L[Render Table]

    L --> M[User Clicks View]

    M --> N[Open Details Modal]

    N --> O[Display Order Lines]
```

---

# Order Status Workflow

```mermaid
graph LR
    A[NEW] --> B[READY]
    B --> C[PICKING]
    C --> D[PACKING]
    D --> E[SHIPPED]

    A --> F[CANCELLED]
    B --> F
    C --> F
    D --> F
```

---

# State Management

## Local State

```ts
interface OrdersState {
  orders: OrderWithDetails[];
  search: string;
  isLoading: boolean;
  statusFilter: OrderStatus | "all";
  selectedOrder: OrderWithDetails | null;
}
```

---

## Computed State (Memoized)

```ts
const filteredOrders = useMemo(() => {
  let result = orders;

  if (statusFilter !== "all") {
    result = result.filter((o) => o.status === statusFilter);
  }

  const q = search.trim().toLowerCase();

  if (q) {
    result = result.filter(
      (o) =>
        o.order_number.toLowerCase().includes(q) ||
        o.customer_name?.toLowerCase().includes(q)
    );
  }

  return result;
}, [orders, search, statusFilter]);

const stats = useMemo(() => {
  return {
    total: orders.length,
    new: orders.filter((o) => o.status === OrderStatus.NEW).length,
    ready: orders.filter((o) => o.status === OrderStatus.READY).length,
    picking: orders.filter((o) => o.status === OrderStatus.PICKING).length,
    packing: orders.filter((o) => o.status === OrderStatus.PACKING).length,
    shipped: orders.filter((o) => o.status === OrderStatus.SHIPPED).length,
    highPriority: orders.filter((o) => o.priority >= 3).length,
  };
}, [orders]);
```

---

# Type Definitions

## OrderStatus Enum

```ts
enum OrderStatus {
  NEW = "new",
  READY = "ready",
  PICKING = "picking",
  PACKING = "packing",
  SHIPPED = "shipped",
  CANCELLED = "cancelled",
}
```

---

## Order Type

```ts
type Order = {
  order_id: number;
  order_number: string;
  customer_name?: string | null;
  status: OrderStatus;
  priority: number;
  created_at: string;
  promised_ship_date?: string | null;
};
```

---

## OrderLine Type

```ts
type OrderLine = {
  order_line_id: number;
  order_id: number;
  product_id: number;
  quantity_ordered: number;
  quantity_picked: number;
  product_name?: string;
  product_sku?: string;
};
```

---

## OrderWithDetails Type

```ts
type OrderWithDetails = Order & {
  order_lines?: OrderLine[];
};
```

---

# API Endpoints

| Method | Endpoint | Description |
|------|------|------|
| GET | `/v1/orders` | Retrieve all orders with details |

---

# Response Example

```json
[
  {
    "order_id": 1,
    "order_number": "ORD-2026-001",
    "customer_name": "Acme Corp",
    "status": "picking",
    "priority": 2,
    "created_at": "2026-03-05T10:30:00Z",
    "promised_ship_date": "2026-03-07T17:00:00Z",
    "order_lines": [
      {
        "order_line_id": 1,
        "order_id": 1,
        "product_id": 42,
        "quantity_ordered": 10,
        "quantity_picked": 5,
        "product_name": "Widget A",
        "product_sku": "WGT-001"
      }
    ]
  }
]
```

---

# Helper Functions

## formatDate

Formats date strings for display.

```ts
function formatDate(dateString?: string | null): string {
  if (!dateString) return "—";

  const date = new Date(dateString);

  return new Intl.DateTimeFormat("en-US", {
    month: "short",
    day: "numeric",
    year: "numeric",
    hour: "2-digit",
    minute: "2-digit",
  }).format(date);
}
```

---

# StatusBadge

Color-coded badge based on order status.

| Status | Colors |
|------|------|
| New | Blue |
| Ready | Purple |
| Picking | Yellow |
| Packing | Orange |
| Shipped | Green |
| Cancelled | Red |

---

# PriorityBadge

Priority indicator based on value.

| Priority | Label | Colors |
|------|------|------|
| ≥ 3 | High | Red |
| 2 | Medium | Orange |
| 1 | Normal | Slate / Gray |

---

# Error Handling

| Scenario | Behavior |
|------|------|
| API Failure | Falls back to mock data |
| 404 Not Found | Uses mock data with console warning |
| No Orders | Displays "No orders found" message |
| No Search Results | Shows "Try adjusting your filters" hint |

---

# Dependencies

| Category | Items |
|------|------|
| React Hooks | `useEffect`, `useMemo`, `useState` |
| Icons | `Eye`, `Search`, `Package`, `AlertCircle` from `lucide-react` |
| Config | `API_BASE_URL` from `config/api` |

---

# User Experience

- Loading spinner during data fetch
- Real-time search filtering
- Status filter tabs with active state highlighting
- Hover effects on table rows
- Modal overlay for order details
- Results count in table footer
- Clear filters button when filters are active

---

# Related Pages

- [[Dashboard]] – Displays order statistics  
- [[Products]] – Products referenced in order lines  
- [[Inventory]] – Stock levels for ordered products