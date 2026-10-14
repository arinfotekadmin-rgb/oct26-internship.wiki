# Tailwind CSS 

## 1. Learning Objectives

By the end of this guide, you should be able to:

- Explain what Tailwind CSS is and how it differs from writing ordinary CSS.
- Add Tailwind CSS to a plain HTML file without npm or Vite.
- Use utility classes for spacing, colours, typography, borders, shadows, and layout.
- Style links and buttons with hover and focus states.
- Create responsive layouts for mobile and desktop screens.
- Build a simple profile webpage for Anandraj, CEO & Founder of AR INFOTEK.
- Troubleshoot common problems.

---

## 2. What Is Tailwind CSS?

Tailwind CSS is a **utility-first CSS framework**. It provides small classes that each apply a particular style. You combine these classes directly in your HTML.

### Using ordinary CSS

HTML:

```html
<div class="profile-card">
    <h1>Anandraj</h1>
    <p>CEO &amp; Founder, AR INFOTEK</p>
</div>
```

CSS:

```css
.profile-card {
    max-width: 600px;
    margin: 40px auto;
    padding: 24px;
    background-color: white;
    border-radius: 12px;
    box-shadow: 0 4px 12px rgb(0 0 0 / 10%);
}

.profile-card h1 {
    font-size: 32px;
    font-weight: bold;
}
```

### Using Tailwind CSS

```html
<div class="mx-auto mt-10 max-w-xl rounded-xl bg-white p-6 shadow-lg">
    <h1 class="text-3xl font-bold">Anandraj</h1>
    <p class="mt-2 text-slate-600">CEO &amp; Founder, AR INFOTEK</p>
</div>
```

With Tailwind, you combine utility classes in the `class` attribute. Tailwind provides the CSS rules for those utilities.

**Remember:** HTML provides structure and content. CSS controls appearance. Tailwind CSS is a framework that helps you apply CSS styles through utility classes.

---

## 3. Set Up Your First Tailwind Project

### Step 1: Create a folder

1. Open File Explorer.
2. Create a folder named `tailwind-learning`.
3. Open VS Code.
4. Select **File → Open Folder** and open `tailwind-learning`.
5. Create a file named `index.html`.

Your folder should look like this:

```text
tailwind-learning/
└── index.html
```

### Step 2: Add the basic HTML structure

Enter the following code in `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Learning Tailwind CSS</title>
</head>
<body>

    <h1>Hello, Tailwind CSS!</h1>

</body>
</html>
```

Save the file and open it in your browser. You should see the heading.

### Step 3: Load Tailwind CSS in the browser

Inside the `<head>` element, add this script:

```html
<script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
```

Your complete HTML file should now look like this:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Learning Tailwind CSS</title>

    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
</head>
<body>

    <h1>Hello, Tailwind CSS!</h1>

</body>
</html>
```

Save the file and refresh your browser.

### What does the script do?

```html
<script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
```

- `<script>` loads and runs JavaScript in the page.
- `src` specifies the location of the JavaScript file.
- The URL points to Tailwind CSS's browser-based package.
- That browser package detects Tailwind utility classes and generates the CSS needed for the page.

A browser does not automatically understand classes such as `p-6` or `text-blue-700`. The Tailwind browser package supplies the styles for those classes.

**Internet requirement:** The script is downloaded from an online service. If the computer is offline or the script cannot load, Tailwind styling will not be generated.

### Step 4: Test your first utility classes

Change the `<h1>` to:

```html
<h1 class="text-3xl font-bold text-blue-700">
    Hello, Tailwind CSS!
</h1>
```

Save and refresh the page.

You should see a larger, bold, blue heading.

- `text-3xl` sets a large font size.
- `font-bold` makes the text bold.
- `text-blue-700` sets the text colour to a shade of blue.

You have now used Tailwind CSS without npm or Vite.

---

## 4. Understand the `class` Attribute

In HTML, the `class` attribute assigns one or more class names to an element.

```html
<p class="text-lg font-bold text-orange-600">
    Welcome to AR INFOTEK
</p>
```

This element has three classes:

1. `text-lg`
2. `font-bold`
3. `text-orange-600`

Each class applies a different style. Separate multiple classes with spaces.

Compare the following:

```html
<p class="text-lg">Large text</p>
<p class="font-bold">Bold text</p>
<p class="text-orange-600">Orange text</p>
<p class="text-lg font-bold text-orange-600">
    Large, bold, orange text
