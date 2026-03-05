# Settings

The **Settings** page provides configuration options for notifications, security, data management, and system preferences.  
Currently, it implements **frontend UI only** with placeholder functionality (no persistence / no backend integration yet).

---

## Route

`/settings`

Configured in `App.tsx` and rendered inside the global `Layout`.

---

## Purpose

The Settings page is designed to:

- Configure notification preferences
- Manage security settings (password change)
- Export data in various formats
- Schedule automated backups
- Set system preferences (timezone)

**Accessible to:** Admins and Managers (protected by `ProtectedRoute`)

---

# Main Features

## 1. Notifications Section

Configure alert and notification preferences.

| Setting | Description | Default |
|---------|-------------|---------|
| Low stock alerts | Notify when items are low | Enabled |
| Order notifications | Notify on order status changes | Enabled |
| Email reports | Send periodic email reports | Disabled |

### State

```ts
const [lowStockAlerts, setLowStockAlerts] = useState(true);
const [orderNotifications, setOrderNotifications] = useState(true);
const [emailReports, setEmailReports] = useState(false);
```

---

## 2. Security Section

Password and access control settings.

**Change Password** button opens a modal with:

- Current password field
- New password field
- Confirm password field

---

## 3. Data Management Section

Backup and export options.

**Export Data** button opens a modal with:

- Export as CSV option
- Export as JSON option

**Schedule Backups** button opens a modal with:

- Frequency selection (Daily, Weekly, Monthly)

---

## 4. System Preferences Section

General system configuration.

**Timezone** dropdown with options:

- UTC-5 (Eastern Time)
- UTC+0 (GMT)
- UTC+1 (Central European Time)
- UTC+2 (Eastern European Time)

---

# Components Used

```
Settings (Page)
├── Page Header
├── Settings Grid (2 columns)
│   ├── Notifications Card
│   │   ├── Icon (Bell)
│   │   └── Checkbox Options
│   ├── Security Card
│   │   ├── Icon (Shield)
│   │   └── Change Password Button
│   ├── Data Management Card
│   │   ├── Icon (Database)
│   │   ├── Export Data Button
│   │   └── Schedule Backups Button
│   └── System Preferences Card
│       ├── Icon (Clock)
│       └── Timezone Select
├── Change Password Modal
├── Export Data Modal
└── Schedule Backups Modal
```

---

# Modal Component

Reusable modal component with:

- ESC key to close
- Click outside to close
- Scroll lock when open
- Header with title and close button
- Content area
- Footer with close button

### Signature (Example)

```ts
function Modal({
  open,
  title,
  subtitle,
  children,
  onClose,
}: {
  open: boolean;
  title: string;
  subtitle?: string;
  children: React.ReactNode;
  onClose: () => void;
}) {
  // ...
}
```

---

## Modal Behavior

```ts
useEffect(() => {
  if (!open) return;

  const prev = document.body.style.overflow;

  const onKeyDown = (e: KeyboardEvent) => {
    if (e.key === "Escape") onClose();
  };

  document.addEventListener("keydown", onKeyDown);
  document.body.style.overflow = "hidden";

  return () => {
    document.removeEventListener("keydown", onKeyDown);
    document.body.style.overflow = prev;
  };
}, [open, onClose]);
```

---

# State Management

## Local State

```ts
interface SettingsState {
  // Notification preferences
  lowStockAlerts: boolean;
  orderNotifications: boolean;
  emailReports: boolean;

  // System preferences
  timezone: string;

  // Modal state
  modal: null | "password" | "export" | "backups";
}
```

---

# User Flow

```mermaid
graph TD
    A[User Opens Settings] --> B[View Settings Grid]

    B --> C{Select Action}

    C -->|Toggle Notification| D[Update Checkbox State]

    C -->|Change Timezone| E[Select from Dropdown]

    C -->|Change Password| F[Open Password Modal]
    F --> G[Enter Passwords]
    G --> H[Submit Change]

    C -->|Export Data| I[Open Export Modal]
    I --> J[Select Format]
    J --> K[Download File]

    C -->|Schedule Backups| L[Open Backups Modal]
    L --> M[Select Frequency]
    M --> N[Save Schedule]
```

---

# Section Icons

| Section | Icon | Color |
|---------|------|-------|
| Notifications | Bell | Blue |
| Security | Shield | Purple |
| Data Management | Database | Green |
| System Preferences | Clock | Orange |

---

# Card Structure

Each settings card follows a consistent structure.

```
┌─────────────────────────────────┐
│ [Icon]  Title                   │
│         Subtitle/description    │
│                                 │
│         [ Settings controls ]   │
│                                 │
└─────────────────────────────────┘
```

---

# Dependencies

| Category | Items |
|------|------|
| React Hooks | `useEffect`, `useState` |
| Icons | `Bell`, `Shield`, `Database`, `Clock`, `X` from `lucide-react` |

---

# Current Limitations

| Feature | Status |
|---------|--------|
| Notification preferences | UI only (not persisted) |
| Change password | UI only (no API call) |
| Export data | UI only (no download) |
| Schedule backups | UI only (no persistence) |
| Timezone | UI only (not applied) |

---

# API Endpoints (Planned)

| Method | Endpoint | Description |
|------|------|------|
| GET | `/v1/settings` | Get user settings |
| PUT | `/v1/settings` | Update settings |
| POST | `/v1/auth/password` | Change password |
| GET | `/v1/export/:format` | Export data |
| POST | `/v1/backups/schedule` | Schedule backup |

---

# User Experience

- Responsive 2-column grid layout
- Color-coded section icons
- Checkbox toggles for notifications
- Dropdown for timezone
- Modal dialogs for complex actions
- ESC key closes modals
- Click outside closes modals

---

# Related Pages

- [[Dashboard]] – Uses notification preferences  
- [[Inventory]] – Low stock alerts  
- [[Orders]] – Order notifications  
- [[Users]] – User password management