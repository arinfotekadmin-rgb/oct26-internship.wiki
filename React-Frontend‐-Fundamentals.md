# React Frontend Fundamentals with Vite and Tailwind CSS


## Learning Outcomes

By the end of this guide, you should be able to:

1. Explain the roles of React, Vite, and Tailwind CSS.
2. Create and run a React project using Vite.
3. Understand JSX and React components.
4. Pass data using props.
5. manage changing UI data using `useState`.
6. Handle clicks, forms, lists, and conditional rendering.
7. Style React components with Tailwind CSS.
8. Split a page into reusable components.
9. Run a production build and understand common errors.
10. Build a responsive training-company landing page.

## Prerequisites

Before starting, you should understand:

- HTML elements, attributes, forms, and semantic structure.
- CSS selectors, spacing, colors, layout, Flexbox, and responsive design.
- JavaScript variables, arrays, objects, functions, arrow functions, conditions, loops, and events.
- Basic terminal commands and how to open a folder in VS Code.

If these topics are unfamiliar, review HTML, CSS, and JavaScript fundamentals first.

---

# 1. Understanding the Frontend Tools

## 1.1 What is React?

**React** is a JavaScript library for building user interfaces. It allows us to split a webpage into small, reusable parts called **components**.

For example, a training-company website might contain:

- Navbar
- Hero section
- Course cards
- About section
- Contact form
- Footer

Instead of writing the whole page as one large file, we can build each section as a component and combine them.

```jsx
function Welcome() {
  return <h1>Welcome to AR INFOTEK</h1>;
}

export default Welcome;
```

React is responsible for describing and updating the user interface.

## 1.2 What is Vite?

**Vite** is a frontend development tool. It creates a project setup, starts a local development server, and builds optimized files for deployment.

Vite provides:

- A fast local development server.
- Automatic browser updates during development (Hot Module Replacement).
- A build process for production.
- Integration with React and other frontend tools.

Vite is not a replacement for React. It is the tool that helps us develop and build the React application.

## 1.3 What is Tailwind CSS?

**Tailwind CSS** is a utility-first CSS framework. Instead of writing a separate CSS rule for every element, we apply small utility classes directly in the JSX.

```jsx
<h1 className="text-4xl font-bold text-blue-700">
  Welcome to AR INFOTEK
</h1>
```

Some examples:

| Tailwind class | Purpose |
|---|---|
| `text-2xl` | Large text |
| `font-bold` | Bold text |
| `text-blue-700` | Blue text |
| `bg-white` | White background |
| `p-6` | Padding on all sides |
| `mt-4` | Top margin |
| `rounded-xl` | Rounded corners |
| `shadow-lg` | Large shadow |
| `flex` | Flexbox layout |
| `grid` | Grid layout |
| `items-center` | Align items on the cross axis |
| `justify-between` | Distribute items with space between |
| `w-full` | Full available width |
| `hover:bg-blue-800` | Change background on hover |
| `md:grid-cols-2` | Two grid columns from the medium breakpoint upward |

In React, use `className` rather than HTML's `class` attribute.

## 1.4 How the tools work together

| Tool | Main responsibility |
|---|---|
| HTML / JSX | Structure and describe content |
| JavaScript | Logic and behaviour |
| React | Components and UI updates |
| Vite | Development server and production build |
| Tailwind CSS | Styling and responsive layout |
| Browser | Displays and runs the frontend |

A simple mental model:

1. Write React components in `.jsx` files.
2. Add Tailwind utility classes to style them.
3. Vite serves the application locally while you develop.
4. When ready, Vite builds static files for hosting.

**Important:** React, Vite, and Tailwind CSS are frontend tools. They do not automatically provide a database, login system, or backend API.

---

# 2. Install the Required Software

## 2.1 Install Node.js

Vite requires a supported Node.js version. Check the current Vite documentation for its minimum supported version before installing.

1. Open the official Node.js website: https://nodejs.org/
2. Download and install a current **LTS** release.
3. Finish the installation.
4. Close and reopen VS Code or the terminal.

## 2.2 Verify Node.js and npm

Open **VS Code → Terminal → New Terminal**.

Run:

```powershell
node -v
npm -v
```

Both commands should print version numbers.

If Windows reports that a command is not recognized, restart the terminal. If the problem continues, check that Node.js was installed and added to the system PATH.

## 2.3 Open a workspace folder

For example, create a folder named `AR-Infotek-Training` in Documents, then open it in VS Code.

In the VS Code terminal, move into the folder if necessary:

```powershell
cd "$HOME\Documents\AR-Infotek-Training"
```

Use the path that matches where you created your folder.

---

# 3. Create a React Project with Vite

## 3.1 Create the project

In the VS Code terminal, run:

```powershell
npm create vite@latest ar-infotek-frontend
```

Follow the prompts:

1. **Framework:** Select `React`.
2. **Variant:** Select `JavaScript` for this beginner guide.

Then run:

```powershell
cd ar-infotek-frontend
npm install
```

`npm install` downloads the dependencies listed in `package.json`.

## 3.2 Open the project

If the current terminal is inside `ar-infotek-frontend`, run:

```powershell
code .
```

If the `code` command is unavailable, use **File → Open Folder** in VS Code and select the project folder.

## 3.3 Start the development server

```powershell
npm run dev
```

Vite prints a local address, commonly similar to:

```text
http://localhost:5173/
```

Open the exact address shown in your terminal in a browser.

Keep the terminal running while you work. To stop the server, focus the terminal and press `Ctrl + C`.

## 3.4 Common project commands

```powershell
npm run dev       # Start local development server
npm run build     # Create production build
npm run preview   # Preview the production build locally
```

Run `npm run preview` after a successful build if you want to test the built output locally.

---

# 4. Understand the Project Structure

A new Vite + React project typically contains files similar to these:

```text
ar-infotek-frontend/
├── node_modules/
├── public/
├── src/
│   ├── assets/
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── .gitignore
├── index.html
├── package.json
├── package-lock.json
└── vite.config.js
```

| File or folder | Purpose |
|---|---|
| `src/` | Main source code for the frontend |
| `src/App.jsx` | Main application component |
| `src/main.jsx` | Entry point that mounts React |
| `src/index.css` | Global CSS and Tailwind import |
| `src/assets/` | Assets imported into components |
| `public/` | Static files served as-is |
| `index.html` | HTML page that hosts the React app |
| `package.json` | Project information, dependencies, and commands |
| `vite.config.js` | Vite configuration |
| `node_modules/` | Installed packages; do not edit manually |
| `dist/` | Production output created by `npm run build` |

The exact filenames can differ slightly depending on the Vite template. Follow the filenames in your own project.

---

# 5. Install Tailwind CSS

This guide uses the current **Tailwind CSS v4** Vite-plugin setup. Tailwind v3 tutorials use a different configuration, so do not mix v3 and v4 instructions.

## 5.1 Install the packages

From the project root, run:

```powershell
npm install tailwindcss @tailwindcss/vite
```

## 5.2 Configure Vite

Open `vite.config.js`. Replace its contents with:

```js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

If your project uses `vite.config.ts`, update that file instead and keep its TypeScript-compatible structure.

## 5.3 Import Tailwind CSS

Open `src/index.css`. Replace its contents with:

```css
@import "tailwindcss";
```

This is the Tailwind CSS v4 import style. For the basic project in this guide, no `tailwind.config.js` file is required.

## 5.4 Confirm the CSS is imported

Open `src/main.jsx`. It should import the global stylesheet, with a line similar to:

```jsx
import './index.css';
```

A typical entry point looks like this:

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

Keep the `index.css` import. Without it, Tailwind styles will not be applied.

## 5.5 Test Tailwind

Temporarily replace `src/App.jsx` with:

```jsx
export default function App() {
  return (
    <main className="min-h-screen bg-slate-100 p-8">
      <h1 className="text-4xl font-bold text-blue-700">
        Tailwind CSS is working!
      </h1>
      <p className="mt-4 text-slate-700">
        React + Vite + Tailwind CSS
      </p>
    </main>
  );
}
```

Save the file and check the browser. If the heading is large and blue on a light background, Tailwind is working.

### If installation fails with a Vite peer-dependency conflict

Tool versions change. Read the error carefully and check the official Vite and Tailwind installation pages linked in the References section. If the installed Tailwind Vite plugin does not yet support the Vite major version selected by the scaffold, use a mutually compatible Vite version supported by that plugin, then reinstall dependencies. Do not immediately use `--force` or `--legacy-peer-deps`, because these options can hide an incompatible dependency combination.

---

# 6. React Fundamentals

## 6.1 What is a component?

A **component** is a reusable piece of a user interface. A React component is usually a JavaScript function that returns JSX.

```jsx
function CourseTitle() {
  return <h2>Full Stack Web Development</h2>;
}

export default function App() {
  return (
    <main>
      <CourseTitle />
      <CourseTitle />
    </main>
  );
}
```

The `CourseTitle` component can be reused wherever needed.

### Component naming rules

- Component names begin with a capital letter: `CourseCard`.
- Use lowercase for normal HTML elements: `div`, `h1`, `button`.
- A component should return JSX describing its UI.
- Keep components focused on one clear responsibility.

## 6.2 What is JSX?

**JSX** is a syntax extension that lets us write HTML-like markup inside JavaScript.

```jsx
const courseName = 'React Fundamentals';

export default function App() {
  return <h1>Learn {courseName}</h1>;
}
```

Curly braces `{}` let us insert JavaScript expressions into JSX.

### JSX versus HTML

| HTML | JSX |
|---|---|
| `class="card"` | `className="card"` |
| `for="email"` | `htmlFor="email"` |
| `<img>` | `<img />` |
| `<input>` | `<input />` |
| Inline event text such as `onclick="..."` | `onClick={handleClick}` |

JSX generally requires elements to be properly closed. If a component returns multiple sibling elements, wrap them in a parent element or a fragment (`<>...</>`).

Correct:

```jsx
return (
  <>
    <h1>Welcome</h1>
    <p>Learn React step by step.</p>
  </>
);
```

## 6.3 Display variables and expressions

```jsx
export default function App() {
  const studentName = 'Anand';
  const completedLessons = 4;
  const totalLessons = 10;

  return (
    <section>
      <h1>Hello, {studentName}</h1>
      <p>
        Lessons completed: {completedLessons} of {totalLessons}
      </p>
      <p>Progress: {completedLessons / totalLessons * 100}%</p>
    </section>
  );
}
```

Curly braces accept JavaScript expressions, such as variables, calculations, and function calls that return values.

## 6.4 Use `className` for styling

```jsx
export default function App() {
  return (
    <h1 className="text-3xl font-bold text-blue-700">
      AR INFOTEK
    </h1>
  );
}
```

React uses `className` because `class` is a JavaScript keyword.

---

# 7. Props: Pass Data to Components

**Props** are values passed from a parent component to a child component. They help make components reusable.

```jsx
function CourseCard({ title, duration, level }) {
  return (
    <article className="rounded-xl border border-slate-200 bg-white p-5 shadow-sm">
      <h2 className="text-xl font-bold text-slate-900">{title}</h2>
      <p className="mt-2 text-slate-600">Duration: {duration}</p>
      <p className="text-slate-600">Level: {level}</p>
    </article>
  );
}

