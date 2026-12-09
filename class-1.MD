# Lesson 1: Your First Web Page (HTML)

**Objective:** build a web page from scratch using HTML, and send it to GitHub.

> **Tip:** you are reading this file in VS Code. Press **Ctrl + Shift + V** to see it in a nicer, formatted view.

> **Call me if you need help at any time!**

---

## What you will learn

- What **HTML** and **tags** are
- The skeleton every web page needs
- Headings, paragraphs, lists, links and images
- How to open your page in the browser
- How to send your work to GitHub

---

## Part 0: Quick check

Open the terminal in VS Code (**Terminal → New Terminal**) and check:

```powershell
git branch
```

The asterisk (`*`) must be next to **your nickname**. Then get the newest lessons:

```powershell
git pull origin main
```

---

## Part 1: What is HTML?

**HTML** is the **skeleton** of a web page. It tells the browser what is on the page: a title, a text, a picture...

HTML uses **tags**. Most tags come in pairs: one to **open** and one to **close** (with a `/`).

```html
<p>Hello, world!</p>
```

- `<p>` opens the paragraph
- `Hello, world!` is the content
- `</p>` closes the paragraph

**Challenge.** Write the HTML for a paragraph that says "I love games".

<details>
<summary>Check your answer</summary>

```html
<p>I love games</p>
```
</details>

---

## Part 2: Create your page

Every web page starts with the same skeleton. Let's build yours.

### Your turn

1. In the Explorer (left side), right-click an empty space → **New Folder** → name it **`lesson-1`**.
2. Right-click the `lesson-1` folder → **New File** → name it **`index.html`**.
3. Copy the code below, paste it into `index.html` and save with **Ctrl + S**.

> Write the names **exactly like this**: lowercase, no spaces.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title></title>
</head>
<body>

</body>
</html>
```

### What does each part do?

| Part | Its job |
|---|---|
| `<!DOCTYPE html>` | Tells the browser: "this is HTML" |
| `<html>` | Holds the whole page |
| `<head>` | Information about the page (you can't see it on the page) |
| `<title>` | The name shown on the **browser tab** |
| `<body>` | Everything you **see** on the page |

> **VS Code shortcut:** in an empty `.html` file, type `!` and press **Tab**. The skeleton appears!

> Lines like `<!-- this -->` are **comments**. The browser ignores them. They are notes for humans.

### Your turn

Between `<title>` and `</title>`, write **My Favourite Things**. Save with **Ctrl + S**.

**Challenge.** Which part of the skeleton shows the name on the browser tab?

<details>
<summary>Check your answer</summary>

The `<title>` tag, inside `<head>`.
</details>

---

## Part 3: Open your page in the browser

1. In the Explorer, **right-click** `index.html` → **Reveal in File Explorer**.
2. **Double-click** `index.html`. Your page opens!

The page is empty, but look at the **browser tab**: it says **My Favourite Things**.

Changed something? Press **Ctrl + S** in VS Code, then **F5** in the browser. You will do this a lot!

---

## Part 4: Headings and paragraphs

**Headings** are titles. They go from `<h1>` (biggest) to `<h6>` (smallest). Use only **one** `<h1>` per page.

**Paragraphs** are normal text.

```html
<h1>My Page</h1>
<h2>About me</h2>
<p>My name is Alex and I am <strong>12</strong> years old.</p>
```

`<strong>` makes a word **bold**.

### Your turn

Inside `<body>`, add:

1. A main heading: **My Favourite Things**
2. A paragraph that introduces you. Make your **name** bold.

Save, go to the browser and press **F5**.

**Challenge.** Write the HTML for:

1. A main heading that says "My Pet"
2. A smaller heading that says "Meet Luna"
3. A paragraph that says "Luna is a dog."

<details>
<summary>Check your answer</summary>

```html
<h1>My Pet</h1>
<h2>Meet Luna</h2>
<p>Luna is a dog.</p>
```
</details>

---

## Part 5: Lists

Use `<ul>` for a list with bullets, and `<ol>` for a numbered list. Each item is an `<li>`.

```html
<ul>
    <li>Pizza</li>
    <li>Pasta</li>
