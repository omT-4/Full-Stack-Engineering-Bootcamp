# Lesson 1.1 - Understanding How the Web Works

## Why Learn This?

Before learning HTML, it's important to understand how a website reaches your browser. HTML is only one part of the complete web development process.

---

# The Journey of a Website

```
User
  │
  ▼
Web Browser
  │
  ▼
Sends Request
  │
  ▼
Internet
  │
  ▼
Web Server
  │
  ├── May access Database
  │
  ▼
Generates Response (HTML)
  │
  ▼
Browser Receives Response
  │
  ▼
Displays Website
```

---

# Components of the Web

## 1. Client (User)

The client is the device or application that requests information from a server.

Examples:

* Chrome
* Firefox
* Edge
* Mobile Browser

---

## 2. Browser

The browser acts as a translator between the user and the server.

Responsibilities:

* Sends requests to servers.
* Reads HTML.
* Applies CSS.
* Executes JavaScript.
* Displays the webpage to the user.

---

## 3. Internet

The internet is the communication medium between the browser and the server.

Without an internet connection, the browser cannot communicate with remote servers.

---

## 4. Server

A server is a computer that listens for requests from clients and returns an appropriate response.

Responsibilities:

* Receives client requests.
* Processes the request.
* May retrieve data from a database.
* Generates a response.
* Sends the response back to the client (browser).

---

## 5. Database

A database stores application data.

Examples:

* User accounts
* Products
* Orders
* Messages
* Comments
* Reviews

The server accesses the database only when data is required.

---

# Where Does HTML Come From?

Browsers do **not** understand Python.

In a Django application:

```
Browser
    │
Request
    │
    ▼
Django View
    │
render(request, "home.html")
    │
    ▼
Template Engine
    │
Reads HTML Template
    │
    ▼
Generates HTML Response
    │
    ▼
Browser Displays Website
```

The browser receives **HTML**, not Python code.

---

# Local vs Remote Files

## Local File

```
hello.html
     │
     ▼
Browser
```

* Stored on your computer.
* Does not require an internet connection.

---

## Remote File

```
Browser
    │
Internet
    │
Server
    │
HTML
    │
Browser
```

* Stored on another computer (server).
* Requires an internet connection.

---

# Connection with Django

Example:

```python
def home(request):
    return HttpResponse("Hello guys welcome to my vlog")
```

Flow:

```
Browser
    │
Request
    │
    ▼
Django View
    │
Returns Response
    │
    ▼
Browser Displays Response
```

Later, instead of returning plain text, Django will return an HTML page using the `render()` function.

---

# Engineering Bridge (DSA ↔ Full-Stack)

**DSA Concept:** Tree

**Full-Stack Concept:** DOM (Document Object Model)

Example:

```
<html>
├── <head>
└── <body>
    ├── <header>
    ├── <main>
    └── <footer>
```

The browser represents every webpage as a tree structure called the DOM. JavaScript interacts with this tree to modify webpages dynamically.

---

# Key Takeaways

* A browser requests webpages from a server.
* The internet enables communication between the browser and the server.
* A server processes requests and returns responses.
* A database stores application data when needed.
* Browsers understand HTML, CSS, and JavaScript—not Python.
* Django uses Python to generate HTML responses for the browser.
* HTML files can be local (on your computer) or remote (on a server).

---

# Lesson Summary

Understanding the request-response cycle is the foundation of web development. Every technology we learn—HTML, CSS, JavaScript, React, Django REST Framework, and deployment—fits somewhere within this flow.

# Lesson 1.2 – What is HTML and Why Was It Invented?

---

# Why Learn This?

Before writing HTML, we need to understand **why HTML exists**. Every technology is created to solve a problem. Understanding that problem makes the technology much easier to learn and remember.

---

# The Problem Before HTML

Imagine Computer A sends this text to Computer B:

Welcome to my website

About Me

My name is Om.

Computer B only receives plain text. It cannot determine:

* Which text is the heading?
* Which text is the paragraph?
* Where should an image appear?
* Which text should be bold?

Humans can infer structure, but browsers cannot. They require explicit instructions.

---

# Why HTML Was Invented

HTML was invented to describe the **structure** of a document so that every browser can display it consistently.

HTML tells the browser:

* This is a heading.
* This is a paragraph.
* This is an image.
* This is a table.
* This is a button.
* This is a form.

---

# What Does HTML Stand For?

HTML = HyperText Markup Language

## HyperText

HyperText allows one document to link to another document.

Unlike a book, where pages are read sequentially, HyperText lets users navigate freely between pages using hyperlinks.

Example:

Home → About → Contact → Products

---

## Markup

Markup means adding labels to content so that the browser understands the purpose of each piece of information.

Example:

Without markup:

Welcome

With markup:

```html
<h1>Welcome</h1>
```

The `<h1>` tag tells the browser that "Welcome" is the main heading.

Another example:

```html
<p>I love programming.</p>
```

The `<p>` tag tells the browser that the content is a paragraph.

---

## Language

HTML is called a **markup language**, not a programming language.

It has:

* Rules
* Syntax
* Standard elements

