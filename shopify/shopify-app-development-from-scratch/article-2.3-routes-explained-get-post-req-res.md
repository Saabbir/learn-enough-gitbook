# 📘 Article 2.3 — Routes Explained (GET, POST, req, res)

## Goal of this article

By the end, you will understand:

* What a **route** really is
* What **GET** and **POST** mean (properly)
* What `req` (request) contains
* What `res` (response) does
* How Shopify apps use routes everywhere

This article is **core backend knowledge**.



## What Is a Route? (Plain English)

A **route** is:

> A rule that says:\
> “If a request comes to _this URL_ with _this method_, run _this code_”

That’s it.



## Route Structure in Express

Every route looks like this:

```
app.METHOD(PATH, HANDLER)
```

Example:

```
app.get('/products', (req, res) => {
  res.send('Products page');
});
```

Read it as:

> “When someone sends a GET request to `/products`, run this function.”



### METHOD — GET vs POST (Very Important)

#### GET

* Used to **fetch** data
* Should not change anything
* Safe to refresh
* Used in browser address bar

Example:

```
app.get('/products', ...)
```

#### POST

* Used to **send** data
* Usually changes something
* Used by forms, APIs, webhooks

Example:

```
app.post('/install', ...)
```

#### Rule of Thumb

* GET → “Give me something”
* POST → “Here’s some data, do something”



### Create Multiple Routes

Update your `app.js`:

```
app.get('/', (req, res) => {
  res.send('Home page');
});

app.get('/about', (req, res) => {
  res.send('About page');
});

app.get('/products', (req, res) => {
  res.send('Products list');
});
```

Restart server and try:

* `/`
* `/about`
* `/products`

Each URL hits a **different route**.



### `req` — The Incoming Request

`req` contains **everything** the client sends.

Important properties:

#### `req.method`

```
console.log(req.method);
```

Outputs:

```
GET
```

#### `req.path`

```
console.log(req.path);
```

#### `req.query` (Query Parameters)

URL:

```
/products?limit=10&sort=asc
```

Code:

```
app.get('/products', (req, res) => {
  console.log(req.query);
  res.send('Check terminal');
});
```

Output:

```
{ limit: '10', sort: 'asc' }
```



## Query Parameters in Shopify Apps

Shopify **heavily** uses query params:

* `shop=my-store.myshopify.com`
* `code=abc123`
* `hmac=xyz`

You will read these via:

```
req.query.shop
```

This is critical for OAuth.



## `res` — The Server’s Reply

`res` controls **what goes back**.

Common methods:

#### `res.send()`

```
res.send('Hello');
```

Can send:

* Text
* HTML
* JSON

#### `res.json()`

```
res.json({ success: true });
```

Sends JSON with correct headers.

#### `res.status()`

```
res.status(404).send('Not found');
```

Status codes matter for APIs.



### Request → Response Lifecycle

Visualize this flow:

1. Client sends request
2. Express finds matching route
3. Your handler runs
4. You build a response
5. Response is sent
6. Request is finished

Once you call `res.send()` → **done**.



## Routes in a Shopify App (Real Examples)

You’ll build routes like:

```
GET  /install
GET  /auth/callback
POST /webhooks/app/uninstalled
GET  /api/products
```

Each route:

* Has a clear job
* Handles one responsibility



## Critical Backend Rule

> One request = one response

You cannot:

* Send twice
* Send later
* Forget to send

If you do, requests hang or crash.



## Mini Exercise (Mental)

Ask yourself:

* If a merchant installs an app → GET or POST?
* If Shopify sends a webhook → GET or POST?
* If browser loads a page → GET or POST?

Answers:

* Install redirect → GET
* Webhook → POST
* Page load → GET



## What You Should Understand Now

You should now be comfortable with:

* What a route is
* How GET and POST differ
* What `req` contains
* What `res` does
* How URLs map to backend logic

If this clicks — backend just got _much_ easier.



## ➡️ Next Article

#### 📘 Article 2.4 — Middleware (The Most Confusing Thing Made Simple)

We’ll explain:

* What middleware really is
* Why everyone struggles with it
* How Express processes requests step by step
* Why Shopify apps rely on middleware heavily
