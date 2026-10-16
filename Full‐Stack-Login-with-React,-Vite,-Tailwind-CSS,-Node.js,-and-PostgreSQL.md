


## 1. How the Login Flow Works

```text
Browser: React + Vite + Tailwind CSS
        |
        | POST /api/auth/login (JSON)
        v
Node.js + Express API
        |
        | Parameterised SQL query
        v
PostgreSQL users table
        |
        | Password hash returned to backend only
        v
bcrypt compares submitted password to stored hash
        |
        v
Backend returns a result; React displays feedback
```

- React builds the login form.
- Tailwind CSS styles it.
- Express validates the request and controls the login logic.
- PostgreSQL stores users and password hashes.
- `bcrypt` verifies the password against the hash.
- Database connection strings stay on the backend, never in React.

## 2. Project Structure

Create a folder called `ar-infotek-login` and open it in VS Code.

```text
ar-infotek-login/
├── frontend/
│   └── src/
│       ├── App.jsx
│       ├── index.css
│       └── main.jsx
└── backend/
    ├── src/
    │   ├── db.js
    │   ├── server.js
    │   └── routes/
    │       └── auth.js
    ├── scripts/
    │   └── create-user.js
    ├── sql/
    │   └── 01_users.sql
    ├── .env
    ├── .env.example
    ├── .gitignore
    └── package.json
```

## 3. Prerequisites

Install Node.js LTS from https://nodejs.org/ and PostgreSQL from https://www.postgresql.org/download/windows/ or use a hosted PostgreSQL provider such as Neon.

Verify Node.js and npm in the VS Code terminal:

```powershell
node -v
npm -v
```

## 4. Create the React + Vite Frontend

From the parent `ar-infotek-login` folder:

```powershell
npm create vite@latest frontend
```

Choose **React** and **JavaScript**, then:

```powershell
cd frontend
npm install
npm install tailwindcss @tailwindcss/vite
```

Replace `frontend/vite.config.js` with:

```js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
  plugins: [react(), tailwindcss()],
  server: { port: 5173 },
});
```

Replace `frontend/src/index.css` with:

```css
@import "tailwindcss";

:root {
  font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", sans-serif;
  color: #172033;
  background: #f3f6fb;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
}

* { box-sizing: border-box; }

body {
  margin: 0;
  min-width: 320px;
  min-height: 100vh;
}
```

Check `frontend/src/main.jsx` imports the stylesheet and app:

```jsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import './index.css';
import App from './App.jsx';

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

This uses Tailwind CSS v4's Vite plugin. Do not mix these instructions with Tailwind v3 setup guides.

## 5. Create the Node.js Backend

Open a second terminal. From the parent folder:

```powershell
mkdir backend
cd backend
npm init -y
npm install express pg bcrypt cors dotenv
npm install --save-dev nodemon
```

Edit `backend/package.json`: retain the dependencies npm created, and add `"type": "module"` and these scripts:

```json
{
  "type": "module",
  "scripts": {
    "dev": "nodemon src/server.js",
    "start": "node src/server.js",
    "create-user": "node scripts/create-user.js"
  }
}
```

Merge these fields into the existing `package.json`; do not replace and delete the generated dependencies.

Package purpose:
- `express`: HTTP API.
- `pg`: PostgreSQL driver.
- `bcrypt`: password hashing and verification.
- `cors`: configure browser cross-origin requests.
- `dotenv`: read backend environment variables.
- `nodemon`: restart the server during development.

## 6. Create the PostgreSQL Users Table

Connect to PostgreSQL using `psql` or a database GUI. Create a practice database if you have permission:

```sql
CREATE DATABASE arinfotek_auth;
```

Connect to it. In `psql`:

```text
\c arinfotek_auth
```

Create `backend/sql/01_users.sql` with:

```sql
CREATE TABLE IF NOT EXISTS users (
    user_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name VARCHAR(120) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    role VARCHAR(30) NOT NULL DEFAULT 'student'
        CHECK (role IN ('student', 'intern', 'mentor', 'admin')),
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Run this SQL against the `arinfotek_auth` database.

| Column | Purpose |
|---|---|
| `user_id` | Unique user ID |
| `full_name` | Display name |
| `email` | Unique login email |
| `password_hash` | Hashed password, never plaintext |
| `role` | Example role for later authorisation |
| `is_active` | Account enabled/disabled flag |
| `created_at` | Account creation timestamp |

A password hash is not meant to be decrypted. During login, the backend uses the password library to compare the submitted password with the stored hash.

## 7. Configure Backend Environment Variables

Create `backend/.env`:

```dotenv
PORT=4000
DATABASE_URL=postgresql://YOUR_DB_USER:YOUR_DB_PASSWORD@localhost:5432/arinfotek_auth
FRONTEND_ORIGIN=http://localhost:5173
NODE_ENV=development
```

Replace the placeholders with your actual local connection details. For a hosted database, use its connection string and follow the provider's TLS instructions.

Create `backend/.env.example` with placeholder values only:

```dotenv
PORT=4000
DATABASE_URL=postgresql://USER:PASSWORD@HOST:5432/DATABASE_NAME
FRONTEND_ORIGIN=http://localhost:5173
NODE_ENV=development
```

Create `backend/.gitignore`:

```gitignore
node_modules/
.env
.env.*
!.env.example
```

Never commit the real `.env` file. Never put secrets in variables prefixed with `VITE_`, because Vite exposes those values to browser code.

## 8. Create the Database Connection Pool

Create `backend/src/db.js`:

```js
import 'dotenv/config';
import pg from 'pg';

const { Pool } = pg;

if (!process.env.DATABASE_URL) {
  throw new Error('DATABASE_URL is missing. Check backend/.env');
}

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  // Configure TLS/SSL according to the database provider's instructions.
});

pool.on('error', (error) => {
  console.error('Unexpected PostgreSQL pool error:', error.message);
});

export default pool;
```

The pool manages reusable connections. Do not disable TLS certificate verification as a shortcut in production.

## 9. Create a Practice User with a Hashed Password

Create `backend/scripts/create-user.js`:

```js
import 'dotenv/config';
import bcrypt from 'bcrypt';
import pool from '../src/db.js';
import { createInterface } from 'node:readline/promises';
import { stdin, stdout } from 'node:process';

const rl = createInterface({ input: stdin, output: stdout });

try {
  const fullName = (await rl.question('Full name: ')).trim();
  const email = (await rl.question('Email: ')).trim().toLowerCase();
  const password = await rl.question('Temporary practice password: ');

  if (!fullName || !email || !password) {
    throw new Error('Name, email, and password are required.');
  }

  if (password.length < 12) {
    throw new Error('Use a dummy practice password of at least 12 characters.');
  }

  const hash = await bcrypt.hash(password, 12);

  const result = await pool.query(
    `INSERT INTO users (full_name, email, password_hash)
     VALUES ($1, $2, $3)
     ON CONFLICT (email) DO NOTHING
     RETURNING user_id, full_name, email, role, is_active`,
    [fullName, email, hash]
  );

  if (result.rowCount === 0) {
    console.log('That email already exists; no record was changed.');
  } else {
    console.log('Practice user created:', result.rows[0]);
  }
} catch (error) {
  console.error('Could not create practice user:', error.message);
  process.exitCode = 1;
} finally {
  rl.close();
  await pool.end();
}
```

This script is for local practice; its password input is visible while typing. Use a dummy password that you do not use elsewhere.

From `backend/`, run:

```powershell
npm run create-user
```

Enter a name, an email, and a dummy password of at least 12 characters. Verify the record without selecting the password hash:

```sql
SELECT user_id, full_name, email, role, is_active, created_at
FROM users;
```

## 10. Create the Login API Route

Create `backend/src/routes/auth.js`:

```js
import { Router } from 'express';
import bcrypt from 'bcrypt';
import pool from '../db.js';

const router = Router();

router.post('/login', async (req, res, next) => {
  try {
    const email = typeof req.body?.email === 'string'
      ? req.body.email.trim().toLowerCase()
      : '';

    const password = typeof req.body?.password === 'string'
      ? req.body.password
      : '';

    if (!email || !password) {
      return res.status(400).json({
        message: 'Email and password are required.',
      });
    }

    if (email.length > 255 || password.length > 1024) {
      return res.status(400).json({ message: 'Invalid login input.' });
    }

    const result = await pool.query(
      `SELECT user_id, full_name, email, password_hash, role, is_active
       FROM users
       WHERE email = $1
       LIMIT 1`,
      [email]
    );

    const user = result.rows[0];

    if (!user || !user.is_active) {
      return res.status(401).json({
        message: 'Invalid email or password.',
      });
    }

    const passwordMatches = await bcrypt.compare(password, user.password_hash);

    if (!passwordMatches) {
      return res.status(401).json({
        message: 'Invalid email or password.',
      });
    }

    // Credential verification only: no session or token is issued by this demo.
    return res.status(200).json({
      message: 'Credentials verified. No login session is configured in this demo.',
      authenticated: false,
      user: {
        id: user.user_id,
        fullName: user.full_name,
        email: user.email,
        role: user.role,
      },
    });
  } catch (error) {
    next(error);
  }
});

export default router;
```

Important:
- `$1` and `[email]` form a parameterised query to reduce SQL injection risk.
- `bcrypt.compare()` checks the password without retrieving the original password.
- The backend never returns `password_hash`.
- Unknown email, inactive account, and incorrect password return a generic credential error.
- This endpoint checks credentials but does not establish a persistent login session.

## 11. Create the Express Server

Create `backend/src/server.js`:

```js
import 'dotenv/config';
import express from 'express';
import cors from 'cors';
import pool from './db.js';
import authRouter from './routes/auth.js';

const app = express();
const port = Number(process.env.PORT || 4000);
const frontendOrigin = process.env.FRONTEND_ORIGIN || 'http://localhost:5173';

app.disable('x-powered-by');

app.use(cors({
  origin: frontendOrigin,
  methods: ['GET', 'POST'],
  allowedHeaders: ['Content-Type'],
}));

app.use(express.json({ limit: '10kb' }));

app.get('/api/health', async (req, res, next) => {
  try {
    await pool.query('SELECT 1');
    res.json({ status: 'ok', database: 'connected' });
  } catch (error) {
    next(error);
  }
});

app.use('/api/auth', authRouter);

app.use((req, res) => {
  res.status(404).json({ message: 'Route not found.' });
});

app.use((error, req, res, next) => {
  console.error('API error:', error.message);
  if (res.headersSent) return next(error);
  res.status(500).json({ message: 'An unexpected server error occurred.' });
});

const server = app.listen(port, () => {
  console.log(`AR INFOTEK backend listening on http://localhost:${port}`);
});