However, HTML cannot:

* Make decisions
* Perform calculations
* Use loops
* Store variables
* Execute business logic

Programming languages such as Python and JavaScript can perform these tasks.

---

# What HTML Can Do

HTML provides the structure of a webpage.

Examples:

* Headings
* Paragraphs
* Images
* Videos
* Audio
* Links
* Tables
* Lists
* Forms
* Buttons

Think of HTML as the skeleton of a webpage.

---

# What HTML Cannot Do

HTML cannot:

* Apply colors
* Change fonts
* Create animations
* Handle button clicks
* Perform calculations
* Connect directly to databases

These responsibilities belong to CSS, JavaScript, and backend technologies.

---

# The Three Pillars of Web Development

HTML → Structure

CSS → Styling

JavaScript → Behaviour

All three work together to create modern websites.

---

# Real-World Analogy

Car Analogy

HTML → Chassis (Foundation)

CSS → Paint, body kit, interior design

JavaScript → Engine, electronics, steering, controls

Without the chassis, the other parts have nothing to attach to.

---

# Company Perspective

Every major website follows this flow:

Server

↓

Generates HTML

↓

Browser receives HTML

↓

Browser builds the webpage

↓

CSS styles it

↓

JavaScript makes it interactive

Even frameworks like React and Angular ultimately produce or work with HTML because browsers understand HTML.

---

# Engineering Bridge (DSA ↔ Full-Stack)

DSA Concept: Tree

HTML documents naturally form a tree structure.

Example:

<html>
├── head
└── body
    ├── header
    ├── main
    └── footer

This tree later becomes the DOM (Document Object Model), which JavaScript manipulates dynamically.

---

# Common Misconceptions

❌ HTML is a programming language.

✔ HTML is a markup language.

---

❌ CSS can work without HTML.

✔ CSS styles HTML elements.

---

❌ JavaScript creates webpage structure.

✔ HTML creates the structure, JavaScript modifies and interacts with it.

---

# Key Takeaways

* HTML stands for HyperText Markup Language.
* HTML was invented to describe the structure of documents.
* HTML is a markup language, not a programming language.
* HTML provides structure.
* CSS provides style.
* JavaScript provides behaviour.
* Every modern website depends on HTML.

---

# Lesson Summary

HTML is the language browsers use to understand the structure of webpages. It labels content such as headings, paragraphs, images, tables, and forms so that browsers can render documents consistently. Every modern frontend technology builds upon HTML rather than replacing it.

# Lesson 1.3 – Building Your First HTML Document

## Why Learn This?

Every HTML webpage follows a standard document structure. Understanding this structure helps us write valid, readable, and professional HTML instead of copying boilerplate code without understanding it.

---

# Standard HTML Structure

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First Website</title>
</head>
<body>

</body>
</html>
```

---

# `<!DOCTYPE html>`

Purpose:

* Tells the browser to use the HTML5 standard.
* Helps browsers render webpages consistently.
* Prevents browsers from entering Quirks Mode.

Important:

* It is a declaration, **not** an HTML tag.

---

# `<html>`

Purpose:

* Root element of every HTML document.
* Everything that belongs to the webpage is placed inside this element.

---

# `<head>`

Purpose:

Contains metadata (information about the webpage).

Examples:

* `<title>`
* CSS links
* Character encoding
* Viewport settings
* Favicon
* SEO information

Content inside `<head>` is generally **not displayed** as webpage content.

---

# `<title>`

Purpose:

* Gives the webpage a name.
* Appears in the browser tab.
* Helps browsers and search engines identify the webpage.

It belongs inside `<head>` because it is metadata.

---

# `<body>`

Purpose:

Contains everything visible to the user.

Examples:

* Headings
* Paragraphs
* Images
* Tables
* Buttons
* Forms
* Videos

---

# Browser Parsing Flow

The browser reads an HTML document from top to bottom.

Flow:

DOCTYPE

↓

Start HTML document

↓

Read metadata (`<head>`)

↓

Read page title

↓

Read visible content (`<body>`)

↓

Render webpage

---

# Browser Error Recovery

Modern browsers try to recover from common HTML mistakes.

Examples:

* Missing `<head>`
* Missing `<body>`
* Missing closing tags

Even though browsers recover, professional developers should always write valid HTML.

---

# Why Follow HTML Standards?

* Improves readability.
* Makes debugging easier.
* Improves maintainability.
* Ensures consistent browser behavior.
* Follows professional development practices.

---

# Engineering Bridge (DSA ↔ Full-Stack)

DSA Concept: Tree

HTML Structure:

html
├── head
│   └── title
└── body

This hierarchy later becomes the DOM Tree that JavaScript interacts with.

---

# New Engineering Terms

Root Element

The top-most HTML element that contains every other HTML element.

Metadata

Information about the webpage rather than visible webpage content.

Render

The process of displaying a webpage after processing HTML, CSS, and JavaScript.

Quirks Mode

A browser compatibility mode that mimics older browser behavior when standards are not followed.

---

# Key Takeaways

* Every HTML document has a standard structure.
* `<!DOCTYPE html>` enables HTML5 standards.
* `<html>` is the root element.
* `<head>` stores metadata.
* `<title>` appears in the browser tab.
* `<body>` contains visible webpage content.
* Browsers recover from many errors, but developers should always write valid HTML.

# Lesson 1.4 – HTML Elements, Tags & Attributes

---

# Why Learn This?

Before building webpages, it's important to understand the basic building blocks of HTML.

Every webpage is made up of HTML elements. To use them correctly, we must understand:

* Tags
* Elements
* Attributes
* Nested Elements
* Parent-Child Relationships
* Void Elements

These concepts form the foundation for every HTML element we'll learn later.

---

# Tags

A tag tells the browser what kind of content it is processing.

There are two types of tags:

## Opening Tag

```html
<h1>
```

Marks the beginning of an element.

---

## Closing Tag

```html
</h1>
```

Marks the end of an element.

The forward slash (`/`) indicates that the element has ended.

---

# Element

An HTML element consists of:

* Opening Tag
* Content
* Closing Tag

Example:

```html
<h1>Hello World</h1>
```

Breakdown:

Opening Tag

```html
<h1>
```

Content

```text
Hello World
```

Closing Tag

```html
</h1>
```

Everything together forms an HTML element.

---

# Tag vs Element

Tag:

```html
<h1>
```

Element:

```html
<h1>Hello World</h1>
```

Remember:

A tag is only part of an element.

An element is the complete structure.

---

# Why Opening and Closing Tags?

The browser must know:

* Where an element begins.
* Where an element ends.

Example:

```html
<h1>Hello World</h1>
```

The browser understands that everything between `<h1>` and `</h1>` belongs to the heading.

---

# Attributes

Attributes provide additional information or configuration for HTML elements.

Example:

```html
<img src="cat.png">
```

The browser understands:

* Element → Image
* Attribute → src
* Value → cat.png

Without the `src` attribute, the browser knows an image should exist but does not know which image to display.

---

# Anatomy of an Attribute

```html
<img src="cat.png">
```

Breakdown:

Attribute Name

```text
src
```

Equals Sign

```text
=
```

Attribute Value

```text
"cat.png"
```

Attribute values are written inside quotation marks.

---

# Parent and Child Elements

HTML elements can contain other HTML elements.

Example:

```html
<html>
    <body>
        <p>Hello</p>
    </body>
