#Profile Webpage

## Stage-by-stage HTML and CSS student manual

**Goal:** Build a minimal profile webpage for Anandraj, CEO & Founder of
AR INFOTEK, starting with plain HTML and adding CSS gradually.

**Tools:** Windows 11, Visual Studio Code, a browser. Create a folder
named `anandraj-profile` containing `index.html` and `style.css`.

> The biography sentence below is sample copy. Replace it with verified
> details before publishing.

------------------------------------------------------------------------

# Stage 1 --- Base HTML structure

Put this in `index.html`:

``` html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Anandraj | CEO &amp; Founder — AR INFOTEK</title>
</head>
<body>

</body>
</html>
```

Save the file and open it in a browser. The page is blank because the
body has no visible content yet.

### Explain each tag and attribute

-   `<!DOCTYPE html>` is a declaration, not an element. It tells the
    browser to use modern HTML standards mode.
-   `<html>` is the root element that contains the document. `lang="en"`
    identifies English as the page's main language.
-   `<head>` contains page information and linked resources. Most of it
    is not visible in the page body.
-   `<meta charset="UTF-8">` sets the character encoding. `<meta>` is a
    void element and has no closing tag.
-   `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
    helps the layout viewport match the device width. `name` identifies
    the metadata setting; `content` supplies its value. This tag helps
    mobile layout, but responsive CSS is still needed.
-   `<title>` sets the browser-tab title, not the visible page heading.
-   `<body>` contains the visible content of the webpage.
-   Opening tags such as `<title>` and closing tags such as `</title>`
    enclose an element's content. The slash marks a closing tag.
-   `&amp;` is a character reference that displays an ampersand (`&`).

------------------------------------------------------------------------

# Stage 2 --- Add the content

Insert this inside `<body> ... </body>`:

``` html
<header>
  <p>AR INFOTEK</p>
</header>

<main>
  <div>
    <p>CEO &amp; Founder</p>
    <h1>Anandraj</h1>
    <p>Building practical learning experiences in technology and software development.</p>
    <a href="https://arinfotek.co.in/">Visit AR INFOTEK</a>
  </div>
</main>

<footer>
  <p>&copy; 2026 AR INFOTEK</p>
</footer>
```

Save and refresh. The browser uses its default styles.

### Explain every tag

-   `<header>` groups introductory content for the page or section. Here
    it holds the company name.
-   `<p>` represents a paragraph. Browsers usually give paragraphs
    default top and bottom margins.
-   `<main>` identifies the page's primary content. A page typically has
    one main content area.
-   `<div>` is a generic block container. It has no special semantic
    meaning or built-in visual style. We use it to group the profile
    content so it can be styled as one card later.
-   `<h1>` is the main heading. It gives the page a clear content
    hierarchy; choose heading levels for structure, not only for their
    default font sizes.
-   `<a>` creates a hyperlink. Its `href` attribute specifies the
    destination; the text between the tags is the clickable label.
-   `<footer>` groups footer information, such as a copyright notice.
-   `&copy;` displays the copyright symbol (`©`).

------------------------------------------------------------------------

# Stage 3 --- Add classes and a span

Replace the body content with this improved version:

``` html
<header class="site-header">
  <p class="brand">AR <span>INFOTEK</span></p>
</header>

<main class="profile-container">
  <div class="profile-card">
    <p class="profile-role">CEO &amp; Founder</p>
    <h1 class="profile-name">Anandraj</h1>
    <p class="profile-description">
      Building practical learning experiences in technology
      and software development.
    </p>
    <a class="profile-link" href="https://arinfotek.co.in/">Visit AR INFOTEK</a>
  </div>
</main>

<footer class="site-footer">
  <p>&copy; 2026 AR INFOTEK</p>
