# Inventory

The **Inventory** page provides a comprehensive view of warehouse stock levels across all locations.  
It supports both **single-location (legacy)** and **multi-location** inventory management.

---

## Route

`/inventory`

Configured in `App.tsx` and rendered inside the global `Layout`.

---

## Purpose

The Inventory page is designed to:

- Display all inventory items with stock levels
- Search across product names, SKUs, and location codes
- Identify low-stock items requiring restocking
- View detailed inventory breakdown by location
- Edit inventory quantities per location

**Accessible to:** Admins and Managers (protected by `ProtectedRoute`)

---

# Main Features

## 1. Low Stock Alert Banner

A warning banner appears when items are below the threshold.

**Threshold:** `20` units

### Logic

```ts
const LOW_STOCK_THRESHOLD = 20;

const lowStockCount = inventory.filter(
  (r) => getTotalQty(r) <= LOW_STOCK_THRESHOLD
).length;
```

---

## 2. Search Functionality

Real-time search across multiple fields:

- Product name
- SKU
- Location codes (across **all locations** for each item)

### Logic

```ts
const filtered = inventory.filter((r) => {
  const locs = getLocations(r);

  return (
    r.product_name.toLowerCase().includes(q) ||
    r.sku.toLowerCase().includes(q) ||
    locs.some((l) => l.location_code.toLowerCase().includes(q))
  );
});
```

---

## 3. Inventory Table

| Column | Description |
|------|------|
| SKU | Product identifier (monospace font) |
| Product | Name and description |
| Quantity | Total stock across all locations |
| Locations | Number of storage locations |
| Status | Low Stock (orange) or In Stock (green) |
| Actions | View details and Edit buttons |

---

## 4. Status Badge

Color-coded stock level indicator.

| Status | Condition | Colors |
|------|------|------|
| Low Stock | Quantity ≤ 20 | Orange |
| In Stock | Quantity > 20 | Green |

---

## 5. Inventory Details Modal

View-only modal showing:

- Product information (name, SKU, description)
- Total quantity across all locations
- Breakdown by location (code and quantity)
- Stock status

---

## 6. Edit Inventory Modal

Edit modal allowing:

- Adjust quantities per location
- Add new locations
- Remove locations
- Input validation and confirmation

---

# Components Used

## ViewInventory (Page)

```
ViewInventory (Page)
├── Page Header
├── Low Stock Alert Banner (conditional)
├── Table Card
│   ├── Search Input
│   └── Inventory Table
│       └── Table Rows
│           ├── StatusBadge
│           └── Action Buttons (View, Edit)
├── InventoryDetailsModal
│   └── Location Breakdown Table
├── EditInventoryModal
│   ├── Location Editor
│   ├── Add Location Button
│   └── Confirmation Dialog
└── Loading Spinner
```

---

# Data Flow

```mermaid
graph TD
    A[Inventory Page Mounts] -->|useEffect| B[Fetch Inventory from API]
    B --> C[Set Inventory State]

    C --> D[Calculate Low Stock Count]
    D --> E[Display Alert if Low Stock > 0]

    C --> F[Apply Search Filter]
    F --> G[Render Filtered Table]

    G --> H{User Action}

    H -->|Search| F

    H -->|View Details| I[Open InventoryDetailsModal]
    I --> J[Display Location Breakdown]

    H -->|Edit| K[Open EditInventoryModal]
    K --> L[Edit Location Quantities]
    L --> M[Submit PUT Request]
    M --> N[Update Inventory State]
    N --> C
```

---

# Multi-Location Support

The page supports both legacy single-location and new multi-location inventory.

```mermaid
graph LR
    A[Inventory Row] --> B{Has locations array?}
    B -->|Yes| C[Use Multi-Location Data]
    B -->|No| D[Fallback to Single Location]
    C --> E[Sum All Location Quantities]
    D --> F[Use quantity + location_code fields]
```

