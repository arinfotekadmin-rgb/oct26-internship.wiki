# AR INFOTEK --- CSS Fundamentals

## Beginner Student Manual \| Windows 11 \| One-Week Web Application Development Internship

**Audience:** Complete beginners\
**Prerequisites:** Basic computer skills and HTML fundamentals\
**Tools:** Windows 11, Visual Studio Code, and a web browser\
**Practice project:** A responsive AR INFOTEK internship landing page\
**Brand colours:** Blue `#1e5aa8`, orange `#ff891c`, dark navy `#0b1324`

## Learning outcomes

By the end of this manual, you should be able to explain CSS, link an
external stylesheet, use selectors and properties, style text and boxes,
build layouts with Flexbox and Grid, create hover/focus states, make
pages responsive, use CSS variables, and debug common styling problems.

## 1. What is CSS?

CSS stands for **Cascading Style Sheets**. HTML describes the structure
and content of a page; CSS controls its appearance and layout.
JavaScript can later add behaviour.

``` html
<h1>Welcome to AR INFOTEK</h1>
<p>Learn by building practical projects.</p>
```

``` css
h1 {
  color: #1e5aa8;
}

p {
  font-size: 18px;
}
```

## 2. Prepare your workspace on Windows 11

1.  Create a folder named `ar-infotek-css-practice`.
2.  Open the folder in Visual Studio Code.
3.  Create `index.html` and `style.css`.
4.  Add this HTML to `index.html`:

``` html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CSS Practice | AR INFOTEK</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <h1>AR INFOTEK</h1>
    <p>Industry-oriented IT training and development</p>
  </header>

  <main class="container">
    <section class="intro-card">
      <h2>Build your skills by building projects</h2>
      <p>Learn web development step by step through hands-on practice.</p>
      <a class="button" href="#programs">Explore Programs</a>
    </section>

    <section id="programs">
      <h2>Our Learning Areas</h2>
      <div class="program-list">
        <article class="program-card">
          <h3>Frontend Development</h3>
          <p>HTML, CSS, JavaScript, and React.</p>
        </article>
        <article class="program-card">
          <h3>Backend Development</h3>
          <p>Node.js, Express, and APIs.</p>
        </article>
        <article class="program-card">
          <h3>Database Development</h3>
          <p>SQL and PostgreSQL fundamentals.</p>
        </article>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <p>&copy; 2026 AR INFOTEK. Practice, build, and learn.</p>
  </footer>
</body>
</html>
```

5.  Put this starter rule in `style.css`:

``` css
body {
  font-family: Arial, sans-serif;
  margin: 0;
  color: #0b1324;
  background-color: #f4f7fb;
}
```

6.  Open `index.html` in a browser. If you use the VS Code Live Server
    extension, right-click the file and select **Open with Live
    Server**. Otherwise, open it directly and refresh after saving.

**Important:** Keep the CSS link filename and actual filename identical.

## 3. CSS syntax

``` css
h1 {
  color: blue;
  font-size: 32px;
}
```

-   `h1` is the **selector**.
-   `color` and `font-size` are **properties**.
-   `blue` and `32px` are **values**.
-   A property and value form a declaration.
-   Curly braces `{ }` enclose declarations.
-   End declarations with semicolons.
-   CSS comments use `/* comment */`.

## 4. Three ways to add CSS

### External CSS --- recommended

``` html
<link rel="stylesheet" href="style.css">
```

An external stylesheet is reusable, easier to maintain, and keeps
styling separate from HTML.

### Internal CSS

``` html
<style>
  h1 {
    color: #1e5aa8;
  }
</style>
```

This goes inside the HTML `<head>` and can be useful for small
demonstrations.

### Inline CSS

``` html
<p style="color: orange;">Important announcement</p>
```

Inline styles can be hard to maintain consistently. Prefer reusable
classes in an external file for projects.

## 5. Selectors

### Element selector

``` css
p {
  line-height: 1.6;
}
```

Styles all paragraph elements.

### Class selector

HTML: `<p class="highlight">Important information</p>`

``` css
.highlight {
  background-color: #fff1e5;
  padding: 12px;
}
```

A class can be reused. In CSS, start the class name with a dot.

### ID selector

HTML: `<section id="programs">...</section>`

``` css
#programs {
  padding-top: 24px;
}
```

An ID should be unique on a page. Use classes for reusable styling.

### Group, descendant, and child selectors

``` css
h1, h2, h3 {
  line-height: 1.2;
}

.program-card p {
  color: #475569;
}

.program-list > article {
  border: 1px solid #dbe3ee;
}
```

