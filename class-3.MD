# Lesson 3: Organize Your Page (Structure and Selectors)

**Objective:** organize a page with semantic tags, ids and classes, and style it with smarter CSS selectors.

> **Tip:** you are reading this file in VS Code. Press **Ctrl + Shift + V** to see it in a nicer, formatted view.

> **Call me if you need help at any time!**

---

## What you will learn

- `div` and `span`: generic boxes
- Semantic tags: `header`, `nav`, `main`, `section`, `footer`
- The difference between `id` and `class`
- Links that jump inside the same page
- New CSS selectors: groups, descendants and ids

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

## Part 1: Create your page

### Your turn

1. In the Explorer, create a folder called **`lesson-3`**.
2. Inside it, create **`index.html`** and **`style.css`**.
3. Copy the code below into `index.html` and save with **Ctrl + S**.
4. Connect `style.css` to your page (remember Lesson 2: the `<link>` goes inside `<head>`).
5. Test it with `body { background-color: lightblue; }`.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Gamer's Corner</title>
</head>
<body>

    <h1>Gamer's Corner</h1>
    <a href="#games">Games</a>
    <a href="#tips">Tips</a>

    <h2>Top Games</h2>
    <p>My three favourite games right now.</p>
    <ul>
        <li>Space Runner</li>
        <li>Pixel Quest</li>
        <li>Turbo Karts</li>
    </ul>

    <h2>Tips</h2>
    <p>Take a break every hour and drink water.</p>

    <p>Made by me, Year 8.</p>

</body>
</html>
```

The two links don't work yet. You will fix them in Part 4.

---

## Part 2: `div` and `span`

These two tags have no special meaning. They are **empty boxes** that you can name and style.

| Tag | What it is | Behaviour |
|---|---|---|
| `<div>` | A box that holds other things | Starts on a **new line** |
| `<span>` | A mark around a few words | Stays **inside the line** |

```html
<div class="card">
    <p>My favourite game is <span class="highlight">Space Runner</span>.</p>
</div>
```

```css
.highlight {
    color: tomato;
    background-color: yellow;
}
```

### Your turn

1. In the **Tips** paragraph, wrap the word **water** in `<span class="highlight">`.
2. Add the `.highlight` rule above to `style.css`.

**Challenge.** Which tag would you use to colour only **two words** inside a paragraph?

<details>
<summary>Check your answer</summary>

`<span>`
</details>

---

## Part 3: Semantic tags

**Semantic** tags look like a `div`, but their **name tells what they are**. This helps browsers, search engines and screen readers.

| Tag | What it holds |
|---|---|
| `<header>` | The top of the page: title, logo |
| `<nav>` | The main links |
| `<main>` | The main content (use it **once**) |
| `<section>` | A group of related content |
| `<footer>` | The bottom of the page: credits |

```html
<body>
    <header>
        <h1>Title</h1>
    </header>

    <nav>
        <a href="#">Link</a>
    </nav>

    <main>
        <section>
            <h2>First group</h2>
            <p>Text</p>
        </section>
    </main>

    <footer>
        <p>Credits</p>
    </footer>
</body>
```

### Your turn

Reorganize your page:

1. Put the `<h1>` inside a `<header>`.
2. Put the two links inside a `<nav>`.
3. Put **each** `<h2>` with its content inside its own `<section>`.
4. Put both sections inside a `<main>`.
5. Put "Made by me, Year 8." inside a `<footer>`.

Save and refresh. The page looks the same, but now it has **meaning**.

**Challenge.** Which tag holds the bottom of the page? Which one should be used only once?

<details>
<summary>Check your answer</summary>

The bottom of the page: `<footer>`. Used only once: `<main>`.
</details>

---

## Part 4: `id` and `class`

Both give a **name** to an element. The difference is how many times you can use it.

| | `class` | `id` |
|---|---|---|
| Use | Many elements | **One** element only |
| HTML | `class="card"` | `id="tips"` |
| CSS | `.card` | `#tips` |

### Links that jump

A link that starts with `#` jumps to the element with that **id**.

```html
<a href="#tips">Go to Tips</a>

<section id="tips">
    <h2>Tips</h2>
</section>
```

