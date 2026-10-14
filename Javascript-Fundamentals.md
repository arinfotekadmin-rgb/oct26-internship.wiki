# JavaScript Fundamentals
## Beginner Documentation | Windows 11 + VS Code + Browser

---

## 1. Learning Objectives

By the end of this guide, you should be able to:

- Explain what JavaScript does on a webpage.
- Add JavaScript to HTML using a `<script>` element or an external `.js` file.
- Use variables, data types, operators, and template literals.
- Write conditions, loops, and functions.
- Work with arrays and objects.
- Select and update HTML elements using the DOM.
- Respond to user actions using events.
- Read basic errors in the browser console.
- Build a small interactive profile webpage.

---

## 2. What Is JavaScript?

HTML defines the structure and content of a webpage. CSS controls its appearance. JavaScript adds behaviour and interactivity.

| Technology | Main responsibility | Example |
|---|---|---|
| HTML | Structure and content | A heading, paragraph, button |
| CSS | Appearance and layout | Colour, spacing, font size |
| JavaScript | Behaviour and logic | Respond to a click, validate a form, update text |

For example, HTML can create a button. CSS can style it. JavaScript can respond when the user clicks it.

JavaScript runs in modern browsers and can also be used in other environments. This guide focuses on JavaScript in the browser.

---

## 3. Create Your First JavaScript Project

### Step 1: Create a folder

Create a folder named `javascript-learning` and open it in VS Code.

Create these files:

```text
javascript-learning/
├── index.html
└── script.js
```

### Step 2: Add HTML

Enter the following in `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JavaScript Fundamentals</title>
</head>
<body>
    <h1>Learning JavaScript</h1>
    <p>Open the browser console to see the message.</p>

    <script src="script.js"></script>
</body>
</html>
```

### Step 3: Add JavaScript

Enter this in `script.js`:

```javascript
console.log("Hello, JavaScript!");
```

### Step 4: Run the page

1. Save both files.
2. Open `index.html` in a browser.
3. Open Developer Tools (usually `F12` or `Ctrl + Shift + I`).
4. Select the **Console** tab.
5. Look for `Hello, JavaScript!`.

The browser displays the HTML page and runs the linked JavaScript file.

### Understand the HTML script element

```html
<script src="script.js"></script>
```

- `<script>` tells the browser to load or execute JavaScript.
- `src="script.js"` specifies the path to the external JavaScript file.
- `</script>` closes the element.
- Placing the script just before `</body>` is a simple beginner-friendly approach because the HTML elements above it have already been parsed.

Another common approach is to put the script in the `<head>` and use `defer`:

```html
<script src="script.js" defer></script>
```

`defer` tells the browser to run the external script after the HTML has been parsed. Use one of these approaches; you do not need both.

---

## 4. Statements, Comments and Output

A JavaScript statement is an instruction.

```javascript
console.log("Welcome to AR INFOTEK");
console.log(10 + 5);
```

`console.log()` prints information in the browser console. It is especially useful while learning and debugging.

### Comments

Comments are notes for people reading the code. JavaScript does not execute them.

```javascript
// This is a single-line comment.

/*
This is a
multi-line comment.
*/

console.log("JavaScript is running");
```

Use comments to explain why something is done when the reason is not obvious. Avoid comments that merely repeat the code.

### Other ways to show information

```javascript
alert("Welcome!");
```

`alert()` opens a browser dialog. It can be useful for a very small demonstration, but it interrupts the user, so it should not be the main way to communicate with users in a real webpage.

---

## 5. Variables: `let`, `const` and `var`

A variable stores a value that your program can use.

```javascript
let studentName = "Anand";
const companyName = "AR INFOTEK";

console.log(studentName);
console.log(companyName);
```

### `let`

Use `let` when the variable will be reassigned.

```javascript
let score = 10;
score = 15;

console.log(score); // 15
```

### `const`

Use `const` when you do not intend to reassign the variable.

```javascript
const course = "JavaScript Fundamentals";
console.log(course);
```

This is not allowed:

```javascript
const course = "HTML";
course = "CSS"; // TypeError: Assignment to constant variable
```

