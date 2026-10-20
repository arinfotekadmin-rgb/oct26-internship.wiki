# Frontend-Only Login UI


## 1. What you will build

The page contains:

- A reusable header at the top.
- A centered login form with email and password fields.
- A show/hide password checkbox.
- A Sign In button.
- A reusable footer at the bottom.
- Responsive styling with Tailwind CSS.

> **Important:** This is a frontend UI demonstration only. The Sign In button does not verify credentials. Any message shown after submitting the form is only a demo message, not proof that a user has authenticated.

## 2. Prerequisites

Install:

- Node.js LTS
- Visual Studio Code
- A modern web browser

Check Node.js and npm in a terminal:

```bash
node --version
npm --version
```

## 3. Create a React project using Vite

Open a terminal in the folder where you want to create the project:

```bash
npm create vite@latest ar-infotek-login-ui -- --template react
cd ar-infotek-login-ui
npm install
```

Install Tailwind CSS for Vite:

```bash
npm install tailwindcss @tailwindcss/vite
```

Open the project folder in VS Code:

```bash
code .
```

If `code .` does not work, open VS Code manually and choose **File → Open Folder**.

## 4. Project structure

Create the `components` folder inside `src`. Your project should look like this:

```text
ar-infotek-login-ui/
├── public/
├── src/
│   ├── components/
│   │   ├── Header.jsx
│   │   └── Footer.jsx
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
└── vite.config.js
```

The key idea is to keep the header and footer reusable instead of writing their markup directly inside the login page.

## 5. Configure Tailwind CSS

Open `vite.config.js` and replace its content with:

```javascript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

Open `src/index.css` and replace its content with:

```css
@import "tailwindcss";

:root {
  font-family: Inter, Arial, Helvetica, sans-serif;
  color: #0f172a;
  background: #f1f5f9;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-width: 320px;
  min-height: 100vh;
}
```

## 6. Create `Header.jsx`

Create `src/components/Header.jsx`:

```jsx
export default function Header() {
  return (
    <header className="w-full border-b border-slate-200 bg-white">
      <div className="mx-auto flex max-w-7xl items-center justify-between gap-4 px-4 py-4 sm:px-6 lg:px-8">
        <a href="/" className="flex items-center gap-3" aria-label="AR INFOTEK home">
          <div className="flex h-10 w-10 items-center justify-center rounded-lg bg-blue-700 text-lg font-extrabold text-white">
            AR
          </div>

          <div>
            <p className="text-lg font-extrabold tracking-wide text-slate-900">
              AR INFOTEK
            </p>
            <p className="text-xs text-slate-500">
              Learn. Build. Grow.
            </p>
          </div>
        </a>

        <p className="hidden text-sm text-slate-600 sm:block">
          Student & Intern Portal
        </p>
      </div>
    </header>
  );
}
```

### Understanding the header

- `export default function Header()` defines and exports a React component.
- The logo is created with text and Tailwind classes, so no image file is required.
- `max-w-7xl mx-auto` keeps the content centered and limits its width.
- `hidden sm:block` hides the portal label on small screens and displays it on larger screens.

You can later replace the text logo with your official company logo.

## 7. Create `Footer.jsx`

Create `src/components/Footer.jsx`:

```jsx
export default function Footer() {
  return (
    <footer className="w-full border-t border-slate-200 bg-white">
      <div className="mx-auto flex max-w-7xl flex-col items-center justify-between gap-2 px-4 py-5 text-center text-sm text-slate-500 sm:flex-row sm:px-6 sm:text-left lg:px-8">
        <p>
          © {new Date().getFullYear()} AR INFOTEK. All rights reserved.
        </p>

        <p>Student & Intern Portal</p>
      </div>
    </footer>
  );
}
```

### Understanding the footer

- The footer is a separate component that can be reused on other pages.
- `new Date().getFullYear()` displays the current year automatically.
- `flex-col sm:flex-row` stacks the content on small screens and places it side by side on larger screens.

## 8. Create the login UI in `App.jsx`

Replace `src/App.jsx` with:

```jsx
import { useState } from "react";
import Header from "./components/Header.jsx";
import Footer from "./components/Footer.jsx";

