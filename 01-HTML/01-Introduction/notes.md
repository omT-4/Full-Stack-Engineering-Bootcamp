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
