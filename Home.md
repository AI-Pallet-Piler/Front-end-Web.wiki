
# AI-Pallet-Piler — Frontend Wiki

This wiki documents the **frontend implementation** of the **AI-Pallet-Piler Platform (Warehouse Management System)**.

The frontend is built as a **single-page application (SPA)** using **React and TypeScript**, with a strong focus on:
- clear component separation
- reusable UI patterns
- role-based navigation and access control
- maintainable, scalable frontend architecture

This wiki focuses **exclusively on the frontend**.  

---

## Tech Stack Overview

- **React** (functional components & hooks)
- **TypeScript**
- **React Router v6** (nested routes & protected routes)
- **Tailwind CSS** (utility-first styling)
- **lucide-react** (icon library)

---

## Key Frontend Features

- Shared application layout (Sidebar, TopBar, Footer)
- Role-based navigation (Admin / Manager)
- Route protection using `ProtectedRoute`
- Product management UI:
  - View products
  - Create new products
  - Edit existing products
  - View product details (modal)
  - Delete product confirmation
- Inventory management UI:
  - View inventory overview
  - Low-stock alerts
  - Multi-location inventory support
  - Inventory details modal
  - Edit inventory modal (per location)
- Clean modal patterns with scroll locking and ESC handling

---

## Application Pages

- **Dashboard** – Overview & alerts
- **Products**
  - Product list
  - Add product
  - Edit product
  - Product details modal
- **Inventory**
  - Inventory overview
  - Inventory details per product
  - Multi-location inventory editing
- **Users** *(work in progress)*

---

## Architecture Principles

- **Pages** handle routing and high-level UI
- **Components** are reusable and UI-focused
- **Context** manages global application state (authentication)
- **Route guards** enforce role-based access
- **Separation of concerns** between frontend and backend layers

---

## Wiki Navigation

Use the pages below to explore the frontend in detail:

- [[Project Structure]]
- [[Tech Stack]]
- [[Routing]]
- [[Authentication & Authorization]]
- [[Navigation & Sidebar]]
- [[Layout System]]
- [[Pages]]
- [[Modals & Components]]
- [[UI & Styling Conventions]]
- [[Known Limitations]]

---

## Notes

- This wiki reflects the current **MVP state** of the frontend.
- Backend APIs are consumed by the frontend but are documented separately.
- Some pages (Users, Settings) are still under active development.