export default function App() {
  return (
    <div className="grid gap-4 md:grid-cols-2">
      <CourseCard
        title="React Fundamentals"
        duration="5 days"
        level="Beginner"
      />
      <CourseCard
        title="Python Web Development"
        duration="5 days"
        level="Beginner"
      />
    </div>
  );
}
```

The `CourseCard` component is defined once and reused with different data.

### Important points about props

- Props are passed by the parent.
- A component reads props but should not mutate them.
- Props can be strings, numbers, arrays, objects, functions, or other React elements.
- Destructuring (`{ title, duration }`) makes props easier to read.

### Exercise

Create a `WorkshopCard` component with props for `title`, `days`, and `description`. Render three workshop cards with different values.

---

# 8. State and `useState`

**State** is data a component remembers. When state changes, React updates the UI to reflect the new value.

Import `useState` from React:

```jsx
import { useState } from 'react';

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div className="space-y-3 p-6">
      <p className="text-xl">Count: {count}</p>
      <button
        className="rounded-lg bg-blue-700 px-4 py-2 text-white hover:bg-blue-800"
        onClick={() => setCount(count + 1)}
      >
        Increase
      </button>
    </div>
  );
}
```

### Understand this line

```jsx
const [count, setCount] = useState(0);
```

- `count`: current state value.
- `setCount`: function used to request an update.
- `0`: initial value.

Do not change state directly:

```jsx
// Incorrect
count = count + 1;
```

Use the setter:

```jsx
// Correct
setCount(count + 1);
```

When the next value depends on the previous value, use the updater form:

```jsx
setCount((previousCount) => previousCount + 1);
```

### When should you use state?

Use state for information that changes and affects what the user sees, such as:

- Whether a menu is open.
- A counter value.
- Text entered in a form.
- A selected filter.
- A list of tasks.

Do not use state for every ordinary constant. Values that never change can usually be regular variables or constants.

---

# 9. Events and User Interaction

React event handlers respond to user actions such as clicks and form submissions.

```jsx
export default function WelcomeButton() {
  function handleClick() {
    alert('Welcome to AR INFOTEK!');
  }

  return (
    <button
      className="rounded-lg bg-orange-500 px-5 py-3 font-semibold text-white hover:bg-orange-600"
      onClick={handleClick}
    >
      Show Welcome
    </button>
  );
}
```

Notice:

```jsx
onClick={handleClick}
```

Pass the function itself. Do not write `onClick={handleClick()}` for a normal click handler, because that calls the function during rendering.

An inline handler is also possible:

```jsx
<button onClick={() => alert('Button clicked!')}>
  Click Me
</button>
```

Use named handler functions when the logic is more than a simple expression.

---

# 10. Conditional Rendering

Conditional rendering means displaying different UI depending on a condition.

## 10.1 Using a ternary expression

```jsx
function LoginStatus({ isLoggedIn }) {
  return (
    <p>
      {isLoggedIn ? 'Welcome back!' : 'Please sign in.'}
    </p>
  );
}
```

## 10.2 Using `&&`

```jsx
function Notice({ showNotice }) {
  return (
    <div>
      {showNotice && (
        <p className="rounded bg-green-100 p-3 text-green-800">
          Your form is ready to submit.
        </p>
      )}
    </div>
  );
}
```

The message appears only when `showNotice` is true.

## 10.3 Toggle content using state

```jsx
import { useState } from 'react';

export default function DetailsToggle() {
  const [showDetails, setShowDetails] = useState(false);

  return (
    <section className="space-y-3">
      <button
        className="rounded bg-blue-700 px-4 py-2 text-white"
        onClick={() => setShowDetails((value) => !value)}
      >
        {showDetails ? 'Hide Details' : 'Show Details'}
      </button>

      {showDetails && (
        <p>AR INFOTEK provides hands-on technical learning activities.</p>
      )}
    </section>
  );
}
```

The content changes when the button is clicked.

---

# 11. Render Arrays with `map()`

Webpages often display lists of courses, services, projects, or team members. Store repeated data in an array and use `map()` to render it.

```jsx
const courses = [
  { id: 1, title: 'React Fundamentals', duration: '5 days' },
  { id: 2, title: 'Python Web Development', duration: '5 days' },
  { id: 3, title: 'Git and GitHub', duration: '2 days' },
];