The first groups selectors, the second targets paragraphs inside
`.program-card`, and the third targets direct article children of
`.program-list`.

### Pseudo-classes

``` css
.button:hover {
  background-color: #ff9f45;
}

.button:focus-visible {
  outline: 3px solid #1e5aa8;
  outline-offset: 3px;
}
```

`:hover` responds to pointer hover; `:focus-visible` helps keyboard
users see the currently focused control.

## 6. Cascade, specificity, and inheritance

More than one rule can apply to an element. The browser resolves
conflicts using the cascade, including specificity and source order.

``` css
p {
  color: gray;
}

.notice {
  color: #1e5aa8;
}
```

A paragraph with `class="notice"` is blue because the class selector is
more specific than the element selector.

Remember: - More specific selectors can override less specific ones. -
When priority and specificity are equal, the later rule generally
wins. - Properties such as `color` and `font-family` commonly inherit. -
`margin`, `padding`, and `border` do not normally inherit. - Avoid
routine use of `!important`; it makes debugging harder.

## 7. Colours and backgrounds

CSS supports named colours, hexadecimal, RGB, and HSL.

``` css
.example-one { color: navy; }
.example-two { color: #1e5aa8; }
.example-three { color: rgb(30, 90, 168); }
.example-four { color: hsl(215, 70%, 39%); }
```

AR INFOTEK practice palette:

  Purpose           Hex value
  ----------------- -----------
  Primary blue      `#1e5aa8`
  Accent orange     `#ff891c`
  Dark navy         `#0b1324`
  Page background   `#f4f7fb`
  Card background   `#ffffff`
  Secondary text    `#475569`

``` css
body {
  background-color: #f4f7fb;
}

.site-header {
  color: #ffffff;
  background-color: #0b1324;
}

.intro-card {
  color: #ffffff;
  background: linear-gradient(135deg, #1e5aa8, #0b1324);
}
```

Ensure text has sufficient contrast. Do not communicate important
information using colour alone.

## 8. Text and fonts

``` css
body {
  font-family: Arial, Helvetica, sans-serif;
  font-size: 16px;
  line-height: 1.6;
  color: #0b1324;
}

h1 {
  font-size: 2.25rem;
  font-weight: 700;
  text-align: center;
  letter-spacing: 1px;
}
```

-   `font-family`: typeface choices.
-   `font-size`: text size.
-   `font-weight`: thickness, often `400` normal and `700` bold.
-   `line-height`: space between lines.
-   `text-align`: text alignment.
-   `letter-spacing`: spacing between characters.
-   `text-decoration`: underline and related decoration.

`1rem` is usually 16px in a browser with the default root font size.
Relative units such as `rem` can help text scale more flexibly.

## 9. CSS units

  -----------------------------------------------------------------------
  Unit                    Meaning                 Typical use
  ----------------------- ----------------------- -----------------------
  `px`                    CSS pixel               Borders and fine
                                                  details

  `%`                     Percentage of a         Flexible widths
                          relevant containing     
                          size                    

  `em`                    Relative to the         Local scaling
                          element's computed font 
                          size for many           
                          properties              

  `rem`                   Relative to the root    Typography and spacing
                          font size               

  `vw`                    1% of viewport width    Viewport-relative
                                                  sizing

  `vh`                    1% of viewport height   Viewport-relative
                                                  sizing
  -----------------------------------------------------------------------

``` css
.container {
  width: 90%;
  max-width: 1100px;
  margin: 0 auto;
}

.card {
  padding: 1.25rem;
}
```

Avoid fixed pixel widths for every element. Flexible widths and maximum
widths usually adapt better to different screens.

## 10. The CSS box model

An element's box consists of:

1.  **Content** --- text, image, or other content.
2.  **Padding** --- space inside the border, around the content.
3.  **Border** --- line around the padding and content.
4.  **Margin** --- space outside the border.

``` css
.card {
  width: 300px;
  padding: 20px;
  border: 2px solid #dbe3ee;
  margin: 16px;
}
```

With the default `content-box`, the declared width applies to content
only; padding and border add to the rendered width. A common reset is:

``` css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

With `border-box`, the declared width includes content, padding, and
border.

-   Use **padding** for space inside a box.
-   Use **margin** for space outside a box.

## 11. Size, borders, and shadows

``` css
.profile-card {
  width: 100%;
  max-width: 420px;
  min-height: 180px;
  border: 1px solid #dbe3ee;
  border-radius: 12px;
  background-color: #ffffff;
  box-shadow: 0 8px 24px rgba(11, 19, 36, 0.08);
}
```

Useful properties include `width`, `height`, `min-width`, `max-width`,
`min-height`, `border`, `border-radius`, `box-shadow`, and `overflow`.

Prefer `min-height` over a rigid height when content may wrap or grow.
Fixed heights can cause text to overflow.

## 12. Display basics

``` css
.block-example { display: block; }
.inline-example { display: inline; }
.hidden-example { display: none; }
```

-   `block`: generally starts on a new line and takes available width.
-   `inline`: flows within text; width and height behave differently
    from block boxes.
-   `inline-block`: flows inline but accepts width and height.
-   `none`: removes the element from layout.
-   `flex` and `grid`: enable modern layout systems.

Do not use repeated `<br>` tags or spaces to create page layout. Use CSS
layout and spacing.

## 13. Flexbox

Flexbox is useful for arranging items along one main direction, as a row
or column.

``` css
.program-list {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

.program-card {
  flex: 1 1 240px;
}
```

Useful container properties: - `display: flex` - `flex-direction: row`
or `column` - `justify-content`: distribution along the main axis -
`align-items`: alignment along the cross axis - `gap`: spacing between
items - `flex-wrap: wrap`: allow items to move to another line

Flex items can use `flex`, `flex-grow`, `flex-shrink`, and `flex-basis`.

## 14. CSS Grid

Grid is useful for layouts organised into rows and columns.

``` css
.program-list {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 20px;
}
```

A responsive grid can automatically fit columns:

``` css
.program-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
}
```

-   `grid-template-columns` defines columns.
-   `repeat()` avoids repeating the same pattern.
-   `minmax()` sets a minimum and maximum size range.
-   `gap` controls the space between rows and columns.
-   `1fr` represents a share of available grid space.

Use Flexbox for a one-dimensional arrangement, such as navigation links.
Use Grid for a two-dimensional card layout. They can be combined.

## 15. Positioning

-   `static`: default normal positioning.
-   `relative`: remains in normal flow but can be offset; can establish
    a reference for positioned descendants.
-   `absolute`: removed from normal flow and positioned relative to a
    containing block.
-   `fixed`: commonly positioned relative to the viewport.
-   `sticky`: behaves like normal flow until a scroll threshold is
    reached.

``` css
.card {
  position: relative;
}

.badge {
  position: absolute;
  top: 12px;
  right: 12px;
}
```

``` html
<article class="card">
  <span class="badge">New</span>
  <h3>Web Development</h3>
  <p>Learn through practical projects.</p>
</article>
```

The positioned parent helps keep the badge at the card's top-right
corner. Do not use absolute positioning as the main method for building
an entire page.

## 16. Buttons, links, and keyboard focus

HTML:

``` html
<a class="button" href="#programs">Explore Programs</a>
```

CSS:

``` css
.button {
  display: inline-block;
  padding: 12px 20px;
  border-radius: 8px;
  background-color: #ff891c;
  color: #0b1324;
  font-weight: 700;
  text-decoration: none;
  transition: background-color 0.2s ease, transform 0.2s ease;
}

.button:hover {
  background-color: #ff9f45;
  transform: translateY(-2px);
}

.button:focus-visible {
  outline: 3px solid #1e5aa8;
  outline-offset: 3px;
}
```

Use a real link for navigation and a `<button>` for an action such as
submitting a form. Interactive controls should be usable with a keyboard
and show a visible focus indicator.

## 17. Responsive images

``` css
img {
  max-width: 100%;
  height: auto;
  display: block;
}
```

This prevents images from overflowing their containers and preserves
their aspect ratio. For fixed-size image areas, `object-fit: cover` can
be useful, but check that cropping does not remove important content.

## 18. Responsive design and media queries

Responsive design adapts a page to phones, tablets, laptops, and larger
screens. Use flexible widths, Grid/Flexbox, and media queries when the
layout needs to change at particular widths.

``` css
.program-list {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 20px;
}

