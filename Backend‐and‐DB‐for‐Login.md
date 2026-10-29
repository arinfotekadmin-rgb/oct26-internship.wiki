# Backend, PostgreSQL Schema, Sample Data, and Login Integration
## Existing React + Vite + Tailwind Frontend + Node.js + Express + PostgreSQL (`webapp`)

## 1. What this guide assumes

- You already have a React + Vite + Tailwind frontend.
- Your frontend contains `src/components/Header.jsx` and `src/components/Footer.jsx`.
- Your PostgreSQL database is named `webapp`.
- You want the full SQL schema and sample data for this login exercise.

This guide does not create a new frontend project or a new database. It creates tables inside `webapp` and adds a `backend` folder beside your existing `frontend` folder.

## 2. Application flow

```text
Existing React login UI
(Header.jsx + App.jsx + Footer.jsx)
              |
              | POST /api/auth/login
              v
Node.js + Express backend
              |
              | SQL query
              v
PostgreSQL database: webapp
              |
              v
Backend returns success/failure JSON
              |
              v
React displays the result
```

## 3. Final project structure

```text
your-project/
├── frontend/                   # Keep your existing frontend
│   ├── src/
│   │   ├── components/
│   │   │   ├── Header.jsx
│   │   │   └── Footer.jsx
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
└── backend/                    # Create this folder
    ├── routes/
    │   └── auth.js
    ├── .env
    ├── .gitignore
    ├── db.js
    ├── server.js
    └── package.json
```

## 4. Create the PostgreSQL schema and sample data

### 4.1 Open the correct database

In pgAdmin, open the Query Tool connected to your existing **`webapp`** database. Or connect with `psql`:

```bash
psql -U postgres -d webapp
```

Replace `postgres` with your actual PostgreSQL username if necessary.

### 4.2 Create the tables

This learning schema has:
- `users`: account credentials and account status.
- `login_audit`: a practice table for login attempt records. The basic route in this guide does not write to this table.

Run the SQL while connected to `webapp`:

```sql
CREATE TABLE IF NOT EXISTS public.users (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    role VARCHAR(30) NOT NULL DEFAULT 'student',
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS public.login_audit (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id INTEGER REFERENCES public.users(id) ON DELETE SET NULL,
    attempted_email VARCHAR(150) NOT NULL,
    was_successful BOOLEAN NOT NULL DEFAULT FALSE,
    attempted_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

> If `public.users` already exists with a different structure, inspect it before proceeding. The backend code below expects the columns shown in the schema.

### 4.3 Insert dummy users

```sql
INSERT INTO public.users (full_name, email, password, role, is_active)
VALUES
    ('Demo Student', 'student@example.com', 'DemoPass123!', 'student', TRUE),
    ('Demo Intern', 'intern@example.com', 'InternPass123!', 'intern', TRUE)
ON CONFLICT (email) DO NOTHING;
```

Sample credentials:

| Role | Email | Password |
|---|---|---|
| Student | `student@example.com` | `DemoPass123!` |
| Intern | `intern@example.com` | `InternPass123!` |

Use only these dummy credentials for local practice. Never use a real or reused password.

### 4.4 Verify the data

```sql
SELECT id, full_name, email, password, role, is_active, created_at
FROM public.users
ORDER BY id;

SELECT *
FROM public.login_audit
ORDER BY attempted_at DESC;
```

The audit table will be empty until records are inserted into it.

### 4.5 Inspect existing tables and columns

List tables in `public`:

```sql
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public'
  AND table_type = 'BASE TABLE'
ORDER BY table_name;
```

Inspect `users` columns:

```sql
SELECT column_name, data_type, is_nullable, column_default
FROM information_schema.columns
WHERE table_schema = 'public'
  AND table_name = 'users'
