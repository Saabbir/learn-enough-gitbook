---
description: >-
  Let’s begin properly — slow, clear, and from first principles. This will feel
  more like a mentor sitting next to you than a tutorial.
---

# 📘 Article 0.1 — What Is a Shopify App?

## Goal of this article

By the end of this article, you will clearly understand:

* What a Shopify app **actually is**
* Why Shopify apps exist
* How Shopify apps are **different from themes**
* What problems apps solve in the real world
* What _kind_ of thing we are going to build in this series

No code yet. Just understanding.



## First: What Is Shopify?

**Shopify** is an e-commerce platform.

It allows **store owners** to:

* Create an online store
* Add products
* Accept payments
* Manage orders
* Handle shipping & taxes

But Shopify **does not** try to do _everything_ itself.

Instead, Shopify says:

> “We’ll handle the core e-commerce.\
> Developers can extend it.”

That’s where **apps** come in.



## What Is a Shopify App? (Plain English)

A **Shopify app** is:

> A **separate web application** that connects to a Shopify store and is allowed to **read or modify store data** (with permission).

Important words there:

* **Separate** → it does NOT live inside Shopify
* **Web application** → it runs on **your own server**
* **With permission** → store owners must approve it



## Common Misunderstanding (Very Important)

#### ❌ A Shopify app is NOT:

* A theme
* A Liquid file
* A JavaScript snippet inside the store
* Something hosted on Shopify servers

#### ✅ A Shopify app IS:

* A Node.js (or other backend) app
* Hosted on **your own server**
* Talking to Shopify via APIs



## Big Picture: Where Does the App Live?

Let’s visualize this.

#### There are **three actors**:

1. **Shopify Store**
   * The merchant’s store
2. **Your App Server**
   * Node.js + Express (we’ll build this)
3. **Browser (Admin)**
   * Where the merchant clicks buttons

Your app:

* Does **not** live in Shopify
* Does **not** live in the browser
* Lives on **your server**



## Why Do Shopify Apps Exist?

Because every store needs **different things**.

#### Examples:

* One store wants subscriptions
* Another wants advanced discounts
* Another wants custom reports
* Another wants CRO experiments
* Another wants AI recommendations

Shopify can’t build all of that.

So instead:

* Shopify exposes APIs
* Developers build apps
* Merchants install apps



## Real-World Examples of Shopify Apps

Let’s make this concrete.

#### 🛒 Product-related apps

* Bulk price updater
* Auto-tag products
* Sync products with ERP

#### 📦 Order-related apps

* Custom fulfillment logic
* Connect to 3PLs
* Fraud detection

#### 📈 Marketing apps

* Email automation
* Upsells
* A/B testing

#### 🧠 Internal tools

* Dashboards
* Reports
* Store health checks

All of these are **Shopify apps**.



## How Does an App Get Access to a Store?

Short answer: **Permission + Token**

Long answer (we’ll go deep later):

1. Merchant clicks **Install app**
2. Shopify shows a **permission screen**
3. Merchant approves
4. Shopify gives your app an **access token**
5. Your app uses that token to call Shopify APIs

This process is called **OAuth**.

Don’t worry — we’ll explain OAuth **from zero** later.



## App vs Theme (Critical Difference)

| Theme            | App                  |
| ---------------- | -------------------- |
| Lives in Shopify | Lives on your server |
| Uses Liquid      | Uses backend code    |
| Mostly frontend  | Mostly backend       |
| Limited power    | Full control         |
| No OAuth         | Requires OAuth       |

> If themes are _how the store looks_,\
> apps are _how the store behaves_.



## What Kind of App Are WE Building?

In this series, we will build:

* A **public Shopify app**
* With **OAuth**
* Using **Node.js + Express**
* With a **database**
* That:
  * Connects to a store
  * Reads store data
  * Saves data
  * Reacts to events (webhooks)

Even if your final goal is a **custom app**, this knowledge still applies.



## Mental Model (Very Important)

Repeat this to yourself:

> “A Shopify app is just a normal web app\
> that Shopify trusts.”

If you understand:

* Servers
* APIs
* OAuth
* Databases

Then Shopify apps become **easy**.



## What You Should Understand Now

Before moving on, you should clearly know:

* What a Shopify app is
* Where it lives
* Why it exists
* How it differs from themes
* That we are building a **real backend app**

If this is clear, you’re ready.



## ➡️ Next Article

#### 📘 Article 0.2 — How the Web Actually Works

We’ll cover:

* What a server really is
* What happens when you visit a URL
* Requests, responses, and ports
* Why backend exists at all

This is the **missing piece** for many frontend devs.
