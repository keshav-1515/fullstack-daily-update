# Day 02 — HTML Fundamentals

> Full-Stack Development Journey | Technical Interview Revision Notes

These notes include practical experiments, technical definitions, important concepts, and doubts resolved while learning HTML.

## Learning Objectives

- Understand the fundamentals of HTML.
- Understand how browsers interpret and render HTML.
- Learn HTML tags, elements, and attributes.
- Understand how HTML forms communicate with the backend.
- Learn the importance of Semantic HTML.

---

## 1. What is HTML?

HTML stands for **HyperText Markup Language**.

It is a markup language used to define the structure, content, and meaning of a webpage.

HTML is not a programming language because it does not independently implement general programming logic, calculations, or conditional statements.

| Technology | Responsibility |
|---|---|
| HTML | Structure and content |
| CSS | Styling and appearance |
| JavaScript | Behaviour and interactivity |

### Meaning of HTML

- **HyperText:** Text containing hyperlinks that allow navigation between webpages or documents.
- **Markup:** Describes the structure and meaning of content using tags.
- **Language:** A standardized set of syntax and rules.

---

## 2. Basic HTML Document Structure

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <title>My First Website</title>
    </head>
    <body>
        <h1>My First Heading</h1>
        <p>My First Paragraph</p>
    </body>
</html>
```

| Component | Purpose |
|---|---|
| `<!DOCTYPE html>` | Enables Standards Mode |
| `<html>` | Root element of the HTML document |
| `<head>` | Contains document information and metadata |
| `<title>` | Defines the document title |
| `<body>` | Contains visible webpage content |
| `<h1>` | Defines a main heading |
| `<p>` | Defines a paragraph |

### Important Observation

The `<title>` element displays the document title in the browser tab, whereas `<h1>` displays a heading inside the webpage.

---

## 3. DOCTYPE Declaration

```html
<!DOCTYPE html>
```

DOCTYPE is a document type declaration that instructs the browser to use Standards Mode.

### Important Points

- It is a declaration, not an HTML tag.
- It does not require a closing tag.
- It should appear at the beginning of an HTML document.
- It helps browsers follow modern web standards.

### Standards Mode vs Quirks Mode

| Standards Mode | Quirks Mode |
|---|---|
| Follows modern web standards | Emulates older browser behaviour |
| Predictable rendering | May cause unexpected layouts |
| Recommended for modern websites | Mainly for backward compatibility |

---

## 4. Browser Compatibility Mode

The browser's rendering mode can be checked using this JavaScript property:

```javascript
document.compatMode
```

| Returned Value | Meaning |
|---|---|
| `CSS1Compat` | Standards Mode or Almost Standards Mode |
| `BackCompat` | Quirks Mode |

### With Modern DOCTYPE

```text
<!DOCTYPE html>
        ↓
Standards Mode
        ↓
CSS1Compat
```

### Without DOCTYPE

```text
No DOCTYPE
        ↓
Quirks Mode
        ↓
BackCompat
```

`document.compatMode` is a read-only property. It reports the rendering mode but does not change it.

The detailed differences between these modes will become more relevant when learning CSS.

---

## 5. What is Rendering?

Rendering is the process through which a browser converts webpage resources into visible content on the user's screen.

```text
HTML Source Code
        ↓
Browser Reads and Interprets HTML
        ↓
Browser Calculates Layout and Appearance
        ↓
Browser Draws Content
        ↓
Visible Webpage
```

### Important Understanding

| Component | Responsibility |
|---|---|
| VS Code | Writing and editing code |
| HTML file | Describing webpage content |
| Browser | Interpreting and rendering the webpage |

HTML cannot render itself. The browser is responsible for rendering.

Examples of browsers include Chrome, Firefox, Edge, and Safari.

---

## 6. HTML Tags, Elements, and Attributes

### HTML Tag

A tag is a markup construct enclosed in angle brackets.

```html
<p>
```

### HTML Element

An element generally consists of an opening tag, content, and a closing tag.

```html
<p>Hello World</p>
```

```text
<p>       Hello World       </p>
Opening     Content         Closing
  Tag                         Tag