ORDER BY ordinal_position;
```

## 5. Create the backend

Create a `backend` folder alongside the existing `frontend` folder. Open a terminal inside `backend` and run:

```bash
npm init -y
npm install express pg cors dotenv
npm install --save-dev nodemon
```

In `backend/package.json`, make sure the `scripts` section includes:

```json
"scripts": {
  "dev": "nodemon server.js",
  "start": "node server.js"
}
```

Keep the dependencies that npm added.

## 6. Configure environment variables

Create `backend/.env`:

```env
PORT=5000
DB_HOST=localhost
DB_PORT=5432
DB_NAME=webapp
DB_USER=postgres
DB_PASSWORD=YOUR_LOCAL_POSTGRES_PASSWORD
FRONTEND_URL=http://localhost:5173
```

Replace `YOUR_LOCAL_POSTGRES_PASSWORD` and use your actual PostgreSQL username if it is not `postgres`.

Create `backend/.gitignore`:

```gitignore
node_modules/
.env
```

Never commit `.env` or put database credentials in frontend code.

## 7. Connect Node.js to PostgreSQL

Create `backend/db.js`:

```javascript
const { Pool } = require("pg");
require("dotenv").config();

const pool = new Pool({
  host: process.env.DB_HOST,
  port: Number(process.env.DB_PORT || 5432),
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
});

pool.on("error", (error) => {
  console.error("Unexpected PostgreSQL pool error:", error.message);
});

module.exports = pool;
```

This file creates a PostgreSQL connection pool using the values in `.env`.

---
## 7a. Connect Vercel Node.js to PostgreSQL Vercel Neon Serverless DB
Create `backend/db.js`:

```javascript
const { Pool } = require("pg");
require("dotenv").config();

if (!process.env.DATABASE_URL) {
  throw new Error("DATABASE_URL is not configured");
}
const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  ssl: {
    rejectUnauthorized: true,
  },
  max: 5,
  connectionTimeoutMillis: 10000,
});

pool.on("error", (error) => {
  console.error("Unexpected PostgreSQL pool error:", error.message);
});

module.exports = {
  query: (text, params) => pool.query(text, params),
  pool,
};
```

## 8. Create the login API

Create `backend/routes/auth.js`:

```javascript
const express = require("express");
const pool = require("../db");

const router = express.Router();

router.post("/login", async (req, res) => {
  const { email, password } = req.body;

  if (
    typeof email !== "string" ||
    typeof password !== "string" ||
    !email.trim() ||
    !password
  ) {
    return res.status(400).json({
      success: false,
      message: "Email and password are required.",
    });
  }

  try {
    // Use SQL parameters instead of concatenating user input.
    const result = await pool.query(
      `SELECT id, full_name, email, role
       FROM public.users
       WHERE LOWER(email) = LOWER($1)
         AND password = $2
         AND is_active = TRUE
       LIMIT 1`,
      [email.trim(), password]
    );

    if (result.rows.length === 0) {
      return res.status(401).json({
        success: false,
        message: "Invalid email or password.",
      });
    }

    const user = result.rows[0];

    return res.status(200).json({
      success: true,
      message: "Login Success",
      user: {
        id: user.id,
        fullName: user.full_name,
        email: user.email,
        role: user.role,
      },
    });
  } catch (error) {
    console.error("Login database error:", error.message);

    return res.status(500).json({
      success: false,
      message: "Unable to process login right now.",
    });
  }
});

module.exports = router;
```

### How the route works

1. Receives email and password as JSON.
2. Validates that both values are present.
3. Searches for an active user with matching credentials.
4. Returns HTTP `200` and `Login Success` if a matching account exists.
5. Returns HTTP `401` if credentials do not match.
6. Returns profile fields without returning the password.

The parameterized query helps prevent SQL injection, but plain-text password storage remains unsafe.

## 9. Create the Express server

Create `backend/server.js`:

```javascript
require("dotenv").config();

const express = require("express");
const cors = require("cors");
const authRoutes = require("./routes/auth");

const app = express();
const PORT = Number(process.env.PORT || 5000);