---

# Helper Functions

```ts
function getLocations(r: InventoryRow): InventoryLocation[] {
  if (r.locations?.length) return r.locations;

  return r.location_code
    ? [{ location_code: r.location_code, quantity: r.quantity ?? 0 }]
    : [];
}

function getTotalQty(r: InventoryRow): number {
  return getLocations(r).reduce((sum, l) => sum + (l.quantity ?? 0), 0);
}
```

---

# State Management

## Local State

```ts
interface ViewInventoryState {
  inventory: InventoryRow[];
  search: string;
  isLoading: boolean;
  selectedRow: InventoryRow | null;  // For edit modal
  detailsRow: InventoryRow | null;   // For details modal
}
```

---

## Computed State (Memoized)

```ts
const filtered = useMemo(() => {
  const q = search.trim().toLowerCase();
  if (!q) return inventory;

  return inventory.filter((r) => {
    const locs = getLocations(r);

    return (
      r.product_name.toLowerCase().includes(q) ||
      r.sku.toLowerCase().includes(q) ||
      locs.some((l) => l.location_code.toLowerCase().includes(q))
    );
  });
}, [inventory, search]);

const lowStockCount = useMemo(() => {
  return inventory.filter((r) => getTotalQty(r) <= LOW_STOCK_THRESHOLD).length;
}, [inventory]);
```

---

# Type Definitions

## InventoryLocation Type

```ts
type InventoryLocation = {
  location_code: string;
  quantity: number;
};
```

---

## InventoryRow Type

```ts
type InventoryRow = {
  inventory_id: number;
  product_id: number;
  location_id: number;
  sku: string;
  product_name: string;
  product_description?: string | null;
  quantity: number;
  location_code: string;
  locations?: InventoryLocation[];
};
```

---

# API Endpoints

| Method | Endpoint | Description |
|------|------|------|
| GET | `/v1/inventory` | Retrieve all inventory items |
| PUT | `/v1/inventory/:id` | Update inventory quantities |

---

# Inventory Response Example

```json
[
  {
    "inventory_id": 1,
    "product_id": 42,
    "location_id": 1,
    "sku": "WGT-001",
    "product_name": "Widget A",
    "product_description": "A sample widget",
    "quantity": 50,
    "location_code": "A-01-01",
    "locations": [
      { "location_code": "A-01-01", "quantity": 30 },
      { "location_code": "B-02-03", "quantity": 20 }
    ]
  }
]
```

---

# Modal Callbacks

## onSaved Callback (Edit Modal)

Updates both the inventory list and the details modal (if open).

```ts
onSaved={(updated) => {
  setInventory((prev) =>
    prev.map((x) => (x.inventory_id === updated.inventory_id ? updated : x))
  );

  setDetailsRow((prev) =>
    prev?.inventory_id === updated.inventory_id ? updated : prev
  );
}}
```

---

# Error Handling

| Scenario | Behavior |
|------|------|
| Fetch Failure | Alert message, empty inventory list |
| Update Failure | Alert message, modal remains open |
| No Results | "No inventory found" message |
| No Search Results | "Try adjusting your search" hint |

---

# Dependencies

| Category | Items |
|------|------|
| React Hooks | `useEffect`, `useMemo`, `useState` |
| Icons | `AlertTriangle`, `Eye`, `PackagePlus`, `Search` from `lucide-react` |
| Components | `EditInventoryModal`, `InventoryDetailsModal` |
| Config | `API_BASE_URL` |

---

# User Experience

- Loading spinner during data fetch
- Real-time search filtering
- Low stock indicator (↓ arrow) on quantities
- Color-coded status badges
- Results count in table footer
- Low stock threshold displayed in footer
- Modals stay in sync after edits

---

# Related Pages

- [[Dashboard]] – Shows low stock count  
- [[Products]] – Product details referenced in inventory  
- [[Orders]] – Order fulfillment depends on inventory