export default function CourseList() {
  return (
    <div className="grid gap-4 md:grid-cols-3">
      {courses.map((course) => (
        <article
          key={course.id}
          className="rounded-xl border border-slate-200 p-5"
        >
          <h2 className="font-bold">{course.title}</h2>
          <p className="mt-2 text-slate-600">{course.duration}</p>
        </article>
      ))}
    </div>
  );
}
```

### Why is `key` required?

React uses the `key` to identify each item when a list changes.

- Use a stable, unique identifier such as `course.id`.
- Avoid using array position as a key if items can be inserted, removed, or reordered.
- Do not generate a new random key on every render.

---

# 12. Forms and Controlled Inputs

React can store form values in state.

```jsx
import { useState } from 'react';

export default function EnquiryForm() {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [message, setMessage] = useState('');

  function handleSubmit(event) {
    event.preventDefault();

    if (!name.trim() || !email.trim()) {
      setMessage('Please enter your name and email address.');
      return;
    }

    setMessage(`Thank you, ${name}! Your form was checked in the browser.`);
  }

  return (
    <form onSubmit={handleSubmit} className="max-w-lg space-y-4">
      <div>
        <label htmlFor="name" className="mb-1 block font-medium">
          Name
        </label>
        <input
          id="name"
          value={name}
          onChange={(event) => setName(event.target.value)}
          className="w-full rounded-lg border border-slate-300 px-3 py-2"
          required
        />
      </div>

      <div>
        <label htmlFor="email" className="mb-1 block font-medium">
          Email
        </label>
        <input
          id="email"
          type="email"
          value={email}
          onChange={(event) => setEmail(event.target.value)}
          className="w-full rounded-lg border border-slate-300 px-3 py-2"
          required
        />
      </div>

      <button
        type="submit"
        className="rounded-lg bg-blue-700 px-5 py-2 font-semibold text-white hover:bg-blue-800"
      >
        Submit Enquiry
      </button>

      {message && <p role="status" aria-live="polite">{message}</p>}
    </form>
  );
}
```

### Important concepts

- `onSubmit` handles the form submission.
- `event.preventDefault()` prevents a normal browser page reload.
- `value={name}` connects the input value to React state.
- `onChange` updates the state as the user types.
- A `<label>` associated with an input improves usability and accessibility.
- `required` and `type="email"` provide useful browser-level validation.

**Important:** This example does not send data to a server. A real enquiry form needs a backend API or form service, plus server-side validation and suitable privacy/security measures. Browser-side validation alone is not a security boundary.

---

# 13. Styling with Tailwind CSS

Tailwind utilities can control typography, colors, spacing, borders, shadows, layout, and responsive behaviour.

## 13.1 Common utility patterns

```jsx
<div className="rounded-xl border border-slate-200 bg-white p-6 shadow-sm">
  <h2 className="text-2xl font-bold text-slate-900">Course Title</h2>
  <p className="mt-3 text-slate-600">Course description goes here.</p>
</div>
```

Read the classes in groups:

- `rounded-xl`: rounded corners.
- `border border-slate-200`: thin light border.
- `bg-white`: white background.
- `p-6`: padding.
- `shadow-sm`: small shadow.
- `text-2xl font-bold`: large bold heading.
- `mt-3`: margin above the paragraph.
- `text-slate-600`: muted text color.

## 13.2 Responsive design

Tailwind supports breakpoint prefixes. An unprefixed class applies by default; prefixed classes apply at that breakpoint and above.

```jsx
<div className="grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-3">
  <div className="rounded-xl bg-white p-5 shadow">Card 1</div>
  <div className="rounded-xl bg-white p-5 shadow">Card 2</div>
  <div className="rounded-xl bg-white p-5 shadow">Card 3</div>
</div>
```

This layout uses:

- One column by default.
- Two columns from the `sm` breakpoint upward.
- Three columns from the `lg` breakpoint upward.

Other useful responsive patterns:

```jsx
<div className="px-4 sm:px-6 lg:px-10">...</div>
<h1 className="text-3xl sm:text-4xl lg:text-5xl">...</h1>
<nav className="hidden md:flex">...</nav>
```

Check your page at mobile, tablet, and desktop widths.

## 13.3 Hover, focus, and transitions

```jsx
<button className="rounded-lg bg-blue-700 px-5 py-3 text-white transition hover:bg-blue-800 focus:outline-2 focus:outline-offset-2 focus:outline-blue-700">
  Explore Courses
</button>
```

- `hover:` styles the element when the pointer is over it.
- `focus:` styles it when it receives keyboard or other focus.
- `transition` animates supported style changes.

Keep visible keyboard focus indicators so the page is usable without a mouse.

## 13.4 AR INFOTEK brand colors

For this learning project, use the following brand palette:

| Purpose | Color |
|---|---|
| Primary blue | `#1e5aa8` |
| Accent orange | `#ff891c` |
| Dark navy | `#0b1324` |

You can use these exact colors with Tailwind's arbitrary color values:

```jsx
<header className="bg-[#0b1324] text-white">
  <span className="text-[#ff891c]">AR INFOTEK</span>
</header>

<button className="bg-[#1e5aa8] text-white hover:bg-[#174780]">
  View Courses
</button>
```

Arbitrary values are useful for a small project. In a larger project, consider defining reusable theme tokens using Tailwind v4's CSS-first theme configuration.

---

# 14. Mini Project — AR INFOTEK Training Landing Page

In this project, you will create a responsive landing page with:

- A navigation header.
- A hero section.
- A list of training courses.
- A short about section.
- An enquiry form.
- A footer.
- A mobile-friendly layout.

The example copy is sample training content. Replace it with current, verified company information before publishing.