app.use(
  cors({
    origin: process.env.FRONTEND_URL || "http://localhost:5173",
  })
);

app.use(express.json());

app.get("/api/health", (req, res) => {
  res.json({
    success: true,
    message: "Backend is running.",
  });
});

app.use("/api/auth", authRoutes);

app.listen(PORT, () => {
  console.log(`Backend running at http://localhost:${PORT}`);
});
```

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/health` | Checks backend status |
| `POST` | `/api/auth/login` | Checks credentials against `webapp.public.users` |

## 10. Start and test the backend

From the `backend` folder:

```bash
npm run dev
```

Expected output:

```text
Backend running at http://localhost:5000
```

Open `http://localhost:5000/api/health` in a browser. Expected JSON:

```json
{
  "success": true,
  "message": "Backend is running."
}
```

### Test the login endpoint

Use Postman or another API client:

- Method: `POST`
- URL: `http://localhost:5000/api/auth/login`
- Header: `Content-Type: application/json`
- Body: raw JSON

```json
{
  "email": "student@example.com",
  "password": "DemoPass123!"
}
```

Expected success response:

```json
{
  "success": true,
  "message": "Login Success",
  "user": {
    "id": 1,
    "fullName": "Demo Student",
    "email": "student@example.com",
    "role": "student"
  }
}
```

The `id` may differ if other records already exist.

Wrong-password test body:

```json
{
  "email": "student@example.com",
  "password": "WrongPassword"
}
```

Expected: HTTP `401` and `Invalid email or password.`

## 11. Connect the existing frontend

Do not recreate the frontend. Keep `Header.jsx`, `Footer.jsx`, Tailwind setup, and the page layout.

Open the existing `frontend/src/App.jsx`.

### 11.1 Add or confirm imports

At the top:

```jsx
import { useState } from "react";
import Header from "./components/Header.jsx";
import Footer from "./components/Footer.jsx";

const API_URL = "http://localhost:5000";
```

If an import already exists, do not duplicate it.

### 11.2 Add state inside your existing `App()` component

```jsx
const [email, setEmail] = useState("");
const [password, setPassword] = useState("");
const [showPassword, setShowPassword] = useState(false);
const [message, setMessage] = useState("");
const [messageType, setMessageType] = useState("");
const [loading, setLoading] = useState(false);
const [loggedInUser, setLoggedInUser] = useState(null);
```

Keep other state variables your page already needs.

### 11.3 Replace the demo `handleSubmit`

```jsx
async function handleSubmit(event) {
  event.preventDefault();

  setMessage("");
  setMessageType("");
  setLoggedInUser(null);
  setLoading(true);

  try {
    const response = await fetch(`${API_URL}/api/auth/login`, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({ email, password }),
    });

    const data = await response.json();

    if (!response.ok) {
      setMessage(data.message || "Login failed.");
      setMessageType("error");
      return;
    }

    setMessage(data.message || "Login Success");
    setMessageType("success");
    setLoggedInUser(data.user);
    setPassword("");
  } catch (error) {
    console.error("Login request failed:", error);
    setMessage("Cannot connect to the backend. Check that it is running.");
    setMessageType("error");
  } finally {
    setLoading(false);
  }
}
```

### 11.4 Connect the form and inputs

Your form must use:

```jsx
<form onSubmit={handleSubmit} className="space-y-5">
```

Your email input must use the `email` state:

```jsx
<input
  id="email"
  type="email"
  autoComplete="username"
  required
  value={email}
  onChange={(event) => setEmail(event.target.value)}
/>
```

Your password input must use the `password` state. Keep your current Tailwind classes and show/hide behavior:

```jsx
<input
  id="password"
  type={showPassword ? "text" : "password"}
  autoComplete="current-password"
  required
  value={password}
  onChange={(event) => setPassword(event.target.value)}
/>
```

### 11.5 Update the Sign In button

