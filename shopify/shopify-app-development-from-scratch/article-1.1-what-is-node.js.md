# 📘 Article 1.1 — What Is Node.js?

## Goal of this article

By the end, you will understand:

* What **Node.js** actually is (no buzzwords)
* How JavaScript can run outside the browser
* Why Node.js exists
* Why Shopify apps commonly use Node
* What Node’s role will be in _our_ app

Still no setup yet — just understanding.



## The Big Question

> “JavaScript runs in the browser… so how can it run on a server?”

Great question. That confusion is **normal**.



## What JavaScript Really Is

JavaScript is just a **programming language**.

It does **not** belong to:

* Browsers
* Frontend
* Backend

Those are just **places where JavaScript can run**.



## Before Node.js (Historical Context)

Originally:

* JavaScript only ran in browsers
* Browsers had JS engines
* Servers used:
  * PHP
  * Java
  * Python
  * Ruby

This created a split:

* JS on frontend
* Something else on backend



## Enter Node.js

**Node.js** is:

> A runtime that lets JavaScript run **outside the browser**

It uses:

* Google’s V8 JavaScript engine
* Extra APIs for:
  * Files
  * Networking
  * Servers

So now JavaScript can:

* Read files
* Listen on ports
* Handle HTTP requests



## Important Distinction

#### ❌ Node.js is NOT:

* A framework
* A language
* A library

#### ✅ Node.js IS:

* A runtime environment

It answers the question:

> “Where does this JavaScript run?”



## Browser JS vs Node.js JS

Same language. Different powers.

| Feature               | Browser JS | Node.js |
| --------------------- | ---------- | ------- |
| DOM                   | ✅          | ❌       |
| `window`              | ✅          | ❌       |
| Filesystem            | ❌          | ✅       |
| HTTP servers          | ❌          | ✅       |
| Environment variables | ❌          | ✅       |



## Why This Matters for Shopify Apps

Shopify apps need to:

* Run servers
* Store secrets
* Call APIs securely
* Handle OAuth
* Receive webhooks

Browsers **cannot** do this.

Node.js **can**.



## What Node.js Gives You

With Node.js, JavaScript can:

* Start a server
* Listen on a port
* Read/write files
* Access environment variables
* Install packages via npm

This is **backend power**.



## Why Shopify Loves Node.js

Shopify officially supports many stacks, but Node is popular because:

* Same language frontend + backend
* Huge ecosystem
* Great async handling
* Official Shopify SDKs support Node well

You’re not locked in — but Node is a **great learning choice**.



## Where Node Fits in Our App

Visualize this:

* Browser → Node.js server
* Node.js server → Shopify
* Node.js server → Database

Node is the **engine**.



## Important Mental Shift

Repeat this:

> “Node.js lets me write backend code using JavaScript.”

You are not learning:

* A new language\
  You _are_ learning:
* A new **environment**



## Sanity Check

You should now be able to answer:

* What is Node.js?
* Is Node a language? (no)
* Is Node a framework? (no)
* Why browsers can’t run backend code
* Why Shopify apps use Node

If yes — you’re doing great.



## ➡️ Next Article

#### 📘 Article 1.2 — Installing Node.js & Understanding npm

We’ll:

* Install Node
* Understand `node` vs `npm`
* Explain `package.json` line by line
* Remove fear around dependencies

This is where **hands-on** begins.
