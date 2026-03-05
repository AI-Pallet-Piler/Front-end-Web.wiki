# Dashboard (Home Page)

The **Dashboard** is the main entry point of the application after authentication.  
It provides a **high-level overview** of the warehouse and highlights important alerts that require attention.

## Route

`/dashboard`

Configured in `App.tsx` and rendered inside the global `Layout`.

## Purpose

The Dashboard is designed to:

- Give users an immediate overview of the warehouse status
- Highlight critical situations such as low stock
- Act as a starting point for daily warehouse operations
- Display key performance indicators (KPIs) for warehouse managers and admins

**Accessible to:** Managers and Admins (protected by `ProtectedRoute`)

---

## Main Features

### 1. Page Header

The page starts with:

- A clear title (**Dashboard**)
- A short descriptive subtitle explaining it's an overview page

This helps users quickly understand their location within the application and the page's purpose.

---

### 2. Low Stock Alert Banner

A warning banner is displayed when items are running low on stock.

**Behavior:**

- Shows the number of low-stock items (**quantity 1–9**)  
  (above 0 and below the threshold)
- Uses an alert icon and orange/amber styling to draw attention
- Contains a direct link to the **Inventory** page for quick action

**Logic:**

```ts
const LOW_STOCK_THRESHOLD = 10;

const lowStockItems = inventory.filter(
  item => item.quantity > 0 && item.quantity < LOW_STOCK_THRESHOLD
);
```

---

### 3. Statistics Overview (KPI Cards)

The dashboard displays key warehouse statistics using **StatCard components** arranged in a responsive grid.

| Metric | Description | Calculation |
|------|------|------|
| Total Products | Count of all warehouse products | `products.length` |
| Active Orders | Orders in progress (`NEW`, `PICKING`, `PACKING`) | Filter by `OrderStatus` enum |
| Completed Today | Orders with `SHIPPED` status and `completed_at` = today | Filter by status + date |
| Low Stock Items | Products with quantity **1–9** (above 0, below threshold) | `qty > 0 && qty < 10` |

Each KPI is displayed using a reusable `StatCard` component containing:

- An icon (product, package, truck, alert)
- A descriptive label
- A highlighted numeric value
- Optional color coding  
  - Red for alerts  
  - Blue for informational metrics

---

## Components Used

```
Dashboard (Page)
├── Layout (global wrapper)
│   ├── Sidebar
│   ├── TopBar
│   ├── Footer
│   └── Main Content
│       ├── PageHeader
│       ├── LowStockAlert (conditional)
│       └── StatCard[] (4 cards)
├── ViewInventoryModal (if user clicks "View Inventory")
└── Loading Spinner (while fetching data)
```

---

## Data Flow

```mermaid
graph TD
    A[Dashboard Page Mounts] -->|useEffect| B[Fetch Data in Parallel]

    B -->|Promise.all| C[Fetch Orders]
    B -->|Promise.all| D[Fetch Products]
    B -->|Promise.all| E[Fetch Inventory]

    C --> F[Calculate Metrics]
    D --> F
    E --> F

    F -->|Filter by OrderStatus| G[activeOrders]
    F -->|Filter by completed_at + SHIPPED| H[completedToday]
    F -->|Filter qty > 0 && qty < 10| I[lowStockItems]

    G --> J[StatCard Grid]
    H --> J
    I --> J

    J --> K[User Views Dashboard]
```

---

## State Management

### Local State

```ts
interface DashboardState {
  orders: Order[];
  products: Product[];
  inventory: Inventory[];
  isLoading: boolean;
}
```

---

### Computed State (Memoized)

```ts
const LOW_STOCK_THRESHOLD = 10;

const activeOrders = useMemo(
  () =>
    orders.filter(o =>
      [OrderStatus.NEW, OrderStatus.PICKING, OrderStatus.PACKING].includes(o.status)
    ).length,
  [orders]
);

const completedToday = useMemo(
  () =>
    orders.filter(o => {
      if (o.status !== OrderStatus.SHIPPED) return false;

      const completed = new Date(o.completed_at);
      const today = new Date();

      return completed.toDateString() === today.toDateString();
    }).length,
  [orders]
);

const lowStockItems = useMemo(
  () =>
    inventory.filter(
      i => i.quantity > 0 && i.quantity < LOW_STOCK_THRESHOLD
    ).length,
  [inventory]
);
```

---

### Context State

**AuthContext**

Used to determine:

- Logged-in user
- User role
- Permissions for viewing dashboard content

---

## User Flow Diagram

```mermaid
graph LR
    A[User Logs In] --> B[Dashboard]
    B --> C[See KPIs]
    C --> D{Stock Issues?}

    D -->|Yes| E[Click Alert Link]
    D -->|No| F[Continue Navigation]

    E --> G[Inventory Page]
    F --> H[Navigate to Other Pages]
```

---

## API Endpoints

| Method | Endpoint | Description |
|------|------|------|
| GET | `/v1/orders` | Retrieve all warehouse orders |
| GET | `/v1/products` | Retrieve all products |
| GET | `/v1/inventory` | Retrieve inventory records |

**Optimization**

The dashboard uses `Promise.all()` to fetch all endpoints **in parallel**, reducing total loading time.

---

## Error Handling

| Scenario | Behavior |
|------|------|
| API Failure | Error is logged and empty arrays are used as a safe fallback |
| No Data | Cards display `0` but page still renders |
| Unauthorized Access | `ProtectedRoute` redirects user to Login |

---

## Dependencies

| Category | Items |
|------|------|
| React Hooks | `useEffect`, `useMemo`, `useState` |
| React Router | `useNavigate`, `useLocation`, `Link` |
| Components | `StatCard`, `Layout`, `LowStockAlert` |
| Context | `AuthContext` |

---

## Key Technical Notes

### Performance

Uses `useMemo` to prevent expensive metric recalculations on every render.

### Parallel Fetching

Uses `Promise.all()` to fetch multiple APIs simultaneously.

### EU Number Format

Handles comma (`,`) as decimal separator in inventory quantities.

### Responsive Design

Tailwind CSS grid adapts layout for:

- Mobile
- Tablet
- Desktop

---

## Related Pages

- [[Inventory]] – View and manage stock levels  
- [[Orders]] – Manage warehouse orders  
- [[Products]] – Manage product catalog