A `const` variable that refers to an object or array can still have its contents changed. `const` prevents reassignment of the variable itself; it does not automatically make the object immutable.

### `var`

`var` is an older way to declare variables. Modern beginner code generally uses `const` by default and `let` when reassignment is needed.

### Variable naming rules

Good examples:

```javascript
let studentName = "Priya";
let totalMarks = 450;
const maxAttempts = 3;
```

Names are case-sensitive: `studentName` and `studentname` are different identifiers. Use meaningful names and the common camelCase style for variables.

---

## 6. Data Types

JavaScript values have different types.

### String

A string stores text.

```javascript
const name = "Anandraj";
const message = 'Welcome to JavaScript';
```

Strings can use single quotes, double quotes or backticks.

### Number

Numbers include integers and decimal values.

```javascript
const age = 25;
const price = 199.50;
```

### Boolean

A boolean is either `true` or `false`.

```javascript
const isStudent = true;
const isLoggedIn = false;
```

### Undefined

A declared variable without an assigned value is `undefined`.

```javascript
let result;
console.log(result); // undefined
```

### Null

`null` represents an intentionally absent value.

```javascript
const selectedCourse = null;
```

### Array

An array stores an ordered collection of values.

```javascript
const subjects = ["HTML", "CSS", "JavaScript"];
console.log(subjects[0]); // HTML
```

### Object

An object groups related information using key-value pairs.

```javascript
const student = {
    name: "Priya",
    age: 18,
    course: "Web Development"
};

console.log(student.name);
console.log(student.course);
```

### Check a value's type

```javascript
console.log(typeof "Hello"); // string
console.log(typeof 42);      // number
console.log(typeof true);    // boolean
```

One JavaScript quirk: `typeof null` returns `"object"`. This is a long-standing behaviour of the language; it does not mean that `null` is an ordinary object.

---

## 7. Operators

Operators perform calculations, comparisons and logical operations.

### Arithmetic operators

```javascript
const a = 10;
const b = 3;

console.log(a + b);  // 13: addition
console.log(a - b);  // 7: subtraction
console.log(a * b);  // 30: multiplication
console.log(a / b);  // approximately 3.333: division
console.log(a % b);  // 1: remainder
console.log(a ** b); // 1000: exponentiation
```

### Assignment operators

```javascript
let total = 10;

total += 5; // Same as total = total + 5
total -= 2; // Same as total = total - 2

console.log(total); // 13
```

### Comparison operators

```javascript
console.log(5 > 3);   // true
console.log(5 < 3);   // false
console.log(5 >= 5);  // true
console.log(5 === 5); // true
console.log(5 !== 3); // true
```

Prefer `===` (strict equality) and `!==` (strict inequality) in most cases. They compare values without automatically converting between different types.

```javascript
console.log(5 == "5");  // true: converts types
console.log(5 === "5"); // false: different types
```

### Logical operators

```javascript
const hasID = true;
const hasTicket = true;

console.log(hasID && hasTicket); // true: AND
console.log(hasID || hasTicket); // true: OR
console.log(!hasID);              // false: NOT
```

- `&&` means both conditions must be true.
- `||` means at least one condition must be true.
- `!` reverses a boolean value.

---

## 8. Strings and Template Literals

A template literal uses backticks and can insert variables using `${...}`.

```javascript
const name = "Anandraj";
const role = "CEO & Founder";

const profileMessage = `My name is ${name}. I am the ${role} of AR INFOTEK.`;

console.log(profileMessage);
```

The expression inside `${...}` is evaluated and inserted into the string.

You can also perform calculations inside a template literal:

```javascript
const first = 10;
const second = 20;

console.log(`The total is ${first + second}.`);
```

### Useful string properties and methods

```javascript
const course = "JavaScript Fundamentals";

console.log(course.length);
console.log(course.toUpperCase());
console.log(course.toLowerCase());
console.log(course.includes("Script"));
```

- `.length` gives the number of UTF-16 code units in a string.
- `.toUpperCase()` returns an uppercase version.
- `.toLowerCase()` returns a lowercase version.
- `.includes()` checks whether a string contains another string.