async function shutdown() {
  server.close(async () => {
    await pool.end();
    process.exit(0);
  });
}

process.on('SIGINT', shutdown);
process.on('SIGTERM', shutdown);
```

Endpoints:

| Method | URL | Purpose |
|---|---|---|
| `GET` | `/api/health` | Checks API/database connectivity |
| `POST` | `/api/auth/login` | Checks the email and password |

CORS only controls which browser origins may read responses. It is not authentication or authorisation.

## 12. Build the React Login Page

Replace `frontend/src/App.jsx` with:

```jsx
import { useState } from 'react';

const API_BASE_URL =
  import.meta.env.VITE_API_BASE_URL || 'http://localhost:4000';

export default function App() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [showPassword, setShowPassword] = useState(false);
  const [rememberMe, setRememberMe] = useState(false);
  const [status, setStatus] = useState('');
  const [statusType, setStatusType] = useState('');
  const [isSubmitting, setIsSubmitting] = useState(false);

  async function handleSubmit(event) {
    event.preventDefault();
    setStatus('');
    setStatusType('');

    const cleanEmail = email.trim().toLowerCase();

    if (!cleanEmail || !password) {
      setStatus('Enter both your email address and password.');
      setStatusType('error');
      return;
    }

    setIsSubmitting(true);

    try {
      const response = await fetch(`${API_BASE_URL}/api/auth/login`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ email: cleanEmail, password }),
      });

      const data = await response.json().catch(() => ({}));

      if (!response.ok) {
        setStatus(data.message || 'Unable to sign in. Please try again.');
        setStatusType('error');
        return;
      }

      setStatus(
        'Credentials verified by the backend. A secure login session is not configured in this demo.'
      );
      setStatusType('success');

      // The checkbox is visual only. Do not store passwords in localStorage.
      console.log('Remember-me selected:', rememberMe);
    } catch {
      setStatus('Cannot reach the login server. Check that the backend is running.');
      setStatusType('error');
    } finally {
      setIsSubmitting(false);
    }
  }

  return (
    <main className="min-h-screen bg-[#f3f6fb] text-[#172033]">
      <div className="mx-auto grid min-h-screen max-w-7xl grid-cols-1 lg:grid-cols-2">
        <section className="flex items-center justify-center px-5 py-10 sm:px-10">
          <div className="w-full max-w-md">
            <div className="mb-10 flex items-center gap-3">
              <span className="grid h-12 w-12 place-items-center rounded-2xl bg-[#1e5aa8] text-lg font-extrabold text-white">
                AR
              </span>
              <div>
                <p className="text-xl font-extrabold text-[#0b1324]">
                  AR <span className="text-[#1e5aa8]">INFOTEK</span>
                </p>
                <p className="text-xs text-slate-500">Learn. Build. Grow.</p>
              </div>
            </div>

            <div className="mb-8">
              <p className="mb-3 text-xs font-extrabold tracking-[0.22em] text-[#1e5aa8]">
                WELCOME BACK
              </p>
              <h1 className="text-3xl font-extrabold tracking-tight text-[#0b1324] sm:text-4xl">
                Sign in to your account
              </h1>
              <p className="mt-4 text-sm leading-6 text-slate-600">
                Enter your registered email and password to continue.
              </p>
            </div>

            <form onSubmit={handleSubmit} className="space-y-5">
              <div>
                <label htmlFor="email" className="mb-2 block text-sm font-semibold">
                  Email address
                </label>
                <input
                  id="email"
                  type="email"
                  autoComplete="username"
                  required
                  value={email}
                  onChange={(event) => setEmail(event.target.value)}
                  placeholder="you@example.com"
                  className="w-full rounded-xl border border-slate-300 bg-white px-4 py-3 text-sm outline-none transition focus:border-[#1e5aa8] focus:ring-4 focus:ring-blue-100"
                />
              </div>

              <div>
                <div className="mb-2 flex items-center justify-between gap-3">
                  <label htmlFor="password" className="block text-sm font-semibold">
                    Password
                  </label>
                  <button
                    type="button"
                    onClick={() => setShowPassword((current) => !current)}
                    aria-controls="password"
                    aria-pressed={showPassword}
                    className="text-xs font-bold text-[#1e5aa8] hover:underline focus-visible:outline-2 focus-visible:outline-offset-2"
                  >
                    {showPassword ? 'Hide password' : 'Show password'}
                  </button>
                </div>
                <input
                  id="password"
                  type={showPassword ? 'text' : 'password'}
                  autoComplete="current-password"
                  required
                  value={password}
                  onChange={(event) => setPassword(event.target.value)}
                  placeholder="Enter your password"
                  className="w-full rounded-xl border border-slate-300 bg-white px-4 py-3 text-sm outline-none transition focus:border-[#1e5aa8] focus:ring-4 focus:ring-blue-100"
                />
              </div>

              <div className="flex flex-wrap items-center justify-between gap-3 text-sm">
                <label className="inline-flex cursor-pointer items-center gap-2 text-slate-600">
                  <input
                    type="checkbox"
                    checked={rememberMe}
                    onChange={(event) => setRememberMe(event.target.checked)}
                    className="h-4 w-4 accent-[#1e5aa8]"
                  />
                  Remember me
                </label>
                <span className="text-xs text-slate-400">
                  Forgot password? Contact your administrator.
                </span>
              </div>

              <button
                type="submit"
                disabled={isSubmitting}
                className="w-full rounded-xl bg-[#1e5aa8] px-5 py-3.5 text-sm font-extrabold text-white shadow-sm transition hover:bg-[#174780] focus-visible:outline-2 focus-visible:outline-offset-2 disabled:cursor-not-allowed disabled:opacity-60"
              >
                {isSubmitting ? 'Checking credentials...' : 'Sign In'}
              </button>

              {status && (
                <p
                  role="status"
                  aria-live="polite"
                  className={`rounded-xl p-3 text-sm leading-6 ${
                    statusType === 'error'
                      ? 'bg-red-50 text-red-700'
                      : 'bg-green-50 text-green-800'
                  }`}
                >
                  {status}
                </p>
              )}
            </form>

            <p className="mt-8 text-center text-xs text-slate-500">
              AR INFOTEK · Training and learning portal
            </p>
          </div>
        </section>

        <aside className="relative hidden overflow-hidden bg-[#0b1324] px-10 py-16 text-white lg:flex lg:items-center xl:px-16">
          <div className="relative z-10 mx-auto max-w-lg">
            <p className="mb-5 text-xs font-extrabold tracking-[0.24em] text-[#ff891c]">
              YOUR LEARNING JOURNEY
            </p>
            <h2 className="text-5xl font-extrabold leading-tight tracking-tight">
              Build skills.<br />Build confidence.
            </h2>
            <p className="mt-6 max-w-md text-base leading-8 text-slate-300">
              Develop practical technology skills through guided learning,
              hands-on activities, and project-based development.
            </p>
            <div className="mt-10 space-y-5">
              {[
                ['01', 'Learn', 'Understand the fundamentals.'],
                ['02', 'Build', 'Apply concepts in projects.'],
                ['03', 'Grow', 'Improve through practice.'],
              ].map(([number, title, description]) => (
                <div key={number} className="flex items-center gap-4">
                  <span className="grid h-11 w-11 shrink-0 place-items-center rounded-xl border border-white/15 text-sm font-extrabold text-[#ff891c]">
                    {number}
                  </span>
                  <div>
                    <h3 className="font-bold">{title}</h3>
                    <p className="mt-1 text-sm text-slate-400">{description}</p>
                  </div>
                </div>
              ))}
            </div>
          </div>
          <div aria-hidden="true" className="absolute -right-32 -top-32 h-96 w-96 rounded-full border border-white/10" />
          <div aria-hidden="true" className="absolute -right-20 -top-20 h-72 w-72 rounded-full border border-white/10" />
        </aside>
      </div>
    </main>
  );
}
```

### React fundamentals used

- `useState` for field values, password visibility, loading, and messages.
- `onChange` for controlled inputs.
- `onSubmit` and `preventDefault()` for form submission.
- `fetch()` to send an HTTP request.
- `async`/`await` to wait for the API response.
- Conditional rendering for status and loading UI.
- Tailwind classes for layout and responsive styling.

## 13. Configure the Frontend API URL

Optionally create `frontend/.env.local`:

```dotenv
VITE_API_BASE_URL=http://localhost:4000
```

Vite variables prefixed with `VITE_` are exposed to frontend code. The API URL is public configuration; database credentials are not. Restart Vite after changing environment variables.

## 14. Run Both Applications

Use two VS Code terminals.

**Terminal 1 — backend**

From `backend/`:

```powershell
npm run dev
```

Check:

```text
http://localhost:4000/api/health
```

Expected response if the database is connected:

```json
{
  "status": "ok",
  "database": "connected"
}
```

**Terminal 2 — frontend**

From `frontend/`:

```powershell
npm run dev
```

Open the URL Vite prints, commonly `http://localhost:5173/`.

