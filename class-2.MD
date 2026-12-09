# Lesson 2: Make It Beautiful (CSS)

**Objective:** use CSS to add colours, fonts and layout to a web page, and send it to GitHub.

> **Tip:** you are reading this file in VS Code. Press **Ctrl + Shift + V** to see it in a nicer, formatted view.

> **Call me if you need help at any time!**

---

## What you will learn

- What **CSS** is and how to connect it to your HTML
- Colours, fonts and text alignment
- What a **class** is
- Boxes: size, space, borders and round corners
- A hover effect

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

## Part 1: What is CSS?

If HTML is the **skeleton** of a page, **CSS** is the **clothes**. It changes how things **look**.

A CSS rule has 3 parts:

```css
p {
    color: red;
}
```

| Part | Example | Meaning |
|---|---|---|
| **Selector** | `p` | **What** do you want to change? |
| **Property** | `color` | **Which** thing do you want to change? |
| **Value** | `red` | **How** should it look? |

Remember: the **colon** `:` goes after the property, and the **semicolon** `;` goes at the end of the line.

**Challenge.** Write a CSS rule that makes all `<h1>` titles blue.

<details>
<summary>Check your answer</summary>

```css
h1 {
    color: blue;
}
```
</details>

---

## Part 2: Create your page

You need a page to decorate. Let's build one.

### Your turn

1. In the Explorer, right-click an empty space → **New Folder** → name it **`lesson-2`**.
2. Right-click the `lesson-2` folder → **New File** → name it **`index.html`**.
3. Copy the code below, paste it into `index.html` and save with **Ctrl + S**.
4. Open it in the browser: right-click `index.html` → **Reveal in File Explorer** → double-click.

> Write the names **exactly like this**: lowercase, no spaces.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My Favourite Game</title>
</head>
<body>

    <h1>My Favourite Game</h1>

    <div class="card">
        <h2>Space Runner</h2>
        <p>Run, jump and fly through space.</p>
        <ul>
            <li>Easy mode</li>
            <li>Hard mode</li>
            <li>Multiplayer</li>
        </ul>
        <a href="https://example.com">Visit the game website</a>
    </div>

</body>
</html>
```

The page looks very plain. Let's fix that!

---

## Part 3: Connect CSS to your HTML

CSS lives in its **own file**. You need to **connect** it to your HTML.

### Your turn

**Step 1.** Create a file called **`style.css`** in the **same folder** as your `index.html` (the `lesson-2` folder).

**Step 2.** Add this line inside the `<head>` of your HTML:

```html
<head>
    <meta charset="UTF-8">
    <title>My Favourite Game</title>
    <link rel="stylesheet" href="style.css">
</head>
```

- `link` connects another file to your page
- `href="style.css"` is the **name** of the file

**Step 3.** Test it! Write this in `style.css`, save both files, and press **F5** in the browser:

```css
body {
    background-color: lightblue;
}
```

If the page turns blue, it works!

> Page has no style? Check: is the file called exactly `style.css`? Is the `<link>` line inside `<head>`? Did you press **Ctrl + S**?

**Challenge.** Which tag connects `style.css` to your HTML page, and where does it go?

<details>
<summary>Check your answer</summary>

The `<link rel="stylesheet" href="style.css">` tag, inside `<head>`.
</details>

---

## Part 4: Colours

There are 2 ways to write a colour:

```css
h1 {
    color: tomato;
    background-color: #1e1e2e;
}
```

- **Colour names:** `red`, `blue`, `tomato`, `gold`...
- **Hex codes:** `#` and 6 characters, like `#1e1e2e`. There are millions!

| Property | Changes |
|---|---|
| `color` | The colour of the **text** |
| `background-color` | The colour **behind** |

> In VS Code, a small coloured square appears next to a colour. Click it to pick any colour you want!

### Your turn

In `style.css`:

1. Change the `body` background to **your own colour** (try a hex code).
2. Give the `h1` a text **colour**.
3. Give the `h2` a **different** text colour from the `h1`.

**Challenge.** Write a rule that makes every `<p>` have **white text** on a **black background**.

<details>
<summary>Check your answer</summary>

```css
p {
    color: white;
    background-color: black;
}
```
</details>

---

## Part 5: Text

```css
body {
    font-family: Arial, sans-serif;
    font-size: 18px;
}

h1 {
    text-align: center;
}
```

| Property | Meaning | Example |
|---|---|---|
| `font-family` | The type of letter | `Arial, sans-serif` |
| `font-size` | How big the text is | `18px` |
| `text-align` | Where the text sits | `left`, `center`, `right` |

