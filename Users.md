# Users

The **Users** page provides comprehensive user management capabilities including creating, editing, and deleting system users.  
It supports three user roles with different permission levels.

---

## Route

`/users`

Configured in `App.tsx` and rendered inside the global `Layout`.

---

## Purpose

The Users page is designed to:

- Display all system users in a searchable table
- Create new users with role-based permissions
- Edit existing user information and roles
- Delete users from the system
- Track user activity (last login)

**Accessible to:** Admins and Managers (protected by `ProtectedRoute`)

---

# Main Features

## 1. User List Table

Displays all users with the following columns.

| Column | Description |
|--------|-------------|
| User | Avatar, name, and email |
| Badge | Badge number (monospace font) |
| Role | Admin, Manager, or Picker |
| Last Login | Timestamp of last login |
| Actions | Edit and Delete buttons |

---

## 2. Search Functionality

Real-time search across multiple fields.

```ts
const filteredUsers = users.filter(
  (user) =>
    user.email.toLowerCase().includes(q) ||
    user.role.toLowerCase().includes(q) ||
    user.name.toLowerCase().includes(q)
);
```

---

## 3. Create User Modal

Form to add new users with:

- Name (**required**)
- Email (**required**)
- Badge Number (**required**)
- Role selection (Admin, Manager, Picker)
- Password (**required for Admin/Manager only**)

### Validation Logic

```ts
if (!newUser.name || !newUser.email || !newUser.badge_number) {
  setCreateError("Name, Email, and Badge Number are required.");
  return;
}

const requiresPassword = newUser.role === "admin" || newUser.role === "manager";

if (requiresPassword && !newUser.password) {
  setCreateError("Password is required for Admin and Manager roles.");
  return;
}
```

---

## 4. Edit User Modal

Edit existing user details:

- Name, email, badge number
- Role change with confirmation
- Password update (**Admin/Manager only**)

### Role Change Confirmation

When downgrading **Admin/Manager → Picker**, a confirmation dialog appears before saving.

---

## 5. Delete User

Delete flow with confirmation modal:

1. User clicks delete button  
2. Confirmation modal appears  
3. User confirms deletion  
4. API `DELETE` request is sent  
5. User removed from list  
6. Toast notification shown

---

## 6. Toast Notifications

Temporary feedback messages for actions.

- Success (green): `"User created successfully!"`
- Error (red): `"Failed to update user."`

Auto-dismiss after **2.5 seconds**.

---

# User Roles

| Role | Description | Password Required |
|------|-------------|------------------|
| Admin | Full system access | Yes |
| Manager | Warehouse management | Yes |
| Picker | Order picking only | No (uses badge) |

---

# Components Used

## ManageUsers (Page)

```
ManageUsers (Page)
├── Page Header
│   └── Add User Button
├── Toast Notification (conditional)
├── Table Card
│   ├── Search Input
│   └── Users Table
│       └── Table Rows
│           ├── Avatar (initials)
│           └── Action Buttons (Edit, Delete)
├── Create User Modal
│   ├── Name Input
│   ├── Email Input
│   ├── Badge Number Input
│   ├── Role Select
│   └── Password Input (conditional)
├── Edit User Modal
│   ├── User Form Fields
│   ├── Role Select
│   ├── Password Input (conditional)
│   └── Role Change Confirmation
├── Delete Confirmation Modal
└── Loading State
```

---

# Data Flow

```mermaid
graph TD
    A[Users Page Mounts] -->|useEffect| B[Fetch Users from API]
    B --> C[Set Users State]

    C --> D[Render Users Table]

    D --> E{User Action}

    E -->|Search| F[Filter Users]
    F --> D

    E -->|Add User| G[Open Create Modal]
    G --> H[Fill Form]
    H --> I[Validate Fields]
    I --> J[POST to API]
    J --> K[Add to Users List]
    K --> L[Show Success Toast]

    E -->|Edit| M[Open Edit Modal]
    M --> N[Modify Fields]
    N --> O{Role Changed?}
    O -->|To Picker| P[Confirm Role Change]
    O -->|No| Q[Save Changes]
    P --> Q
    Q --> R[PUT to API]
    R --> S[Update Users List]
    S --> L

    E -->|Delete| T[Open Delete Modal]
    T --> U[Confirm Delete]
    U --> V[DELETE to API]
    V --> W[Remove from List]
    W --> L
```

---

# State Management

## Local State

```ts
interface ManageUsersState {
  users: UserData[];
  searchTerm: string;
  isLoading: boolean;

  // Edit modal
  editingUser: UserData | null;
  isSaving: boolean;
  editPassword: string;
  pendingRoleChange: string | null;

  // Create modal
  isCreateOpen: boolean;
  createError: string;
  newUser: CreateUserForm;

  // Delete modal
  deleteTarget: UserData | null;
  isDeleting: boolean;

  // Toast
  toast: { type: "success" | "error"; message: string } | null;
}
```

---

# Type Definitions

## UserData Type

```ts
interface UserData {
  user_id: number;
  name: string;
  email: string;
  badge_number: string;
  role: "admin" | "manager" | "picker";
  created_at: string;
  updated_at: string;
  last_login: string | null;
}
```

---

## CreateUserForm Type

```ts
type CreateUserForm = {
  name: string;
  email: string;
  badge_number: string;
  role: "admin" | "manager" | "picker";
  password: string;
};
```

---

# API Endpoints

| Method | Endpoint | Description |
|------|------|------|
| GET | `/v1/users` | Retrieve all users |
| POST | `/v1/users/create` | Create new user |
| PUT | `/v1/users/:id` | Update user |
| DELETE | `/v1/users/:id` | Delete user |

---

# Create User Request Example

```json
{
  "name": "John Doe",
  "email": "john@warehouse.com",
  "badge_number": "12345",
  "role": "picker",
  "password": "secure_password"
}
```

---

# User Response Example

```json
{
  "user_id": 1,
  "name": "John Doe",
  "email": "john@warehouse.com",
  "badge_number": "12345",
  "role": "picker",
  "created_at": "2026-03-05T10:30:00Z",
  "updated_at": "2026-03-05T10:30:00Z",
  "last_login": null
}
```

---

# Toast Notification System

```ts
const showToast = (t: { type: "success" | "error"; message: string }) => {
  setToast(t);
  window.setTimeout(() => setToast(null), 2500);
};
```

---

# Error Handling

| Scenario | Behavior |
|------|------|
| Fetch Failure | Toast error, empty users list |
| Create Validation Error | Error message shown in modal |
| Create API Error | Toast error, modal remains open |
| Update Failure | Toast error |
| Delete Failure | Toast error |

---

# Dependencies

| Category | Items |
|------|------|
| React Hooks | `useEffect`, `useMemo`, `useState` |
| Icons | `Search`, `UserPlus`, `Trash2`, `X`, `Pencil`, `CheckCircle2`, `AlertTriangle` from `lucide-react` |
| Config | `API_BASE_URL` |

---

# User Experience

- Loading state during data fetch
- Real-time search filtering
- Avatar with user initials
- Role-based password field visibility
- Confirmation for role downgrades
- Toast notifications for feedback
- Auto-dismiss toast after 2.5s
- Results count in table footer

---

# Security Notes

- Passwords are only required for Admin/Manager roles
- Pickers authenticate via badge number
- Password field hidden when role is Picker
- Role change confirmation prevents accidental downgrades

---

# Related Pages

- [[Login]] – User authentication  
- [[Dashboard]] – Access based on user role  
- [[Orders]] – Pickers assigned to orders