Keep both terminals running during testing.

## 15. Test the Login Flow

First run `npm run create-user` from `backend/` and create a dummy practice account.

| Test | Expected result |
|---|---|
| Empty fields | Browser form validation asks for values |
| Unknown email | Generic invalid credentials response |
| Incorrect password | Same generic invalid credentials response |
| Correct practice credentials | Backend confirms credentials were checked, but says no session is configured |
| Backend stopped | Frontend reports it cannot reach the server |
| Database unavailable | Health check returns an error |
| Narrow browser | Login form remains usable |

Use dummy credentials only. Do not test with real student passwords or reused personal passwords.

## 16. Troubleshooting

### Cannot reach the backend
- Ensure Express is running.
- Open `http://localhost:4000/api/health`.
- Check `VITE_API_BASE_URL`.
- Restart Vite after editing `.env.local`.
- Check the browser Console and Network tabs.

### CORS error
- Confirm `FRONTEND_ORIGIN=http://localhost:5173`.
- Ensure the frontend origin matches exactly.
- Restart the backend after changing `.env`.
- Do not use unrestricted CORS as a security solution.

### Database connection fails
- Check the database server, host, port, database name, username, and password.
- Confirm the table was created in the database referenced by `DATABASE_URL`.
- Follow the hosted provider's TLS instructions.

