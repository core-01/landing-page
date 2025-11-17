# Project Structure Documentation

## Overview
**Email-to-Timesheet Automation System** - A production-grade React.js frontend application for automating the flow of information from email to database to dashboard to timesheet to ticketing system.

**Tech Stack**: React 18.3+ | TypeScript | Redux Toolkit | Tailwind CSS | Vite | Axios | React Router

---

## Complete Folder Structure

```
project/
├── .env                          # Environment variables (local)
├── .env.example                  # Environment variables template
├── .gitignore                    # Git ignore rules
├── eslint.config.js              # ESLint configuration
├── index.html                    # HTML entry point
├── package.json                  # Dependencies and scripts
├── postcss.config.js             # PostCSS configuration
├── README.md                     # Project documentation
├── tailwind.config.js            # Tailwind CSS configuration
├── tsconfig.app.json             # TypeScript config for app
├── tsconfig.json                 # TypeScript main config
├── tsconfig.node.json            # TypeScript config for build tools
├── vite.config.ts                # Vite build configuration
│
├── .bolt/                        # Bolt deployment config
│   ├── config.json              # Bolt configuration
│   └── prompt                   # Bolt prompt file
│
└── src/                          # Source code directory
    ├── App.tsx                   # Main application component with routing
    ├── index.css                 # Global styles
    ├── main.tsx                  # Application entry point
    ├── vite-env.d.ts             # Vite environment types
    │
    ├── components/               # Reusable React components
    │   ├── ProtectedRoute.tsx     # Route protection wrapper (auth guard)
    │   │
    │   ├── common/               # Reusable UI components
    │   │   ├── Badge.tsx         # Status/tag badge component
    │   │   ├── Button.tsx        # Customizable button component
    │   │   ├── Card.tsx          # Card container component
    │   │   ├── Input.tsx         # Form input field component
    │   │   ├── Loading.tsx       # Loading spinner component
    │   │   ├── Modal.tsx         # Modal dialog component
    │   │   ├── Select.tsx        # Dropdown select component
    │   │   └── Table.tsx         # Data table component
    │   │
    │   └── layout/               # Layout components
    │       ├── Header.tsx        # Top navigation header
    │       ├── Layout.tsx        # Main layout wrapper
    │       └── Sidebar.tsx       # Left sidebar navigation
    │
    ├── hooks/                    # Custom React hooks
    │   ├── useAppDispatch.ts      # Typed Redux dispatch hook
    │   └── useAppSelector.ts      # Typed Redux selector hook
    │
    ├── pages/                    # Page-level components
    │   ├── DashboardPage.tsx      # Main dashboard with metrics & charts
    │   ├── EmailsPage.tsx         # Email management & processing
    │   ├── IntegrationsPage.tsx   # Jira/Slack/Teams integration config
    │   ├── LoginPage.tsx          # User authentication page
    │   ├── LogsPage.tsx           # System & error logs viewer
    │   ├── TicketsPage.tsx        # Ticket CRUD & management
    │   ├── TimesheetsPage.tsx     # Time entry & approval workflow
    │   └── UsersPage.tsx          # User management (admin only)
    │
    ├── redux/                    # Redux state management
    │   ├── store.ts              # Redux store configuration
    │   │
    │   └── slices/               # Redux slices (actions + reducers)
    │       ├── authSlice.ts      # Authentication state
    │       ├── dashboardSlice.ts # Dashboard data state
    │       ├── emailSlice.ts     # Email list & status state
    │       ├── themeSlice.ts     # Dark/light theme state
    │       ├── ticketSlice.ts    # Ticket data state
    │       ├── timesheetSlice.ts # Timesheet entries state
    │       └── userSlice.ts      # User list state
    │
    ├── services/                 # API service layer
    │   ├── api.ts                # Axios instance with JWT interceptors
    │   ├── authService.ts        # Authentication API calls (mock login)
    │   ├── dashboardService.ts   # Dashboard metrics API
    │   ├── emailService.ts       # Email CRUD API
    │   ├── integrationService.ts # Integration config API
    │   ├── logService.ts         # System/error logs API
    │   ├── ticketService.ts      # Ticket CRUD & comments API
    │   ├── timesheetService.ts   # Timesheet CRUD & approval API
    │   └── userService.ts        # User management API
    │
    ├── types/                    # TypeScript type definitions
    │   └── index.ts              # All interfaces & enums
    │
    └── utils/                    # Utility functions
        ├── formatters.ts         # Date formatting & status labels
        └── mockData.ts           # Mock data for development/testing
```