String methods generally return a new string; they do not change the original string.

---

## 9. Conditional Statements

Conditions let a program make decisions.

### `if` and `else`

```javascript
const marks = 75;

if (marks >= 90) {
    console.log("Grade A");
} else if (marks >= 60) {
    console.log("Grade B");
} else {
    console.log("Keep practising");
}
```

Explanation:

- `if` checks the first condition.
- `else if` checks another condition if the earlier condition was false.
- `else` runs if none of the earlier conditions was true.
- Curly braces `{}` contain the code for each branch.

### Example: eligibility

```javascript
const age = 18;

if (age >= 18) {
    console.log("Eligible by age");
} else {
    console.log("Not yet eligible by age");
}
```

This is only a programming example; real eligibility rules may require additional conditions.

### Ternary operator

For a short two-way choice, use `condition ? valueIfTrue : valueIfFalse`.

```javascript
const isLoggedIn = true;
const status = isLoggedIn ? "Welcome back" : "Please log in";

console.log(status);
```

Use `if...else` when the decision has several steps or would become difficult to read as a ternary expression.

---

## 10. Loops

Loops repeat instructions.

### `for` loop

```javascript
for (let i = 1; i <= 5; i++) {
    console.log(i);
}
```

This prints the numbers 1 through 5.

- `let i = 1` initialises the counter.
- `i <= 5` is the condition checked before each iteration.
- `i++` increases the counter by one after each iteration.
- The loop stops when the condition becomes false.

### `while` loop

```javascript
let count = 1;

while (count <= 3) {
    console.log(count);
    count++;
}
```

Make sure a loop's condition will eventually become false. Otherwise, you can create an infinite loop.

### Loop through an array

```javascript
const subjects = ["HTML", "CSS", "JavaScript"];

for (const subject of subjects) {
    console.log(subject);
}
```

`for...of` iterates over the values in an iterable, such as an array.

### `forEach()`

```javascript
const skills = ["HTML", "CSS", "JavaScript"];

skills.forEach(function (skill) {
    console.log(skill);
});
```

This runs the callback function once for each array item.

---

## 11. Functions

A function is a reusable block of code.

### Function declaration

```javascript
function greet() {
    console.log("Welcome to AR INFOTEK!");
}

greet();
```

The function is defined first and called using `greet()`.

### Parameters and arguments

```javascript
function greetStudent(name) {
    console.log(`Welcome, ${name}!`);
}

greetStudent("Priya");
greetStudent("Rahul");
```

- `name` is a parameter.
- `"Priya"` and `"Rahul"` are arguments passed to the function.

### Return values

```javascript
function add(a, b) {
    return a + b;
}

const result = add(10, 5);
console.log(result); // 15
```

`return` sends a value back to the code that called the function and ends that function call.

### Arrow functions

```javascript
const multiply = (a, b) => {
    return a * b;
};

console.log(multiply(4, 3)); // 12
```

For a single expression, an arrow function can use an implicit return:

```javascript
const square = number => number * number;

console.log(square(5)); // 25
```

Use regular function declarations while first learning functions, then practise arrow functions.

---

## 12. Arrays

Arrays hold ordered lists of values. Array indexes start at `0`.

```javascript
const skills = ["HTML", "CSS", "JavaScript"];

console.log(skills[0]); // HTML
console.log(skills[1]); // CSS
console.log(skills.length); // 3
```

### Common array methods

```javascript
const skills = ["HTML", "CSS"];

skills.push("JavaScript");
console.log(skills); // ["HTML", "CSS", "JavaScript"]

skills.pop();
console.log(skills); // ["HTML", "CSS"]
```

- `push()` adds an item to the end of an array.
- `pop()` removes the last item and returns it.
- `includes()` checks whether a value exists.
- `indexOf()` returns the first matching index or `-1` if not found.

```javascript
const subjects = ["HTML", "CSS", "JavaScript"];

console.log(subjects.includes("CSS")); // true
console.log(subjects.indexOf("JavaScript")); // 2
```

### `map()`

`map()` creates a new array by transforming each item.

