# AR INFOTEK — Integrate Existing Login Frontend and Backend
## React + Vite + Tailwind CSS + Express + PostgreSQL (`webapp`)

This guide connects the two existing project Wiki pages:

- [Frontend UI for Login Page](https://github.com/arinfotekadmin-rgb/oct26-internship/wiki/Front%E2%80%90End%E2%80%90UI%E2%80%90For%E2%80%90Login%E2%80%90Page)
- [Backend and DB for Login](https://github.com/arinfotekadmin-rgb/oct26-internship/wiki/Backend%E2%80%90and%E2%80%90DB%E2%80%90for%E2%80%90Login)

The frontend currently displays a demo-only message. The backend provides `POST /api/auth/login`, which checks credentials against `webapp.public.users`. This guide connects them without recreating your frontend, header, footer, or database.

## 1. Expected folder structure

Keep your existing frontend folder and add the backend beside it:

```text
oct26-internship/
├── frontend/
│   └── src/
│       ├── components/
│       │   ├── Header.jsx
│       │   └── Footer.jsx
│       ├── App.jsx
│       ├── index.css
│       └── main.jsx
└── backend/
    ├── routes/
    │   └── auth.js
    ├── .env
    ├── .gitignore
    ├── db.js
    ├── server.js
    └── package.json
```

Your parent folder can have a different name. The important point is that `frontend` and `backend` are side by side.

## 2. Confirm the backend is ready

The frontend will call:

```text
POST http://localhost:5000/api/auth/login
```

The backend should expect this JSON request:

```json
{
  "email": "student@example.com",
  "password": "DemoPass123!"
}
```

A successful response should look like:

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

An incorrect password should return HTTP `401` with a response similar to:

```json
{
  "success": false,
  "message": "Invalid email or password."
}
```

The backend health endpoint is:

```text
GET http://localhost:5000/api/health
```

Before changing the frontend, check `backend/.env`:

```env
PORT=5000
DB_HOST=localhost
DB_PORT=5432
DB_NAME=webapp
DB_USER=postgres
DB_PASSWORD=YOUR_LOCAL_POSTGRES_PASSWORD
FRONTEND_URL=http://localhost:5173
```

Use your actual PostgreSQL username and password. Confirm `webapp.public.users` has these columns: `id`, `full_name`, `email`, `password`, `role`, and `is_active`.

Start the backend:

```bash
cd backend
npm run dev
```

Open `http://localhost:5000/api/health`. Continue when the backend returns a JSON success response.

## 3. Update `frontend/src/App.jsx`

In the frontend tutorial, the existing submit handler only shows a message saying the form is not connected. Replace the entire `frontend/src/App.jsx` with the code below. It retains the header, footer, AR INFOTEK styling, email/password fields, show/hide password, Remember me checkbox, and Forgot password message, while adding the backend request.

```jsx
import { useState } from "react";
import Header from "./components/Header.jsx";
import Footer from "./components/Footer.jsx";

const API_URL = "http://localhost:5000";

export default function App() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [showPassword, setShowPassword] = useState(false);
  const [message, setMessage] = useState("");
  const [messageType, setMessageType] = useState("");
  const [loading, setLoading] = useState(false);
  const [loggedInUser, setLoggedInUser] = useState(null);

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
        body: JSON.stringify({
          email: email.trim(),
          password,
        }),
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

  function handleClearDemoLogin() {
    // Clears only frontend state; this is not server-side logout.
    setLoggedInUser(null);
    setEmail("");
    setPassword("");
    setMessage("");
    setMessageType("");
  }

  function handleForgotPassword() {
    setMessage("Please contact your administrator to reset your password.");
    setMessageType("info");
  }

  return (
    <div className="flex min-h-screen flex-col bg-slate-100">
      <Header />

      <main className="flex flex-1 items-center justify-center px-4 py-10">
        <section className="w-full max-w-md rounded-2xl border border-slate-200 bg-white p-6 shadow-lg sm:p-8">
          <div className="mb-8 text-center">
            <p className="mb-2 text-sm font-bold uppercase tracking-[0.2em] text-orange-500">
              AR INFOTEK
            </p>
            <h1 className="text-3xl font-bold text-slate-900">
              Welcome back
            </h1>
            <p className="mt-2 text-sm leading-6 text-slate-600">
              Sign in to access your student or intern portal.
            </p>
          </div>

          {loggedInUser ? (
            <div className="space-y-5">
              <div
                role="status"
                className="rounded-lg border border-green-200 bg-green-50 p-4 text-green-800"
              >
                <p className="font-semibold">Login Success</p>
                <p className="mt-2">Welcome, {loggedInUser.fullName}!</p>
                <p className="text-sm">Email: {loggedInUser.email}</p>
                <p className="text-sm">Role: {loggedInUser.role}</p>
              </div>
              <p className="text-xs leading-5 text-slate-500">
                This demo checks credentials only; it does not create a
                persistent authenticated session.
              </p>
              <button
                type="button"
                onClick={handleClearDemoLogin}
                className="w-full rounded-lg border border-slate-300 px-4 py-3 font-semibold text-slate-700 transition hover:bg-slate-50"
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
                  name="email"
                  type="email"
                  autoComplete="username"
                  required
                  value={email}
                  onChange={(event) => setEmail(event.target.value)}
                  placeholder="you@example.com"
                  className="w-full rounded-lg border border-slate-300 px-4 py-3 text-slate-900 outline-none transition placeholder:text-slate-400 focus:border-blue-600 focus:ring-4 focus:ring-blue-100"
                />
              </div>

              <div>
                <div className="mb-2 flex items-center justify-between gap-3">
                  <label
                    htmlFor="password"
                    className="block text-sm font-semibold text-slate-700"
                  >
                    Password
                  </label>
                  <button
                    type="button"
                    onClick={() =>
                      setShowPassword((currentValue) => !currentValue)
                    }
                    className="text-sm font-medium text-blue-700 hover:text-blue-900"
                  >
                    {showPassword ? "Hide" : "Show"}
                  </button>
                </div>
                <input
                  id="password"
                  name="password"
                  type={showPassword ? "text" : "password"}
                  autoComplete="current-password"
                  required
                  value={password}
                  onChange={(event) => setPassword(event.target.value)}
                  placeholder="Enter your password"
                  className="w-full rounded-lg border border-slate-300 px-4 py-3 text-slate-900 outline-none transition placeholder:text-slate-400 focus:border-blue-600 focus:ring-4 focus:ring-blue-100"
                />
              </div>

              <div className="flex items-center justify-between gap-3 text-sm">
                <label className="flex items-center gap-2 text-slate-600">
                  <input
                    type="checkbox"
                    className="h-4 w-4 rounded border-slate-300 accent-blue-700"
                  />
                  Remember me
                </label>
                <button
                  type="button"
                  onClick={handleForgotPassword}
                  className="font-medium text-blue-700 hover:text-blue-900"
                >
                  Forgot password?
                </button>
              </div>

              <button
                type="submit"
                disabled={loading}
                className="w-full rounded-lg bg-blue-700 px-4 py-3 font-semibold text-white shadow-sm transition hover:bg-blue-800 focus:outline-none focus:ring-4 focus:ring-blue-200 disabled:cursor-not-allowed disabled:opacity-60"
              >
                {loading ? "Checking..." : "Sign In"}
              </button>

              {message && (
                <p
                  role="status"
                  className={
                    messageType === "success"
                      ? "rounded-lg border border-green-200 bg-green-50 p-3 text-sm leading-5 text-green-800"
                      : messageType === "error"
                        ? "rounded-lg border border-red-200 bg-red-50 p-3 text-sm leading-5 text-red-700"
                        : "rounded-lg border border-amber-200 bg-amber-50 p-3 text-sm leading-5 text-amber-900"
                  }
                >
                  {message}
                </p>
              )}
            </form>
          )}

          <p className="mt-6 text-center text-xs leading-5 text-slate-500">
            If you need access, contact your administrator.
          </p>
        </section>
      </main>

      <Footer />
    </div>
  );
}
```

**Do not create a second `App()` component.** Replace the existing file with the complete version above. Keep `Header.jsx`, `Footer.jsx`, `main.jsx`, `index.css`, and the Tailwind configuration from your frontend tutorial.

## 4. Run frontend and backend

Open two terminals in VS Code.

**Terminal 1 — backend**

```bash
cd backend
npm run dev
```

**Terminal 2 — frontend**

```bash
cd frontend
npm run dev
```

Open the Vite URL printed in Terminal 2, usually `http://localhost:5173`. Keep both terminals running.

## 5. Test login

Use the dummy student account from the backend/database tutorial:

| Field | Value |
|---|---|
| Email | `student@example.com` |
| Password | `DemoPass123!` |

Expected behavior:

1. Enter the email and password.
2. Click **Sign In**.
3. The button displays **Checking...** while the request is running.
4. The backend checks `webapp.public.users`.
5. If credentials match an active account, the page displays **Login Success**, name, email, and role.
6. If credentials do not match, the page displays **Invalid email or password**.

Try an incorrect password too; it must not display success.

## 6. Verify the request in browser developer tools

1. Open the login page.
2. Press `F12`.
3. Select the **Network** tab.
4. Submit the form and select the `login` request.

For a successful request, expect:

- URL: `http://localhost:5000/api/auth/login`
- Method: `POST`
- Status: `200`
- Response contains `success: true` and a `user` object.

For invalid credentials, expect HTTP `401`.

Do not share logs or screenshots containing real passwords.

## 7. Troubleshooting

### Cannot connect to the backend
- Ensure Terminal 1 is running.
- Open `http://localhost:5000/api/health`.
- Check `API_URL` at the top of `App.jsx`.

### CORS error
In `backend/.env`, make sure `FRONTEND_URL` exactly matches the Vite origin, usually `http://localhost:5173`. Restart the backend after changing `.env`.

### PostgreSQL connection error
- Confirm `DB_NAME=webapp`.
- Check `DB_USER` and `DB_PASSWORD`.
- Ensure `public.users` exists in the `webapp` database.

### Login always fails
Run this query in pgAdmin's Query Tool connected to `webapp`:

```sql
SELECT id, full_name, email, password, role, is_active
FROM public.users
ORDER BY id;
```

Confirm the dummy account exists and `is_active` is `TRUE`. This query is for local testing only; do not display passwords from a real database.

### Demo-only message still appears
Replace the old `App.jsx` with the integrated version in Section 3 and save it.

### Missing backend dependencies
From the backend folder, run:

```bash
npm install
```

## 8. What this integration does and does not do

**It does:**
- Send the form credentials to Express.
- Check the account in PostgreSQL.
- Display success or failure feedback.
- Show the matched user's name, email, and role.
- Keep the existing header/footer UI.

**It does not:**
- Create a persistent login session.
- Secure private pages or backend endpoints.
- Implement password reset.
- Persist the Remember me option.
- Provide a server-side logout.

The “Clear demo login” button only clears React state; it is not a real logout.

## 9. Completion checklist

- [ ] Existing frontend folder retained.
- [ ] `Header.jsx` and `Footer.jsx` retained.
- [ ] Backend connects to PostgreSQL database `webapp`.
- [ ] `/api/health` returns success.
- [ ] `App.jsx` calls `POST /api/auth/login`.
- [ ] Correct dummy credentials display Login Success.
- [ ] Incorrect credentials display an error.
- [ ] Loading state appears during the request.
- [ ] Only dummy credentials are used.

## 10. Security reminder

The existing backend example compares plain-text passwords. This is unsafe for real accounts. Before production use, use bcrypt or Argon2, HTTPS, rate limiting, and secure server-side sessions or a carefully designed token flow. Every protected backend endpoint must verify the user's identity and permissions.

## Related Wiki pages

- [Frontend-Only Login UI](https://github.com/arinfotekadmin-rgb/oct26-internship/wiki/Front%E2%80%90End%E2%80%90UI%E2%80%90For%E2%80%90Login%E2%80%90Page)
- [Backend and DB for Login](https://github.com/arinfotekadmin-rgb/oct26-internship/wiki/Backend%E2%80%90and%E2%80%90DB%E2%80%90for%E2%80%90Login)
