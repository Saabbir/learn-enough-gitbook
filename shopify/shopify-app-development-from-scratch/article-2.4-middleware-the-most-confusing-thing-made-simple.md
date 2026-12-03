# 📘 Article 2.4 — Middleware (The Most Confusing Thing Made Simple)

## Goal of this article

By the end, you will understand:

* What **middleware** actually is
* Why Express uses middleware
* How middleware runs step-by-step
* What `next()` really does
* Why middleware is critical for Shopify apps

Once this clicks, Express will feel **logical**, not magical.



## What Is Middleware? (Plain English)

Middleware is:

> A function that runs **between** the request and the response.

That’s it.

It sits in the **middle**:

```
Request → Middleware → Route → Response
```



## Why Does Express Need Middleware?

Because most apps need to:

* Log requests
* Parse request bodies
* Authenticate users
* Verify signatures
* Handle errors

Instead of repeating this logic in every route,\
Express runs **middleware** before routes.



## Middleware Mental Model (Very Important)

Imagine an **airport security line**:

1. Check passport
2. Scan bags
3. Verify ticket
4. Board plane

Each step:

* Can stop you
* Or pass you forward

Middleware works the same way.



## What Middleware Looks Like

A middleware function looks like this:

```
function myMiddleware(req, res, next) {
  console.log('Middleware ran');
  next();
}
```

Key parts:

* `req` → request
* `res` → response
* `next()` → move to next step



## What Does `next()` Do?

`next()` means:

> “I’m done. Continue to the next middleware or route.”

If you **don’t** call `next()`:

* Request stops
* Route never runs

This is **intentional**.



## Add Your First Middleware

Update `app.js`:

```
app.use((req, res, next) => {
  console.log('Request received:', req.path);
  next();
});
```

Now restart server and visit `/`.

Terminal output:

```
Request received: /
```

Middleware ran **before** the route.

### `app.use` vs `app.get`

* `app.use` → runs for **every request**
* `app.get` → runs only for a specific route



## Middleware Order Matters (Critical)

Express runs middleware **top to bottom**.

Example:

```
app.use(middlewareA);
app.use(middlewareB);

app.get('/', handler);
```

Order:

1. middlewareA
2. middlewareB
3. handler

If order is wrong → bugs.



## Common Built-In Middleware

#### Body parser (JSON)

```
app.use(express.json());
```

This:

* Reads request body
* Parses JSON
* Attaches it to `req.body`

Without it:

```
req.body === undefined
```

#### URL-encoded data (forms)

```
app.use(express.urlencoded({ extended: true }));
```

Used for form submissions.



## Middleware in Shopify Apps (Very Important)

Shopify apps rely heavily on middleware for:

* OAuth validation
* HMAC verification
* Session checks
* Webhook verification
* Logging

You’ll see patterns like:

```
app.use(verifyShopifyRequest);
app.use(loadShopFromDB);
```

Each middleware:

* Does one job
* Passes control forward



## Blocking Requests (Powerful Concept)

Middleware can **stop** requests:

```
app.use((req, res, next) => {
  if (!req.query.shop) {
    return res.status(400).send('Missing shop');
  }
  next();
});
```

This is how security works.



## Request Flow (Visual)

1. Request enters
2. Middleware #1
3. Middleware #2
4. Route handler
5. Response sent



## One Sentence That Makes It Click

Repeat this:

> Middleware is just a function that runs before routes and can allow or block requests.

That’s it.



## What You Should Understand Now

You should now be clear on:

* What middleware is
* Why it exists
* What `next()` does
* Why order matters
* Why Shopify apps depend on middleware

If this clicks — Express stops being scary.



## ➡️ Next Article

#### 📘 Article 3.1 — What Is a Database? (Beginner Friendly)

We’ll switch gears and cover:

* Why apps need databases
* What data persistence means
* SQL vs NoSQL (at a high level)
* Why we’ll start with SQLite

This sets up **real app state**.
