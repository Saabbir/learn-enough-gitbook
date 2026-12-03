# 📘 Article 0.3 — What Is Backend Development?

## Goal of this article

By the end, you will clearly understand:

* What **backend development** really means
* What runs on the backend vs frontend
* Why backend code cannot live in the browser
* What _you_ will be responsible for in a Shopify app
* How this fits into everything we’ll build

Still no code. Just **mental clarity**.



## First: The Simplest Definition

Backend development is:

> Writing code that runs on a **server** to handle logic, security, data, and communication.

That’s it.

Frontend shows things.\
Backend **decides things**.



## Frontend vs Backend (Truth Version)

Let’s be precise.

#### Frontend

Runs:

* In the browser

Responsible for:

* UI
* Buttons
* Forms
* Displaying data
* User interaction

Cannot:

* Keep secrets
* Securely talk to databases
* Safely call private APIs

#### Backend

Runs:

* On a server

Responsible for:

* Authentication
* Authorization
* Business logic
* Databases
* APIs
* Security
* Talking to other services (like Shopify)



## Why Backend Code MUST Be on a Server

Anything in the browser is **public**.

That means:

* View Source
* DevTools
* Network tab
* JS files are readable

So if you put this in frontend JS:

```
const SHOPIFY_SECRET = "shpss_123456";
```

It is **not a secret**.



## Backend Is the “Trusted Brain”

Think of backend as:

* The **brain**
* The **gatekeeper**
* The **bouncer**

Frontend asks:

> “Can I do this?”

Backend decides:

> “Yes / No — and here’s the result.”



## Backend Responsibilities (Real World)

Here’s what backend usually does:

#### 1️⃣ Authentication

* Who are you?
* Are you logged in?
* Is this request trusted?

#### 2️⃣ Authorization

* What are you allowed to do?
* Can this app access products?
* Can it write orders?

#### 3️⃣ Data Storage

* Saving data
* Reading data
* Updating data
* Deleting data

Databases live **behind** the backend.

#### 4️⃣ Business Logic

Rules like:

* “Only sync products after install”
* “Don’t call API more than X times”
* “If app uninstalled, delete data”

This logic does **not** belong in frontend.

#### 5️⃣ Talking to Other Systems

Example:

* Backend → Shopify API
* Backend → Payment provider
* Backend → Email service

Frontend never talks directly to these.



## Request Flow (Very Important)

Let’s visualize this clearly.

1. Browser sends request
2. Backend receives request
3. Backend runs logic
4. Backend talks to DB / APIs
5. Backend sends response
6. Browser updates UI

Everything funnels through backend.



## Backend in a Shopify App

In a Shopify app, backend code handles:

* App installation
* OAuth flow
* Storing access tokens
* Calling Shopify APIs
* Receiving webhooks
* Cleaning up on uninstall

Frontend **cannot** do these safely.



## Important Realization

A Shopify app is:

> A **backend application first**\
> with an optional frontend UI

Many Shopify apps:

* Have no fancy UI
* Run silently
* Work in the background



## What Backend Tech Will We Use?

We’ll keep it beginner-friendly.

* **JavaScript**
* **Node.js**
* **Express.js**
* **SQLite (database)**

No frameworks overload.\
No magic.



## Mental Model (Lock This In)

Repeat this:

> Frontend = presentation\
> Backend = control

or

> Frontend asks\
> Backend decides



## What You Should Understand Now

Before moving on, you should be clear on:

* What backend development is
* Why backend code must be on a server
* What backend is responsible for
* Why Shopify apps are backend-heavy
* Why frontend alone is not enough

If this feels clear (even slightly), you’re doing great.



## ➡️ Next Article

#### 📘 Article 1.1 — What Is Node.js?

We’ll finally start touching **actual technology**.

We’ll cover:

* What Node.js is
* Why JavaScript runs on servers
* Why Shopify apps love Node
* How Node fits into backend development