### Your turn

1. Add `id="games"` to the first `<section>` and `id="tips"` to the second.
2. To see the jump, make the sections tall. Add to `style.css`:

```css
section {
    min-height: 500px;
}
```

(`min-height` means "at least this tall".)

3. Click the links in your nav. The page jumps!

**Challenge.** Write the CSS selector for an element with `id="intro"`, and another for `class="intro"`.

<details>
<summary>Check your answer</summary>

```css
#intro { }
.intro { }
```

The id uses `#`. The class uses `.`
</details>

---

## Part 5: Smarter selectors

You can combine selectors to choose **exactly** what you want.

| Selector | Example | What it picks |
|---|---|---|
| Element | `p` | All `<p>` |
| Class | `.card` | All with `class="card"` |
| Id | `#tips` | The one with `id="tips"` |
| **Group** | `h1, h2` | The `<h1>` **and** the `<h2>` (comma) |
| **Descendant** | `nav a` | Only the `<a>` **inside** a `<nav>` (space) |

```css
/* Titles */
h1, h2 {
    color: tomato;
}

/* Only links inside the nav */
nav a {
    color: navy;
}

#tips {
    background-color: lightyellow;
}
```

> Text between `/*` and `*/` is a **comment**. The browser ignores it. Use it to label your CSS.

### Your turn

In `style.css`, add:

1. A comment and a rule that gives `h1, h2` the same colour.
2. A rule for `nav a` with a colour of your choice.
3. A rule that gives `header` and `footer` a dark background colour and white text.
4. A rule for `#tips` with a different background colour.

**Challenge.** Write one rule that makes all `<h2>` and `<h3>` gold.

<details>
<summary>Check your answer</summary>

```css
h2, h3 {
    color: gold;
}
```
</details>

**Challenge.** What does `footer a` pick?

<details>
<summary>Check your answer</summary>

Only the links that are **inside** the `<footer>`.
</details>

---

## Part 6: Find the bug

Each piece of code has **one mistake**. Find it and fix it.

```html
<!-- a: two boxes need the same style -->
<div id="box">One</div>
<div id="box">Two</div>

<!-- b -->
<header>
    <h1>Hi</h1>
</main>
```

```css
/* c: I want only the links inside the nav */
nav, a {
    color: red;
}

/* d: the HTML has id="tips" */
.tips {
    background-color: yellow;
}
```

<details>
<summary>Check your answers</summary>

```html
<!-- a: an id must be used only once. Use a class -->
<div class="box">One</div>
<div class="box">Two</div>

<!-- b: the closing tag must match -->
<header>
    <h1>Hi</h1>
</header>
```

```css
/* c: the comma means "nav AND a". Use a space */
nav a {
    color: red;
}

/* d: an id needs # */
#tips {
    background-color: yellow;
}
```
</details>

---

## Part 7: Send your work to GitHub

```powershell
git add .
git commit -m "Lesson 3: structure and selectors"
git push
```

**Show your screen to your teacher.**

---

## Bonus mission: a third section

1. Add a third `<section>` called **Gaming Setup** with its own `id`.
2. Add a link to it inside your `<nav>`.
3. Make the nav links change colour on hover. Hint: `nav a:hover`.

When it works, send it with a **new commit**:

```powershell
git add .
git commit -m "Lesson 3: add a third section"
git push
```

---

## Final checklist

- [ ] I created the `lesson-3` folder with `index.html` and `style.css`
- [ ] My page uses `header`, `nav`, `main`, `section` and `footer`
- [ ] My nav links jump to the sections with `id`
- [ ] I used a group selector and a descendant selector
- [ ] I used comments in my CSS
- [ ] I did `git add`, `git commit` and `git push`

---

## New words from today

| Word | Meaning |
|---|---|
| **div** | A generic box that starts on a new line |
| **span** | A generic mark inside a line of text |
| **Semantic** | A tag whose name tells what it is |
| **id** | A unique name for one element |
| **Group selector** | `h1, h2`: picks both |
| **Descendant selector** | `nav a`: picks the link inside the nav |
| **Comment** | A note the browser ignores |