</footer>
```

### What is `class`?

The `class` attribute labels an element so CSS can select it. In HTML,
write `class="profile-card"`; in CSS, the corresponding class selector
begins with a dot: `.profile-card`. A class can be reused on multiple
elements.

We use these classes as styling hooks: - `.site-header`: top brand
area - `.brand`: company name - `.profile-container`: area around the
card - `.profile-card`: white profile panel - `.profile-role`: role
label - `.profile-name`: main heading - `.profile-description`: short
biography - `.profile-link`: link styled like a button - `.site-footer`:
bottom area

### What is `<span>`?

`<span>` is a generic inline container, often used to style part of a
line of text. Here, `INFOTEK` is inside a span so it can have a
different colour from `AR`.

  -----------------------------------------------------------------------
  Tag                     Default behaviour       Common use
  ----------------------- ----------------------- -----------------------
  `<div>`                 Block-level container   Group several elements
                                                  or a section

  `<span>`                Inline container        Group a word or short
                                                  phrase
  -----------------------------------------------------------------------

Neither `div` nor `span` adds semantic meaning. Prefer semantic tags
like `header`, `main`, `footer`, and headings when they suit the
content.

------------------------------------------------------------------------

# Stage 4 --- Connect the external CSS file

Inside `<head>`, add this line below the viewport metadata:

``` html
<link rel="stylesheet" href="style.css">
```

Create `style.css` in the same folder and add:

``` css
body {
  font-family: Arial, Helvetica, sans-serif;
}
```

-   `<link>` connects the HTML document to an external resource.
-   `rel="stylesheet"` says the linked resource is a stylesheet.
-   `href="style.css"` gives its path. Since both files are in the same
    folder, this relative path is correct.
-   `<link>` is a void element and has no closing tag.
-   `body` is the CSS selector.
-   `font-family` is the property.
-   `Arial, Helvetica, sans-serif` is the value. The browser tries the
    fonts in order, then falls back to a generic sans-serif font.
-   Braces `{}` enclose declarations, and a semicolon ends each
    declaration.
-   `font-family` is inherited by many child elements unless another
    rule overrides it.

Save both files and refresh the browser. If the font does not change,
check the CSS filename and link path.

------------------------------------------------------------------------

# Stage 5 --- Set global sizing, colour, and spacing

Replace the earlier `body` rule with the one below, and add the
universal selector rule above it. Do not keep duplicate body rules.

``` css
*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
  color: #0b1324;
  background-color: #f4f7fb;
  line-height: 1.6;
}
```

### Explain each selector and property

-   `*` is the universal selector; it selects all elements.
-   `*::before` and `*::after` select the elements' CSS-generated
    before/after pseudo-elements.
-   `box-sizing: border-box` makes declared width/height include
    content, padding, and border. This makes layout sizing more
    predictable.
-   `margin: 0` removes the browser's default outer margin from the
    body.
-   `font-family` sets the typeface and fallback choices.
-   `color: #0b1324` sets the default text colour to AR INFOTEK dark
    navy. Many text elements inherit it.
-   `background-color: #f4f7fb` sets a light blue-grey page background.
-   `line-height: 1.6` sets line height to about 1.6 times the font
    size, giving paragraphs more breathing room.
-   Hex colours begin with `#`; for example, `#ffffff` is white.

The CSS box model has four parts: **content**, **padding** (inside
space), **border**, and **margin** (outside space). With the default
`content-box`, padding and border are added outside the declared width.
`border-box` includes them in that width.

------------------------------------------------------------------------

# Stage 6 --- Style the header and footer

Add this CSS:

``` css
.site-header {
  padding: 20px;
  text-align: center;
  color: #ffffff;
  background-color: #0b1324;
}

.brand {
  margin: 0;
  font-size: 20px;
  font-weight: 700;
  letter-spacing: 2px;
}

.brand span {
  color: #ff891c;
}

.site-footer {
  padding: 16px;
  text-align: center;
  color: #ffffff;
  background-color: #0b1324;
}

.site-footer p {
  margin: 0;
  font-size: 14px;
}
```

### Explain each property

-   `padding: 20px` creates 20 pixels of space inside the header. One
    value applies to all four sides.
-   `text-align: center` centres inline content such as text
    horizontally; it does not automatically centre every block element.
-   `color: #ffffff` makes the text white.
-   `background-color: #0b1324` sets a dark navy background.
-   `margin: 0` removes the brand paragraph's default outer spacing.
-   `font-size: 20px` sets the brand text size.
-   `font-weight: 700` makes text bold; 700 is commonly the bold weight.
-   `letter-spacing: 2px` adds space between characters.
-   `.brand span` is a descendant selector: it selects a span inside an
    element with class `brand`. It makes only `INFOTEK` orange.