```

### HTML Attribute

An attribute provides additional information or configuration for an HTML element.

```html
<input type="text" name="username">
```

Here, `type` and `name` are attributes.

### Void Elements

Some HTML elements do not contain content or require closing tags.

Examples:

```html
<br>
<hr>
<img src="photo.jpg" alt="Profile photo">
<input type="text">
```

---

## 7. Headings and Paragraphs

HTML provides six levels of headings.

```html
<h1>Heading Level 1</h1>
<h2>Heading Level 2</h2>
<h3>Heading Level 3</h3>
<h4>Heading Level 4</h4>
<h5>Heading Level 5</h5>
<h6>Heading Level 6</h6>

<p>This is a paragraph.</p>
```

Heading levels represent the hierarchy of webpage content, not simply different text sizes.

---

## 8. Text Formatting

| Tag | Purpose |
|---|---|
| `<strong>` | Indicates strong importance |
| `<em>` | Indicates emphasis |
| `<b>` | Draws attention to text |
| `<i>` | Represents alternate voice or terminology |
| `<mark>` | Highlights relevant text |
| `<br>` | Creates a line break |
| `<hr>` | Represents a thematic break |

Examples:

```html
<p>I am learning <strong>HTML</strong>.</p>

<p>This is <em>important</em>.</p>
```

---

## 9. Hyperlinks

Hyperlinks allow users to navigate between webpages or resources.

```html
<a href="https://github.com">Visit GitHub</a>
```

| Attribute | Purpose |
|---|---|
| `href` | Specifies the destination |
| `target` | Specifies where to open the linked resource |

Example:

```html
<a href="https://github.com"
   target="_blank"
   rel="noopener">
    Visit GitHub
</a>
```

`target="_blank"` generally opens the link in a new browser tab.

---

## 10. HTML Lists

### Unordered List

```html
<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>
```

### Ordered List

```html
<ol>
    <li>Learn HTML</li>
    <li>Learn CSS</li>
    <li>Learn JavaScript</li>
</ol>
```

| Tag | Purpose |
|---|---|
| `<ul>` | Unordered list |
| `<ol>` | Ordered list |
| `<li>` | List item |

---

## 11. HTML Tables

Tables are used to represent structured tabular data.

```html
<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Department</th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <td>Student 1</td>
            <td>CSE</td>
        </tr>
    </tbody>
</table>
```

| Tag | Purpose |
|---|---|
| `<table>` | Defines a table |
| `<thead>` | Groups header rows |
| `<tbody>` | Groups body rows |
| `<tr>` | Defines a table row |
| `<th>` | Defines a header cell |
| `<td>` | Defines a data cell |

---

## 12. HTML Forms

An HTML form is used to collect user input and submit information for processing.

Common applications include:

- Login pages
- Registration pages
- Search fields
- Contact forms
- Feedback forms

### Example

```html
<form action="process.php" method="POST">
    <label for="fname">First Name:</label>
    <input type="text" id="fname" name="first-name">

    <br><br>

    <label for="email">Email:</label>
    <input type="email" id="email" name="email">

    <br><br>

    <button type="submit">Submit</button>
</form>
```

### Important Form Attributes

| Attribute | Purpose |
|---|---|
| `action` | Specifies where form data is submitted |
| `method` | Specifies the HTTP method |
| `type` | Specifies the kind of input control |
| `name` | Identifies the input during form submission |
| `id` | Identifies an element within the document |
| `for` | Associates a label with an input |
| `placeholder` | Displays a temporary input hint |
| `required` | Requires input before normal form submission |
| `value` | Specifies an input's value or initial value |

---

## 13. Understanding the `name` Attribute

One important doubt during learning was why the `name` attribute is necessary when the `type` attribute already exists.

```html
<input type="text" name="first-name">
```

### Difference

- `type="text"` tells the browser what kind of input control to display.
- `name="first-name"` identifies the submitted information.

Suppose the user enters `Ram`. The browser represents the submitted information as:

```text
first-name = Ram
```

Here:

- Key: `first-name`
- Value: `Ram`

### Without the `name` Attribute

```html
<input type="text">
```

The input field still appears, and the user can enter information. However, its value is not included in normal HTML form submission because it has no `name`.

### Future Backend Implementation

In Python Flask, submitted data can be accessed using:

```python
first_name = request.form["first-name"]
```

This Flask example is for future reference. Backend implementation has not yet been completed.

---

## 14. GET vs POST in HTML Forms

This topic connects HTML forms with the HTTP methods studied during Day 1.

| GET | POST |
|---|---|
| Typically used to retrieve information | Used to submit information for processing |
| Form data appears in the URL query string | Form data is sent in the request body |
| Suitable for search forms | Suitable for registration and login submissions |

POST does not automatically encrypt data. HTTPS is required to protect data during transmission.

### Form Submission Flow

```text
User Enters Information
          ↓
