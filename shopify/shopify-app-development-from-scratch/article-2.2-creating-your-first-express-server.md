# 📘 Article 2.2 — Creating Your First Express Server

## Goal of this article

By the end, you will:

* Install Express
* Create a real backend server
* Understand **each line** of server code
* Open a route in the browser
* Truly _feel_ how backend works

This is where backend becomes **real**.



## Before We Start — What Are We Building?

We are building:

* A server
* That listens on a port
* And responds to a browser request

Nothing more. Nothing less.



## Step 1 — Install Express

Inside your project folder:

```
npm install express
```

What just happened:

* Express was downloaded
* Added to `node_modules`
* Saved in `package.json`

Check `package.json`:

```
"dependencies": {
  "express": "^4.18.0"
}
```

That’s npm doing its job.



## Step 2 — Create the Server File

We’ll use:

```
app.js
```

Your folder now:

```
shopify-app/
├── app.js
├── node_modules/
├── package.json
└── package-lock.json
```



## Step 3 — Write the Server (Line by Line)

Open `app.js` and write this:

```
const express = require('express');
```

#### What this does

* Imports the Express library
* Gives us a function called `express`

#### Next line:

```
const app = express();
```

#### What this does

* Creates an **Express application**
* `app` is your server instance

Think:

> “This is my backend app”

#### Now add a route:

```
app.get('/', (req, res) => {
  res.send('Hello from my first server');
});
```

Let’s break this down **slowly**.

##### `app.get`

* Handles HTTP **GET** requests

##### `'/'`

* The URL path
* This means: homepage

##### `(req, res)`

* `req` → incoming request
* `res` → response we send back

##### `res.send(...)`

* Sends text to the browser
* Ends the response

#### Final Step — Start Listening

Add this at the bottom:

```
app.listen(3000, () => {
  console.log('Server running on http://localhost:3000');
});
```

#### What this does

* Starts the server
* Listens on port **3000**
* Keeps Node running



### Full `app.js` (Final)

```
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send('Hello from my first server');
});

app.listen(3000, () => {
  console.log('Server running on http://localhost:3000');
});
```

Nothing hidden. Nothing skipped.



## Step 4 — Run the Server

In terminal:

```
node app.js
```

You should see:

```
Server running on http://localhost:3000
```



## Step 5 — Open It in the Browser

Open:

```
http://localhost:3000
```

You should see:

```
Hello from my first server
```

🎉 **That is a backend server responding to a browser.**



## What Just Happened (Important)

Let’s connect the dots:

1. Browser sent a request to `/`
2. Express matched the route
3. Your function ran
4. Server sent a response
5. Browser displayed it

This is **everything** backend does.



## Stop & Restart (Reality Check)

* Stop server → `Ctrl + C`
* Restart → `node app.js`

You must restart when code changes (for now).

Later we’ll automate this.



## Very Important Mental Shift

Repeat this:

> “My server is just JavaScript\
> running forever and waiting for requests.”

No magic.\
No cloud yet.\
No Shopify yet.



## What You Should Be Comfortable With Now

You should now understand:

* How to install Express
* What `app` represents
* How routes work
* What `req` and `res` are
* How a server listens on a port
* How a browser talks to your backend

If this worked — you’re officially a backend dev now 🙂



## ➡️ Next Article

#### 📘 Article 2.3 — Routes Explained (GET, POST, req, res)

We’ll go deeper into:

* Multiple routes
* URL paths
* Query parameters
* Request vs response
* Why Shopify apps rely heavily on routes