### `relation "users" does not exist`
Run `01_users.sql` against the exact database in `DATABASE_URL`.

### Invalid credentials
Confirm the practice user was created, the email matches, the account is active, and the password matches the one used when creating the hash. Never switch to plaintext password storage to fix this.

### Tailwind styles are missing
Check `tailwindcss` and `@tailwindcss/vite`, `tailwindcss()` in `vite.config.js`, `@import "tailwindcss";` in `index.css`, and the CSS import in `main.jsx`.

## 17. Security: What Is Missing Before Production?

This example checks credentials but **does not establish a logged-in session**. Do not treat its success message as authorisation to access protected data.

Before real deployment, add and review:

1. **Session or token management:** Use a well-designed session or token architecture.
2. **Secure cookies where applicable:** For cookie-based sessions, use HTTPS and appropriate `HttpOnly`, `Secure`, and `SameSite` settings. Add CSRF protection where required.
3. **Rate limiting:** Restrict repeated login attempts.
4. **Password hashing:** Use a suitable password-hashing algorithm and work factor; consider Argon2id or bcrypt.
5. **Server-side authorisation:** Enforce permissions on protected backend routes. Hiding a React page is not security.
6. **TLS:** Use HTTPS for deployed frontend and backend and configure database TLS correctly.
7. **Password recovery:** Implement a verified reset flow.
8. **Secret management:** Keep database credentials on the server and out of Git.
9. **Safe logs:** Never log passwords, hashes, session cookies, or tokens.
10. **Testing:** Test inactive accounts, bad credentials, rate limits, session expiry, SQL injection attempts, and permission boundaries.