```jsx
<button
  type="submit"
  disabled={loading}
  className="w-full rounded-lg bg-blue-700 px-4 py-3 font-semibold text-white hover:bg-blue-800 disabled:opacity-60"
>
  {loading ? "Checking..." : "Sign In"}
</button>
```

### 11.6 Display the result

Put this JSX below the Sign In button inside the form:

```jsx
{message && (
  <p
    role="status"
    className={
      messageType === "success"
        ? "rounded-lg border border-green-200 bg-green-50 p-3 text-sm text-green-800"
        : "rounded-lg border border-red-200 bg-red-50 p-3 text-sm text-red-700"
    }
  >
    {message}
  </p>
)}

{loggedInUser && (
  <div className="rounded-lg bg-slate-50 p-3 text-sm text-slate-700">
    <p>Welcome, {loggedInUser.fullName}!</p>
    <p>Email: {loggedInUser.email}</p>
    <p>Role: {loggedInUser.role}</p>
  </div>
)}
```

Keep `<Header />` before `<main>` and `<Footer />` after `</main>`. Only update the login form's state and submit behavior.

## 12. Run the complete application

Use two terminals.

**Terminal 1 — backend**

```bash
cd backend
npm run dev
```

**Terminal 2 — existing frontend**

```bash
cd frontend
npm run dev
```

Open the Vite URL, usually `http://localhost:5173`.

Test with:

- Email: `student@example.com`
- Password: `DemoPass123!`

When the credentials match a row in `webapp.public.users`, the page should display **Login Success** and the practice user's profile details. Incorrect credentials should display an error.

## 13. Troubleshooting

### PostgreSQL authentication failed
Check `DB_HOST`, `DB_PORT`, `DB_NAME=webapp`, `DB_USER`, and `DB_PASSWORD` in `backend/.env`. Restart the backend after editing `.env`.

### `relation "public.users" does not exist`
Run the schema SQL while connected to the `webapp` database, not another database.

### Login always fails
Run this query in `webapp`:

```sql
SELECT id, email, password, role, is_active
FROM public.users
ORDER BY id;
```

Confirm the sample account exists and `is_active` is `TRUE`.

### CORS error
Make sure `FRONTEND_URL` exactly matches the URL printed by Vite. Restart the backend after changing `.env`.

### Cannot connect to backend
Open `http://localhost:5000/api/health` and inspect the backend terminal for errors.

### Demo-only message still appears
Replace the old `handleSubmit` function in `App.jsx` with the API-connected version and save the file.

## 14. Optional cleanup

To remove only the sample users created by this guide:

```sql
DELETE FROM public.users
WHERE email IN ('student@example.com', 'intern@example.com');
```

Do not run this if you want to keep those accounts.

To remove the learning tables entirely, only if you are certain you no longer need their data:

```sql
DROP TABLE IF EXISTS public.login_audit;
DROP TABLE IF EXISTS public.users;
```

**Warning:** `DROP TABLE` permanently removes the tables and their data. Do not run it on a database containing data you need.

## 15. Completion checklist

- [ ] Used existing database `webapp`.
- [ ] Created `public.users` and `public.login_audit`.
- [ ] Inserted dummy student and intern accounts.
- [ ] Created `backend` alongside existing `frontend`.
- [ ] Configured `.env` and excluded it from Git.
- [ ] Backend starts successfully.
- [ ] `/api/health` returns success.
- [ ] Correct practice credentials return `Login Success`.
- [ ] Incorrect credentials return an error.
- [ ] Existing React UI calls the backend.
- [ ] `Header.jsx` and `Footer.jsx` still render.
- [ ] Only dummy credentials are used.

## 16. Security reminder

This is for local learning only. Plain-text passwords are not safe for real users. The successful response is not a secure login session, and React state alone does not protect private pages or backend endpoints.

Before production use, replace plain-text passwords with bcrypt or Argon2, use HTTPS, add rate limiting, and implement secure server-side sessions or carefully designed token authentication. Every protected backend endpoint must verify the user's identity and permissions.