-   `.site-footer p` selects paragraphs inside the footer, without
    affecting other paragraphs.
-   The footer's `padding` adds inner space; its `font-size: 14px` makes
    the copyright text smaller.

------------------------------------------------------------------------

# Stage 7 --- Create and centre the profile card

Add:

``` css
.profile-container {
  width: 90%;
  max-width: 760px;
  margin: 48px auto;
}

.profile-card {
  padding: 40px;
  text-align: center;
  background-color: #ffffff;
  border: 1px solid #dbe3ee;
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(11, 19, 36, 0.08);
}
```

### Explain each property

-   `width: 90%` makes the container 90% of its containing block's
    width.
-   `max-width: 760px` prevents it from growing beyond 760 pixels on a
    wide screen while allowing it to shrink on smaller screens.
-   `margin: 48px auto` sets top/bottom margins to 48px and left/right
    margins to `auto`. With a constrained width, this commonly centres
    the container.
-   `padding: 40px` adds space inside the card.
-   `text-align: center` centres the card's inline content, including
    text.
-   `background-color: #ffffff` gives the card a white background.
-   `border: 1px solid #dbe3ee` is shorthand for a 1-pixel, solid,
    light-grey border.
-   `border-radius: 16px` rounds the corners.
-   `box-shadow: 0 10px 30px rgba(11, 19, 36, 0.08)` adds a soft shadow.
    The first value is horizontal offset, the second vertical offset,
    the third blur radius, and `rgba(...)` specifies a colour with
    transparency (`0.08` alpha).

A shadow is decorative; the card should remain readable without it.

------------------------------------------------------------------------

# Stage 8 --- Style the role, name, and description

Add:

``` css
.profile-role {
  margin: 0 0 8px;
  color: #1e5aa8;
  font-size: 14px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 2px;
}

.profile-name {
  margin: 0 0 16px;
  color: #0b1324;
  font-size: 42px;
  line-height: 1.2;
}

.profile-description {
  max-width: 520px;
  margin: 0 auto 24px;
  color: #475569;
  font-size: 17px;
}
```

-   `margin: 0 0 8px` uses three values: top `0`, left/right `0`, bottom
    `8px`.
-   `color` sets the role to primary blue and the name to dark navy.
-   `font-size` sets text size in CSS pixels.
-   `font-weight: 700` makes the role bold.
-   `text-transform: uppercase` displays the role in uppercase without
    changing the text stored in HTML.
-   `letter-spacing: 2px` spreads out the role letters.
-   `font-size: 42px` makes the name prominent.
-   `line-height: 1.2` keeps the heading's line spacing compact.
-   `max-width: 520px` limits the description's line length for
    readability.
-   `margin: 0 auto 24px` means top `0`, left/right `auto`, bottom
    `24px`. Combined with `max-width`, it centres the paragraph and adds
    space beneath it.
-   `color: #475569` uses slate grey for supporting text.
-   `font-size: 17px` sets the description's size.

------------------------------------------------------------------------

# Stage 9 --- Style the link like a button

Add:

``` css
.profile-link {
  display: inline-block;
  padding: 12px 22px;
  border-radius: 8px;
  color: #0b1324;
  background-color: #ff891c;
  font-weight: 700;
  text-decoration: none;
  transition: background-color 0.2s ease, transform 0.2s ease;
}

.profile-link:hover {
  background-color: #ff9f45;
  transform: translateY(-2px);
}

.profile-link:focus-visible {
  outline: 3px solid #1e5aa8;
  outline-offset: 4px;
}
```

-   `display: inline-block` lets the anchor flow inline while behaving
    like a box that can receive padding.
-   `padding: 12px 22px` means 12px top/bottom and 22px left/right.
-   `border-radius: 8px` rounds the corners.
-   `color` sets the link text; `background-color` sets its orange
    background.
-   `font-weight: 700` makes the label bold.
-   `text-decoration: none` removes the default underline.
-   `transition: background-color 0.2s ease, transform 0.2s ease`
    animates colour and transform changes over 0.2 seconds with an ease
    timing curve.
