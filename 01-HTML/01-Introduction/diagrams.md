# Lesson 1.2 Diagrams

## Why HTML Was Invented

Computer A

↓

Plain Text

↓

Computer B

↓

Cannot identify headings, paragraphs, images, etc.

↓

Need a standard structure

↓

HTML

---

## Three Pillars of Web Development

```
         Website

            │

  ┌─────────┼─────────┐

  ▼         ▼         ▼

HTML       CSS   JavaScript
```

Structure    Style    Behaviour

---

## Company Flow

Server

↓

HTML

↓

Browser

↓

CSS Applied

↓

JavaScript Executed

↓

Interactive Website

---

## HTML Tree

<html>

├── head

└── body

├── header

├── main

└── footer

# Lesson 1.3 Diagrams

## HTML Document Structure

html
│
├── head
│   └── title
│
└── body

---

## Browser Parsing Flow

DOCTYPE

↓

HTML

↓

HEAD

↓

TITLE

↓

BODY

↓

Render Webpage

---

## Head vs Body

HEAD

↓

Metadata

↓

Not visible as webpage content

---

BODY

↓

Visible webpage content

# Lesson 1.4 Diagrams

## Element Structure

```text
Element

├── Opening Tag

├── Content

└── Closing Tag
```

---

## Parent–Child Relationship

```text
html
│
└── body
     │
     └── p
          │
          └── Hello
```

---

## Proper Nesting

Correct

```text
Open div

↓

Open p

↓

Close p

↓

Close div
```

Incorrect

```text
Open div

↓

Open p

↓

Close div ❌

↓

Close p ❌
```

---

## Attribute Structure

```text
<img src="cat.png">

      │

      ├── Attribute Name → src

      ├── Equals Sign → =

      └── Value → "cat.png"
```

---

## Browser Parsing

```text
Read Opening Tag

↓

Read Content

↓

Read Closing Tag

↓

Create HTML Element

↓

Add to DOM Tree
```
# Lesson 1.5 Diagrams

## Heading Hierarchy

```text
h1
│
├── h2
│   ├── h3
│   └── h3
│
└── h2
```

---

## Browser Workflow

```text
Read HTML

↓

Parse Element

↓

Understand Meaning

↓

Create DOM Node

↓

Apply Default Browser Styles

↓

Render
```

---

## Whitespace Collapsing

```text
HTML Source

Hello


World

↓

Browser

↓

Hello World
```

---

## Meaning vs Appearance

```text
Semantic HTML

↓

Meaning

↓

Browser Interpretation

↓

Default Appearance
```
