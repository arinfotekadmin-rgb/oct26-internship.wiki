Simple Login Authentication
## React + Vite + Tailwind CSS + Node.js + Express + PostgreSQL

## 1. How it works

1. The user enters an email and password in React.
2. React sends them to `POST /api/auth/login`.
3. Express checks the credentials in PostgreSQL.
4. The backend returns success or failure.
5. React displays the result.

```text
React + Vite + Tailwind CSS
        |
        | POST /api/auth/login
        v
Node.js + Express
        |
        | SQL query
        v
PostgreSQL users table
        |
        v
Success or failure response
```

**Scope:** This checks credentials only. It does not create a persistent login session, issue a token, or protect other pages and APIs.

## 2. Prerequisites

Install Node.js LTS, PostgreSQL, and Visual Studio Code. Verify Node.js and npm:

```bash
node --version
npm --version
```

Make sure PostgreSQL is running and you can connect using pgAdmin or `psql`.

## 3. Create the project folders

Create and open this folder in VS Code:

```text
ar-infotek-login/
├── backend/
└── frontend/
```

## 4. Create the PostgreSQL database and table

Connect to PostgreSQL and run:

```sql
CREATE DATABASE arinfotek_login;
```

Connect to the new `arinfotek_login` database, then run:

```sql
CREATE TABLE users (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    role VARCHAR(30) NOT NULL DEFAULT 'student',
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Insert a made-up practice account:

```sql
INSERT INTO users (full_name, email, password, role)
VALUES ('Demo Student', 'student@example.com', 'DemoPass123!', 'student');
```

Check the record:

```sql
SELECT id, full_name, email, password, role, is_active
FROM users;
```

The `password` column intentionally stores plain text in this exercise. Do not use this schema design for a real application.

## 5. Create the Node.js backend

Open a terminal at the main project folder:

```bash
cd backend
npm init -y
npm install express pg cors dotenv
npm install --save-dev nodemon
```

In `backend/package.json`, ensure the `scripts` section includes:

```json
"scripts": {
  "dev": "nodemon server.js",
  "start": "node server.js"
}
```

Keep the dependencies that npm added. Create this structure:

```text
backend/
├── .env
├── .gitignore
├── db.js
├── server.js
└── routes/
    └── auth.js
```

### 5.1 Configure environment variables

Create `backend/.env`:

```env
PORT=5000
DB_HOST=localhost
DB_PORT=5432
DB_NAME=arinfotek_login
DB_USER=postgres
DB_PASSWORD=YOUR_LOCAL_POSTGRES_PASSWORD
FRONTEND_URL=http://localhost:5173
```

Replace `YOUR_LOCAL_POSTGRES_PASSWORD` with your local PostgreSQL password. Keep database credentials in the backend only.

Create `backend/.gitignore`:

```gitignore
node_modules/
.env
```

### 5.2 Connect to PostgreSQL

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

### 5.3 Create the login route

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
    // Use query parameters to avoid SQL injection.
    const result = await pool.query(
      `SELECT id, full_name, email, role
       FROM users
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
      message: "Login successful.",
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

**Explanation:**
- Reads the email and password from the request body.
- Checks that both fields are provided.
- Uses `$1` and `$2` SQL parameters rather than concatenating user input.
- Finds an active account with matching credentials.
- Returns profile details, never the password.
- Uses a generic error message for incorrect credentials.

### 5.4 Create the Express server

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
  res.json({ success: true, message: "Backend is running." });
});

app.use("/api/auth", authRoutes);

app.listen(PORT, () => {
  console.log(`Backend running at http://localhost:${PORT}`);
});
```

### 5.5 Start and check the backend

From the `backend` folder:

```bash
npm run dev
```

Expected output:

```text
Backend running at http://localhost:5000
```

Open `http://localhost:5000/api/health` in your browser. You should receive a JSON response. If PostgreSQL connection errors occur, check the database name, username, password, port, and service status.

## 6. Create the React + Vite frontend

Open a **second terminal** at the main project folder:

```bash
npm create vite@latest frontend -- --template react
cd frontend
npm install
npm install tailwindcss @tailwindcss/vite
```

### 6.1 Configure Vite and Tailwind CSS

Replace `frontend/vite.config.js`:

```javascript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

Replace `frontend/src/index.css`:

```css
@import "tailwindcss";

body {
  margin: 0;
  min-width: 320px;
  font-family: Arial, Helvetica, sans-serif;
}
```

Ensure `frontend/src/main.jsx` imports the CSS:

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import "./index.css";
import App from "./App.jsx";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

### 6.2 Create the login page

Replace `frontend/src/App.jsx`:

```jsx
import { useState } from "react";

const API_URL = "http://localhost:5000";

export default function App() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [showPassword, setShowPassword] = useState(false);
  const [loading, setLoading] = useState(false);
  const [message, setMessage] = useState("");
  const [loggedInUser, setLoggedInUser] = useState(null);

  async function handleSubmit(event) {
    event.preventDefault();
    setMessage("");
    setLoggedInUser(null);
    setLoading(true);

    try {
      const response = await fetch(`${API_URL}/api/auth/login`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ email, password }),
      });

      const data = await response.json();

      if (!response.ok) {
        setMessage(data.message || "Login failed.");
        return;
      }

      setMessage(data.message);
      setLoggedInUser(data.user);
      setPassword("");
    } catch (error) {
      console.error("Login request failed:", error);
      setMessage("Cannot connect to the backend. Check that it is running.");
    } finally {
      setLoading(false);
    }
  }

  function handleLogoutDemo() {
    // This clears only the UI state. It is not server-side logout.
    setLoggedInUser(null);
    setEmail("");
    setPassword("");
    setMessage("Demo login state cleared.");
  }

  return (
    <main className="flex min-h-screen items-center justify-center bg-slate-100 px-4 py-10">
      <section className="w-full max-w-md rounded-2xl bg-white p-8 shadow-xl">
        <div className="mb-7 text-center">
          <p className="mb-2 text-sm font-bold uppercase tracking-widest text-orange-500">
            AR INFOTEK
          </p>
          <h1 className="text-3xl font-bold text-slate-900">Welcome back</h1>
          <p className="mt-2 text-sm text-slate-600">
            Sign in using your registered account.
          </p>
        </div>

        {loggedInUser ? (
          <div className="space-y-4">
            <div
              className="rounded-lg border border-green-200 bg-green-50 p-4 text-green-800"
              role="status"
            >
              <p className="font-semibold">Login successful!</p>
              <p className="mt-1 text-sm">Welcome, {loggedInUser.fullName}.</p>
              <p className="text-sm">Email: {loggedInUser.email}</p>
              <p className="text-sm">Role: {loggedInUser.role}</p>
            </div>
            <p className="text-sm text-slate-600">
              This demo checks credentials only; it does not create a persistent
              authenticated session.
            </p>
            <button
              type="button"
              onClick={handleLogoutDemo}
              className="w-full rounded-lg border border-slate-300 px-4 py-3 font-semibold text-slate-700 hover:bg-slate-50"
            >
              Clear demo login
            </button>
          </div>
        ) : (
          <form onSubmit={handleSubmit} className="space-y-5">
            <div>
              <label
                htmlFor="email"
                className="mb-2 block text-sm font-semibold text-slate-700"
              >
                Email address
              </label>
              <input
                id="email"
                type="email"
                autoComplete="username"
                required
                value={email}
                onChange={(event) => setEmail(event.target.value)}
                placeholder="student@example.com"
                className="w-full rounded-lg border border-slate-300 px-4 py-3 outline-none transition focus:border-blue-600 focus:ring-2 focus:ring-blue-100"
              />
            </div>

            <div>
              <label
                htmlFor="password"
                className="mb-2 block text-sm font-semibold text-slate-700"
              >
                Password
              </label>
              <input
                id="password"
                type={showPassword ? "text" : "password"}
                autoComplete="current-password"
                required
                value={password}
                onChange={(event) => setPassword(event.target.value)}
                placeholder="Enter your password"
                className="w-full rounded-lg border border-slate-300 px-4 py-3 outline-none transition focus:border-blue-600 focus:ring-2 focus:ring-blue-100"
              />
              <label className="mt-3 flex items-center gap-2 text-sm text-slate-600">
                <input
                  type="checkbox"
                  checked={showPassword}
                  onChange={(event) => setShowPassword(event.target.checked)}
                />
                Show password
              </label>
            </div>

            <button
              type="submit"
              disabled={loading}
              className="w-full rounded-lg bg-blue-700 px-4 py-3 font-semibold text-white transition hover:bg-blue-800 disabled:cursor-not-allowed disabled:opacity-60"
            >
              {loading ? "Checking..." : "Sign in"}
            </button>

            {message && (
              <p
                role="alert"
                className="rounded-lg bg-red-50 p-3 text-sm text-red-700"
              >
                {message}
              </p>
            )}
          </form>
        )}

        <p className="mt-7 text-center text-xs text-slate-500">
          Learning project — do not use real passwords.
        </p>
      </section>
    </main>
  );
}
```

## 7. Run the application

Keep the backend running in Terminal 1:

```bash
cd backend
npm run dev
```

In Terminal 2, from the main project folder:

```bash
cd frontend
npm run dev
```

Vite will print a local URL, usually `http://localhost:5173`. Open it in your browser.