-   `:hover` is a pseudo-class active while a pointer is over the link.
-   `transform: translateY(-2px)` visually moves the link upward by 2px
    without changing surrounding layout.
-   `:focus-visible` provides a focus style for keyboard navigation.
-   `outline: 3px solid #1e5aa8` draws a blue outline outside the border
    box.
-   `outline-offset: 4px` separates the outline from the link by 4px.

Keep the focus indicator visible so keyboard users can tell where they
are. Use an anchor for navigation; use a `<button>` for an action such
as submitting a form.

------------------------------------------------------------------------

# Stage 10 --- Add responsive styling

Add this at the bottom of `style.css`:

``` css
@media (max-width: 600px) {
  .profile-container {
    width: 92%;
    margin: 24px auto;
  }

  .profile-card {
    padding: 26px 20px;
  }

  .profile-name {
    font-size: 34px;
  }

  .profile-description {
    font-size: 16px;
  }
}
```

-   `@media (max-width: 600px)` applies the enclosed rules when the
    viewport is 600 CSS pixels wide or narrower.
-   `width: 92%` gives the card area more of the narrow screen.
-   `margin: 24px auto` reduces vertical spacing while keeping the
    container centred.
-   `padding: 26px 20px` sets 26px top/bottom and 20px left/right.
-   `font-size: 34px` reduces the name size on small screens.
-   `font-size: 16px` adjusts the description for a phone-sized display.

The 600px breakpoint is an example, not a universal rule. Choose
breakpoints based on when the content needs more room.

To test, save and refresh. Press **F12** in Chrome or Edge, open the
device toolbar, and select a narrow viewport. Check that the card fits
and the text remains readable.

------------------------------------------------------------------------

# Stage 11 --- Complete `index.html`

Use this final HTML:

``` html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Anandraj | CEO &amp; Founder — AR INFOTEK</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <p class="brand">AR <span>INFOTEK</span></p>
  </header>

  <main class="profile-container">
    <div class="profile-card">
      <p class="profile-role">CEO &amp; Founder</p>
      <h1 class="profile-name">Anandraj</h1>
      <p class="profile-description">
        Building practical learning experiences in technology
        and software development.
      </p>
      <a class="profile-link" href="https://arinfotek.co.in/">Visit AR INFOTEK</a>
    </div>
  </main>

  <footer class="site-footer">
    <p>&copy; 2026 AR INFOTEK</p>
  </footer>
</body>
</html>
```

------------------------------------------------------------------------

# Stage 12 --- Complete `style.css`

Use this complete stylesheet if you want to compare your work or replace
duplicate rules. It combines all the stages above.

``` css
*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
  color: #0b1324;
  background-color: #f4f7fb;
  line-height: 1.6;
}

.site-header {
  padding: 20px;
  text-align: center;
  color: #ffffff;
  background-color: #0b1324;
}

.brand {
  margin: 0;
  font-size: 20px;
  font-weight: 700;
  letter-spacing: 2px;
}

.brand span {
  color: #ff891c;
}

.profile-container {
  width: 90%;
  max-width: 760px;
  margin: 48px auto;
}

.profile-card {
  padding: 40px;
  text-align: center;
  background-color: #ffffff;
  border: 1px solid #dbe3ee;
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(11, 19, 36, 0.08);
}

.profile-role {
  margin: 0 0 8px;
  color: #1e5aa8;
  font-size: 14px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 2px;
}

.profile-name {
  margin: 0 0 16px;
  color: #0b1324;
  font-size: 42px;
  line-height: 1.2;
}

.profile-description {
  max-width: 520px;
  margin: 0 auto 24px;
  color: #475569;
  font-size: 17px;
}

.profile-link {
  display: inline-block;
  padding: 12px 22px;
  border-radius: 8px;
  color: #0b1324;
  background-color: #ff891c;
  font-weight: 700;
  text-decoration: none;
  transition: background-color 0.2s ease, transform 0.2s ease;
}

.profile-link:hover {
  background-color: #ff9f45;
  transform: translateY(-2px);
}

.profile-link:focus-visible {
  outline: 3px solid #1e5aa8;
  outline-offset: 4px;
}

.site-footer {
  padding: 16px;
  text-align: center;
  color: #ffffff;
  background-color: #0b1324;
}

.site-footer p {
  margin: 0;
  font-size: 14px;
}

@media (max-width: 600px) {
  .profile-container {
    width: 92%;
    margin: 24px auto;
  }

  .profile-card {
    padding: 26px 20px;
  }

  .profile-name {
    font-size: 34px;
  }

  .profile-description {
    font-size: 16px;
  }
}
```