</p>
```

### Practice

1. Remove `font-bold`. Observe the result.
2. Change `text-orange-600` to `text-green-700`.
3. Add `italic`.
4. Save and refresh the browser after each change.

---

## 5. Spacing: Padding and Margin

Spacing is one of the most frequently used parts of Tailwind CSS.

### Padding

Padding creates space **inside** an element, between its content and its border.

```html
<div class="bg-blue-100 p-6">
    This box has padding.
</div>
```

- `bg-blue-100` gives the box a light blue background.
- `p-6` adds padding on all four sides.

Common padding classes:

| Class | Purpose |
|---|---|
| `p-2` | Padding on all sides |
| `p-4` | More padding on all sides |
| `p-6` | Larger padding on all sides |
| `px-4` | Padding on the left and right |
| `py-4` | Padding on the top and bottom |
| `pt-4` | Padding on the top |
| `pb-4` | Padding on the bottom |

### Margin

Margin creates space **outside** an element.

```html
<p class="mt-4">This paragraph has top margin.</p>
```

Common margin classes:

| Class | Purpose |
|---|---|
| `m-4` | Margin on all sides |
| `mx-auto` | Automatic left and right margins |
| `mx-4` | Margin on the left and right |
| `my-4` | Margin on the top and bottom |
| `mt-4` | Margin on the top |
| `mb-4` | Margin on the bottom |

The number is taken from Tailwind's spacing scale. It does not mean that `p-4` is four pixels.

### Practice

Add the following to the body:

```html
<div class="bg-orange-100 p-2">Small padding</div>
<div class="mt-4 bg-orange-100 p-6">Larger padding and top margin</div>
```

Observe the difference between padding and margin.

---

## 6. Colours and Backgrounds

Tailwind has colour families such as `slate`, `gray`, `red`, `orange`, `green`, and `blue`.

Examples:

```html
<p class="text-blue-700">Blue text</p>
<p class="text-orange-600">Orange text</p>
<p class="text-green-700">Green text</p>

<div class="bg-slate-900 p-4 text-white">
    Dark background with white text
</div>

<div class="mt-4 bg-orange-100 p-4 text-orange-900">
    Light orange background
</div>
```

### Understand the class names

- `text-blue-700`: sets the text colour.
- `bg-slate-900`: sets the background colour.
- `text-white`: sets the text colour to white.
- `bg-orange-100`: sets a light orange background.

Colour shade numbers indicate different shades in the palette. A lower number is often lighter and a higher number is often darker, although the exact palette should be checked in the documentation.

### Practice

Create three boxes using `bg-blue-100`, `bg-orange-100`, and `bg-green-100`. Give each box `p-4` and `mt-4`.

---

## 7. Typography: Text Size, Weight and Alignment

### Text size

```html
<p class="text-sm">Small text</p>
<p class="text-base">Base text</p>
<p class="text-lg">Large text</p>
<p class="text-2xl">Extra-large text</p>
<p class="text-4xl">Very large text</p>
```

Common size classes include `text-xs`, `text-sm`, `text-base`, `text-lg`, `text-xl`, `text-2xl`, `text-3xl`, and `text-4xl`.

### Font weight

```html
<p class="font-normal">Normal weight</p>
<p class="font-medium">Medium weight</p>
<p class="font-semibold">Semibold weight</p>
<p class="font-bold">Bold weight</p>
```

### Text alignment

```html
<p class="text-left">Left-aligned text</p>
<p class="text-center">Centred text</p>
<p class="text-right">Right-aligned text</p>
```

### Other useful typography utilities

| Class | Purpose |
|---|---|
| `uppercase` | Displays text in uppercase |
| `capitalize` | Capitalises the first letter of each word |
| `italic` | Uses italic text |
| `leading-7` | Sets line height |
| `tracking-wide` | Increases letter spacing |
| `underline` | Underlines text |

### Practice

Create a heading with `text-3xl font-bold text-center`, and a paragraph with `mt-4 leading-7 text-slate-600`.

---

## 8. Width, Rounded Corners, Borders and Shadows

These utilities help create cards and panels.

```html
<div class="mx-auto max-w-md rounded-xl border border-slate-200 bg-white p-6 shadow-lg">
    <h2 class="text-xl font-bold">Student Profile</h2>
    <p class="mt-2 text-slate-600">Learning HTML and Tailwind CSS.</p>