User Submits Form
          ↓
Browser Creates HTTP Request
          ↓
Backend Receives Data
          ↓
Backend Processes Data
          ↓
Server Returns HTTP Response
```

---

## 15. Practical Experiment — Form Submission Error

### Objective

Understand what happens when an HTML form is submitted without an available backend.

### Implementation

A form was created using an `action` pointing to `Process.php` and the POST method.

```html
<form action="Process.php" method="POST">
    <label>First Name:</label>
    <input type="text" name="first-name">
</form>
```

### Observation

After entering `hi` in the input field and pressing Enter, the browser attempted to open `Process.php`.

The following error appeared:

```text
ERR_FILE_NOT_FOUND
```

### Reason

- Pressing Enter triggered form submission.
- The browser checked the `action` attribute.
- The destination file was unavailable.
- The HTML document was opened locally rather than through a configured backend server.

### Learning Outcome

HTML can create forms and collect input, but server-side processing requires an appropriate backend.

Creating a PHP file alone is not sufficient to execute PHP code.

Since my Full-Stack roadmap uses Python and Flask, PHP implementation is not required at this stage.

---

## 16. HTML Input Types

| Input Type | Purpose |
|---|---|
| `text` | Normal text |
| `password` | Password input |
| `email` | Email address |
| `number` | Numeric input |
| `date` | Date selection |
| `checkbox` | Independent option selection |
| `radio` | Single selection within a group |
| `file` | File selection |
| `submit` | Form submission |

Other useful form elements:

```html
<textarea name="message"></textarea>

<select name="department">
    <option value="cse">CSE</option>
    <option value="ece">ECE</option>
</select>

<button type="submit">Submit</button>
```

---

## 17. HTML Images

Images are added using the `<img>` element.

```html
<img src="photo.jpg" alt="Profile photo">
```

| Attribute | Purpose |
|---|---|
| `src` | Specifies the image location |
| `alt` | Provides alternative text |
| `width` | Specifies image width |
| `height` | Specifies image height |

### Controlling Image Dimensions

```html
<img src="photo.jpg"
     alt="Profile photo"
     width="300">
