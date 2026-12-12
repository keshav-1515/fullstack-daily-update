# Day 3: CSS Fundamentals

> Full-Stack Development Learning Journey | Beginner Revision Notes

Day 3 focused on the foundations of CSS and on applying styles to an HTML practice page. These notes separate the concepts I studied from the features that are visible in my practice files. They record learning progress, not mastery.

## Learning overview

| Item | Details |
| --- | --- |
| Course | CSS Crash Course for Absolute Beginners |
| Instructor | Traversy Media |
| Duration | Approximately 1 hour 25 minutes |
| Status | Completed |
| Video | [Watch on YouTube](https://www.youtube.com/watch?v=yfoY53QXEnI) |

### Current learning status

| Status | Topics |
| --- | --- |
| Studied | CSS syntax, three ways to apply CSS, selectors, colours, typography, units, box model, cascade, pseudo-classes, relative paths and background images |
| Practically implemented | External CSS, containers, element and class selectors, a descendant selector, colours, fonts, spacing, borders, rounded corners, centred container width, links, categories and image-based list markers |
| Further revision required | Independent use of inline and internal CSS, deeper cascade and specificity rules, responsive sizing, advanced selectors and larger page layouts |

---

## 1. Introduction to CSS

CSS stands for **Cascading Style Sheets**. It controls the presentation of HTML content.

HTML describes the structure and meaning of a page. CSS controls how that structure looks.

| HTML | CSS |
| --- | --- |
| Creates headings, paragraphs, links, forms and containers | Controls colours, fonts, spacing, borders and layout |
| Describes content and structure | Describes presentation |

Example:

```html
<h1>Hello World</h1>
```

```css
h1 {
    color: red;
    text-align: center;
}
```

The HTML creates the heading. The CSS changes its appearance.

## 2. CSS syntax

A basic CSS rule contains a selector and a declaration block:

```css
p {
    color: #131313;
    font-size: 18px;
}
```

| Part | Example | Purpose |
| --- | --- | --- |
| Selector | `p` | Selects the HTML elements to style |
| Property | `color` | Identifies the visual feature to change |
| Value | `#131313` | Specifies the setting for the property |
| Declaration | `color: #131313;` | Combines a property and value |
| Declaration block | `{ ... }` | Groups declarations for the selector |

A colon separates the property from its value. A semicolon ends a declaration.

## 3. Ways to apply CSS

### Inline CSS

Inline CSS is written in an element's `style` attribute:

```html
<p style="color: blue;">Inline style example</p>
```

It can be useful for a small experiment, but repeated inline styles are difficult to maintain.

### Internal CSS

Internal CSS is placed inside a `<style>` element, normally in the document `<head>`:

```html
<head>
    <style>
        p {
            color: blue;
        }
    </style>
</head>
```

It applies to that HTML document.

### External CSS

External CSS is stored in a separate file:

```html
<link rel="stylesheet" type="text/css" href="style.css">
```

The practice page uses this external stylesheet approach. Keeping styles in `style.css` separates presentation from HTML structure and makes the styles easier to reuse and update.

## 4. Containers and selectors

### HTML `div` containers

A `div` is a general block container used to group related HTML elements:

```html
<div class="header">
    <h1>Hello World</h1>
    <p>Paragraph content</p>
</div>
```

The class gives CSS a way to style this group.

### Element selectors

An element selector targets every matching HTML element:

```css
body {
    background-color: hsl(0, 16%, 94%);
}

a {
    text-decoration: none;
}
```

### Class selectors

A class selector begins with a period and targets elements whose `class` attribute contains that name:

```css
.header {
    background-color: #b81515;
}
```

The HTML uses the class without the period:

```html
<div class="header">
```

### Descendant selectors

A descendant selector targets matching elements inside another selected element:

```css
.categories ul {
    padding-left: 20px;
}

.categories li {
    padding-bottom: 8px;
}
```

These rules affect `ul` and `li` elements inside an element with the `categories` class.

## 5. Colours and typography

### Background and text colours

`background-color` controls the background. `color` controls the foreground text colour.

```css
body {
    background-color: hsl(0, 16%, 94%);
    color: #131313;
}
```

The body background covers the page canvas. A container can set its own background and visually cover the body colour within that container:

```css
.header {
    background-color: #b81515;
}
```

### HEX colours

HEX colours use hexadecimal red, green and blue values:

```css
color: #131313;
background-color: #b81515;
```

The short form `#000` means black and `#fff` means white.

### HSL colours

HSL represents hue, saturation and lightness:

```css
background-color: hsl(0, 16%, 94%);
```

- **Hue** selects a position on the colour wheel.
- **Saturation** controls colour intensity.
- **Lightness** controls how dark or light the colour is.

### Font properties

```css
body {
    font-family: Arial, Helvetica, sans-serif;
    font-size: 26px;
    font-weight: normal;
    line-height: 1.5;
}
```

| Property | Purpose |
| --- | --- |
| `font-family` | Provides an ordered list of preferred fonts |
| `font-size` | Sets the text size |
| `font-weight` | Controls how light or bold text appears |
| `line-height` | Controls the vertical distance between lines of text |

If Arial is unavailable, the browser tries Helvetica and then a generic sans-serif font.

## 6. CSS units

### Pixels

`px` is an absolute CSS length unit:

```css
font-size: 26px;
padding: 20px;
```

It provides a fixed CSS-pixel value, although the physical size on a screen can still depend on the device and browser scaling.

### `em` units

`em` is a relative unit connected to font size.

If an element's computed font size is 20 pixels:

```css
padding: 1.5em;
```

The padding is:

```text
1.5 × 20px = 30px
```

When `em` is used for `font-size` itself, it is calculated relative to the inherited font size from the parent. For many other properties, it is calculated using the element's own computed font size.

| Absolute-style unit | Relative unit |
| --- | --- |
| `px` uses a CSS-pixel length | `em` changes with font size |
| Useful for exact small values | Useful when spacing should scale with text |

## 7. CSS Box Model

Every rendered element can be understood as a box with four layers:

```text
Margin
└── Border
    └── Padding
        └── Content
```

| Layer | Meaning |
| --- | --- |
| Content | The text, image or child content |
| Padding | Space between content and border |
| Border | Line surrounding the padding and content |
| Margin | Space outside the border |

### Margin versus padding

- **Padding** creates space inside the border.
- **Margin** creates space outside the border and separates the element from nearby elements.

```css
.header-1 {
    border: 3px dotted #ccc;
    padding: 20px;
    margin: 20px 0;
}
```

### Borders and rounded corners

```css
.categories {
    border: 1px #ccc solid;
    padding: 10px;
    border-radius: 15px;
}
```

`border-radius` rounds the corners of the element's border box.

### Shorthand properties

Shorthand sets several related values in one declaration:

```css
padding: 20px;
margin: 20px 0;
border: 1px #ccc solid;
```

- `padding: 20px` sets all four sides.
- `margin: 20px 0` sets top and bottom to 20 pixels, and left and right to 0.
- `border` combines width, colour and style.

## 8. Width, automatic margins and alignment

The practice container uses:

```css
.container {
    width: 80%;
    margin: auto;
}
```

The container occupies 80% of the available width. Automatic left and right margins share the remaining horizontal space, which centres the block when it has a width smaller than its containing block.

Text alignment is separate from block centring:

```css
.categories {
    text-align: center;
}
```

`text-align: center` centres inline content, including text, within the categories box. It does not set the width of the categories container.

## 9. CSS Cascade and overriding

The word **cascading** refers to how the browser chooses between competing declarations.

At an introductory level, the browser considers:

1. Whether a declaration has special importance.
2. Where the style came from.
3. Selector specificity.
4. Source order when competing declarations otherwise have the same priority.

Example from the practice stylesheet:

```css
.categories ul {
    padding: 0;
    padding-left: 20px;
    list-style: square;
    list-style: none;
}
```

The later `list-style: none` overrides the earlier `list-style: square` because both declarations apply to the same selected elements with the same priority.

The later declaration does not add its value to the earlier declaration. It replaces the competing value for that property.

Some properties inherit from a parent. For example, the body's `color` and font settings normally pass to descendant text unless a more specific rule replaces them. Properties such as borders, margins and padding do not normally inherit.

## 10. Hyperlinks, lists and pseudo-classes

### Styling hyperlinks

```css
a {
    text-decoration: none;
    color: #000;
}
```

This removes the default underline and makes ordinary link text black.

### Pseudo-classes

A pseudo-class selects an element in a particular state:

```css
a:link {
    color: black;
}

a:visited {
    color: yellow;
}

a:hover {
    color: red;
}

a:active {
    color: green;
}
```

| Pseudo-class | State |
| --- | --- |
| `:link` | An unvisited link |
| `:visited` | A destination that browser history treats as visited |
| `:hover` | The pointer is over the element |
| `:active` | The link is being activated |

A useful ordering rule is **LVHA**:

```text
Link → Visited → Hover → Active
```

This order helps the interaction rules override the normal link states as intended.

### Styling lists

The normal marker can be changed or removed:

```css
.categories ul {
    list-style: none;
}
```

Each list item in the practice file also receives spacing and a dotted bottom border.

## 11. Relative image paths and custom markers

Relative paths in a CSS file are resolved from the location of that CSS file.

- `./` means the current directory.
- `../` means the parent directory.

If `style.css` and the `images` folder are in the same Day 3 directory, these point to the same place:

```css
url('images/check.jpg')
url('./images/check.jpg')
```

This goes up one directory first and therefore points somewhere different:

```css
url('../images/check.jpg')
```

### `list-style-image`

CSS can use an image as a list marker:

```css
.categories li {
    list-style-image: url('images/example.jpg');
}
```

However, `list-style-image` uses the image's intrinsic dimensions and offers limited sizing control. A large source image can therefore create a very large marker.

### Background-image marker

A background image gives more control:

```css
.categories li {
    list-style: none;
    background-image: url('images/check.jpg');
    background-size: 20px 20px;
    background-repeat: no-repeat;
    background-position: left center;
    padding-left: 30px;
}
```

| Property | Purpose |
| --- | --- |
| `background-image` | Chooses the marker image |
| `background-size` | Controls its displayed width and height |
| `background-repeat` | Prevents the image from repeating |
| `background-position` | Places it at the left and vertically centred |
| `padding-left` | Leaves room so text does not overlap the image |

This background-image technique is present in the practice stylesheet. The image file itself is intentionally not included in this repository, so the custom marker will not render unless the referenced local asset is supplied.

---

## 12. Practical implementation

The original practice code is preserved without replacing it with more advanced code.

### Repository files

```text
Day-03-CSS/
├── README.md
├── sample.html
└── style.css
```

No image assets are included.

### External stylesheet connection

[`sample.html`](sample.html) connects to [`style.css`](style.css):

```html
<link rel="stylesheet" type="text/css" href="style.css">
```

### Implemented containers

The HTML contains:

- A main `.container` wrapper.
- A `.header` section with a heading and paragraph.
- A second `.header-1` section.
- A `.categories` section containing a heading, list and links.
- A basic form with name, email and message fields.

### Actual styles in `style.css`

| Implementation | Evidence in the practice files |
| --- | --- |
| Body background and text colour | `background-color: hsl(0, 16%, 94%)` and `color: #131313` |
| Typography | Arial/Helvetica fallback, 26-pixel font size, normal weight and 1.5 line height |
| Link styling | Removed underline, black normal colour, red hover, green active and yellow visited states |
| Centred page container | `width: 80%` with `margin: auto` |
| First content box | Red background, solid/dotted border variations and 20-pixel padding |
| Second content box | Dotted grey border, padding and vertical margin |
| Categories box | Border, padding, 15-pixel rounded corners and centred text |
| Category list | Default list style removed and left padding adjusted |
| Category items | Bottom spacing, dotted separators and a sized background marker |

Headings and paragraphs do not have dedicated rules. They receive applicable inherited body styles and the visual effects of their containing boxes.

The HTML form is present, but the current CSS does not yet contain dedicated `.form-group` or form-control rules. Form styling therefore remains future practice.

### Preserved practice details

The stylesheet keeps experiments such as:

```css
border: 5px black solid;
border-width: 9px;
border-bottom-width: 3px;
border-top-style: dotted;
```

These declarations demonstrate how later longhand properties can change individual parts of an earlier border shorthand.

---

## 13. Mistakes encountered and solutions

### Mistake 1: Incorrect CSS property syntax

Incorrect:

```css
font -family: Arial, Helvetica, sans-serif;
```

Correct:

```css
font-family: Arial, Helvetica, sans-serif;
```

CSS property names must use their exact syntax. `font -family` contains an invalid space, so the browser does not recognize it as the `font-family` property.

Browsers are designed to continue rendering when they find invalid CSS. The browser ignores an invalid declaration and continues processing the remaining valid declarations instead of stopping the entire stylesheet.

### Mistake 2: CSS class styling did not appear

The `.header` background colour did not appear because the HTML file contained unsaved changes.

The debugging steps are:

1. Save both the HTML and CSS files.
2. Check that the HTML class and CSS selector match exactly.
3. Refresh the browser.
4. If needed, inspect the element in browser Developer Tools.

The HTML uses `class="header"` while CSS uses `.header`.

### Mistake 3: Misunderstanding repeated CSS declarations

The practice CSS contains individual padding properties followed by shorthand:

```css
padding-top: 20px;
padding-bottom: 20px;
padding-right: 20px;
padding-left: 20px;

padding: 20px;
```

This does not create 40 pixels of padding. CSS does not add competing declarations together.

`padding: 20px` sets all four padding sides to 20 pixels. Because it appears later and has the same priority, its values replace the earlier side values. In this example, the final values happen to remain 20 pixels on every side.

### Mistake 4: Understanding the visited pseudo-class

The earlier links all used the same destination:

```html
<a href="#">Category 1</a>
<a href="#">Category 2</a>
```

The browser tracks visited destination URLs, not whether each individual anchor element was clicked. Because both anchors point to the same `#` destination, visiting that destination can make all matching links appear visited.

The recommended ordering is LVHA:

```css
a:link {
    color: black;
}

a:visited {
    color: yellow;
}

a:hover {
    color: red;
}

a:active {
    color: green;
}
```

The current practice HTML uses separate destinations such as `category1.html` and `category2.html`. Those destination files are not part of this practice folder.

### Mistake 5: Incorrect relative image path

Incorrect for an `images` folder beside `style.css`:

```css
list-style-image: url('../images/keshav.jpg');
```

Correct:

```css
list-style-image: url('images/keshav.jpg');
```

`../` first moves to the parent directory. `./` stays in the current directory, and omitting `./` has the same current-directory meaning in this example.

The path is resolved from the CSS file, not from the HTML file. The personal image used during that local experiment is intentionally excluded from this repository.

### Mistake 6: Oversized list marker image

The marker appeared extremely large because `list-style-image` used the source image's intrinsic dimensions.

The discussed alternative was:

```css
.categories li {
    list-style: none;
    background-image: url('images/keshav.jpg');
    background-size: 20px 20px;
    background-repeat: no-repeat;
    background-position: left center;
    padding-left: 30px;
}
```

The practice stylesheet implements this technique with `images/check.jpg` instead of `images/keshav.jpg`. It controls the displayed marker size with `background-size: 20px 20px`. As noted above, image files are not included in this repository.

---

## 14. Important concepts understood

### HTML structure versus CSS presentation

HTML defines what the content is and how it is organized. CSS defines how that content appears.

### Body versus container backgrounds

The body background applies to the page. A child container can paint its own background over its box without changing the body background outside that box.

### Element selectors versus class selectors

| Element selector | Class selector |
| --- | --- |
| Targets every matching element name | Targets elements assigned a class |
| Example: `a` | Example: `.header` |
| Useful for a shared base style | Useful for a reusable named group |

### Margin versus padding

Margin is outside the border. Padding is inside the border around the content.

### Absolute versus relative units

`px` gives a CSS-pixel length. `em` scales according to font size and is useful when spacing or text should grow together.

### CSS inheritance

Descendants normally inherit some text-related properties, such as colour and font family. They do not normally inherit layout-box properties such as margin, padding and border.

### Interaction through pseudo-classes

Pseudo-classes allow CSS to respond to element state. For example, `:hover` applies while the pointer is over a link and `:active` applies while it is being activated.

### Competing declarations

The cascade chooses the winning declaration using importance, origin, specificity and source order. Values do not automatically add together.

### Maintainability of external stylesheets

An external stylesheet:

- Keeps presentation separate from HTML structure.
- Avoids repeating the same declarations.
- Can style multiple pages.
- Makes visual changes easier to find and maintain.
- Can be cached by the browser.

---

## 15. Learning outcome

During Day 3, I learned the foundations of CSS and practised applying styles to an HTML page. I created and styled containers, changed page and container colours, applied typography, used the box model, styled links and categories, experimented with pseudo-classes, and used a background image technique for custom list markers.

The most important conceptual learning was that CSS follows a cascade: declarations compete and override one another instead of automatically adding together. I also learned to debug invalid property syntax, unsaved files, visited-link behaviour and relative image paths.

I have completed an introductory course and practical exercise, but I still need repeated independent practice before considering these topics mastered.

## 16. Progress checklist

- [x] Introduction to CSS
- [x] CSS syntax and declarations
- [x] Element, class and descendant selectors
- [x] External stylesheet connection
- [x] Colours and typography
- [x] CSS units and line height
- [x] Box model, spacing and borders
- [x] Cascade and declaration overriding
- [x] Link pseudo-classes
- [x] Relative image paths
- [x] Background-image list marker technique
- [ ] Build another page without following the course
- [ ] Practise selector specificity with more examples
- [ ] Practise responsive units and layouts

## 17. Upcoming topics

These topics are planned and are **not yet marked as completed**:

- [ ] CSS Flexbox
- [ ] CSS Grid
- [ ] Responsive Web Design
- [ ] CSS Animations and Transitions
- [ ] CSS Frameworks
- [ ] HTML and CSS Mini Project

## 18. Quick revision

```text
HTML                 → Structure and content
CSS                  → Presentation

selector             → Chooses elements
property             → Feature to change
value                → Setting for the property
declaration          → property: value;

.class               → Class selector
element              → Element selector
.parent child        → Descendant selector

content
  ↓
padding
  ↓
border
  ↓
margin

px                    → CSS-pixel length
em                    → Relative to font size

margin: auto          → Can centre a sized block horizontally
text-align: center    → Centres inline content inside a block

Cascade              → Chooses between competing declarations
Inheritance          → Some parent styles pass to descendants

LVHA                 → Link, Visited, Hover, Active
./                    → Current directory
../                   → Parent directory
```

---

**Day 3 — CSS Fundamentals completed at an introductory level.**
