Welcome to the oct26-internship wiki!
# AR INFOTEK — HTML Fundamentals
## Day 1 Student Manual | Windows 11 | Complete Beginners

**Goal:** Learn HTML structure and elements, then build an AR INFOTEK internship homepage and registration form.

## 1. What Is HTML?

**HTML (HyperText Markup Language)** structures content on web pages. It defines headings, paragraphs, links, images, lists, tables, forms, and page sections.

| Technology | Purpose |
|---|---|
| HTML | Structure and meaning |
| CSS | Appearance, colors, spacing, layout |
| JavaScript | Behavior and interactivity |

HTML alone does not style a page like a finished website or save form submissions to a database.

## 2. Set Up Your Project on Windows 11

1. Install [Visual Studio Code](https://code.visualstudio.com/).
2. Create a folder named `ar-infotek-html`.
3. Open VS Code and select **File → Open Folder**.
4. Create a file named `index.html`.
5. Save your work with **Ctrl + S**.
6. Open `index.html` in your browser by double-clicking it in File Explorer.
7. After editing, save the file and refresh the browser.

## 3. Your First HTML Document

Enter this code in `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Web Page</title>
</head>
<body>
    <h1>Hello, World!</h1>
    <p>This is my first HTML page.</p>
</body>
</html>
```

### Explanation

| Code | Purpose |
|---|---|
| `<!DOCTYPE html>` | Tells the browser to use modern HTML standards mode. |
| `<html lang="en">` | Root element; declares English as the page language. |
| `<head>` | Holds metadata and information about the document. |
| `<meta charset="UTF-8">` | Sets character encoding. |
| `<meta name="viewport" ...>` | Helps the page display correctly on mobile devices. |
| `<title>` | Sets the browser-tab title. |
| `<body>` | Holds the page content visible to users. |
| `<h1>` | Top-level heading. |
| `<p>` | Paragraph. |

## 4. Tags, Elements, and Attributes

Example:

```html
<p>This is a paragraph.</p>
```

- `<p>` is the opening tag.
- `This is a paragraph.` is the content.
- `</p>` is the closing tag.
- Together, they form a paragraph element.

### Attributes

Attributes provide additional information:

```html
<a href="https://example.com">Visit Example</a>
<img src="images/logo.png" alt="AR INFOTEK logo">
```

In the link, `href` specifies the destination. In the image, `src` specifies the file and `alt` provides alternative text.

Use quotation marks around attribute values. Nest elements correctly.

Correct:

```html
<p>This is <strong>important</strong> text.</p>
```

Incorrect:

```html
<p>This is <strong>important</p></strong>
```

## 5. Headings, Paragraphs, and Text Formatting

HTML has six heading levels, from `<h1>` to `<h6>`:

```html
<h1>AR INFOTEK Internship</h1>
<h2>About the Program</h2>
<h3>What You Will Learn</h3>
<p>Learn web development through practical projects.</p>
<p><strong>Important:</strong> Save your work regularly.</p>
<p>Please <em>read the instructions carefully</em>.</p>
<p>Water: H<sub>2</sub>O; square: x<sup>2</sup>.</p>
```

Use headings to organize the content, not simply to change text size. Use `<br>` for meaningful line breaks, such as in an address—not to create large gaps.

## 6. Links

### Link to another website

```html
<a href="https://example.com">Visit Example</a>
```

### Link to another file in the project

If the folder contains `index.html` and `about.html`:

```html
<a href="about.html">About Us</a>
```

### Link to a section on the same page

```html
<a href="#courses">View Courses</a>

<section id="courses">
    <h2>Courses</h2>
    <p>Explore our training modules.</p>
</section>
```

The link works because the section has `id="courses"`.

For links opening a new tab, use `target="_blank"` with `rel="noopener noreferrer"` when appropriate.

## 7. Images

```html
<img src="images/ar-infotek-logo.png" alt="AR INFOTEK logo" width="180">
```

Example folder structure:

```text
ar-infotek-html/
    index.html
    images/
        ar-infotek-logo.png
```

If the image does not appear, check the filename, extension, spelling, and relative path. Use meaningful `alt` text when an image communicates information.

## 8. Lists

### Unordered list

```html
<ul>
    <li>HTML fundamentals</li>
    <li>CSS styling</li>
    <li>JavaScript basics</li>
</ul>
```

### Ordered list

```html
<ol>
    <li>Complete the registration form.</li>
    <li>Review your details.</li>
    <li>Submit the form.</li>
</ol>
```

Each list item uses `<li>`. Use `<ul>` when order does not matter and `<ol>` when sequence matters.

## 9. Semantic HTML

Semantic elements describe the role of the content.

| Element | Purpose |
|---|---|
| `<header>` | Introductory content for a page or section |
| `<nav>` | Navigation links |
| `<main>` | Main page content |
| `<section>` | Thematic group of content, usually with a heading |
| `<article>` | Self-contained content |
| `<aside>` | Related or supplementary content |
| `<footer>` | Footer information |
| `<div>` | Generic block container |
| `<span>` | Generic inline container |

Example:

```html
<body>
    <header>
        <h1>AR INFOTEK</h1>
    </header>

    <nav aria-label="Main navigation">
        <a href="#about">About</a>
        <a href="#register">Register</a>
    </nav>

    <main>
        <section id="about">
            <h2>About Us</h2>
            <p>Practical IT training and development.</p>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 AR INFOTEK</p>
    </footer>
</body>
```

Semantic markup improves readability, structure, and accessibility.

## 10. HTML Forms

Forms collect information from users. Common controls include text inputs, email inputs, dropdowns, radio buttons, checkboxes, text areas, and buttons.

### A simple form

```html
<form action="/register" method="post">
    <label for="fullName">Full Name</label>
    <input type="text" id="fullName" name="fullName" required>

    <label for="email">Email Address</label>
    <input type="email" id="email" name="email" required>

    <button type="submit">Submit</button>
</form>
```

### Important form attributes

- `label` describes the field.
- A label's `for` should match the input's `id`.
- `name` identifies the field in submitted form data.
- `required` asks the browser to require a value.
- `type="email"` provides basic browser email-format validation.
- `action` specifies the submission destination.
- `method="post"` requests a POST submission.

A placeholder can provide a hint, but it should not replace a visible label.

### Common input types

| Type | Purpose |
|---|---|
| `text` | General short text |
| `email` | Email address |
| `tel` | Telephone number |
| `password` | Password entry |
| `date` | Date selection |
| `radio` | One choice from a group |
| `checkbox` | One or more choices |
| `file` | File selection |
| `submit` | Submit a form |

### Dropdown

```html
<label for="degree">Degree</label>
<select id="degree" name="degree" required>
    <option value="">Select your degree</option>
    <option value="BE">B.E.</option>
    <option value="BTech">B.Tech.</option>
    <option value="BCA">BCA</option>
    <option value="Other">Other</option>
</select>
```

### Radio buttons

Radio buttons in the same group should share the same `name`:

```html
<p>Preferred Mode</p>
<label><input type="radio" name="mode" value="online" required> Online</label>
<label><input type="radio" name="mode" value="in-person"> In person</label>
```

### Checkboxes

```html
<p>Areas of Interest</p>
<label><input type="checkbox" name="interests" value="frontend"> Frontend</label>
<label><input type="checkbox" name="interests" value="backend"> Backend</label>
<label><input type="checkbox" name="interests" value="database"> Database</label>
```

### Text area

```html
<label for="reason">Why do you want to join?</label>
<textarea id="reason" name="reason" rows="5" required></textarea>
```

**Important:** HTML validation is not a replacement for server-side validation. The sample `action="/register"` will not work as a real registration service until a backend endpoint is implemented. HTML alone does not store submissions in PostgreSQL.

## 11. Tables

Use tables for data arranged in rows and columns—not for the main layout of a web page.

```html
<table>
    <caption>Training Modules</caption>
    <thead>
        <tr>
            <th scope="col">Module</th>
            <th scope="col">Technology</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Web Structure</td>
            <td>HTML</td>
        </tr>
        <tr>
            <td>Web Styling</td>
            <td>CSS</td>
        </tr>
    </tbody>
</table>
```

- `<table>` creates the table.
- `<caption>` describes it.
- `<thead>` groups header rows.
- `<tbody>` groups data rows.
- `<tr>` creates a row.
- `<th>` creates a header cell.
- `<td>` creates a data cell.

## 12. Comments, Entities, IDs, and Classes

### Comments

```html
<!-- Main navigation begins here -->
<nav>...</nav>
```

Comments are not displayed as page content. Do not put passwords or API keys in comments: browser-delivered source is visible to users.

### Common entities

| Character | Entity |
|---|---|
| `&` | `&amp;` |
| `<` | `&lt;` |
| `>` | `&gt;` |
| `"` | `&quot;` |
| `©` | `&copy;` |
| `₹` | `&#8377;` |

Example:

```html
<p>HTML uses &lt;tags&gt; to mark up content.</p>
<p>&copy; 2026 AR INFOTEK</p>
```

### IDs and classes

An `id` should be unique on the page:

```html
<section id="internship">
    <h2>Internship Program</h2>
</section>
```

A class can be reused:

```html
<section class="course-card">Frontend Development</section>
<section class="course-card">Backend Development</section>
```

CSS can later select these elements using `#internship` or `.course-card`.

## 13. Accessibility and Good HTML Practices

1. Use semantic elements where appropriate.
2. Add meaningful `alt` text to informative images.
3. Associate visible labels with form controls.
4. Use headings in a logical order.
5. Use links for navigation and buttons for actions.
6. Use descriptive link text.
7. Ensure controls are keyboard-accessible.
8. Do not rely on color alone to communicate important information.
9. Close and nest elements correctly.
10. Do not include secrets in client-side HTML.
11. Remember that browser validation can be bypassed; validate important data on the server.

---

# 14. Build the AR INFOTEK Internship Homepage

Replace the contents of `index.html` with the following complete example. This stage focuses on HTML structure; it will look mostly unstyled until CSS is added.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Explore the AR INFOTEK web application development internship.">
    <title>AR INFOTEK | Web Development Internship</title>
</head>
<body>
    <header>
        <p>AR INFOTEK</p>
        <h1>Web Application Development Internship</h1>
        <p>Learn by building practical projects.</p>

        <nav aria-label="Main navigation">
            <a href="#about">About</a>
            <a href="#learning">What You Will Learn</a>
            <a href="#registration">Register</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <main>
        <section id="about">
            <h2>Build Your Web Development Skills</h2>
            <p>Learn how web applications are structured and developed through guided practice and projects.</p>
            <p>The learning path begins with HTML and CSS, then moves to JavaScript, React, Node.js, and PostgreSQL.</p>
            <a href="#registration">Register for the Internship</a>
        </section>

        <section id="learning">
            <h2>What You Will Learn</h2>
            <ul>
                <li>HTML: structure web pages</li>
                <li>CSS: style and arrange page content</li>
                <li>Tailwind CSS: build interfaces using utility classes</li>
                <li>JavaScript: add logic and interactivity</li>
                <li>React: build reusable user-interface components</li>
                <li>Node.js: develop server-side application logic</li>
                <li>PostgreSQL: store and query structured data</li>
                <li>Git and GitHub: track and share code</li>
            </ul>
        </section>

        <section id="registration">
            <h2>Internship Registration</h2>
            <p>Complete the form below to provide your registration details.</p>

            <form action="/register" method="post">
                <div>
                    <label for="fullName">Full Name</label>
                    <input type="text" id="fullName" name="fullName" autocomplete="name" required>
                </div>

                <div>
                    <label for="email">Email Address</label>
                    <input type="email" id="email" name="email" autocomplete="email" required>
                </div>

                <div>
                    <label for="mobile">Mobile Number</label>
                    <input type="tel" id="mobile" name="mobile" autocomplete="tel" required>
                </div>

                <div>
                    <label for="college">College Name</label>
                    <input type="text" id="college" name="college" required>
                </div>

                <div>
                    <label for="degree">Degree</label>
                    <select id="degree" name="degree" required>
                        <option value="">Select your degree</option>
                        <option value="BE">B.E.</option>
                        <option value="BTech">B.Tech.</option>
                        <option value="BCA">BCA</option>
                        <option value="BSc">B.Sc.</option>
                        <option value="MCA">MCA</option>
                        <option value="Other">Other</option>
                    </select>
                </div>

                <div>
                    <label for="studyYear">Current Year of Study</label>
                    <select id="studyYear" name="studyYear" required>
                        <option value="">Select your year</option>
                        <option value="1">First year</option>
                        <option value="2">Second year</option>
                        <option value="3">Third year</option>
                        <option value="4">Fourth year</option>
                        <option value="completed">Course completed</option>
                    </select>
                </div>

                <fieldset>
                    <legend>Preferred Training Mode</legend>
                    <label><input type="radio" name="mode" value="online" required> Online</label>
                    <label><input type="radio" name="mode" value="in-person"> In person</label>
                </fieldset>

                <fieldset>
                    <legend>Areas of Interest</legend>
                    <label><input type="checkbox" name="interests" value="frontend"> Frontend development</label>
                    <label><input type="checkbox" name="interests" value="backend"> Backend development</label>
                    <label><input type="checkbox" name="interests" value="database"> Database development</label>
                </fieldset>

                <div>
                    <label for="reason">Why do you want to join?</label>
                    <textarea id="reason" name="reason" rows="5" required></textarea>
                </div>

                <div>
                    <label>
                        <input type="checkbox" name="consent" value="yes" required>
                        I confirm that the details provided are accurate.
                    </label>
                </div>

                <button type="submit">Submit Registration</button>
                <button type="reset">Clear Form</button>
            </form>

            <p>
                Note: This is a frontend example. It will not store or send registrations
                successfully until a backend endpoint is implemented.
            </p>
        </section>
    </main>

    <footer id="contact">
        <h2>Contact AR INFOTEK</h2>
        <p>Hosur, Tamil Nadu, India</p>
        <p><a href="https://arinfotek.co.in/">Visit the AR INFOTEK website</a></p>
        <p>&copy; 2026 AR INFOTEK. All rights reserved.</p>
    </footer>
</body>
</html>
```

## 15. Test Your HTML Page

1. Save the file with **Ctrl + S**.
2. Open `index.html` in a browser.
3. Click each navigation link and confirm it moves to the correct section.
4. Try submitting the form with required fields empty.
5. Enter an invalid email format and observe browser validation.
6. Select a degree, study year, training mode, and areas of interest.
7. Inspect the page source or browser developer tools if something looks wrong.
8. Remember: the form is not connected to a backend yet, so it will not store registration data.

## 16. Common Beginner Errors

### Browser still shows the old page
Save with **Ctrl + S**, then refresh the browser.

### File is not recognized as HTML
Make sure the file is named `index.html`, not `index.html.txt`.

### Image or link does not work
Check the spelling, filename, extension, and relative path in `src` or `href`.

### Tags are incorrectly nested
Close nested elements in reverse order:

```html
<p><strong>Correct nesting</strong></p>
```

### Placeholder used instead of a label
Use a visible label. A placeholder disappears when the user types and is not a reliable label replacement.

### Form data is not saved
HTML alone cannot save data to PostgreSQL. A working application needs a backend, server-side validation, and database integration.

## 17. HTML Quick Reference

| Requirement | Example |
|---|---|
| Heading | `<h1>Heading</h1>` |
| Paragraph | `<p>Paragraph</p>` |
| Link | `<a href="about.html">About</a>` |
| Image | `<img src="photo.jpg" alt="Description">` |
| Unordered list | `<ul><li>Item</li></ul>` |
| Ordered list | `<ol><li>Step</li></ol>` |
| Section | `<section><h2>Title</h2></section>` |
| Text input | `<input type="text" name="name">` |
| Email input | `<input type="email" name="email">` |
| Dropdown | `<select name="degree">...</select>` |
| Text area | `<textarea name="reason"></textarea>` |
| Submit button | `<button type="submit">Submit</button>` |
| Comment | `<!-- Comment -->` |
| Copyright symbol | `&copy;` |

## 18. Recommended Learning Resources

- [MDN HTML overview](https://developer.mozilla.org/en-US/docs/Web/HTML)
- [MDN HTML elements reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element)
- [MDN HTML forms guide](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms)
- [WHATWG HTML Standard](https://html.spec.whatwg.org/)

## Completion Checklist

- [ ] Explain the purpose of HTML.
- [ ] Describe the difference between HTML, CSS, and JavaScript.
- [ ] Create and open an HTML file on Windows 11.
- [ ] Explain `<!DOCTYPE html>`, `<head>`, and `<body>`.
- [ ] Use headings, paragraphs, links, images, and lists.
- [ ] Structure a page with semantic HTML.
- [ ] Explain `id`, `class`, and common attributes.
- [ ] Create a form with labels, text inputs, a dropdown, radio buttons, checkboxes, and a text area.
- [ ] Use basic browser form validation.
- [ ] Explain why a backend is required to store form submissions.
- [ ] Build and test the AR INFOTEK internship homepage.

**Next step:** Use CSS to style the homepage, improve spacing and typography, create a responsive layout, and make the registration form easier to use.