export default function App() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [showPassword, setShowPassword] = useState(false);
  const [message, setMessage] = useState("");

  function handleSubmit(event) {
    event.preventDefault();

    // UI demonstration only: no credentials are checked.
    setMessage(
      "Demo only: this form is not connected to an authentication service."
    );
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
                onClick={() =>
                  setMessage("Please contact your administrator to reset your password.")
                }
                className="font-medium text-blue-700 hover:text-blue-900"
              >
                Forgot password?
              </button>
            </div>

            <button
              type="submit"
              className="w-full rounded-lg bg-blue-700 px-4 py-3 font-semibold text-white shadow-sm transition hover:bg-blue-800 focus:outline-none focus:ring-4 focus:ring-blue-200"
            >
              Sign In
            </button>

            {message && (
              <p
                role="status"
                className="rounded-lg border border-amber-200 bg-amber-50 p-3 text-sm leading-5 text-amber-900"
              >
                {message}
              </p>
            )}
          </form>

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

### How `App.jsx` includes the components

These imports load the components from the `components` folder:

```jsx
import Header from "./components/Header.jsx";
import Footer from "./components/Footer.jsx";
```

Then the components are rendered inside the main layout:

```jsx
<div className="flex min-h-screen flex-col">
  <Header />
  <main className="flex-1">
    {/* Login form goes here */}
  </main>
  <Footer />
</div>
```

The actual `App.jsx` above includes the complete form and layout. The outer `flex min-h-screen flex-col` layout keeps the footer near the bottom even when the login card is short.

## 9. Check `main.jsx`

Open `src/main.jsx` and ensure it imports `index.css` and renders `App`:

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

## 10. Run the project

In the terminal, from the project folder, run:

```bash
npm run dev
```

Vite displays a local URL, usually:

```text
http://localhost:5173
```

Open the URL in your browser. The header, login card, and footer should appear.

## 11. Test the UI

- [ ] Header logo and portal label are visible.
- [ ] Email field accepts a valid email format.
- [ ] Password field hides characters by default.
- [ ] Show/Hide toggles password visibility.
- [ ] Browser requires the email and password fields.
- [ ] Clicking **Sign In** shows the demo-only message.
- [ ] Footer displays the current year.
- [ ] Layout remains usable on a narrow mobile screen.

No database, backend server, password storage, or real authentication is involved.

## 12. Common errors

### Tailwind styles are not visible

- Confirm `tailwindcss` and `@tailwindcss/vite` are installed.
- Confirm `vite.config.js` imports and registers `tailwindcss()`.
- Confirm `src/index.css` contains `@import "tailwindcss";`.
- Restart the Vite server after changing configuration.

### Cannot find `Header.jsx` or `Footer.jsx`

Check spelling and paths. The expected paths are:

```text
src/components/Header.jsx
src/components/Footer.jsx
```

Imports are case-sensitive in many deployment environments:

```jsx
import Header from "./components/Header.jsx";
import Footer from "./components/Footer.jsx";
```

### Page is blank

- Check the browser developer console for errors.
- Confirm `main.jsx` imports `App.jsx`.
- Confirm each component has a `export default` declaration as shown.
- Save all files and refresh the page.

## 13. Final folder structure

```text
ar-infotek-login-ui/
├── src/
│   ├── components/
│   │   ├── Header.jsx
│   │   └── Footer.jsx
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
└── vite.config.js
```

## 14. Summary

- `Header.jsx` contains the reusable top header.
- `Footer.jsx` contains the reusable footer.
- `App.jsx` imports both components and arranges them around the login form.
- `index.css` loads Tailwind CSS.
- `main.jsx` renders the `App` component.
- Vite runs the frontend development server.

**Next step:** when the visual design is ready, connect the form to a backend authentication API. Until then, this is a UI-only prototype and must not be presented as secure login functionality.