## 14.1 Create the component files

Inside `src`, create a folder named `components`.

Create this structure:

```text
src/
├── components/
│   ├── Navbar.jsx
│   ├── Hero.jsx
│   ├── CourseCard.jsx
│   ├── Courses.jsx
│   ├── About.jsx
│   ├── EnquiryForm.jsx
│   └── Footer.jsx
├── App.jsx
├── index.css
└── main.jsx
```

You can create the files from VS Code's Explorer panel: right-click the folder → **New Folder** or **New File**.

## 14.2 `src/components/Navbar.jsx`

```jsx
export default function Navbar() {
  return (
    <header className="bg-[#0b1324] text-white">
      <nav className="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
        <a href="#home" className="text-xl font-extrabold tracking-wide">
          AR <span className="text-[#ff891c]">INFOTEK</span>
        </a>

        <div className="hidden items-center gap-6 text-sm md:flex">
          <a className="hover:text-[#ff891c]" href="#courses">Courses</a>
          <a className="hover:text-[#ff891c]" href="#about">About</a>
          <a className="hover:text-[#ff891c]" href="#contact">Contact</a>
        </div>

        <a
          href="#contact"
          className="rounded-lg bg-[#ff891c] px-4 py-2 text-sm font-bold text-[#0b1324] transition hover:bg-orange-300"
        >
          Enquire Now
        </a>
      </nav>
    </header>
  );
}
```

This navigation is responsive in layout, but it intentionally hides the link group on small screens. A real production site should provide a mobile menu button and an accessible open/close menu rather than leaving mobile visitors without those links.

## 14.3 `src/components/Hero.jsx`

```jsx
export default function Hero() {
  return (
    <section id="home" className="bg-[#0b1324] text-white">
      <div className="mx-auto grid max-w-7xl items-center gap-10 px-4 py-20 sm:px-6 md:grid-cols-2 lg:px-8 lg:py-28">
        <div>
          <p className="mb-4 font-semibold uppercase tracking-[0.2em] text-[#ff891c]">
            Learn • Build • Grow
          </p>

          <h1 className="max-w-2xl text-4xl font-extrabold leading-tight sm:text-5xl lg:text-6xl">
            Build practical skills for the technology industry.
          </h1>

          <p className="mt-6 max-w-xl leading-7 text-slate-300">
            Explore hands-on technical training, workshops, and guided project
            learning designed to help learners practise real development skills.
          </p>

          <div className="mt-8 flex flex-wrap gap-4">
            <a
              href="#courses"
              className="rounded-lg bg-[#ff891c] px-6 py-3 font-bold text-[#0b1324] hover:bg-orange-300"
            >
              Explore Training
            </a>
            <a
              href="#about"
              className="rounded-lg border border-slate-500 px-6 py-3 font-semibold hover:bg-white/10"
            >
              Learn About Us
            </a>
          </div>
        </div>

        <div className="rounded-3xl border border-white/10 bg-white/5 p-8 shadow-2xl">
          <p className="text-sm font-semibold uppercase tracking-widest text-[#ff891c]">
            Practical Learning
          </p>
          <h2 className="mt-3 text-3xl font-bold">Learn by building</h2>
          <ul className="mt-6 space-y-3 text-slate-200">
            <li>✓ Guided coding exercises</li>
            <li>✓ Project-based practice</li>
            <li>✓ Industry-oriented topics</li>
            <li>✓ Portfolio development</li>
          </ul>
        </div>
      </div>
    </section>
  );
}
```

## 14.4 `src/components/CourseCard.jsx`

```jsx
export default function CourseCard({ title, description, duration }) {
  return (
    <article className="flex h-full flex-col rounded-2xl border border-slate-200 bg-white p-6 shadow-sm transition hover:-translate-y-1 hover:shadow-lg">
      <p className="text-sm font-bold uppercase tracking-wider text-[#1e5aa8]">
        Training Programme
      </p>
      <h3 className="mt-3 text-xl font-bold text-slate-900">{title}</h3>
      <p className="mt-3 flex-1 leading-7 text-slate-600">{description}</p>
      <p className="mt-5 border-t border-slate-100 pt-4 text-sm font-semibold text-slate-700">
        Duration: {duration}
      </p>
    </article>
  );
}
```

This component receives `title`, `description`, and `duration` as props.

## 14.5 `src/components/Courses.jsx`

```jsx
import CourseCard from './CourseCard.jsx';

const courses = [
  {
    id: 1,
    title: 'Frontend Web Development',
    description: 'Learn component-based UI development, responsive layouts, and modern frontend workflows.',
    duration: '5 days',
  },
  {
    id: 2,
    title: 'Python Web Development',
    description: 'Practise Python web application fundamentals and build a small project.',
    duration: '5 days',
  },
  {
    id: 3,
    title: 'Git and GitHub',
    description: 'Learn version control, commits, branches, merging, and collaborative workflows.',
    duration: '2 days',
  },
];

export default function Courses() {
  return (
    <section id="courses" className="bg-slate-50 py-20">
      <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div className="mx-auto max-w-2xl text-center">
          <p className="font-bold uppercase tracking-widest text-[#1e5aa8]">
            What You Can Learn
          </p>
          <h2 className="mt-3 text-3xl font-extrabold text-slate-900 sm:text-4xl">
            Training built around practice
          </h2>
          <p className="mt-4 leading-7 text-slate-600">
            Sample programmes for learning and demonstration. Update the course
            names and durations to match the actual offering.
          </p>
        </div>

        <div className="mt-10 grid gap-6 md:grid-cols-2 lg:grid-cols-3">
          {courses.map((course) => (
            <CourseCard
              key={course.id}
              title={course.title}
              description={course.description}
              duration={course.duration}
            />
          ))}
        </div>
      </div>
    </section>
  );
}
```