## 8. Test the login

Use the practice account inserted in Section 4.

| Test | Email | Password | Expected result |
|---|---|---|---|
| Correct credentials | `student@example.com` | `DemoPass123!` | Login successful |
| Wrong password | `student@example.com` | `WrongPassword` | Invalid email or password |
| Unknown account | `unknown@example.com` | `DemoPass123!` | Invalid email or password |
| Missing field | Leave a field empty | Any | Browser validation prevents submission |

## 9. Troubleshooting

### Cannot connect to backend
- Check that the backend is running.
- Open `http://localhost:5000/api/health`.
- Ensure `API_URL` in `App.jsx` matches the backend address.

### CORS error
- Check `FRONTEND_URL` in `backend/.env`.
- Restart the backend after editing `.env`.
- Use the exact URL printed by Vite.

### PostgreSQL password authentication failed
- Verify `DB_USER` and `DB_PASSWORD`.
- Confirm PostgreSQL is running and that the account can connect.

### `relation "users" does not exist`
- Create the table in the `arinfotek_login` database.
- Confirm `DB_NAME=arinfotek_login`.

### Port already in use
Stop the other process using port `5000`, or choose a different backend port and update `API_URL` in `App.jsx`.

## 10. Security limitations

This is a **local learning demonstration**, not production authentication.

- Plain-text password storage is unsafe and is used here only because this version specifically avoids hashing.
- The API does not establish a persistent session or issue a token.
- React state alone does not secure pages or backend routes.
- Every protected backend endpoint must independently verify authentication and authorisation.
- Use HTTPS for deployed applications and add rate limiting.
- For real users, replace plain-text passwords with bcrypt or Argon2 and implement a secure session or token approach.
- Never return passwords in API responses or place database credentials in frontend code.

**Recommended next step:** after this local demo works, implement password hashing and a proper server-side session before using login for real users.

## 11. Final project structure

```text
ar-infotek-login/
├── backend/
│   ├── routes/
│   │   └── auth.js
│   ├── .env
│   ├── .gitignore
│   ├── db.js
│   ├── package.json
│   └── server.js
└── frontend/
    ├── src/
    │   ├── App.jsx
    │   ├── index.css
    │   └── main.jsx
    ├── vite.config.js
    └── package.json
```

## 12. Completion checklist

- [ ] PostgreSQL database and `users` table created.
- [ ] Practice user inserted.
- [ ] Backend `.env` configured.
- [ ] Backend can connect to PostgreSQL.
- [ ] `/api/health` endpoint works.
- [ ] Correct credentials return success.
- [ ] Incorrect credentials return an error.
- [ ] React login page renders correctly.
- [ ] Frontend can call the backend.
- [ ] No real or reused password is used in this plain-text demonstration.
