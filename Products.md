# Products

The **Products** feature provides comprehensive management of warehouse products including viewing, adding, editing, and deleting products.  
It consists of three sub-pages:

- **View Products** (list)
- **Add Product** (form)
- **Edit Product** (form)

---

## Routes

| Route | Page | Description |
|-------|------|-------------|
| `/products` | `ViewProduct` | Main product list with search and actions |
| `/products/add` | `AddProduct` | Form to create a new product |
| `/products/edit/:productId` | `EditProduct` | Form to modify an existing product |

All routes are configured in `App.tsx` and rendered inside the global `Layout`.

---

## Purpose

The Products pages are designed to:

- Display all warehouse products in a searchable table
- View detailed product specifications
- Add new products with dimensions, weight, and handling flags
- Edit existing product information
- Delete products from the system
- Create initial inventory entries for new products

**Accessible to:** Admins and Managers (protected by `ProtectedRoute`)

---

# Main Features

## 1. Product List (ViewProduct)

### Search Functionality

Real-time search across product **name** and **SKU**.

```ts
const filteredProducts = products.filter(
  (p) => p.name.toLowerCase().includes(q) || p.sku.toLowerCase().includes(q)
);
```

---

### Products Table

| Column | Description |
|------|------|
| SKU | Unique product identifier (monospace font) |
| Product | Name and description |
| Weight | Weight in kilograms |
| Dimensions | Length × Width × Height in cm |
| Flags | Handling badges (Fragile, Liquid, Upright) |
| Actions | View, Edit, Delete buttons |

---

### Product Badges

Color-coded handling flags.

| Flag | Color | Description |
|------|------|-------------|
| Fragile | Orange | Product requires careful handling |
| Liquid | Blue | Product contains liquid |
| Upright | Purple | Product must remain upright |

---

## 2. Add Product (AddProduct)

Form to create new products with:

- Basic info (name, SKU, category, description)
- Physical specs (length, width, height, weight)
- Handling flags (fragile, liquid, upright)
- Initial inventory (quantity, location code)

---

### Number Input Handling

Supports EU decimal format (comma as separator).

```ts
function normalizeNumberInput(v: string) {
  if (v.trim() === "") return "";
  const normalized = v.replace(",", ".");
  const num = Number(normalized);
  if (Number.isNaN(num)) return v;
  return String(Math.max(0, num));
}
```

---

## 3. Edit Product (EditProduct)

Same form as Add Product, but **pre-populated** with existing product data.

### Optimization

Uses router state when navigating from product list to avoid an extra API call.

```ts
const productFromState = (location.state as { product?: Product })?.product;

if (productFromState) {
  setProduct(productFromState);
} else {
  // Fetch from API as fallback
  fetch(`${API_BASE_URL}/v1/products/${productId}`);
}
```

---

## 4. View Product Modal

Clicking the **eye icon** opens a modal displaying:

- Product name and SKU
- Full description
- Physical dimensions and weight
- Handling flags
- Timestamps (created, updated)

---

## 5. Delete Product

Delete flow with confirmation:

1. User clicks delete button  
2. Confirmation modal appears  
3. User confirms deletion  
4. API `DELETE` request is sent  
5. Product is removed from list (optimistic UI)

```ts
const confirmDelete = async () => {
  const res = await fetch(
    `${API_BASE_URL}/v1/products/${deleteTarget.product_id}`,
    { method: "DELETE" }
  );

  if (!res.ok) throw new Error("Failed to delete product");

  setProducts((prev) =>
    prev.filter((p) => p.product_id !== deleteTarget.product_id)
  );
};
```

---

# Components Used

## ViewProduct (Page)

```
ViewProduct (Page)
├── Page Header
│   └── Add Product Button (Link)
├── Search Input
├── Products Table
│   └── Table Rows
│       ├── Badge (Fragile/Liquid/Upright)
│       └── Action Buttons
├── ViewProductModal
├── DeleteProductModal
└── Loading Spinner
```

---

## AddProduct (Page)

```
AddProduct (Page)
├── Page Header
│   └── Back Button (Link)
├── Form Card
│   ├── Basic Information Section
│   │   ├── Name Input
│   │   ├── SKU Input
│   │   ├── Category Select
│   │   └── Description Textarea
│   ├── Physical Specifications Section
│   │   ├── Dimensions Inputs (L × W × H)
│   │   ├── Weight Input
│   │   └── Dimensions Preview
│   ├── Handling Flags Section
│   │   ├── Fragile Checkbox
│   │   ├── Liquid Checkbox
│   │   └── Upright Checkbox
│   └── Initial Inventory Section
│       ├── Quantity Input
│       └── Location Code Input
└── Submit Button
```

---

## EditProduct (Page)

```
EditProduct (Page)
├── Same structure as AddProduct
└── Pre-populated with existing product data
```

---

# Data Flow