```javascript
const numbers = [1, 2, 3];

const doubled = numbers.map(number => number * 2);

console.log(doubled); // [2, 4, 6]
```

### `filter()`

`filter()` creates a new array containing items that pass a condition.

```javascript
const marks = [35, 72, 90, 48];

const passes = marks.filter(mark => mark >= 50);

console.log(passes); // [72, 90]
```

---

## 13. Objects

Objects group related data and functions.

```javascript
const student = {
    name: "Priya",
    age: 18,
    course: "Web Development"
};

console.log(student.name);
console.log(student["course"]);
```

Both dot notation and bracket notation can access properties.

### Update an object property

```javascript
student.age = 19;
student.city = "Hosur";

console.log(student.age);
console.log(student.city);
```

### Object with a method

```javascript
const profile = {
    name: "Anandraj",
    role: "CEO & Founder",
    introduce() {
        return `I am ${this.name}, ${this.role} of AR INFOTEK.`;
    }
};

console.log(profile.introduce());
```

In this method, `this.name` and `this.role` refer to the object's properties when the method is called as `profile.introduce()`.

---

## 14. The DOM: Connecting JavaScript to HTML

The **Document Object Model (DOM)** is the browser's representation of the HTML page as objects that JavaScript can access and update.

Consider this HTML:

```html
<h1 id="page-title">Original Heading</h1>
<p id="description">Original description.</p>
```

JavaScript can find those elements and change their content.

```javascript
const title = document.getElementById("page-title");
title.textContent = "Updated Heading";
```

### Common DOM methods and properties

| Method or property | Purpose |
|---|---|
| `document.getElementById("id")` | Finds an element by its ID |
| `document.querySelector("selector")` | Finds the first element matching a CSS selector |
| `document.querySelectorAll("selector")` | Finds all elements matching a CSS selector |
| `element.textContent` | Reads or sets text content |
| `element.innerHTML` | Reads or sets HTML markup |
| `element.value` | Reads the value of a form control |
| `element.classList.add("class")` | Adds a class |
| `element.classList.remove("class")` | Removes a class |
| `element.classList.toggle("class")` | Adds the class if absent, or removes it if present |

For plain text, prefer `textContent`. Do not place untrusted user input into `innerHTML`, because doing so can create cross-site scripting (XSS) vulnerabilities.

### Select an element using CSS selector syntax

```javascript
const heading = document.querySelector("h1");
const firstCard = document.querySelector(".card");
```

- `"h1"` selects the first `<h1>` element.
- `".card"` selects the first element whose class includes `card`.
- `"#page-title"` selects the element with ID `page-title`.

---

## 15. Events: Responding to User Actions

An event represents something that happens, such as a click, key press, or form submission.

### Button click example

HTML:

```html
<button id="change-button">Change Message</button>
<p id="message">The message has not changed.</p>
```

JavaScript:

```javascript
const button = document.getElementById("change-button");
const message = document.getElementById("message");

button.addEventListener("click", function () {
    message.textContent = "You clicked the button!";
});
```

Explanation:

- `getElementById()` finds the button and paragraph.
- `addEventListener()` registers a function to run when an event occurs.
- `"click"` is the event name.
- The function inside `addEventListener()` is the event handler.
- `textContent` updates the paragraph's text.

### Common events

| Event | When it occurs |
|---|---|
| `click` | A user clicks an element |
| `input` | The value of an input changes as the user edits it |
| `change` | A form control's value is committed or changed |
| `submit` | A form is submitted |
| `keydown` | A key is pressed |
| `mouseover` | A pointer moves onto an element or one of its descendants |

For accessible interactions, use native buttons and links rather than making arbitrary elements clickable.

---

## 16. Read Input from a Form

HTML:

```html
<label for="student-name">Your name:</label>
<input id="student-name" type="text" placeholder="Enter your name">

<button id="greet-button" type="button">Greet Me</button>

<p id="greeting"></p>
```

JavaScript:

```javascript
const nameInput = document.getElementById("student-name");
const greetButton = document.getElementById("greet-button");
const greeting = document.getElementById("greeting");

greetButton.addEventListener("click", function () {
    const name = nameInput.value.trim();

    if (name === "") {
        greeting.textContent = "Please enter your name.";
        return;
    }

    greeting.textContent = `Hello, ${name}!`;
});
```

