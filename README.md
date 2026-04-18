# Authentication Experiments - Full Stack React & Node.js

## Overview
This repository contains three authentication experiments covering client-side validation, JWT-based protected routes, and Role-Based Access Control (RBAC).

---

## Experiment 3.1.1 — Login Form with React State Management

### Aim
Create a secure login form using React state management for client-side validation.

### Tech Stack
- React 18+
- React Hook Form 7.49+
- Material UI 5.14+

### Setup
```bash
cd exp-3.1.1-login-form
npm install
npm start
```

### Expected Output
- Validated login form
- Loading spinner on submit
- Success and error alerts
- Controlled inputs

---

## Experiment 3.1.2 — Protected Routes with JWT Verification

### Aim
Implement protected routes using JWT authentication with React Router and Express middleware.

### Tech Stack
- React 18+, React Router 6+
- Express 4+, jsonwebtoken 9+
- Axios 1.6+

### Setup

**Backend:**
```bash
cd exp-3.1.2-protected-routes/server
npm install
node server.js
# Server runs on http://localhost:3001
```

**Frontend:**
```bash
cd exp-3.1.2-protected-routes/client
npm install
npm start
# Client runs on http://localhost:3000
```

### Expected Output
- Login redirects unauthenticated users
- Authenticated users can access private routes
- JWT verified on server
- Token stored in localStorage

---

## Experiment 3.1.3 — Role-Based Access Control (RBAC)

### Aim
Implement RBAC with role-specific routes and API access restrictions.

### Tech Stack
- React 18+, React Router 6+
- Express 4+, MongoDB
- Mongoose 7.6+

### Setup

**MongoDB:** Make sure MongoDB is running locally on port 27017.

**Backend:**
```bash
cd exp-3.1.3-rbac/server
npm install
node server.js
# Server runs on http://localhost:3002
```

**Frontend:**
```bash
cd exp-3.1.3-rbac/client
npm install
npm start
# Client runs on http://localhost:3000
```

### Default Users (seeded on first run)
| Username | Password   | Role  |
|----------|------------|-------|
| admin    | admin123   | admin |
| user     | user123    | user  |

### Expected Output
- Admin-only dashboard
- Unauthorized users blocked
- Role-based menus
- Permission-controlled APIs

---

## Course Outcomes
- **CO2:** Develop interactive and responsive front-end applications using HTML, CSS, JavaScript, and React.js.
- **CO4:** Debug, test, and optimize full-stack applications by analyzing performance and security aspects.