```mermaid
graph TD
    A[User Navigates to /products] --> B[Fetch Products from API]
    B --> C[Display Product List]

    C --> D{User Action}

    D -->|Search| E[Filter Products]
    E --> C

    D -->|View| F[Open ViewProductModal]
    F --> G[Display Product Details]

    D -->|Add| H[Navigate to /products/add]
    H --> I[Fill Product Form]
    I --> J[Submit POST Request]
    J --> K[Navigate to /products]

    D -->|Edit| L[Navigate to /products/edit/:id]
    L --> M{Has Router State?}
    M -->|Yes| N[Use Cached Product]
    M -->|No| O[Fetch Product from API]
    N --> P[Pre-populate Form]
    O --> P
    P --> Q[Submit PUT Request]
    Q --> K

    D -->|Delete| R[Open Delete Modal]
    R --> S[Confirm Delete]
    S --> T[Submit DELETE Request]
    T --> U[Remove from List]
```

---

# State Management

## ViewProduct State

```ts
interface ViewProductState {
  products: Product[];
  search: string;
  isLoading: boolean;
  selected: Product | null;        // For view modal
  deleteTarget: Product | null;    // For delete modal
  isDeleting: boolean;
}
```

---

## AddProduct State

```ts
interface AddProductState {
  form: ProductForm;
  isSubmitting: boolean;
}
```

---

## EditProduct State

```ts
interface EditProductState {
  product: Product | null;
  form: ProductForm;
  isLoading: boolean;
  isSubmitting: boolean;
}
```

---

# Type Definitions

## Product Type

```ts
type Product = {
  product_id: number;
  sku: string;
  name: string;
  description?: string | null;
  length_cm: number;
  width_cm: number;
  height_cm: number;
  weight_kg: number;
  is_fragile: boolean;
  is_liquid: boolean;
  requires_upright: boolean;
  max_stack_layers?: number | null;
  pick_frequency?: number | null;
  created_at?: string | null;
  updated_at?: string | null;
};
```

---

## ProductForm Type

```ts
type ProductForm = {
  name: string;
  sku: string;
  category: string;
  description: string;
  length_cm: string;
  width_cm: string;
  height_cm: string;
  weight_kg: string;
  manufacturer: string;
  supplier: string;
  is_fragile: boolean;
  is_liquid: boolean;
  requires_upright: boolean;
  initial_quantity: string;
  location_code: string;
};
```

---

# API Endpoints

| Method | Endpoint | Description |
|------|------|------|
| GET | `/v1/products` | Retrieve all products |
| GET | `/v1/products/:id` | Retrieve single product |
| POST | `/v1/products` | Create new product |
| PUT | `/v1/products/:id` | Update existing product |
| DELETE | `/v1/products/:id` | Delete product |

---

# Create Product Request Example

```json
{
  "name": "Widget A",
  "sku": "WGT-001",
  "description": "A sample widget",
  "length_cm": 10,
  "width_cm": 5,
  "height_cm": 3,
  "weight_kg": 0.5,
  "is_fragile": true,
  "is_liquid": false,
  "requires_upright": false,
  "max_stack_layers": 10,
  "pick_frequency": 0,
  "initial_quantity": 100,
  "location_code": "A-01-01"
}
```

---

# Product Response Example

```json
{
  "product_id": 1,
  "sku": "WGT-001",
  "name": "Widget A",
  "description": "A sample widget",
  "length_cm": 10,
  "width_cm": 5,
  "height_cm": 3,
  "weight_kg": 0.5,
  "is_fragile": true,
  "is_liquid": false,
  "requires_upright": false,
  "max_stack_layers": 10,
  "pick_frequency": 0,
  "created_at": "2026-03-05T10:30:00Z",
  "updated_at": "2026-03-05T10:30:00Z"
}
```

---

# Helper Functions

## formatDimensions

```ts
function formatDimensions(p: Product) {
  return `${p.length_cm} × ${p.width_cm} × ${p.height_cm} cm`;
}
```

---

## normalizeNumberInput

Handles EU decimal format and prevents negative values.

```ts
function normalizeNumberInput(v: string) {
  if (v.trim() === "") return "";
  const normalized = v.replace(",", ".");
  const num = Number(normalized);
  if (Number.isNaN(num)) return v;
  return String(Math.max(0, num));
}
```

---

# Error Handling

| Scenario | Behavior |
|------|------|
| API Fetch Failure | Console error, empty product list |
| Create Failure | Alert message, form remains |
| Update Failure | Alert message, form remains |
| Delete Failure | Alert message, product stays in list |
| Product Not Found | Displays loading then redirect |

---

# Category Options

```ts
const CATEGORY_OPTIONS = [
  "Electronics",
  "Industrial",
  "Furniture",
  "Chemicals",
  "Packaging",
];
```

---

# Dependencies

| Category | Items |
|------|------|
| React Hooks | `useEffect`, `useMemo`, `useState` |
| React Router | `Link`, `useNavigate`, `useLocation`, `useParams` |
| Icons | `Eye`, `Search`, `Trash2`, `ArrowLeft`, `Save` from `lucide-react` |
| Components | `ViewProductModal`, `DeleteProductModal` |

---

# User Experience

- Loading spinner during data fetch
- Real-time search filtering
- Dimensions preview while typing
- Optimistic UI updates for delete
- Router state optimization for edit page
- Success/error alerts for form submissions
- Disabled submit button while processing

---

# Related Pages

- [[Dashboard]] – Shows total products count  
- [[Inventory]] – Stock levels per product  
- [[Orders]] – Products in order lines