Key ideas:

- `.value` reads the input's current value.
- `.trim()` removes whitespace from the beginning and end of a string.
- The `if` statement checks whether the user entered an empty value.
- `return` exits the event handler early.
- A template literal inserts the name into the greeting.

The label's `for` value matches the input's `id`, which helps users and assistive technologies identify the input.

---

## 17. Basic Form Validation

JavaScript can check form input before showing a result. Browser-side checks improve usability but are not a replacement for server-side validation when sending data to a server.

```html
<form id="contact-form">
    <label for="email">Email address:</label>
    <input id="email" name="email" type="email" required>

    <button type="submit">Check Email</button>
    <p id="form-message" aria-live="polite"></p>
</form>
```

```javascript
const form = document.getElementById("contact-form");
const formMessage = document.getElementById("form-message");

form.addEventListener("submit", function (event) {
    event.preventDefault();

    const email = document.getElementById("email").value.trim();

    if (email === "") {
        formMessage.textContent = "Please enter your email address.";
        return;
    }

    formMessage.textContent = "The form input has been received by this demo.";
});
```

- `submit` runs when the form is submitted.
- `event.preventDefault()` stops the browser's default form submission for this demonstration.
- `aria-live="polite"` helps assistive technology announce updates to the message.
- This demo does not send or store the email address.

The `type="email"` and `required` attributes also provide built-in browser validation.

---

## 18. Combining JavaScript with CSS Classes

JavaScript can add or remove CSS classes to change a page's appearance.

HTML:

```html
<p id="status-message" class="status">Welcome to the course.</p>
<button id="toggle-button" type="button">Toggle Highlight</button>
```

CSS in a `style.css` file:

```css
.status {
    padding: 12px;
    background-color: #f1f5f9;
    color: #0f172a;
}

.highlight {
    background-color: #dbeafe;
    color: #1d4ed8;
    font-weight: bold;
}
```

Link the stylesheet in the HTML `<head>`:

```html
<link rel="stylesheet" href="style.css">
```

JavaScript:

```javascript
const statusMessage = document.getElementById("status-message");
const toggleButton = document.getElementById("toggle-button");

toggleButton.addEventListener("click", function () {
    statusMessage.classList.toggle("highlight");
});
```

When the button is clicked, `highlight` is added if it is absent and removed if it is present.

The same concept can be used with Tailwind classes, but for beginner exercises it is useful to understand how JavaScript and CSS work together.

---

## 19. JavaScript and Tailwind CSS Together

If a page already loads Tailwind's browser CDN, JavaScript can toggle Tailwind classes.

HTML:

```html
<div id="profile-card" class="rounded-xl bg-white p-6 shadow">
    <h2 class="text-xl font-bold">Anandraj</h2>
    <p class="mt-2 text-slate-600">CEO &amp; Founder, AR INFOTEK</p>
</div>

<button id="highlight-card" type="button"
        class="mt-4 rounded-lg bg-blue-700 px-4 py-2 text-white">
    Highlight Profile
</button>
```

JavaScript:

```javascript
const profileCard = document.getElementById("profile-card");
const highlightButton = document.getElementById("highlight-card");

highlightButton.addEventListener("click", function () {
    profileCard.classList.toggle("ring-4");
    profileCard.classList.toggle("ring-orange-400");
});
```

The button toggles two Tailwind utility classes. The Tailwind browser script must be loaded for these utilities to have their intended styling.

---

## 20. Scope and Basic Debugging

### Scope

Scope describes where a variable can be accessed.

```javascript
const course = "JavaScript";

function showCourse() {
    const topic = "Variables";
    console.log(course);
    console.log(topic);
}

showCourse();

// console.log(topic); // ReferenceError: topic is not defined here
```

- `course` is declared outside the function and can be accessed inside it.
- `topic` is declared inside the function and is only available within that function's scope.

### Common errors

**ReferenceError:** A variable or function name is not available where it is used.

