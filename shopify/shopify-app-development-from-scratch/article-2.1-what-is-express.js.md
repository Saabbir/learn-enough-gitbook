# 📘 Article 2.1 — What Is Express.js?

## Goal of this article

By the end, you will understand:

* What **Express.js** is (clearly)
* Why we don’t use raw Node HTTP
* What problem Express solves
* How Express fits into Shopify apps
* What we’ll use Express for in this series

No setup yet. Just **clarity first**.



## First: Can Node Create Servers Without Express?

Yes. Node has a built-in `http` module.

Example (do NOT memorize this):

```
const http = require('http');

const server = http.createServer((req, res) => {
  res.write('Hello');
  res.end();
});

server.listen(3000);
```

This works… but it’s painful.



## Why Raw Node HTTP Is Painful

With raw Node:

* You manually parse URLs
* You manually handle methods
* You manually parse request bodies
* You manually set headers
* Code becomes messy fast

This is **not** what we want as beginners.



## Enter Express.js

**Express.js** is:

> A minimal framework built on top of Node’s HTTP module

It does:

* The boring stuff for you
* The repetitive stuff for you
* The annoying stuff for you

So you can focus on:

* Logic
* Routes
* Features



## What Express Actually Gives You

Express provides:

* Routing (`/install`, `/auth/callback`)
* Request parsing
* Response helpers
* Middleware system
* Clean structure

All of which are **perfect** for Shopify apps.



## Important Distinction

#### ❌ Express is NOT:

* A replacement for Node
* A language
* Magic

#### ✅ Express IS:

* A thin layer on top of Node

Node still:

* Runs the app
* Listens on ports
* Executes JavaScript

Express just **organizes** things.



## Express Mental Model

Think of Express as:

> A receptionist for your server

It:

* Receives requests
* Checks the path
* Sends them to the right handler



## Express in a Shopify App

Shopify apps need routes like:

* `/install`
* `/auth/callback`
* `/webhooks/orders/create`
* `/api/products`

Express is **perfect** for this.



## How Express Handles Requests

High level flow:

1. Request hits server
2. Express checks middleware
3. Express matches route
4. Route handler runs
5. Response sent back

This flow is **everything** in Express.



## Why Express Is Beginner Friendly

* Very small API
* Easy to read code
* Huge community
* Tons of examples
* Used in production everywhere

Perfect for learning **fundamentals**.



## What We’ll Build With Express

Using Express, we will:

* Start a server
* Create routes
* Handle OAuth redirects
* Verify requests
* Respond with HTML / JSON
* Receive Shopify webhooks

All step by step.



## One Key Insight Before Moving On

> Express does not “run” your app.\
> Node does.

Express just helps you **handle HTTP**.

If you remember this, confusion disappears.



## What You Should Understand Now

You should now be clear on:

* Why raw Node HTTP is painful
* What Express.js solves
* What Express is (and isn’t)
* Why Shopify apps use Express
* That Express is not magic

If yes — you’re ready to build a server.



## ➡️ Next Article

#### 📘 Article 2.2 — Creating Your First Express Server

We will:

* Install Express
* Create a real server
* Listen on a port
* Handle a request
* See it in the browser

This is your **first real backend server**.
