# 📘 Article 3.1 — What Is a Database? (Beginner Friendly)

## Goal of this article

By the end, you will clearly understand:

* Why apps **need** databases
* What “data persistence” really means
* What kinds of data Shopify apps store
* SQL vs NoSQL (high-level, no stress)
* Why we’ll start with **SQLite**

No queries yet. No setup yet. Just **mental clarity**.



## First: The Core Problem Databases Solve

Imagine this backend code:

```
let shopName = "my-store.myshopify.com";
```

Question:

> What happens when the server restarts?

Answer:

> 💥 Data is gone.

This is the **core problem**.



## What Is a Database? (Plain English)

A database is:

> A place where data is stored **permanently**, even when your app restarts.

Key word: **permanently**.

#### “Permanent” Means

* Server crashes → data stays
* App restarts → data stays
* Deployment happens → data stays

Without a database:

* Your app has **no memory**



## What Data Does a Shopify App Store?

A Shopify app usually stores things like:

* Shop domain (`my-store.myshopify.com`)
* Access token
* App installation status
* App settings
* Sync state
* Metadata

Example:

```
Shop:
- domain
- access_token
- installed_at
```

This **cannot** live in memory.



## Memory vs Database (Critical Difference)

| Memory (JS variables) | Database        |
| --------------------- | --------------- |
| Lost on restart       | Persistent      |
| Fast                  | Slightly slower |
| Temporary             | Permanent       |
| Unsafe                | Reliable        |

Apps use **both**, but for different things.



## Data Persistence (Important Term)

**Data persistence** means:

> Data survives beyond the current runtime of the app

Databases exist **only** for persistence.



## Where Does a Database Live?

Usually:

* On the same server (small apps)
* Or a separate service (production scale)

But conceptually:

```
Browser → Server → Database
```

Frontend **never** talks to database directly.



## Tables, Rows, Columns (Mental Model)

Think of a database like **Excel**, but smarter.

#### Table

* Like a spreadsheet

#### Row

* One record

#### Column

* One field

Example:

| id | shop\_domain | access\_token |
| -- | ------------ | ------------- |
| 1  | my-store…    | shpat\_…      |



## Why Frontend Devs Struggle Here

Because frontend devs are used to:

* State in JS
* State in memory
* State resetting on refresh

Backend state must **outlive the app**.



## SQL vs NoSQL (High Level Only)

You’ll hear these terms a lot. Here’s the **truth-level** version.

#### SQL Databases

Examples:

* SQLite
* MySQL
* PostgreSQL

Characteristics:

* Tables
* Fixed schema
* Structured data
* Very reliable

Think:

> “Organized, strict, predictable”

#### NoSQL Databases

Examples:

* MongoDB
* Firebase

Characteristics:

* Flexible structure
* JSON-like data
* Less rigid

Think:

> “Flexible, loose, fast to prototype”



## Which One Do Shopify Apps Use?

**Both**, but…

For learning and correctness:

* SQL is **better**
* Forces you to understand data
* Closer to real production thinking



## Why We Start With SQLite

SQLite is:

* A real SQL database
* Stored as a **single `.db` file**
* No server setup
* Beginner friendly
* Used in real apps

Perfect for:

* Learning
* Local development
* Understanding fundamentals

Later, you can switch to Postgres **without changing your thinking**.



## Important Clarification

SQLite is **not a toy**.

* Used in browsers
* Used in mobile apps
* Used in production systems

We use it because:

> Less setup → more learning



## Example: Without a Database (Bad)

```
const shops = [];

shops.push({
  domain: "my-store.myshopify.com",
  token: "abc"
});
```

Restart server → ❌ gone.



## With a Database (Good)

```
shops.db
```

Server restarts → ✅ data still there.

That’s the difference.



## One Sentence That Locks It In

Repeat this:

> A database is the long-term memory of my app.

If you remember that, everything else makes sense.



## ✅ What You Should Understand Now

You should now be clear on:

* Why apps need databases
* What persistence means
* What kind of data Shopify apps store
* High-level SQL vs NoSQL
* Why SQLite is our starting point

If this feels clear — you’re ready to **touch a real database**.



## ➡️ Next Article

#### 📘 Article 3.2 — SQLite Basics (Commands, `.db` File, Tables)

We will:

* Create a `.db` file
* Open SQLite
* Run real commands
* Understand `.tables`, `.schema`, `.exit`
* See data stored on disk

This is where backend starts feeling **real and solid**.