</div>
```

Explanation:

- `mx-auto`: uses automatic horizontal margins to centre a constrained block.
- `max-w-md`: limits the maximum width.
- `rounded-xl`: rounds the corners.
- `border`: adds a border.
- `border-slate-200`: sets the border colour.
- `bg-white`: makes the background white.
- `p-6`: adds padding.
- `shadow-lg`: adds a larger shadow.
- `text-xl`: sets the heading size.
- `font-bold`: makes the heading bold.
- `mt-2`: adds top margin.
- `text-slate-600`: sets a muted text colour.

### Common width and appearance classes

| Class | Purpose |
|---|---|
| `w-full` | Uses the full available width |
| `max-w-sm` | Sets a small maximum width |
| `max-w-md` | Sets a medium maximum width |
| `max-w-xl` | Sets a larger maximum width |
| `rounded-md` | Medium rounded corners |
| `rounded-lg` | Large rounded corners |
| `rounded-2xl` | Extra-large rounded corners |
| `rounded-full` | Fully rounded shape |
| `border` | Adds a border |
| `shadow-sm` | Small shadow |
| `shadow-md` | Medium shadow |
| `shadow-lg` | Large shadow |

### Practice

Change `max-w-md` to `max-w-xl`. Then change `rounded-xl` to `rounded-full` and observe why `rounded-full` is not usually suitable for a large rectangular card.

---

## 9. Layout with Flexbox

Flexbox arranges items in a row or column.

```html
<div class="flex items-center justify-between gap-4 bg-slate-900 p-4 text-white">
    <span class="font-bold">AR INFOTEK</span>
    <span class="text-sm">Web Development Training</span>
</div>
```

Explanation:

- `flex`: creates a flex container.
- `items-center`: aligns items along the cross axis.
- `justify-between`: places available space between items.
- `gap-4`: adds space between items.
- `bg-slate-900`: sets a dark background.
- `p-4`: adds padding.
- `text-white`: makes text white.

To arrange the items vertically, use `flex flex-col`.

```html
<div class="flex flex-col gap-2 bg-slate-100 p-4">
    <div class="bg-white p-3">First item</div>
    <div class="bg-white p-3">Second item</div>
</div>
```

### Practice

Create a simple header with the company name on the left and a label on the right. Use `flex`, `items-center`, `justify-between`, and `gap-4`.

---

## 10. Layout with Grid

Grid is useful when you need rows and columns.

```html
<div class="grid grid-cols-1 gap-4 md:grid-cols-2">
    <div class="rounded-lg bg-white p-4 shadow">HTML</div>
    <div class="rounded-lg bg-white p-4 shadow">CSS</div>
    <div class="rounded-lg bg-white p-4 shadow">Tailwind CSS</div>
    <div class="rounded-lg bg-white p-4 shadow">JavaScript</div>
</div>
```

Explanation:

- `grid`: creates a grid container.
- `grid-cols-1`: creates one column by default.
- `gap-4`: adds space between grid items.
- `md:grid-cols-2`: switches to two columns at the medium breakpoint and above.

### Practice

Change `md:grid-cols-2` to `md:grid-cols-3`. Resize the browser and observe the layout.

---

## 11. Hover, Focus and Button Styling

Tailwind uses state prefixes to apply utilities in particular situations.

```html
<a
    href="https://arinfotek.co.in/"
    class="inline-block rounded-lg bg-blue-700 px-5 py-3 font-semibold text-white hover:bg-blue-800 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-700"
>
    Visit AR INFOTEK
</a>
```

Explanation:

- `inline-block`: allows the link to behave as an inline element while accepting padding and other box properties.
- `rounded-lg`: rounds the corners.
- `bg-blue-700`: sets the default background.
- `px-5`: adds horizontal padding.
- `py-3`: adds vertical padding.
- `font-semibold`: makes the text semibold.
- `text-white`: makes the text white.
- `hover:bg-blue-800`: changes the background on pointer hover.
- `focus-visible:outline-2`: adds a visible focus outline when appropriate, such as during keyboard navigation.
- `focus-visible:outline-offset-2`: adds space between the element and its outline.
- `focus-visible:outline-blue-700`: sets the outline colour.

Other useful state utilities:

- `active:scale-95`: slightly scales an element while it is active.
- `disabled:opacity-50`: lowers opacity on a disabled control.
- `disabled:cursor-not-allowed`: changes the cursor for a disabled control.

Do not use hover as the only way to communicate important information. Make sure keyboard focus is visible.

---

## 12. Responsive Design

Responsive design means the page adjusts to different screen sizes.

Tailwind uses a mobile-first approach: unprefixed classes apply by default, while responsive prefixes apply at their breakpoint and above.

```html
<h1 class="text-2xl md:text-4xl">
    Responsive Heading