</html>
```

Relationships:

* html → Parent of body
* body → Child of html
* body → Parent of p
* p → Child of body

These relationships create the structure of an HTML document.

---

# Nested Elements

When one element is placed inside another, it is called nesting.

Example:

```html
<body>

    <h1>Hello</h1>

</body>
```

The `<h1>` element is nested inside the `<body>` element.

---

# Proper Nesting

Elements should close in the reverse order in which they are opened.

Correct:

```html
<div>

    <p>Hello</p>

</div>
```

Incorrect:

```html
<div>

    <p>Hello

</div>

</p>
```

Improper nesting can cause unexpected browser behavior and makes code difficult to understand.

---

# Void Elements

Most HTML elements have both opening and closing tags.

Some elements do not contain content and therefore do not require closing tags.

Examples:

```html
<img>

<br>

<hr>
```

These are called void (empty) elements.

---

# Browser Perspective

When the browser reads:

```html
<h1>Hello</h1>
```

It processes the document like this:

1. Found opening `<h1>`.
2. Everything until `</h1>` belongs to this heading.
3. Found closing `</h1>`.
4. Heading completed.

The browser builds the document structure using these relationships.

---

# Engineering Bridge (DSA ↔ Full-Stack)

## Tree

HTML naturally forms a tree.

```text
html
│
└── body
     │
     └── h1
          │
          └── Hello
```

This becomes the DOM Tree that JavaScript interacts with.

---

## Stack

Nested HTML elements behave like a stack.

Example:

```html
<div>

    <p>

        <span>Hello</span>

    </p>

</div>
```

Processing order:

Open div

↓

Open p

↓

Open span

↓

Close span

↓

Close p

↓

Close div

The last element opened is the first one closed (LIFO).

---

# New Engineering Terms

## Tag

A piece of markup that marks the beginning or end of an HTML element.

---

## Element

A complete HTML structure consisting of an opening tag, content, and (usually) a closing tag.

---

## Attribute

Additional information that configures or describes an HTML element.

---

## Parent Element

An element that directly contains another element.

---

## Child Element

An element directly contained inside another element.

---

## Nested Elements

Elements placed inside other elements.

---

## Void Element

An HTML element that does not require a closing tag because it cannot contain content.

---

# Key Takeaways

* Tags and elements are different concepts.
* An element consists of opening tag, content, and closing tag.
* Attributes provide additional information to elements.
* HTML elements form parent-child relationships.
* HTML documents naturally form a tree structure.
* Nested elements should be closed in reverse order.
* Void elements do not require closing tags.

---

# Lesson Summary

HTML is built from elements. Each element has a specific purpose, may contain attributes, and forms part of a larger document structure. Understanding elements, attributes, nesting, and parent-child relationships is essential because every webpage, framework, and frontend library relies on these core HTML concepts.
