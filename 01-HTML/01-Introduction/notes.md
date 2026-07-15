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