---

## File Descriptions

### Root Configuration Files

| File | Purpose |
|------|---------|
| `.env` | Runtime environment variables (API URL, app config) |
| `.env.example` | Template for environment variables |
| `.gitignore` | Specifies files to exclude from git |
| `package.json` | Dependencies, scripts, and project metadata |
| `tsconfig.json` | TypeScript compiler configuration |
| `vite.config.ts` | Vite bundler configuration |
| `tailwind.config.js` | Tailwind CSS theme customization |
| `eslint.config.js` | Code linting rules |
| `postcss.config.js` | PostCSS plugins for CSS processing |
| `index.html` | HTML template that mounts React app |

---

### Source Code Structure

#### **App.tsx**
- Main application component
- Configures React Router with all routes
- Applies dark mode styling based on Redux theme state
- Wraps pages with Layout and ProtectedRoute components
- Route mapping:
  - `/login` - LoginPage
  - `/` - DashboardPage (admin default)
  - `/emails` - EmailsPage
  - `/tickets` - TicketsPage
  - `/timesheets` - TimesheetsPage
  - `/users` - UsersPage (admin only)
  - `/integrations` - IntegrationsPage (admin/manager)
  - `/logs` - LogsPage (admin only)

#### **main.tsx**
- Application entry point
- Renders React DOM
- Wraps app with Redux Provider and BrowserRouter

#### **index.css**
- Global CSS styles
- Tailwind CSS imports
- Base styling for HTML elements
- Dark mode specific styles

---

### Components

#### **ProtectedRoute.tsx**
- Higher-order component for route protection
- Checks user authentication and role-based access
- Redirects unauthenticated users to login
- Validates user role against allowed roles

#### **Common Components** (components/common/)
| Component | Purpose |
|-----------|---------|
| `Badge.tsx` | Displays status, priority, or category badges with color coding |
| `Button.tsx` | Reusable button with variants (primary, secondary, danger) |
| `Card.tsx` | Container component for content grouping |
| `Input.tsx` | Text input field with label and validation |
| `Loading.tsx` | Spinner animation for loading states |
| `Modal.tsx` | Dialog box for confirmations and forms |
| `Select.tsx` | Dropdown selection component |
| `Table.tsx` | Data table with sorting and filtering capabilities |

#### **Layout Components** (components/layout/)
| Component | Purpose |
|-----------|---------|
| `Header.tsx` | Top navigation bar with logo, theme toggle, user menu |
| `Layout.tsx` | Main layout wrapper combining Header and Sidebar |
| `Sidebar.tsx` | Left navigation menu with links to all modules |

---

### Pages

| Page | Purpose | Role Access |
|------|---------|-------------|
| `LoginPage.tsx` | User authentication form | Public |
| `DashboardPage.tsx` | KPI metrics & charts (emails, tickets, timesheets) | All roles |
| `EmailsPage.tsx` | Email list, status filtering, ticket creation | All roles |
| `TicketsPage.tsx` | Ticket list, CRUD, comments, status tracking | All roles |
| `TimesheetsPage.tsx` | Time entry, submission, manager approval workflow | All roles |
| `UsersPage.tsx` | User list, create/edit/delete, role assignment | Admin only |
| `IntegrationsPage.tsx` | Configure Jira, Slack, Teams integrations | Admin/Manager |
| `LogsPage.tsx` | System events, error logs, filtering, export | Admin only |