@media (max-width: 800px) {
  .program-list {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 560px) {
  .program-list {
    grid-template-columns: 1fr;
  }

  .site-header {
    padding: 24px 16px;
  }
}
```

The browser applies the rules inside a media query only when its
condition matches. Choose breakpoints based on when content becomes
cramped, not just a particular device model. Keep the HTML viewport tag:

``` html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

## 19. CSS variables

Custom properties make repeated values consistent and easier to update.

``` css
:root {
  --color-primary: #1e5aa8;
  --color-accent: #ff891c;
  --color-dark: #0b1324;
  --color-background: #f4f7fb;
  --color-surface: #ffffff;
  --space-small: 8px;
  --space-medium: 16px;
  --space-large: 24px;
}

.site-header {
  background-color: var(--color-dark);
}

.button {
  background-color: var(--color-accent);
}
```

Define shared variables near the top of the stylesheet. If a brand
colour changes, you can update it in one place.

## 20. Complete CSS for the practice project

Replace the contents of `style.css` with the following stylesheet. Keep
the HTML from Section 2.

``` css
/* AR INFOTEK — CSS Fundamentals Practice */

:root {
  --color-primary: #1e5aa8;
  --color-accent: #ff891c;
  --color-dark: #0b1324;
  --color-background: #f4f7fb;
  --color-surface: #ffffff;
  --color-text: #0b1324;
  --color-muted: #475569;
  --color-border: #dbe3ee;
  --shadow-card: 0 8px 24px rgba(11, 19, 36, 0.08);
}

*,
*::before,
*::after {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
  font-size: 16px;
  line-height: 1.6;
  color: var(--color-text);
  background-color: var(--color-background);
}

img {
  max-width: 100%;
  height: auto;
  display: block;
}

a {
  color: var(--color-primary);
}

.site-header {
  padding: 36px 20px;
  text-align: center;
  color: #ffffff;
  background: linear-gradient(135deg, var(--color-dark), var(--color-primary));
}

.site-header h1 {
  margin: 0 0 8px;
  font-size: clamp(2rem, 5vw, 3rem);
  letter-spacing: 1px;
}

.site-header p {
  margin: 0;
  color: #e5edf8;
}

.container {
  width: min(1100px, 92%);
  margin: 32px auto;
}

section {
  margin-bottom: 36px;
}

h2 {
  margin-top: 0;
  color: var(--color-dark);
  line-height: 1.25;
}

.intro-card {
  padding: clamp(24px, 5vw, 48px);
  border-radius: 16px;
  color: #ffffff;
  background: linear-gradient(135deg, var(--color-primary), var(--color-dark));
  box-shadow: var(--shadow-card);
}

.intro-card h2 {
  color: #ffffff;
  font-size: clamp(1.6rem, 4vw, 2.25rem);
}

.intro-card p {
  max-width: 650px;
  color: #e5edf8;
}

.button {
  display: inline-block;
  margin-top: 12px;
  padding: 12px 20px;
  border: 2px solid transparent;
  border-radius: 8px;
  color: var(--color-dark);
  background-color: var(--color-accent);
  font-weight: 700;
  text-decoration: none;
  transition: background-color 0.2s ease, transform 0.2s ease;
}

.button:hover {
  background-color: #ff9f45;
  transform: translateY(-2px);
}

.button:focus-visible {
  outline: 3px solid var(--color-primary);
  outline-offset: 3px;
}

.program-list {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 20px;
}

.program-card {
  padding: 24px;
  border: 1px solid var(--color-border);
  border-radius: 12px;
  background-color: var(--color-surface);
  box-shadow: var(--shadow-card);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.program-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 28px rgba(11, 19, 36, 0.12);
}

.program-card h3 {
  margin-top: 0;
  color: var(--color-primary);
}

.program-card p {
  margin-bottom: 0;
  color: var(--color-muted);
}

.site-footer {
  padding: 20px;
  text-align: center;
  color: #e5edf8;
  background-color: var(--color-dark);
}

.site-footer p {
  margin: 0;
}

@media (max-width: 800px) {
  .program-list {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 560px) {
  .container {
    width: min(100% - 28px, 1100px);
    margin-top: 20px;
  }

  .program-list {
    grid-template-columns: 1fr;
  }

  .program-card {
    padding: 20px;
  }

  .site-header {
    padding: 28px 16px;
  }
}

@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }

  *,
  *::before,
  *::after {
    transition-duration: 0.01ms !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
  }
}
```

### What to observe

1.  The header and hero use AR INFOTEK's brand colours.
2.  Cards appear in three columns on wide screens, two on medium
    screens, and one on narrow screens.
3.  Hovering over the button or cards changes their appearance.
4.  CSS variables centralise repeated colours and values.
5.  `box-sizing: border-box` makes sizing easier to reason about.
6.  The reduced-motion media query respects users who prefer less
    animation.

## 21. Common mistakes and debugging

### CSS does not appear

1.  Confirm `index.html` and `style.css` are in the expected locations.
2.  Check the filename in `<link rel="stylesheet" href="style.css">`.
3.  Check for missing braces, misspelled properties, and missing
    semicolons.
4.  Save both files and refresh the browser.
5.  Press **F12** to open Developer Tools. Inspect the element and its
    computed styles.
6.  Check the Console and Network tabs for errors or a missing
    stylesheet.

### A class selector does not work

HTML:

``` html
<div class="program-card">...</div>
```

Correct CSS:

``` css
.program-card {
  padding: 20px;
}
```

A class selector needs a dot. `program-card { ... }` is an element
selector and will not target the class.

### Unexpected gaps or widths

-   Check default margins on headings and paragraphs.
-   Review the box model in Developer Tools.
-   Use `box-sizing: border-box`.
-   Use `gap` for spacing between Grid/Flexbox items.
-   Do not use repeated `<br>` tags or spaces for layout.

### Mobile layout overflows

-   Look for fixed widths that are too large.
-   Add `max-width: 100%` to images.
-   Check long words, tables, and wide child elements.
-   Use responsive Grid/Flexbox.
-   Verify the viewport meta tag is present.

### A style is unexpectedly overridden

-   Search for duplicate rules.
-   Compare selector specificity.
-   Check for inline styles or `!important`.
-   Inspect computed styles in Developer Tools.
-   Fix the original conflict instead of adding more `!important` rules.

## 22. Practice tasks

### Beginner

1.  Change the page background colour.
2.  Make the main heading blue and centre it.
3.  Add padding to the header.
4.  Give each program card a rounded border.
5.  Change paragraph line-height to `1.8`.

### Intermediate

6.  Add a fourth card for **Internship & Project Mentoring**.
7.  Make the new card fit the responsive layout without adding a special
    rule for that individual card.
8.  Add a `:hover` style to program cards.
9.  Create a reusable `.section-title` class and apply it to a heading.
10. Add a CSS variable for the page background and use it on `body`.

### Responsive and debugging

11. Resize the browser to a phone-sized width and check for horizontal
    scrolling.
12. Temporarily change the stylesheet filename in the HTML, observe the
    result, and then fix it.
13. Add a media query that reduces header padding below `560px`.
14. Use Developer Tools to inspect the padding, margin, and width of a
    card.
15. Use the Tab key to verify that the button-style link has a visible
    focus indicator.

## 23. Quick reference

  Goal                      CSS example
  ------------------------- -------------------------------------
  Set text colour           `color: #1e5aa8;`
  Set background            `background-color: #f4f7fb;`
  Change font size          `font-size: 1.25rem;`
  Add inner spacing         `padding: 20px;`
  Add outer spacing         `margin: 20px;`
  Round corners             `border-radius: 12px;`
  Add a border              `border: 1px solid #dbe3ee;`
  Centre a block            `margin-inline: auto;`
  Create a flex layout      `display: flex;`
  Create a grid layout      `display: grid;`
  Space layout items        `gap: 16px;`
  Limit content width       `max-width: 1100px;`
  Make images responsive    `max-width: 100%; height: auto;`
  Apply breakpoint styles   `@media (max-width: 600px) { ... }`
  Define a variable         `--color-primary: #1e5aa8;`
  Use a variable            `color: var(--color-primary);`

## 24. Recommended learning resources

-   MDN CSS first steps:
    https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics
-   MDN CSS selectors:
    https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_selectors
-   MDN CSS box model:
    https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Box_model
-   MDN Flexbox:
    https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout
-   MDN CSS Grid:
    https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout
-   MDN responsive design:
    https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design
-   MDN CSS reference:
    https://developer.mozilla.org/en-US/docs/Web/CSS/Reference

## 25. Completion checklist

-   [ ] Explain the difference between HTML and CSS.
-   [ ] Link an external stylesheet correctly.
-   [ ] Use element, class, ID, descendant, and pseudo-class selectors.
-   [ ] Change colours, fonts, spacing, borders, and dimensions.
-   [ ] Explain content, padding, border, and margin.
-   [ ] Use `box-sizing: border-box`.
-   [ ] Build a row with Flexbox and a card layout with Grid.
-   [ ] Use a media query for smaller screens.
-   [ ] Use CSS variables for shared colours.
-   [ ] Debug a missing stylesheet or an overridden rule.
-   [ ] Finish and test the responsive AR INFOTEK landing page.

**Next step:** Once HTML structure and CSS presentation are comfortable,
begin JavaScript fundamentals. JavaScript adds interactivity; later,
React helps build reusable user-interface components.
