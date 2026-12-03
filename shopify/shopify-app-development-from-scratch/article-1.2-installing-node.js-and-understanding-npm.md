# 📘 Article 1.2 — Installing Node.js & Understanding npm

## Goal of this article

By the end, you will:

* Install **Node.js**
* Understand what **npm** actually does
* Know what `package.json` is **and why it exists**
* Stop feeling confused by dependencies

This article removes a _huge_ mental block for beginners.



## First: What Are We Installing Exactly?

When people say:

> “Install Node.js”

They really mean:

* Install **Node runtime**
* Install **npm** (comes with Node)

#### After installation, you get:

* `node` → runs JavaScript
* `npm` → installs libraries



## What Is npm? (Plain English)

**npm** is:

> A tool that downloads other people’s JavaScript code and manages it for you

Instead of:

* Copy-pasting files
* Manually updating libraries

You say:

```
npm install express
```

And npm:

* Downloads it
* Saves it
* Keeps track of versions



## Step 1 — Install Node.js

#### 👉 Go to:

[https://nodejs.org](https://nodejs.org)

Choose:

* **LTS (Long Term Support)** ✅\
  Not “Current”.

Why?

* Stable
* Used in production
* Fewer surprises



### Verify Installation

Open your terminal and run:

```
node -v
```

You should see something like:

```
v18.x.x
```

Then:

```
npm -v
```

You should see:

```
9.x.x
```

If both work → ✅ you’re set.



### Important Terminal Reality Check

When you run:

```
node
```

You are:

> Running JavaScript **outside the browser**

This is the key shift.



### Quick Test (Optional but Helpful)

Create a file:

```
test.js
```

Put this inside:

```
console.log("Hello from Node");
```

Run:

```
node test.js
```

If you see the message → Node works.



## Step 2 — What Is a Project?

A **Node project** is just:

* A folder
* With a `package.json` file

Nothing more.



### What Is `package.json`?

`package.json` is:

> The ID card of your project

It answers:

* What is this project?
* What libraries does it use?
* How do we run it?



## Step 3 — Create Your First Project

Create a folder:

```
mkdir shopify-app
cd shopify-app
```

Initialize npm:

```
npm init
```

Answer the questions (you can press Enter for all).

This creates:

```
package.json
```



### Let’s Read `package.json` (Line by Line)

Example:

```
{
  "name": "shopify-app",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {},
  "dependencies": {}
}
```

#### What each part means:

##### `"name"`

Project name.\
Used internally by npm.

***

##### `"version"`

Your app’s version.\
Important later for updates.

***

##### `"main"`

Entry file.

* Tells Node where execution starts
* We’ll change this later

***

##### `"scripts"`

Shortcuts.

Example:

```
"scripts": {
  "start": "node app.js"
}
```

Then you can run:

```
npm start
```

***

##### `"dependencies"`

Libraries your app needs to run.

Example:

```
"dependencies": {
  "express": "^4.18.0"
}
```



## Key Insight About Dependencies

You **do not** commit libraries to your repo.

Instead:

* `package.json` lists them
* `npm install` downloads them

This is why `node_modules` is huge and ignored.



## Common Beginner Fear (Let’s Kill It)

> “There are too many dependencies 😰”

Truth:

* You didn’t write them
* You don’t need to understand them all
* You only need to know **what problem they solve**

You are a **user** of libraries, not their author.



## How This Relates to Shopify Apps

Every Shopify app:

* Is a Node project
* Has `package.json`
* Uses npm packages
* Starts with a single entry file

You’re already on the right path.



## What You Should Be Comfortable With Now

You should now understand:

* What Node.js is (runtime)
* What npm is (package manager)
* What `package.json` does
* How Node projects are structured
* That nothing magical is happening

If this feels _mostly clear_, that’s perfect.



## ➡️ Next Article

#### 📘 Article 1.3 — Your First Node Script (Properly)

We will:

* Understand how Node executes files
* Learn `require` / `import`
* Understand `process.env`
* Prepare for building a real server

This is where you start thinking like a backend dev.