## 14.6 `src/components/About.jsx`

```jsx
export default function About() {
  return (
    <section id="about" className="bg-white py-20">
      <div className="mx-auto grid max-w-7xl gap-10 px-4 sm:px-6 md:grid-cols-2 lg:px-8">
        <div>
          <p className="font-bold uppercase tracking-widest text-[#1e5aa8]">
            About AR INFOTEK
          </p>
          <h2 className="mt-3 text-3xl font-extrabold text-slate-900">
            Learn technology through hands-on practice.
          </h2>
        </div>

        <div className="leading-8 text-slate-600">
          <p>
            AR INFOTEK is presented here as a sample training-company website.
            Use this section to explain the organisation's verified services,
            teaching approach, and project experience.
          </p>
          <p className="mt-4">
            Replace this demonstration paragraph with approved company content
            before deploying the page publicly.
          </p>
        </div>
      </div>
    </section>
  );
}
```

## 14.7 `src/components/EnquiryForm.jsx`

```jsx
import { useState } from 'react';

export default function EnquiryForm() {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [status, setStatus] = useState('');

  function handleSubmit(event) {
    event.preventDefault();

    if (!name.trim() || !email.trim()) {
      setStatus('Please complete both fields.');
      return;
    }

    setStatus(`Thank you, ${name.trim()}. This demo form has validated your input.`);
    setName('');
    setEmail('');
  }

  return (
    <section id="contact" className="bg-slate-50 py-20">
      <div className="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8">
        <div className="text-center">
          <p className="font-bold uppercase tracking-widest text-[#1e5aa8]">
            Get in Touch
          </p>
          <h2 className="mt-3 text-3xl font-extrabold text-slate-900">
            Enquire about a programme
          </h2>
          <p className="mt-4 text-slate-600">
            This demonstration form does not send data to a server.
          </p>
        </div>

        <form onSubmit={handleSubmit} className="mt-8 space-y-5 rounded-2xl border border-slate-200 bg-white p-6 shadow-sm sm:p-8">
          <div>
            <label htmlFor="enquiry-name" className="mb-2 block font-semibold text-slate-800">
              Your name
            </label>
            <input
              id="enquiry-name"
              value={name}
              onChange={(event) => setName(event.target.value)}
              autoComplete="name"
              required
              className="w-full rounded-lg border border-slate-300 px-4 py-3 outline-none focus:border-[#1e5aa8] focus:ring-2 focus:ring-blue-100"
              placeholder="Enter your name"
            />
          </div>

          <div>
            <label htmlFor="enquiry-email" className="mb-2 block font-semibold text-slate-800">
              Email address
            </label>
            <input
              id="enquiry-email"
              type="email"
              value={email}
              onChange={(event) => setEmail(event.target.value)}
              autoComplete="email"
              required
              className="w-full rounded-lg border border-slate-300 px-4 py-3 outline-none focus:border-[#1e5aa8] focus:ring-2 focus:ring-blue-100"
              placeholder="you@example.com"
            />
          </div>

          <button
            type="submit"
            className="w-full rounded-lg bg-[#1e5aa8] px-5 py-3 font-bold text-white transition hover:bg-blue-800 focus:outline-2 focus:outline-offset-2 focus:outline-[#1e5aa8]"
          >
            Submit Enquiry
          </button>

          {status && (
            <p role="status" aria-live="polite" className="rounded-lg bg-blue-50 p-3 text-sm text-blue-900">
              {status}
            </p>
          )}
        </form>
      </div>
    </section>
  );
}
```

## 14.8 `src/components/Footer.jsx`

```jsx
export default function Footer() {
  return (
    <footer className="bg-[#0b1324] px-4 py-8 text-center text-sm text-slate-300">
      <p>
        © {new Date().getFullYear()} AR INFOTEK. Replace this sample footer
        with the organisation's approved details.
      </p>
    </footer>
  );
}
```

## 14.9 `src/App.jsx`

```jsx
import Navbar from './components/Navbar.jsx';
import Hero from './components/Hero.jsx';
import Courses from './components/Courses.jsx';
import About from './components/About.jsx';
import EnquiryForm from './components/EnquiryForm.jsx';
import Footer from './components/Footer.jsx';

export default function App() {
  return (
    <>
      <Navbar />
      <main>
        <Hero />
        <Courses />
        <About />
        <EnquiryForm />
      </main>
      <Footer />
    </>
  );
}
```

## 14.10 Check `src/index.css`

```css
@import "tailwindcss";

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  min-width: 320px;
  font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont,
    "Segoe UI", sans-serif;
}
```

## 14.11 Run the project

In the terminal, from the project root:

```powershell
npm run dev
```

Open the local URL shown by Vite. Click the navigation links, inspect the course cards, and submit the demo enquiry form.

### What you practised