</ul>

<ol>
    <li>Wake up</li>
    <li>Code</li>
</ol>
```

- `ul` = **u**nordered list (bullets)
- `ol` = **o**rdered list (numbers)
- `li` = **l**ist **i**tem

### Your turn

Add to your page:

1. A smaller heading: **My favourite foods**. Under it, a **bullet list** with 3 foods.
2. A smaller heading: **My top 3 games**. Under it, a **numbered list** with 3 games.

**Challenge.** Write a numbered list with three items: "Eat", "Sleep", "Code".

<details>
<summary>Check your answer</summary>

```html
<ol>
    <li>Eat</li>
    <li>Sleep</li>
    <li>Code</li>
</ol>
```
</details>

---

## Part 6: Links and images

### Links

The `<a>` tag makes a link. The `href` says **where** it goes.

```html
<a href="https://example.com">Visit my website</a>
```

### Images

The `<img>` tag shows a picture. It has **no closing tag**.

```html
<img src="photo.jpg" alt="A dog running on the beach">
```

- `src` = the **file** of the picture (it must be in the **same folder** as your HTML file)
- `alt` = a **description** of the picture, for people who cannot see it

> Picture file names: **lowercase**, **no spaces**. Example: `photo.jpg`

### Your turn

1. Add a **link** to a website you like.
2. Save any picture you like inside the `lesson-1` folder and name it **`photo.jpg`**. Add it to your page with a good `alt` description.

**Challenge.** Write the HTML for:

1. A link to `https://example.com` with the text "Click here"
2. An image from the file `cat.png`, with a description

<details>
<summary>Check your answer</summary>

```html
<a href="https://example.com">Click here</a>
<img src="cat.png" alt="A cat sleeping">
```

The `alt` text can be any good description.
</details>

---

## Part 7: Find the bug

Programmers make mistakes all the time. The skill is **finding** them! Each piece of HTML below has **one mistake**. Find it and fix it.

```html
<!-- a -->
<p>Hello world<p>

<!-- b -->
<a href="https://example.com">Visit

<!-- c -->
<img src="cat.png">
```

<details>
<summary>Check your answers</summary>

```html
<!-- a: the closing tag needs a slash -->
<p>Hello world</p>

<!-- b: the link was never closed -->
<a href="https://example.com">Visit</a>

<!-- c: the image needs an alt description -->
<img src="cat.png" alt="A cat sleeping">
```
</details>

---

## Part 8: Send your work to GitHub

Run these 3 commands in the terminal:

```powershell
git add .
git commit -m "Lesson 1: my first web page"
git push
```

- `git add .` puts your files in the box
- `git commit -m "..."` seals the box with a label
- `git push` sends the box to GitHub

> Write a **clear message** inside the quotes. Say what you did!

**Show your screen to your teacher.**

---

## Bonus mission: your hobby page

Create a **second page** about your favourite hobby. Make a new file **`hobby.html`** inside `lesson-1`.

It needs at least: a title, one `<h1>`, two `<h2>`, one paragraph and one list.

Then add a link **from `index.html` to `hobby.html`**:

```html
<a href="hobby.html">My hobby page</a>
```

When it works, send it with a **new commit**:

```powershell
git add .
git commit -m "Lesson 1: add my hobby page"
git push
```

---

## Final checklist

- [ ] I created the `lesson-1` folder and `index.html`
- [ ] My page has a title, headings and paragraphs
- [ ] My page has a bullet list and a numbered list
- [ ] My page has a link and an image with `alt`
- [ ] I opened my page in the browser
- [ ] I did `git add`, `git commit` and `git push`

---

## New words from today

| Word | Meaning |
|---|---|
| **HTML** | The skeleton of a web page |
| **Tag** | A word between `< >` that tells the browser what something is |
| **Head** | Information about the page |
| **Body** | Everything you see on the page |
| **Comment** | A note the browser ignores |
| **Alt** | A description of an image |
| **Commit** | A save point with a label |
| **Push** | Send your commits to GitHub |
