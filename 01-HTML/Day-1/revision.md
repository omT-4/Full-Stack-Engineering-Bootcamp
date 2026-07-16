# Day 1 Revision – HTML Foundations

---

# Lessons Covered

* Lesson 1.1 – Understanding How the Web Works
* Lesson 1.2 – What is HTML and Why Was It Invented?
* Lesson 1.3 – Building Your First HTML Document
* Lesson 1.4 – HTML Elements, Tags & Attributes

---

# 1. How the Web Works

Request–Response Flow

User

↓

Browser

↓

Internet

↓

Server

↓

(Optional) Database

↓

Server Generates Response

↓

Browser Receives Response

↓

Browser Renders Webpage

---

## Browser Responsibilities

* Sends requests.
* Reads HTML.
* Applies CSS.
* Executes JavaScript.
* Renders the webpage.

---

## Server Responsibilities

* Receives requests.
* Processes requests.
* May communicate with a database.
* Returns a response to the browser.

---

## Database

Stores application data such as:

* Users
* Products
* Orders
* Messages
* Reviews

---

# 2. Why HTML Exists

Before HTML, browsers received plain text but could not determine:

* Headings
* Paragraphs
* Images
* Tables
* Structure

HTML was invented to describe the **structure** of a document.

---

# HTML

HTML = HyperText Markup Language

## HyperText

Documents connected through hyperlinks instead of being read sequentially.

---

## Markup

Labels that describe the purpose of content.

Example:

Heading

Paragraph

Image

Table

---

## Language

HTML has syntax and rules.

However, it is a **markup language**, not a programming language.

---

# HTML vs CSS vs JavaScript

HTML

↓

Structure

CSS

↓

Presentation / Styling

JavaScript

↓

Behaviour / Interactivity

---

# 3. HTML Document Structure

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>
</head>
<body>

</body>
</html>
```

---

## DOCTYPE

Purpose:

* Enables HTML5 Standards Mode.
* Prevents Quirks Mode.

---

## html

The root element of every HTML document.

Everything belongs inside it.

---

## head

Contains metadata.

Examples:

* Title
* CSS links
* Viewport
* Character encoding
* SEO information

---

## title

Describes the webpage.

Appears in the browser tab.

---

## body

Contains everything visible to users.

Examples:

* Headings
* Paragraphs
* Images
* Buttons
* Forms

---

# Browser Parsing

Browser reads HTML from top to bottom.

Process:

DOCTYPE

↓

HTML

↓

HEAD

↓

BODY

↓

Render

---

# Browser Error Recovery

Modern browsers are forgiving.

They often recover from:

* Missing closing tags
* Missing head
* Missing body

Professional developers should still write valid HTML.

---

# 4. HTML Elements

Tag

↓

Marks the beginning or end of an element.

---

Element

↓

Opening Tag

*

Content

*

Closing Tag

---

Example

```html
<h1>Hello</h1>
```

Tag:

```html
<h1>
```

Element:

```html
<h1>Hello</h1>
```

---

# Attributes

Attributes provide additional information about HTML elements.

Example:

```html
<img src="cat.png">
```

Attribute Name:

src

Attribute Value:

cat.png

---

# Parent–Child Relationship

```text
html
│
└── body
     │
     └── h1
```

Parent contains child elements.

---

# Nested Elements

Elements placed inside other elements.

Proper nesting improves readability and helps browsers build the correct document structure.

---

# Void Elements

Void elements do not contain content and therefore do not require closing tags.

Examples:

* img
* br
* hr

---

# DSA ↔ Full-Stack Connections

Tree

↓

HTML Document

↓

DOM Tree

---

Stack (LIFO)

↓

Nested Elements

↓

Last Opened

↓

First Closed

---

# Key Takeaways

* Browsers understand HTML, CSS and JavaScript—not Python.
* HTML defines structure.
* CSS defines presentation.
* JavaScript defines behaviour.
* HTML documents follow a standard structure.
* html is the root element.
* head contains metadata.
* body contains visible content.
* Tags and elements are different concepts.
* Attributes configure HTML elements.
* HTML naturally forms a tree.
* Proper nesting follows stack behaviour.

---

# One-Minute Revision

If you remember only these points, you're ready for Day 2:

✓ Browser → Request → Server → Response

✓ HTML = Structure

✓ CSS = Style

✓ JavaScript = Behaviour

✓ head = Metadata

✓ body = Visible Content

✓ title = Browser Tab

✓ Element ≠ Tag

✓ Attributes = Extra Information

✓ HTML = Tree

✓ Nested Elements = Stack