```javascript
console.log(studentName); // Error if studentName has not been declared
```

**SyntaxError:** The code's syntax is invalid.

```javascript
if (true {
    console.log("Missing closing parenthesis");
}
```

**TypeError:** An operation is attempted on a value that does not support it.

### Debugging checklist

1. Open the browser Developer Tools with `F12` or `Ctrl + Shift + I`.
2. Select **Console**.
3. Read the error message and the file/line number.
4. Check spelling and capitalisation.
5. Check quotation marks, parentheses, braces and semicolons.
6. Confirm that the JavaScript file path in the HTML is correct.
7. Use `console.log()` to inspect values while debugging.

Semicolons are commonly used at the end of statements in these examples. JavaScript can insert some semicolons automatically, but consistent use helps beginners read code.

---

## 21. Mini Project: Interactive AR INFOTEK Profile

Create these files:

```text
javascript-profile/
├── index.html
├── style.css
└── script.js
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Anandraj | AR INFOTEK</title>
    <link rel="stylesheet" href="style.css">
    <script src="script.js" defer></script>
</head>
<body>
    <main class="profile-card">
        <p class="eyebrow">AR INFOTEK</p>
        <h1>Anandraj</h1>
        <p class="role">CEO &amp; Founder</p>

        <p>
            Building practical learning experiences in technology
            and software development.
        </p>

        <label for="visitor-name">Your name</label>
        <input id="visitor-name" type="text" placeholder="Enter your name">

        <button id="greet-button" type="button">Personalise Greeting</button>
        <p id="greeting" aria-live="polite">Welcome!</p>

        <button id="theme-button" type="button">Toggle Card Highlight</button>

        <a href="https://arinfotek.co.in/">Visit AR INFOTEK</a>
    </main>
</body>
</html>
```

### `style.css`

```css
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    min-height: 100vh;
    display: grid;
    place-items: center;
    padding: 24px;
    background: #f1f5f9;
    color: #0f172a;
    font-family: Arial, sans-serif;
    line-height: 1.6;
}

.profile-card {
    width: 100%;
    max-width: 560px;
    padding: 32px;
    background: white;
    border: 1px solid #e2e8f0;
    border-radius: 16px;
    box-shadow: 0 10px 30px rgb(15 23 42 / 10%);
}

.eyebrow {
    color: #c2410c;
    font-size: 0.85rem;
    font-weight: bold;
    letter-spacing: 0.12em;
    text-transform: uppercase;
}

h1 {
    margin-bottom: 0;
    font-size: 2.25rem;
}

.role {
    margin-top: 4px;
    color: #475569;
    font-weight: bold;
}

label {
    display: block;
    margin-top: 20px;
    font-weight: bold;
}

input {
    width: 100%;
    margin-top: 6px;
    padding: 10px;
    border: 1px solid #cbd5e1;
    border-radius: 8px;
    font: inherit;
}

button,
a {
    display: inline-block;
    margin-top: 12px;
    padding: 10px 16px;
    border: 0;
    border-radius: 8px;
    background: #1d4ed8;
    color: white;
    font: inherit;
    text-decoration: none;
    cursor: pointer;
}

button:hover,
a:hover {
    background: #1e40af;
}

button:focus-visible,
a:focus-visible,
input:focus-visible {
    outline: 3px solid #fb923c;
    outline-offset: 2px;
}

.profile-card.highlighted {
    border-color: #fb923c;
    box-shadow: 0 0 0 4px #fed7aa;
}

#greeting {
    min-height: 1.6em;
    font-weight: bold;
}

@media (max-width: 480px) {
    .profile-card {
        padding: 20px;
    }

    h1 {
        font-size: 1.8rem;
    }
}
```

### `script.js`

```javascript
const nameInput = document.getElementById("visitor-name");
const greetButton = document.getElementById("greet-button");
const greeting = document.getElementById("greeting");

const themeButton = document.getElementById("theme-button");
const profileCard = document.querySelector(".profile-card");

greetButton.addEventListener("click", function () {
    const visitorName = nameInput.value.trim();

    if (visitorName === "") {
        greeting.textContent = "Please enter your name first.";
        return;
    }

    greeting.textContent = `Welcome to AR INFOTEK, ${visitorName}!`;
});

themeButton.addEventListener("click", function () {
    profileCard.classList.toggle("highlighted");
});
```