- Components: `Navbar`, `Hero`, `Courses`, `About`, `EnquiryForm`, `Footer`.
- Props: `CourseCard` receives course information.
- Arrays and `map()`: `Courses` renders each course.
- State: `EnquiryForm` stores input values and status.
- Events: button clicks and form submission.
- Tailwind CSS: spacing, color, typography, borders, shadows, and responsive grids.
- Semantic HTML: `header`, `nav`, `main`, `section`, `article`, `form`, and `footer`.

---

# 15. React Hooks: A Beginner Introduction

A **Hook** is a React function that lets a component use React features. Hooks must be called at the top level of a function component or custom Hook—not inside loops, conditions, or nested functions.

## 15.1 `useState`

Use it to remember a value that can change and affects the UI.

```jsx
const [isOpen, setIsOpen] = useState(false);
```

## 15.2 `useEffect`

`useEffect` is used to synchronise a component with an external system, such as a browser API, a timer, or a network connection.

Example: update the browser tab title when a counter changes.

```jsx
import { useEffect, useState } from 'react';

export default function PageTitleCounter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    document.title = `Count: ${count}`;
  }, [count]);

  return (
    <button
      className="rounded bg-blue-700 px-4 py-2 text-white"
      onClick={() => setCount((current) => current + 1)}
    >
      Count: {count}
    </button>
  );
}
```

The dependency array `[count]` means the effect re-runs when `count` changes. React runs an effect after rendering.

Do not use `useEffect` for every calculation or to duplicate data that can be calculated directly during rendering. Learn `useState` and component rendering first.

---

# 16. How React Updates the Page

A simplified cycle:

1. A component renders using its current props and state.
2. React calculates what the UI should look like.
3. React updates the necessary parts of the DOM.
4. When state changes, React renders again.

For example, when `setCount` updates a counter, React runs the component again with the new state and updates the displayed count.

**Important:** Do not manually change DOM elements with `document.querySelector()` to update React-managed UI in normal component code. Prefer state and JSX so React remains responsible for rendering.

---

# 17. Connect React to a Backend Later

React can send HTTP requests to a backend API, but a backend is not created automatically by Vite.

For example, a frontend might request course data from an API:

```jsx
const response = await fetch('/api/courses');

if (!response.ok) {
  throw new Error('Unable to load courses');
}

const courses = await response.json();
```

This snippet only illustrates the request. It will work only when a backend or development proxy provides `/api/courses`. In a real application, also handle loading states, errors, authentication where appropriate, and server-side validation.

For AR INFOTEK, a future architecture might be:

```text
Browser
  |
  | React + Tailwind CSS
  | built and served with Vite
  v
Backend API (for example, Node.js + Express)
  |
  v
Database (for example, PostgreSQL)
```

Never put database passwords, secret API keys, or other private credentials in frontend source code. Frontend code is delivered to the user's browser and can be inspected.

---

# 18. Accessibility and Good Frontend Practices

Follow these habits from the beginning:

1. Use semantic elements such as `header`, `nav`, `main`, `section`, `article`, and `footer`.
2. Give every form input a meaningful label.
3. Use buttons for actions and links for navigation.
4. Make sure controls can be used with a keyboard.
5. Keep focus indicators visible.
6. Use readable font sizes and sufficient color contrast.
7. Add meaningful `alt` text to informative images; use empty alt text for purely decorative images.
8. Give repeated list items stable keys.
9. Keep components small and focused.
10. Use descriptive names such as `CourseCard`, `handleSubmit`, and `courses`.
11. Do not store secrets in React source code.
12. Validate important data on the backend, not only in the browser.
13. Test the layout at different screen sizes.
14. Replace sample content and links before deployment.
15. Avoid copying a Tailwind v3 setup into a Tailwind v4 project.

---

# 19. Common Errors and Troubleshooting

## Error 1: `node` or `npm` is not recognized

**Possible causes:** Node.js is not installed, or the terminal has not refreshed its PATH.

**Try:**
1. Install a supported Node.js LTS version.
2. Close and reopen VS Code.
3. Run `node -v` and `npm -v` again.

## Error 2: `npm run dev` says the script is missing

**Possible cause:** You are in the wrong folder or `package.json` does not have a `dev` script.

**Try:**
1. Run `pwd` in a compatible terminal or check the terminal path.
2. Make sure you are inside the project folder.
3. Open `package.json` and check the `scripts` section.
4. Run `npm install` if dependencies have not been installed.

## Error 3: Blank page in the browser

**Try:**
1. Check the browser developer console (`F12` → Console).
2. Check the terminal for compile errors.
3. Confirm `src/main.jsx` imports `App.jsx`.
4. Confirm the `index.html` file contains the expected root element, usually `<div id="root"></div>`.
5. Check JSX for missing closing tags, brackets, or quotes.

## Error 4: Tailwind classes have no effect

**Try:**
1. Confirm `tailwindcss` and `@tailwindcss/vite` are installed.
2. Confirm `tailwindcss()` is included in `vite.config.js`.
3. Confirm `src/index.css` contains `@import "tailwindcss";`.
4. Confirm `main.jsx` imports `./index.css`.
5. Restart the dev server after changing configuration.
6. Confirm you are following the Tailwind v4 setup, not mixing it with v3 instructions.

## Error 5: `Failed to resolve import`

**Possible cause:** A file path or filename does not match.