> Changing `body` changes **the whole page** at once.

### Your turn

1. In the `body` rule, set the font to `Arial, sans-serif` and the size to `18px`.
2. Make the `h1` **centered**.

**Challenge.** Write a rule that centers all `<h2>` titles and makes them `30px`.

<details>
<summary>Check your answer</summary>

```css
h2 {
    text-align: center;
    font-size: 30px;
}
```
</details>

---

## Part 6: Classes

What if you want to style **only one** box, not every `<div>`? Give it a **class**.

Look at your HTML. The box already has a class:

```html
<div class="card">
    <h2>Space Runner</h2>
    <p>Run, jump and fly through space.</p>
</div>
```

In your CSS, use a **dot** and the class name:

```css
.card {
    background-color: white;
}
```

> The dot `.` is very important! Without it, CSS looks for a tag called `card`, and it does not exist.

### Your turn

Add this rule to `style.css`. The card gets a white background!

```css
.card {
    background-color: white;
}
```

**Challenge.** An HTML box has `class="menu"`. Write the CSS selector for it.

<details>
<summary>Check your answer</summary>

```css
.menu {
}
```

The selector is `.menu`, with a dot.
</details>

---

## Part 7: Boxes

Every element is a **box**. You can change its size, space and border:

```css
.card {
    width: 300px;
    padding: 20px;
    border: 2px solid black;
    border-radius: 10px;
    margin: 20px auto;
}
```

| Property | Meaning |
|---|---|
| `width` | How wide the box is |
| `padding` | Space **inside** the box |
| `border` | The line around the box (size, style, colour) |
| `border-radius` | Round corners. Bigger number = rounder |
| `margin` | Space **outside** the box |

> **Magic trick:** `margin: 20px auto;` puts the box in the **center** of the page. It only works if the box has a `width`.

### Your turn

Add to your `.card` rule:

1. A `width` of `300px`
2. A `padding` of `20px`
3. A `border` and a `border-radius`
4. A `margin` that centers the card on the page

**Challenge.** Which property gives space **inside** a box, and which gives space **outside**?

<details>
<summary>Check your answer</summary>

Inside: `padding`. Outside: `margin`.
</details>

---

## Part 8: Hover

You can change something when the mouse is **over** it. Add `:hover` to the selector:

```css
a {
    color: blue;
}

a:hover {
    color: orange;
}
```

Move your mouse over the link. The colour changes!

### Your turn

Make your link **change colour** when the mouse is over it.

**Challenge.** Write a rule that makes a link turn **red** when the mouse is over it.

<details>
<summary>Check your answer</summary>

```css
a:hover {
    color: red;
}
```
</details>

---

## Part 9: Find the bug

Each piece of CSS below has **one mistake**. Find it and fix it.

```css
/* a */
p {
    color red;
}

/* b */
h1 {
    color: blue
    font-size: 40px;
}

/* c: the HTML has class="card" */
card {
    padding: 20px;
}
```

<details>
<summary>Check your answers</summary>

```css
/* a: the colon is missing */
p {
    color: red;
}

/* b: the semicolon after blue is missing */
h1 {
    color: blue;
    font-size: 40px;
}

/* c: a class needs a dot */
.card {
    padding: 20px;
}
```
</details>

---

## Part 10: Send your work to GitHub

```powershell
git add .
git commit -m "Lesson 2: styling my page with CSS"
git push
```

**Show your screen to your teacher.**

---

## Bonus mission: two cards

1. Copy the whole `<div class="card">...</div>` and paste it **under** the first one.
2. Change the game name, text and list to **another game** you love.
3. Both cards should look the same without writing any new CSS. Why?

<details>
<summary>Check your answer</summary>

Because both use the same class, `card`. One CSS rule styles all of them.
</details>

When it works, send it with a **new commit**:

```powershell
git add .
git commit -m "Lesson 2: add a second card"
git push
```

---

## Final checklist

- [ ] I created the `lesson-2` folder with `index.html` and `style.css`
- [ ] I connected the CSS with the `<link>` line
- [ ] My page has colours and a new font
- [ ] My `.card` has width, padding, border and round corners
- [ ] My link changes colour on hover
- [ ] I did `git add`, `git commit` and `git push`

---

## New words from today

| Word | Meaning |
|---|---|
| **CSS** | The language that styles a web page |
| **Selector** | What you want to change |
| **Property** | Which thing you want to change |
| **Value** | How it should look |
| **Class** | A name you give to an element so you can style only it |
| **Padding** | Space inside a box |
| **Margin** | Space outside a box |
| **Hover** | When the mouse is over something |
