# Login

The **Login** page is the authentication entry point for all users. It supports two distinct authentication flows based on user role:

- **Badge-based login** for Pickers
- **Email/Password login** for Managers and Admins

---

## Route

`/login`

This is the default route for unauthenticated users. After successful authentication, users are redirected to their appropriate destination.

---

## Purpose

The Login page is designed to:

- Authenticate warehouse staff before accessing the application
- Support multiple authentication methods based on user role
- Redirect Pickers to a separate mobile-optimized application
- Redirect Managers/Admins to the Dashboard

**Accessible to:** All users (public route)

---

# Main Features

## 1. Role Toggle

Users can switch between two authentication modes:

- **Picker** – Badge-based authentication
- **Manager/Admin** – Email and password authentication

The toggle updates the form fields dynamically based on selection.

---

## 2. Picker Authentication (Badge Login)

Pickers authenticate using their unique badge number.

### Flow

1. User enters badge number  
2. System validates badge exists via API  
3. If valid, user is redirected to the **Picker App** (separate application)  
4. If invalid, an error message is displayed  

### Logic

```ts
const badgeRes = await fetch(`${API_BASE_URL}/v1/users/badge/${badge}`);

if (!badgeRes.ok) {
  throw new Error("Invalid badge number");
}

const pickerData = await badgeRes.json();

window.location.href =
  `${PICKER_APP_URL}?userId=${pickerData.user_id}&name=${encodeURIComponent(pickerData.name)}`;
```

---

## 3. Manager/Admin Authentication (Email + Password)

Managers and Admins authenticate using email and password credentials.

### Flow

1. User enters email and password  
2. System sends credentials to authentication API  
3. API returns JWT token on success  
4. Token is decoded to extract user information and role  
5. User data is stored in **AuthContext** and **localStorage**  
6. User is redirected to **Dashboard**

### Logic

```ts
const res = await fetch(`${API_BASE_URL}/v1/auth/login`, {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ email, password }),
});

if (!res.ok) {
  throw new Error("Invalid email or password");
}

const { token } = await res.json();

const payload = JSON.parse(atob(token.split(".")[1]));

localStorage.setItem("token", token);

login({
  user_id: payload.user_id,
  name: payload.name,
  email: payload.email,
  role: payload.role,
});

navigate("/dashboard");
```

---

## 4. Form Validation

Basic client-side validation before API calls:

- Badge number must not be empty (**Picker mode**)
- Email and password must not be empty (**Manager/Admin mode**)
- Error messages are displayed below the form on failure

---

# Components Used

```
Login (Page)
├── Role Toggle (Picker / Manager-Admin)
├── Form Container
│   ├── Badge Input (Picker mode)
│   │   └── Badge Number Field
│   └── Credentials Form (Manager/Admin mode)
│       ├── Email Field
│       └── Password Field
├── Submit Button
├── Error Message (conditional)
└── Loading Spinner (during authentication)
```

---

# Authentication Flow Diagram

```mermaid
graph TD
    A[User Visits /login] --> B{Select Role}

    B -->|Picker| C[Enter Badge Number]
    B -->|Manager/Admin| D[Enter Email + Password]

    C --> E[Submit Badge]
    E --> F{Badge Valid?}

    F -->|Yes| G[Redirect to Picker App]
    F -->|No| H[Show Error]

    D --> I[Submit Credentials]
    I --> J{Credentials Valid?}

    J -->|Yes| K[Receive JWT Token]
    J -->|No| L[Show Error]

    K --> M[Decode JWT Payload]
    M --> N[Store Token in localStorage]
    N --> O[Update AuthContext]
    O --> P[Redirect to Dashboard]
```

---

# State Management

## Local State

```ts
interface LoginState {
  role: "picker" | "manager";
  badge: string;
  email: string;
  password: string;
  error: string | null;
  isLoading: boolean;
}
```

---

## Context Integration

```ts
login({
  user_id: number;
  name: string;
  email: string;
  role: "admin" | "manager" | "picker";
});
```

---

# JWT Token Structure

```ts
interface JWTPayload {
  user_id: number;
  name: string;
  email: string;
  role: "admin" | "manager" | "picker";
  iat: number;
  exp: number;
}
```

### Decoding

```ts
const payload = JSON.parse(atob(token.split(".")[1]));
```

---

# API Endpoints

| Method | Endpoint | Description |
|------|------|------|
| GET | `/v1/users/badge/:badge` | Lookup picker by badge number |
| POST | `/v1/auth/login` | Authenticate with email/password |

---

# Request / Response Examples

## Picker Badge Lookup

**Request**

```
GET /v1/users/badge/12345
```

**Response**

```json
{
  "user_id": 42,
  "name": "John Picker",
  "badge": "12345",
  "role": "picker"
}
```

---

## Manager/Admin Login

**Request**

```
POST /v1/auth/login
Content-Type: application/json
```

```json
{
  "email": "admin@warehouse.com",
  "password": "securepassword"
}
```

**Response**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

---

# Error Handling

| Scenario | Behavior |
|------|------|
| Invalid Badge | "Invalid badge number" error displayed |
| Invalid Credentials | "Invalid email or password" error displayed |
| Network Error | Generic error message displayed and logged |
| Empty Fields | Form validation prevents submission |

---

# Environment Variables

| Variable | Description |
|------|------|
| `VITE_API_BASE_URL` | Backend API base URL |
| `VITE_PICKER_APP_URL` | URL of the separate Picker application |

---

# Dependencies

| Category | Items |
|------|------|
| React Hooks | `useState` |
| React Router | `useNavigate` |
| Context | `useAuth` from `AuthContext` |
| Icons | `Loader2` from `lucide-react` |

---

# Security Considerations

- Passwords are **never stored client-side**
- Credentials are sent directly to the authentication API
- JWT tokens are stored in **localStorage** for session persistence
- Token expiration is handled by the backend
- Badge lookup does not expose sensitive data

---

# User Experience

- Loading spinner displayed during API calls
- Error messages are clear and actionable
- Form inputs are disabled during submission
- Automatic redirect after successful login

---

# Related Pages

- [[Dashboard]] – Redirect destination for Managers/Admins