CORS is not authentication. A role sent by the browser must never be trusted; retrieve roles from trusted server-side state and enforce them in backend middleware.

## 18. Suggested Next Steps for AR INFOTEK

| Stage | Feature |
|---|---|
| 1 | Login form and credential verification |
| 2 | Registration or admin-created users |
| 3 | Session/token management |
| 4 | Logout and session expiry |
| 5 | Protected dashboard API |
| 6 | Student, intern, mentor, and admin permissions |
| 7 | Password recovery |
| 8 | Login rate limiting and audit events |
| 9 | Deployment with HTTPS and environment variables |
| 10 | Automated authentication tests |

## 19. Quick Reference

| Task | Command or endpoint |
|---|---|
| Create Vite app | `npm create vite@latest frontend` |
| Install Tailwind v4 | `npm install tailwindcss @tailwindcss/vite` |
| Install backend packages | `npm install express pg bcrypt cors dotenv` |
| Start backend | `npm run dev` in `backend/` |
| Create practice user | `npm run create-user` in `backend/` |
| Start frontend | `npm run dev` in `frontend/` |
| Health endpoint | `GET http://localhost:4000/api/health` |
| Login endpoint | `POST http://localhost:4000/api/auth/login` |
| Password verification | `bcrypt.compare(password, user.password_hash)` |
| Parameterised query | `pool.query('SELECT ... WHERE email = $1', [email])` |

## 20. Official References

- React: https://react.dev/learn
- Vite: https://vite.dev/guide/
- Tailwind CSS with Vite: https://tailwindcss.com/docs/installation/using-vite
- Express: https://expressjs.com/
- node-postgres: https://node-postgres.com/
- PostgreSQL: https://www.postgresql.org/docs/
- bcrypt: https://www.npmjs.com/package/bcrypt
- OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- OWASP Password Storage Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
- OWASP Session Management Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html

## Final Checklist

- [ ] Create the Vite React frontend.
- [ ] Configure Tailwind CSS v4.
- [ ] Create the Express backend and health endpoint.
- [ ] Create the PostgreSQL `users` table.
- [ ] Configure a private backend `.env` file.
- [ ] Create a practice user with a hashed password.
- [ ] Verify the password using `bcrypt.compare()`.
- [ ] Use parameterised SQL.
- [ ] Send login requests from React using `fetch()`.
- [ ] Test valid and invalid practice credentials.
- [ ] Keep database credentials and password hashes off the frontend.
- [ ] Understand that this example does not establish a persistent login session.
- [ ] Complete a security review before using real accounts.

**End of Documentation — AR INFOTEK Login with React, Vite, Tailwind CSS, Node.js, and PostgreSQL**