</h1>
```

- `text-2xl`: applies by default.
- `md:text-4xl`: applies at the medium breakpoint and above.

Common default breakpoints:

| Prefix | Common default breakpoint |
|---|---:|
| `sm:` | 640px and above |
| `md:` | 768px and above |
| `lg:` | 1024px and above |
| `xl:` | 1280px and above |
| `2xl:` | 1536px and above |

Example responsive grid:

```html
<div class="grid grid-cols-1 gap-4 md:grid-cols-2 lg:grid-cols-3">
    <div class="bg-white p-4 shadow">Card One</div>
    <div class="bg-white p-4 shadow">Card Two</div>
    <div class="bg-white p-4 shadow">Card Three</div>
</div>
```

The grid has one column by default, two columns at `md` and above, and three columns at `lg` and above.

**Practice:** Test your webpage at a narrow browser width and a wider width. Responsive utilities only work when the class is spelled correctly and the Tailwind browser script has loaded.

---

## 13. Build a Profile Webpage for Anandraj

Now combine the concepts you have learned.

Replace the contents of `index.html` with the complete example below. This page uses HTML structure and Tailwind utility classes. The profile description is sample copy; replace it with verified details before publishing.

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Anandraj | AR INFOTEK</title>

    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
</head>

<body class="min-h-screen bg-slate-100 text-slate-900">

    <header class="bg-slate-900 px-6 py-5 text-white">
        <div class="mx-auto flex max-w-4xl items-center justify-between gap-4">
            <h1 class="text-xl font-bold">AR INFOTEK</h1>
            <span class="text-sm text-slate-300">Technology Training</span>
        </div>
    </header>

    <main class="px-4 py-10 md:py-16">

        <section class="mx-auto max-w-2xl overflow-hidden rounded-2xl bg-white shadow-lg">

            <div class="bg-blue-700 px-6 py-8 text-white md:px-10">
                <p class="text-sm font-semibold uppercase tracking-widest text-orange-300">
                    CEO &amp; Founder
                </p>

                <h2 class="mt-3 text-3xl font-bold md:text-4xl">
                    Anandraj
                </h2>

                <p class="mt-2 text-blue-100">
                    AR INFOTEK
                </p>
            </div>

            <div class="p-6 md:p-10">
                <h3 class="text-xl font-semibold">Profile</h3>

                <p class="mt-3 leading-7 text-slate-600">
                    Building practical learning experiences in technology
                    and software development.
                </p>

                <h3 class="mt-8 text-xl font-semibold">Areas of Learning</h3>

                <div class="mt-4 grid grid-cols-1 gap-3 sm:grid-cols-3">
                    <div class="rounded-lg border border-slate-200 p-4 text-center font-medium">
                        HTML
                    </div>

                    <div class="rounded-lg border border-slate-200 p-4 text-center font-medium">
                        CSS
                    </div>

                    <div class="rounded-lg border border-slate-200 p-4 text-center font-medium">
                        Tailwind CSS
                    </div>
                </div>

                <a
                    href="https://arinfotek.co.in/"
                    class="mt-8 inline-block rounded-lg bg-orange-500 px-5 py-3 font-semibold text-white hover:bg-orange-600 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-orange-600"
                >
                    Visit Website
                </a>
            </div>

        </section>

    </main>

    <footer class="px-4 py-6 text-center text-sm text-slate-500">
        &copy; 2026 AR INFOTEK. All rights reserved.
    </footer>

</body>
</html>
```

### Important classes used in the project

| Class | Explanation |
|---|---|
| `min-h-screen` | Makes the body's minimum height at least the viewport height |
| `mx-auto max-w-4xl` | Centres the constrained header content |
| `flex items-center justify-between` | Places header items in a row and separates them |
| `overflow-hidden` | Clips content that extends beyond the rounded card edges |
| `bg-blue-700` | Gives the profile header a blue background |
| `text-blue-100` | Applies a light blue text colour |
| `md:px-10` | Increases horizontal padding at the medium breakpoint and above |
| `sm:grid-cols-3` | Uses three grid columns at the small breakpoint and above |
| `text-center` | Centres text |
| `border border-slate-200` | Adds a subtle border |
| `bg-orange-500` | Applies an orange background to the link |
| `hover:bg-orange-600` | Darkens the link background on hover |

### Try these changes

1. Change the profile header from `bg-blue-700` to `bg-slate-900`.
2. Change the button from `bg-orange-500` to `bg-blue-700`, and update its hover colour.
3. Change the card's `rounded-2xl` to `rounded-lg`.
4. Change the heading from `text-3xl` to `text-4xl`.
5. Add a fourth learning card and observe the grid on narrow and wide screens.
6. Use the `Tab` key to test keyboard focus on the website link.