### How to run the project

1. Create the three files in the same folder.
2. Copy each code block into the matching file.
3. Save all files.
4. Open `index.html` in your browser.
5. Enter a name and click **Personalise Greeting**.
6. Click **Toggle Card Highlight**.
7. Test the form with an empty name and with a name containing spaces.

This project uses plain JavaScript. It does not require npm or Vite.

### Mini-project concepts

- `defer` ensures the external script runs after the HTML has been parsed.
- `getElementById()` and `querySelector()` select elements.
- `addEventListener()` responds to clicks.
- `.value` reads the input.
- `.trim()` removes surrounding whitespace.
- `if` checks for an empty name.
- `textContent` updates the greeting safely as text.
- `classList.toggle()` adds or removes a CSS class.
- The CSS class `.highlighted` changes the card's appearance.

The profile description is sample copy. Replace it with accurate, approved details before publishing.

---

## 22. Practice Exercises

Complete these exercises in order.

### Exercise 1 — Variables
Create variables for a student's name, age, and course. Print them using `console.log()`.

### Exercise 2 — Calculations
Create two number variables. Print their sum, difference, product and quotient.

### Exercise 3 — Conditions
Store a student's mark. Print `"Pass"` when the mark is at least 50; otherwise print `"Needs more practice"`.

### Exercise 4 — Loops
Print numbers 1 through 10 using a `for` loop.

### Exercise 5 — Functions
Write a function `square(number)` that returns the square of a number.

### Exercise 6 — Arrays
Create an array of five skills. Print each skill using `for...of`.

### Exercise 7 — Objects
Create an object containing a student's name, course and age. Print each property.

### Exercise 8 — DOM
Create a paragraph and a button. When the button is clicked, change the paragraph's text.

### Exercise 9 — Input
Create a text input and button. Display a greeting using the entered name.

### Exercise 10 — Mini project
Complete the interactive AR INFOTEK profile project. Add one extra feature of your own, such as a button that shows or hides a short description.

---

## 23. Quick Reference

| Concept | Example |
|---|---|
| Print to console | `console.log("Hello")` |
| Declare a changeable variable | `let score = 10` |
| Declare a non-reassignable variable | `const name = "Priya"` |
| Strict equality | `a === b` |
| Condition | `if (score >= 50) { ... }` |
| Loop | `for (let i = 0; i < 5; i++) { ... }` |
| Function | `function greet() { ... }` |
| Arrow function | `const add = (a, b) => a + b` |
| Array | `const skills = ["HTML", "CSS"]` |
| Object | `const student = { name: "Priya" }` |
| Find element by ID | `document.getElementById("title")` |
| Find element by selector | `document.querySelector(".card")` |
| Update text | `element.textContent = "Updated"` |
| Listen for a click | `button.addEventListener("click", handler)` |
| Read input | `input.value` |
| Add/remove a class | `element.classList.toggle("active")` |
| Debug | `console.log(variable)` |

---

## 24. Official References

- MDN JavaScript Guide: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide
- MDN JavaScript reference: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference
- MDN DOM introduction: https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction
- MDN browser Developer Tools: https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Tools_and_setup/What_are_browser_developer_tools

These resources explain the language and browser APIs in greater depth.

---

## 25. Final Checklist

- [ ] I can explain the role of JavaScript in a webpage.
- [ ] I can connect an external JavaScript file to HTML.
- [ ] I understand `let`, `const`, common data types and operators.
- [ ] I can write conditions, loops and functions.
- [ ] I can work with arrays and objects.
- [ ] I can select HTML elements through the DOM.
- [ ] I can respond to clicks and read form input.
- [ ] I can update text and CSS classes using JavaScript.
- [ ] I can use the browser console to find errors.
- [ ] I can complete the interactive profile project without npm or Vite.

**AR INFOTEK learning tip:** Write and test one small example at a time. Predict the result before running the code, then use the browser console to check your understanding.
