---
description: Read this slowly. Don’t skim. This article is foundational.
---

# 📘 Article 0.2 — How the Web Actually Works

## Goal of this article

By the end, you will clearly understand:

* What a **server** really is
* What happens when you type a URL and press Enter
* What **requests** and **responses** actually mean
* Why backend exists at all
* How this relates directly to Shopify apps

No Shopify yet. No Node yet. Just **truth-level understanding**.



## First: What Is the Web?

The web is **not**:

* Magic
* HTML files floating in the air
* “The browser doing stuff”

The web is simply:

> **Computers talking to other computers using agreed rules**

Those rules are called **HTTP**.



## Two Main Characters

Every web interaction has **two sides**:

1. **Client**
2. **Server**

#### Client

* Browser (Chrome, Safari)
* Mobile app
* Another server

#### Server

* A computer that is:
  * Always on
  * Waiting for requests
  * Connected to the internet



## What Is a Server (Really)?

A server is **just a computer**.

Not special hardware.\
Not magic.

The only difference:

> A server **listens** for requests instead of clicking buttons.



## The “Listening” Idea (Very Important)

A server:

* Opens a **port**
* Listens on that port
* Responds when someone knocks

Example:

```
Server is listening on port 3000
```

That means:

> “If anyone sends a message to this computer on port 3000, I’ll respond.”



## What Is a Port?

Think of a server like an apartment building.

* Building address → IP address
* Apartment number → Port

Examples:

* `https://example.com:80`
* `https://example.com:443`
* `http://localhost:3000`

Different apps listen on **different ports**.



## What Happens When You Visit a Website?

Let’s slow this down.

You type:

```
https://example.com
```

#### Step-by-step reality:

1. Browser finds the server’s IP
2. Browser sends a **request**
3. Server receives the request
4. Server decides what to do
5. Server sends back a **response**
6. Browser renders the response

That’s it.\
That’s the entire web.



## What Is a Request?

A **request** is a message.

It contains:

* URL
* Method (GET, POST, etc.)
* Headers
* Sometimes data (body)

Example (simplified):

```
GET /products
```

Meaning:

> “Hey server, please give me products.”



## What Is a Response?

A **response** is the server’s reply.

It contains:

* Status code (200, 404, etc.)
* Headers
* Body (HTML, JSON, text)

Example:

```
200 OK
[HTML or JSON]
```

Meaning:

> “Here you go.”



## Why Backend Exists (Key Insight)

Frontend alone **cannot**:

* Secure secrets
* Talk safely to databases
* Authenticate users
* Call private APIs
* Verify permissions

So we need **backend**.

Backend:

* Runs on the server
* Has secrets
* Has logic
* Controls access



## Real Example (Very Important)

Imagine this:

❌ Frontend JS:

```
fetch('https://shopify.com/admin/api', {
  headers: {
    'X-Shopify-Access-Token': 'SECRET'
  }
})
```

This is **dangerous**.

Anyone can:

* View source
* Steal your token
* Destroy stores



## Correct Way

```
Browser → Your Server → Shopify
```

Your server:

* Holds the token
* Makes the API call
* Returns safe data

This is **exactly** what a Shopify app does.



## How Shopify Fits Into This

Now connect the dots.

* Browser → your app server
* Your app server → Shopify
* Shopify → your app server
* Your app server → browser

Everything is **request / response**.



## Mental Model (Memorize This)

> A backend app is just a traffic controller.

It:

* Receives requests
* Makes decisions
* Talks to other systems
* Sends responses



## Test Your Understanding

You should now be able to answer:

* What is a server?
* What is a port?
* What is a request?
* What is a response?
* Why frontend alone is not enough?
* Why Shopify apps need servers?

If yes — you’re ready.



## ➡️ Next Article

#### 📘 Article 0.3 — What Is Backend Development?

We’ll cover:

* Backend responsibilities
* Backend vs frontend roles
* What code runs where
* What _we_ will write vs what Shopify provides