---

## 14. Common Problems

### Problem 1: Tailwind classes have no effect

Check that:

1. The script URL is exactly:

   ```html
   <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
   ```

2. The computer is connected to the internet.
3. The script has not been blocked by a network, browser extension, or security setting.
4. You saved the HTML file and refreshed the browser.
5. The class names are spelled correctly.

### Problem 2: The page works on one computer but not another

The browser CDN needs to be downloaded. A computer without internet access may show unstyled HTML. A school or college network may also block the CDN.

### Problem 3: I want to use this for a real website

The browser CDN is intended for learning and experimentation, not production. Later, when you are ready to build a production site, use a proper Tailwind build setup such as the Tailwind CLI or a supported framework integration. Those workflows generate a CSS file ahead of time.

### Problem 4: Can I write my own CSS too?

Yes. You can create a separate `style.css` file and link it normally:

```html
<link rel="stylesheet" href="style.css">
```

Tailwind utility classes and your own CSS can be used on the same page. If both style the same property, the result depends on the generated CSS rules and cascade. Avoid conflicting utilities while learning.

---

## 15. Beginner Practice Exercises

Complete these exercises in order.

### Exercise 1 — Heading

Create a heading that is large, bold, centred and blue.

Suggested classes: `text-3xl`, `font-bold`, `text-center`, `text-blue-700`.

### Exercise 2 — Information card

Create a white card with padding, rounded corners and a shadow.

Suggested classes: `max-w-md`, `mx-auto`, `bg-white`, `p-6`, `rounded-xl`, `shadow-lg`.

### Exercise 3 — Company header

Create a dark header containing the company name on the left and a short label on the right.

Suggested classes: `flex`, `items-center`, `justify-between`, `bg-slate-900`, `text-white`, `p-4`.

### Exercise 4 — Button

Create a link styled like a button. Make its background change when the pointer hovers over it, and include a visible keyboard focus outline.

Suggested classes: `inline-block`, `rounded-lg`, `px-5`, `py-3`, `hover:bg-blue-800`, `focus-visible:outline-2`.

### Exercise 5 — Responsive cards

Create three cards. Show one column by default and three columns on larger screens.

Suggested classes: `grid`, `grid-cols-1`, `lg:grid-cols-3`, `gap-4`.

### Exercise 6 — Final mini-project

Build a responsive student profile page containing:

- A company or course header.
- A student's name and role.
- A short introduction.
- Three skill cards.
- A button or link.
- A footer.

Use at least ten different Tailwind utilities and test the page on a narrow and a wide screen.

---

## 16. Quick Reference

| Requirement | Example |
|---|---|
| Light background | `bg-slate-100` |
| White card | `bg-white` |
| Dark text | `text-slate-900` |
| Blue text | `text-blue-700` |
| Padding | `p-6` |
| Horizontal padding | `px-4` |
| Vertical padding | `py-4` |
| Top margin | `mt-4` |
| Centre a constrained block | `mx-auto max-w-xl` |
| Large heading | `text-3xl font-bold` |
| Muted paragraph | `text-slate-600` |
| Rounded card | `rounded-xl` |
| Border | `border border-slate-200` |
| Shadow | `shadow-lg` |
| Flex row | `flex items-center gap-4` |
| Two-column responsive grid | `grid grid-cols-1 md:grid-cols-2` |
| Hover background | `hover:bg-blue-800` |
| Keyboard focus outline | `focus-visible:outline-2` |
| Responsive padding | `p-4 md:p-8` |

---

## 17. Official Documentation

For current utilities and details, refer to the official Tailwind CSS documentation:

- Tailwind CSS documentation: https://tailwindcss.com/docs
- Tailwind CSS browser setup: https://tailwindcss.com/docs/installation/play-cdn

The browser CDN is convenient for learning. It should not be treated as the recommended production installation method.

---

## 18. Final Checklist

- [ ] I can explain what Tailwind CSS is.
- [ ] I can use Tailwind without npm or Vite.
- [ ] I understand why the browser script is needed.
- [ ] I can use spacing, colour and typography utilities.
- [ ] I can style cards, borders, shadows and links.
- [ ] I can use Flexbox and Grid utilities.
- [ ] I can apply hover and keyboard focus states.
- [ ] I can create a mobile-first responsive layout.
- [ ] I can build and customise the Anandraj profile webpage.
- [ ] I understand that the browser CDN is for learning, not production.

**AR INFOTEK learning tip:** Change one utility class at a time, save the file, refresh the browser and observe the result. Understanding the effect of each utility is more useful than memorising long class lists.
