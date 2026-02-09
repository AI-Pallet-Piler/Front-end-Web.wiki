# Dashboard

The **Dashboard** is the main entry point of the application after authentication.  
It provides a **high-level overview** of the warehouse and highlights important alerts that require attention.

---

## Route
/dashboard


Configured in `App.tsx` and rendered inside the global `Layout`.

---

## Purpose

The Dashboard is designed to:
- Give users an immediate overview of the warehouse status
- Highlight critical situations such as low stock
- Act as a starting point for daily warehouse operations

---

## Main Features

### 1. Page Header

The page starts with:
- A clear title (**Dashboard**)
- A short descriptive subtitle

This helps users quickly understand where they are in the application.

---

### 2. Low Stock Alert Banner

A warning banner is displayed when items are running low on stock.

**Behavior:**
- Shows the number of low-stock items
- Uses an alert icon and orange styling to draw attention
- Contains a direct link to the **Inventory** page

```ts
<Link to="/inventory">View Inventory</Link>```

### 3. Statistics Overview

The dashboard displays key warehouse statistics using card components.

Displayed metrics:
*Total Products
*Active Orders
*Low Stock Items
Each metric is presented in a card containing:
*An icon
*A descriptive label
*A highlighted numeric value