**Try:**
- Check spelling and capitalisation.
- Confirm the file exists.
- Confirm relative imports start with `./` or `../` as appropriate.
- For example: `import Hero from './components/Hero.jsx';`

## Error 6: Changes are not visible

**Try:**
- Save the file.
- Check that the terminal running Vite is still active.
- Read any terminal errors.
- Refresh the browser if necessary.
- If the server stopped, run `npm run dev` again.

## Error 7: Tailwind/Vite dependency conflict

Dependency compatibility can change as new major versions are released. Read the npm error and check the official Tailwind and Vite documentation. Install versions whose peer dependency ranges are compatible. Avoid forcing installation as the first solution.

---

# 20. Build and Deployment Basics

## 20.1 Create a production build

```powershell
npm run build
```

Vite creates a `dist/` directory containing the production files.

## 20.2 Preview the build locally

```powershell
npm run preview
```

Open the local URL shown in the terminal and test the built site.

## 20.3 Deploy the frontend

A Vite-built frontend can be hosted on a static web hosting service. The exact deployment settings depend on the provider.

General process:

1. Build the project successfully.
2. Push the project source to a Git repository.
3. Configure the hosting provider to install dependencies and run the build.
4. Set the output directory to `dist`.
5. Add any required environment variables carefully.
6. Test the deployed page on desktop and mobile.

If the frontend calls a separate backend, configure the correct API address and the backend's CORS settings where needed. Do not expect a frontend static host to run your Node.js/Express server unless the platform separately supports that backend.

---

# 21. Practice Exercises

Complete these in order.

## Beginner

1. Change the hero heading and paragraph.
2. Change the primary button text.
3. Change the background and text colors using Tailwind.
4. Add one more course object to the `courses` array.
5. Add a new prop called `mode` to `CourseCard`.
6. Change the number of grid columns at the `lg` breakpoint.

## Intermediate

7. Create a `WorkshopCard` component with title, duration, and description props.
8. Add a section that displays three services.
9. Add a button that shows and hides an extra paragraph using `useState`.
10. Add a select box to the enquiry form for a preferred training programme.
11. Show a success message after form validation.
12. Create a simple mobile navigation menu controlled by state. Ensure the menu button has an accessible name and an `aria-expanded` value.

## Advanced beginner

13. Add a course filter that displays only courses matching a selected category.
14. Move the course data into a separate `src/data/courses.js` file and export it.
15. Add loading and error UI states for a sample API request.
16. Make the page's headings and spacing responsive.
17. Run `npm run build` and fix any errors.

---

# 22. Quick Reference

| Task | Example |
|---|---|
| Define a component | `function Header() { return <header />; }` |
| Export a component | `export default Header;` |
| Import a component | `import Header from './components/Header.jsx';` |
| Use a component | `<Header />` |
| Pass a prop | `<CourseCard title="React" />` |
| Read a prop | `function CourseCard({ title }) { ... }` |
| Create state | `const [open, setOpen] = useState(false);` |
| Handle a click | `onClick={handleClick}` |
| Render a list | `{items.map((item) => <li key={item.id}>{item.name}</li>)}` |
| Conditional UI | `{isOpen && <p>Details</p>}` |
| Apply Tailwind | `className="rounded-lg bg-blue-700 p-4 text-white"` |
| Start Vite | `npm run dev` |
| Build for production | `npm run build` |
| Preview the build | `npm run preview` |

---

# 23. Recommended Learning Sequence

| Stage | Topic | Practice outcome |
|---|---|---|
| 1 | React, Vite, Tailwind overview | Explain each tool's purpose |
| 2 | Project setup | Run the starter project locally |
| 3 | JSX and components | Build a simple page from components |
| 4 | Props | Reuse cards with different data |
| 5 | State and events | Build an interactive counter and toggle |
| 6 | Arrays and keys | Render course cards from data |
| 7 | Forms | Validate a simple enquiry form |
| 8 | Tailwind utilities | Style typography, colors, and spacing |
| 9 | Responsive design | Make a layout work on mobile and desktop |
| 10 | Mini project | Complete the AR INFOTEK landing page |
| 11 | Production build | Generate and preview `dist/` |
| 12 | Backend integration | Understand how a frontend calls an API |

---

# 24. Official References

Use official documentation when a command or API changes.

- React — Learn React: https://react.dev/learn
- React — Quick Start: https://react.dev/learn
- Vite — Getting Started: https://vite.dev/guide/
- Tailwind CSS — Install with Vite: https://tailwindcss.com/docs/installation/using-vite
- Tailwind CSS — Documentation: https://tailwindcss.com/docs
- Node.js — Official website: https://nodejs.org/

---

# Final Checklist

Before marking this lesson complete, confirm that you can:

- [ ] Explain React, Vite, and Tailwind CSS.
- [ ] Create and start a Vite React project.
- [ ] Explain `App.jsx`, `main.jsx`, and `index.css`.
- [ ] Write JSX using `className`.
- [ ] Create and reuse components.
- [ ] Pass props to a child component.
- [ ] Use `useState` to update a UI.
- [ ] Handle button clicks and form submission.
- [ ] Render arrays with `map()` and stable keys.
- [ ] Use Tailwind utility classes and responsive breakpoints.
- [ ] Build a responsive landing page.
- [ ] Run `npm run build`.
- [ ] Explain why a form needs a backend to submit real data securely.

**End of Documentation — AR INFOTEK React Frontend Fundamentals**