---

### Redux State Management (redux/)

#### **store.ts**
- Configures Redux store with all slices
- Integrates middleware

#### **Redux Slices** (redux/slices/)

| Slice | State Managed |
|-------|---------------|
| `authSlice.ts` | User authentication, token, login status |
| `dashboardSlice.ts` | Dashboard metrics and chart data |
| `emailSlice.ts` | Email list, filters, selected email |
| `ticketSlice.ts` | Ticket list, filters, selected ticket |
| `timesheetSlice.ts` | Timesheet entries, filters |
| `userSlice.ts` | User list for management pages |
| `themeSlice.ts` | Dark/light mode toggle state |

---

### API Services (services/)

#### **api.ts**
- Axios HTTP client configuration
- Base URL from environment variables
- Request interceptor: Adds JWT token to headers
- Response interceptor: Handles 401 errors (redirect to login)
- 10-second request timeout

#### **authService.ts**
- `login()` - Authenticates user (mock login with hardcoded users)
- `logout()` - Clears token and user from localStorage
- `getCurrentUser()` - Retrieves stored user from localStorage
- `getToken()` - Gets stored JWT token
- `setToken()` - Stores JWT token
- `setUser()` - Stores user object

#### **emailService.ts**
- `getEmails()` - Fetch all emails
- `getEmail(id)` - Get specific email
- `updateEmailStatus(id, status)` - Update email status

#### **ticketService.ts**
- `getTickets()` - Fetch all tickets
- `getTicket(id)` - Get specific ticket
- `createTicket()` - Create new ticket
- `updateTicket(id)` - Update ticket
- `getComments(ticketId)` - Get ticket comments
- `addComment()` - Add new comment
- `getStatusHistory(ticketId)` - Get ticket status changes

#### **timesheetService.ts**
- `getTimesheets()` - Fetch all timesheets
- `getTimesheet(id)` - Get specific timesheet
- `createTimesheet()` - Create new entry
- `updateTimesheet(id)` - Update entry
- `submitTimesheet(id)` - Submit for approval
- `approveTimesheet(id)` - Manager approval
- `rejectTimesheet(id)` - Manager rejection
- `exportTimesheets()` - Export to PDF/Excel

#### **userService.ts**
- `getUsers()` - Fetch all users
- `getUser(id)` - Get specific user
- `createUser()` - Create new user
- `updateUser(id)` - Update user
- `deleteUser(id)` - Delete user
- `getRoles()` - Get available roles

#### **integrationService.ts**
- `getIntegrations()` - Get all configured integrations
- `getIntegration(id)` - Get specific integration
- `updateIntegration(id)` - Update integration config
- `testIntegration(id)` - Test connection
- `getIntegrationLogs(id)` - Get integration event logs

#### **dashboardService.ts**
- `getMetrics()` - Get KPI numbers
- `getWeeklyTimelogChart()` - Get chart data
- `getTicketProgressChart()` - Get chart data
- `getEmailStatusChart()` - Get chart data

#### **logService.ts**
- `getSystemLogs()` - Get system event logs
- `getErrorLogs()` - Get error logs
- `getLogsByService(service)` - Filter logs by service
- `exportLogs(type)` - Export logs to file

---

### Types (types/index.ts)

**User & Authentication**
- `User` interface - User profile data
- `UserRole` enum - ADMIN, MANAGER, EMPLOYEE
- `AuthState` interface - Redux auth state

**Email**
- `Email` interface - Email properties
- `EmailStatus` enum - UNPROCESSED, PROCESSED, TICKET_CREATED, FAILED
- `Attachment` interface - Email attachment

**Ticket**
- `Ticket` interface - Ticket full data
- `TicketType` enum - INCIDENT, SERVICE_REQUEST, CHANGE_REQUEST
- `Priority` enum - LOW, MEDIUM, HIGH, CRITICAL
- `TicketStatus` enum - OPEN, IN_PROGRESS, PENDING, RESOLVED, CLOSED
- `Comment` interface - Ticket comment
- `StatusHistoryEntry` interface - Status change history