------------------------------------------------------------------------

# How the browser combines HTML and CSS

1.  The browser reads `index.html`.
2.  It builds the page structure from elements such as `header`, `main`,
    `div`, `span`, and `footer`.
3.  It finds `<link rel="stylesheet" href="style.css">` and loads the
    CSS file.
4.  It matches selectors to elements. For example, `.profile-card`
    selects the `div` with `class="profile-card"`, while `.brand span`
    selects the span inside the brand paragraph.
5.  It computes styles and lays out the page.
6.  When the viewport is 600px wide or narrower, the media-query rules
    apply.

**HTML describes structure and content. CSS controls presentation and
layout.**

## HTML tags used

  Tag / syntax        Purpose
  ------------------- ------------------------------------------
  `<!DOCTYPE html>`   Requests modern HTML standards mode
  `<html>`            Root element
  `<head>`            Metadata and linked resources
  `<meta>`            Character encoding and viewport metadata
  `<title>`           Browser-tab title
  `<link>`            Loads the external stylesheet
  `<body>`            Visible page content
  `<header>`          Introductory/company content
  `<main>`            Primary content area
  `<div>`             Groups profile content for styling
  `<p>`               Paragraph text
  `<span>`            Separately styles part of the brand name
  `<h1>`              Main heading
  `<a>`               Hyperlink
  `<footer>`          Footer information
  `&amp;`             Displays `&`
  `&copy;`            Displays `©`

## CSS properties used

  Property                      Purpose
  ----------------------------- -------------------------------------------------
  `box-sizing`                  Controls how declared dimensions are calculated
  `margin`                      Outside spacing
  `padding`                     Inside spacing
  `width`, `max-width`          Responsive sizing limits
  `font-family`                 Typeface and fallback fonts
  `font-size`                   Text size
  `font-weight`                 Text thickness
  `line-height`                 Line spacing
  `color`, `background-color`   Text and background colours
  `text-align`                  Horizontal alignment of inline content
  `letter-spacing`              Spacing between letters
  `text-transform`              Text presentation such as uppercase
  `border`                      Border thickness, style, and colour
  `border-radius`               Rounded corners
  `box-shadow`                  Decorative shadow
  `display`                     Element layout behaviour
  `text-decoration`             Underline and related decoration
  `transition`                  Smoothly animates property changes
  `transform`                   Visually changes position or shape
  `outline`, `outline-offset`   Visible keyboard focus indicator
  `@media`                      Applies styles only when a condition is true

## Practice tasks

Make one change at a time, save, refresh, and observe:

1.  Change the page background colour.
2.  Change the orange brand highlight to blue.
3.  Change the card's `border-radius` from `16px` to `24px`.
4.  Change the description's `max-width` from `520px` to `420px`.
5.  Increase the link padding to `14px 28px`.
6.  Temporarily remove `text-decoration: none` and observe the link.
7.  Change the media query breakpoint from `600px` to `700px`.
8.  Add a new `<span>` around one word in the description and style it.
9.  Add one accurate profile detail in a new paragraph and style it with
    a new class.
10. Use the browser's Developer Tools to inspect the card's margin,
    padding, and width.

## Completion checklist

-   [ ] Base HTML structure is correct.
-   [ ] Profile shows the role, name, description, website link, and
    footer.
-   [ ] `div` groups the profile card content.
-   [ ] `span` allows part of the brand name to be styled separately.
-   [ ] The external stylesheet loads.
-   [ ] The card has controlled spacing, a border, rounded corners, and
    a subtle shadow.
-   [ ] The link has hover and keyboard-focus states.
-   [ ] The page is readable on a narrow screen.
-   [ ] The two files are saved in the same project folder.

**Next step:** Create a second profile card or add an "About" section.
After that, use JavaScript to add a simple interactive feature.