```

Specifying only the width normally preserves the image's original proportions.

Incorrectly specifying both width and height can distort an image.

Advanced image styling and responsive sizing will be studied during CSS.

---

## 18. Block and Inline Elements

### Block Elements

By default, block elements generally begin on a new line and occupy the available width.

Examples:

- `<div>`
- `<h1>`
- `<p>`
- `<section>`

### Inline Elements

Inline elements generally remain within the current line of text.

Examples:

- `<span>`
- `<a>`
- `<strong>`
- `<em>`

| Block | Inline |
|---|---|
| Generally starts on a new line | Generally stays within the current line |
| Generally occupies available width | Generally occupies the required space |
| Example: `<div>` | Example: `<span>` |

These default behaviours can be modified using CSS.

---

## 19. Semantic HTML

Semantic HTML uses meaningful elements that describe the purpose of webpage content.

### Non-Semantic HTML

```html
<div>My Website</div>
<div>Navigation Links</div>
<div>Main Content</div>
<div>Copyright</div>
```

### Semantic HTML

```html
<header>My Website</header>
<nav>Navigation Links</nav>
<main>Main Content</main>
<footer>Copyright</footer>
```

### Important Semantic Elements

| Element | Purpose |
|---|---|
| `<header>` | Introductory content |
| `<nav>` | Navigation links |
| `<main>` | Main webpage content |
| `<section>` | Groups related content |
| `<article>` | Independent content |
| `<aside>` | Additional related content |
| `<footer>` | Footer information |

### Advantages

- Improves code readability.
- Improves maintainability.
- Helps search engines understand content.
- Improves accessibility.
- Provides meaningful document structure.

Semantic elements describe content but do not automatically create advanced visual layouts.

---

## 20. HTML Comments

Comments are used to document code and are not rendered as visible webpage content.

```html
<!-- This is an HTML comment -->
```

Comments can still be viewed through the webpage source code.

Sensitive information should never be stored in HTML comments.

---

## 21. HTML Quotations — Optional Reference

| Tag | Purpose |
|---|---|
| `<blockquote>` | Extended quotation |
| `<q>` | Short inline quotation |
| `<cite>` | Title of a creative work |
| `<abbr>` | Abbreviation |

Detailed quotation elements are a lower priority during initial Full-Stack learning.

---

## 22. Important Doubts Resolved

| Question | Understanding |
|---|---|
| Why is HTML a markup language? | It describes content using markup rather than general programming logic. |
| Where does the title appear? | In the browser tab. |
| Why do we use DOCTYPE? | To enable Standards Mode. |
| What is rendering? | Converting webpage resources into visible content. |
| Who renders HTML? | The browser. |
| What is `CSS1Compat`? | A compatibility value indicating non-Quirks Mode. |
| What is `BackCompat`? | A compatibility value indicating Quirks Mode. |
| Why do we use forms? | To collect and submit user input. |
| Why do we use the `action` attribute? | To specify the submission destination. |
| Why do we use the `name` attribute? | To identify submitted input data. |
| Why did `Process.php` produce an error? | The requested destination was unavailable. |
| Why is Semantic HTML important? | It describes the meaning and purpose of content. |

---

## 23. Interview Questions and Answers

### Q1. Is HTML a programming language?

No. HTML is a markup language used to describe webpage structure and content.

### Q2. What is the difference between a tag and an element?

A tag is an individual markup construct. An element is the document component represented by the markup, including its content where applicable.

### Q3. What is the purpose of DOCTYPE?

It instructs the browser to use Standards Mode.

### Q4. What is the difference between `head` and `body`?

The `head` contains document information and metadata. The `body` contains the webpage's visible content.

### Q5. What is the difference between `title` and `h1`?

The `title` defines the document title, while `h1` defines a main heading within the webpage.

### Q6. What is browser rendering?

The process of converting webpage resources into visible content.

### Q7. What is the difference between `action` and `method`?

`action` specifies where form data is submitted. `method` specifies the HTTP method used.

### Q8. What is the difference between `type` and `name`?

`type` determines the input control. `name` identifies its value during form submission.

### Q9. What happens if an input does not have a `name`?

Its value is not included in normal HTML form submission.

### Q10. Can HTML independently authenticate a user?

No. Authentication against stored credentials requires application logic, typically implemented on the backend.

### Q11. What is Semantic HTML?

The practice of using meaningful HTML elements that describe the purpose of content.

### Q12. What is the difference between `div` and `span`?

`div` is a general-purpose block container by default. `span` is a general-purpose inline container by default.

### Q13. Why is the `alt` attribute important?

It provides alternative text for images and improves accessibility.

### Q14. Does POST encrypt form data?

No. HTTPS provides encryption during transmission.

### Q15. What is a void element?

An HTML element that cannot contain child content and does not have a closing tag, such as `img`, `br`, or `input`.

---

## 24. Last-Minute Interview Revision

```text
HTML         → Structure and meaning
CSS          → Styling
JavaScript   → Behaviour

DOCTYPE      → Standards Mode
CSS1Compat   → Non-Quirks Mode
BackCompat   → Quirks Mode

Browser      → Rendering
Title        → Browser tab
Body         → Visible webpage content

Form         → Collects and submits input
Action       → Submission destination
Method       → HTTP method
Type         → Input control
Name         → Submitted data identifier

GET          → URL query string
POST         → Request body
HTTPS        → Encryption during transmission

src          → Image location
alt          → Alternative text

Semantic     → Meaningful elements
div          → General block container
span         → General inline container
```

---

## 25. Learning Resources

- Traversy Media — HTML Crash Course for Absolute Beginners
- W3Schools — HTML Tutorial
- MDN Web Docs — HTML Documentation
- Chrome DevTools
- VS Code

---

## 26. Learning Progress

- [x] HTML fundamentals
- [x] HTML document structure
- [x] DOCTYPE and browser rendering concepts
- [x] Basic HTML webpage experiment
- [x] HTML forms and submission attributes
- [x] Form submission error experiment
- [x] Introduction to images
- [x] Introduction to Semantic HTML
- [ ] Independent practice of all HTML elements
- [ ] Block and inline elements practical verification
- [ ] Personal portfolio using only HTML
- [ ] HTML knowledge assessment
- [ ] CSS fundamentals

---

## Conclusion

Day 2 focused on understanding HTML fundamentals, webpage structure, browser rendering, and form submission.

The most important practical learning was understanding how HTML forms connect frontend input with backend processing.

The next objective is to strengthen HTML through independent implementation before proceeding to CSS.

**Learning approach:** Understand → Implement → Experiment → Analyze → Document.
