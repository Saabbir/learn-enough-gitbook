# 📘 Article 1.3 — Your First Node Script (Properly)

## Goal of this article

By the end, you will:

* Understand **how Node runs a file**
* Know what the **entry file** is
* Understand `require` / `import` at a conceptual level
* Learn what `process.env` is and why it matters
* Be mentally ready to create a server next

This article turns Node from “mystery” into “tool”.



## How Node Executes Code

When you run:

```
node app.js
```

Node does **exactly** this:

1. Reads `app.js` from top to bottom
2. Executes every line
3. Exits when finished (unless something keeps it alive)

There is no magic loop.\
No hidden framework.



## What Is the Entry File?

The **entry file** is:

* The first file Node executes
* Usually defined in `package.json`

Example:

```
"main": "app.js"
```

This means:

> “Start execution from `app.js`”



## Node ≠ Browser

Before we write anything, remember:

* No `window`
* No `document`
* No DOM

Node code is **not** frontend code.



## Step 1 — Create `app.js`

Inside your project folder:

```
shopify-app/
├── app.js
└── package.json
```

Put this in `app.js`:

```
console.log("App starting...");
```

Run:

```
node app.js
```

You should see:

```
App starting...
```

Congrats. That’s a backend app.



## Important Insight

This file:

* Runs on your machine
* Could also run on a server
* Does not depend on a browser

This is exactly how Shopify apps start.



## `require` — Importing Code (CommonJS)

Node allows you to split code into files.

Example:

```
const fs = require('fs');
```

This means:

> “Give me the filesystem module”

`fs` lets Node:

* Read files
* Write files



## Built-in vs Installed Modules

#### Built-in

* `fs`
* `path`
* `http`

No install needed.

#### Installed (via npm)

* `express`
* `dotenv`

Must be in `dependencies`.



## Example: Importing Your Own File

Create:

```
utils.js
```

```
// utils.js
function sayHello() {
  console.log("Hello from utils");
}

module.exports = sayHello;
```

Now in `app.js`:

```
const sayHello = require('./utils');

sayHello();
```

Run again:

```
node app.js
```

Node executes:

* `app.js`
* Imports `utils.js`
* Runs the function



## Key Mental Model

> `require` is just loading another file.

Nothing more.



## `process.env` — Environment Variables

This is **critical** for Shopify apps.

#### What are environment variables?

They are:

* Values outside your code
* Set by the system
* Used for secrets

Example:

```
SHOPIFY_API_KEY=abc123
```

#### Access in Node:

```
console.log(process.env.SHOPIFY_API_KEY);
```

Why this matters:

* Secrets don’t live in code
* Different values for dev / prod



## Why We Care (Future You Will Thank You)

Shopify apps require:

* API keys
* API secrets
* Access tokens

These **must never** be hard-coded.

`process.env` is how we stay safe.



## Execution Order (Important)

Node runs files **top to bottom**.

This matters when:

* Loading env vars
* Initializing servers
* Registering routes

Order matters.



## Mental Checkpoint

You should now understand:

* How Node runs a file
* What the entry file is
* What `require` does
* Why files are split
* What `process.env` is used for

If yes — you’re officially past the “backend fear wall”.



## ➡️ Next Article

#### 📘 Article 2.1 — What Is Express.js?

We’ll introduce:

* What Express is
* Why we don’t use raw Node HTTP
* How Express simplifies backend work
* How Express fits into Shopify apps

This is where we build **real servers**.