**Timesheet**
- `Timesheet` interface - Time entry data
- `TimesheetStatus` enum - DRAFT, SUBMITTED, APPROVED, REJECTED

**Integration**
- `Integration` interface - Integration configuration
- `IntegrationType` enum - JIRA, SLACK, TEAMS
- `IntegrationLog` interface - Integration event log

**Logs**
- `SystemLog` interface - System event log
- `ErrorLog` interface - Error log entry
- `LogLevel` enum - INFO, WARNING, ERROR, DEBUG
- `LogStatus` enum - SUCCESS, FAILURE, WARNING

**Dashboard**
- `DashboardMetrics` interface - KPI numbers
- `ChartData` interface - Chart point data

---

### Utilities

#### **formatters.ts**
- Date formatting functions (ISO to readable format)
- Status label formatting (OPEN → "Open")
- Priority styling functions
- Color mapping for status badges

#### **mockData.ts**
Mock data for development (used when backend is unavailable):
- `mockMetrics` - Dashboard KPIs
- `mockEmails` - 3 sample emails
- `mockTickets` - 3 sample tickets
- `mockTimesheets` - 3 sample time entries
- `mockUsers` - 4 test users (admin, employee, manager)
- Chart data arrays

---

### Custom Hooks

#### **useAppDispatch.ts**
- Typed Redux dispatch hook
- Eliminates need for type casting when dispatching actions

#### **useAppSelector.ts**
- Typed Redux selector hook
- Eliminates need for type casting when accessing state

---

## Authentication & Credentials

### Mock Users (for testing without backend)
```
Username: admin          | Password: password  | Role: ADMIN
Username: sarah.williams | Password: password  | Role: EMPLOYEE
Username: michael.chen   | Password: password  | Role: EMPLOYEE
Username: david.manager  | Password: password  | Role: MANAGER
```

### Token Storage
- JWT token stored in `localStorage` under key `token`
- User object stored in `localStorage` under key `user`
- Automatically cleared on logout or 401 response

---

## Development Scripts

```bash
npm run dev        # Start development server (localhost:5173)
npm run build      # Build for production
npm run preview    # Preview production build
npm run lint       # Run ESLint checks
npm run typecheck  # Run TypeScript type checking
```

---

## Key Features

✅ **Dashboard** - Real-time metrics with charts
✅ **Email Management** - View, process, and create tickets from emails
✅ **Ticket System** - Full CRUD with comments and status tracking
✅ **Timesheet Module** - Time logging with manager approval workflow
✅ **User Management** - CRUD operations with role assignment
✅ **Integrations** - Configure Jira, Slack, Teams
✅ **System Logs** - Monitor events and errors
✅ **Dark Mode** - Full theme support with localStorage persistence
✅ **Responsive Design** - Mobile, tablet, desktop optimized
✅ **Role-Based Access** - Admin, Manager, Employee permissions
✅ **JWT Authentication** - Secure token-based auth
✅ **Mock Data** - Works without backend for testing

---

## Environment Variables

```env
VITE_API_BASE_URL=http://localhost:8080/api
VITE_APP_NAME=Email Timesheet Automation
VITE_APP_VERSION=1.0.0
```

---

## Technology Stack Summary

| Layer | Technology |
|-------|-----------|
| **Framework** | React 18.3+ |
| **Language** | TypeScript 5.5+ |
| **State** | Redux Toolkit 2.9+ |
| **Routing** | React Router 7.9+ |
| **Styling** | Tailwind CSS 3.4+ |
| **Build** | Vite 5.4+ |
| **HTTP** | Axios 1.13+ |
| **Icons** | Lucide React 0.344+ |
| **Charts** | Recharts 3.3+ |
| **Animation** | Framer Motion 12.23+ |
| **Database** | Supabase (optional) |
| **Linting** | ESLint 9.9+ |

---

