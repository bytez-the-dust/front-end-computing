# Lesson 4: Boxes, Space and Fonts

**Objective:** control the size and space of boxes, turn links into buttons, and choose fonts for your page.

> **Tip:** you are reading this file in VS Code. Press **Ctrl + Shift + V** to see it in a nicer, formatted view.

> **Call me if you need help at any time!**

---

## What you will learn

- The box model: content, padding, border and margin
- Why `box-sizing: border-box` saves you
- `display`: block, inline and inline-block
- Units: `px`, `%` and `rem`
- Google Fonts and text styling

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

1. In the Explorer, create a folder called **`lesson-4`**.
2. Inside it, create **`index.html`** and **`style.css`**.
3. Copy the code below into `index.html` and save with **Ctrl + S**.
4. Connect `style.css` to your page with the `<link>` tag, inside `<head>`.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Pet Club</title>
</head>
<body>

    <header>
        <h1>Pet Club</h1>
        <nav>
            <a href="#">Home</a>
            <a href="#">Pets</a>
            <a href="#">Contact</a>
        </nav>
    </header>

    <main>
        <section class="card">
            <h2>Luna the Dog</h2>
            <p>Luna loves long walks and loud barks.</p>
        </section>

        <section class="card">
            <h2>Milo the Cat</h2>
            <p>Milo loves sleeping and eating tuna.</p>
        </section>

        <section class="card">
            <h2>Coco the Rabbit</h2>
            <p>Coco loves carrots and soft grass.</p>
        </section>
    </main>

    <footer>
        <p>Pet Club, Year 8 project</p>
    </footer>

</body>
</html>
```

---

## Part 2: The box model

**Every** element on a page is a box with 4 layers:

```
+-------------------------------+
|            margin             |
|   +-----------------------+   |
|   |        border         |   |
|   |   +---------------+   |   |
|   |   |    padding    |   |   |
|   |   |   [content]   |   |   |
|   |   +---------------+   |   |
|   +-----------------------+   |
+-------------------------------+
```

| Layer | Meaning |
|---|---|
| **Content** | The text or picture |
| **Padding** | Space **inside**, around the content |
| **Border** | The line around the padding |
| **Margin** | Space **outside**, away from other boxes |

### Shorthand: many values in one line

```css
.card {
    padding: 20px;              /* all 4 sides */
    padding: 10px 30px;         /* top and bottom, then left and right */
    padding: 5px 10px 15px 20px; /* top, right, bottom, left (clockwise) */
}
```

You can also choose one side: `margin-top`, `padding-left`, `border-bottom`...

### Your turn

Give the `.card` class:

1. `padding` of `20px`
2. A `border` of `2px solid` and a colour
3. `margin` of `20px 0`
4. `border-radius` of `10px`

**Challenge.** What does `margin: 10px 40px;` mean?

<details>
<summary>Check your answer</summary>

`10px` on the top and bottom, `40px` on the left and right.
</details>

---

## Part 3: `box-sizing`

There is a trap. Look at this box:

```css
.card {
    width: 300px;
    padding: 20px;
    border: 2px solid black;
}
```

You would think the box is **300px** wide. But the browser adds the padding and the border **on top**:

300 + 20 + 20 + 2 + 2 = **344px**

The fix is to tell the browser: "the width **includes** padding and border".

```css
* {
    box-sizing: border-box;
}
```

The `*` selector means **everything**. Now the box is exactly **300px**.

> Almost every developer writes this rule at the **top** of the CSS file.

### Your turn

Add the `*` rule at the **top** of `style.css`.

**Challenge.** A box has `width: 200px`, `padding: 10px` and `border: 5px solid` (**without** `border-box`). How wide is it in total?

<details>
<summary>Check your answer</summary>

200 + 10 + 10 + 5 + 5 = **230px**. With `border-box` it would be exactly **200px**.
</details>

---

## Part 4: `display`

The `display` property decides **how a box behaves**.

| Value | Behaviour | Examples |
|---|---|---|
| `block` | Starts on a **new line**, takes the full width. Accepts width and height | `div`, `p`, `h1`, `section` |
| `inline` | Stays **in the line**. Ignores width and height | `a`, `span` |
| `inline-block` | Stays **in the line**, but accepts width, height and padding | |
| `none` | Hides the element completely | |

### Turn links into buttons

```css
nav a {
    display: inline-block;
    padding: 10px 20px;
    background-color: tomato;
    color: white;
    text-decoration: none;
    border-radius: 5px;
}
```

`text-decoration: none` removes the underline of a link.

### Your turn

Style `nav a` like the example above. Choose your own colours!

**Challenge.** Which `display` value keeps a box in the line **and** lets you set padding and width?

<details>
<summary>Check your answer</summary>

`inline-block`
</details>

---

## Part 5: Units and centering

| Unit | Meaning |
|---|---|
| `px` | A fixed number of pixels |
| `%` | A percentage of the **parent** box |
| `rem` | A multiple of the base font size. `1rem` is usually `16px` |

To make a page that is **not too wide** and sits in the **center**:

```css
main {
    max-width: 800px;
    margin: 0 auto;
}
```

`max-width` means "as wide as needed, but never wider than this".

### Your turn

1. Add the `main` rule above to `style.css`.
2. Make the `.card` boxes fill the main area with `width: 100%;`. Thanks to `border-box`, they fit perfectly!
3. Set `h1` to `font-size: 2.5rem;` and `p` to `font-size: 1rem;`.

**Challenge.** What is the difference between `width: 800px` and `max-width: 800px`?

<details>
<summary>Check your answer</summary>

`width: 800px` is **always** 800px. `max-width: 800px` can be **smaller** on small screens, but never bigger than 800px.
</details>

---

## Part 6: Fonts and text

### Google Fonts

1. Add this line inside `<head>`, **above** your `style.css` link:

```html
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;700&display=swap" rel="stylesheet">
```

2. Use the font in your CSS. Always add a **backup** font after the comma:

```css
body {
    font-family: "Poppins", sans-serif;
}
```

> You need **internet** to load the font.

### More text properties

| Property | Example | Effect |
|---|---|---|
| `font-weight` | `700` or `bold` | Thicker letters |
| `line-height` | `1.6` | Space between lines |
| `letter-spacing` | `2px` | Space between letters |
| `text-transform` | `uppercase` | Changes to CAPITALS |
| `text-decoration` | `none` or `underline` | Line on the text |

### Your turn

1. Add the Google Fonts link and use **Poppins** on the `body`.
2. Make the `h1` `uppercase` with a `letter-spacing` of `3px`.
3. Give the `p` a `line-height` of `1.6`.
4. Center the text of the `footer`.

**Challenge.** Write the CSS to make every `<h2>` bold and uppercase.

<details>
<summary>Check your answer</summary>

```css
h2 {
    font-weight: bold;
    text-transform: uppercase;
}
```
</details>

---

## Part 7: Find the bug

Each piece of CSS has **one mistake**. Find it and fix it.

```css
/* a */
.card {
    padding: 20 px;
}

/* b */
body {
    font-family: Poppins sans-serif;
}

/* c: I want the main area centered */
main {
    max-width: 800px;
    margin: 0 center;
}

/* d: I want buttons that sit side by side AND accept padding */
nav a {
    display: inline;
    padding: 10px 20px;
}
```

<details>
<summary>Check your answers</summary>

```css
/* a: no space between number and unit */
.card {
    padding: 20px;
}

/* b: a comma is missing */
body {
    font-family: "Poppins", sans-serif;
}

/* c: the keyword is auto */
main {
    max-width: 800px;
    margin: 0 auto;
}

/* d: inline ignores vertical padding. Use inline-block */
nav a {
    display: inline-block;
    padding: 10px 20px;
}
```
</details>

---

## Part 8: Send your work to GitHub

```powershell
git add .
git commit -m "Lesson 4: boxes, display and fonts"
git push
```

**Show your screen to your teacher.**

---

## Bonus mission: a bigger club

1. Add a **fourth** card with another pet.
2. Give the cards a `background-color` and change their text colour.
3. Change `nav a` to `display: block`. What happens to the links? Change it back to `inline-block`.

When it works, send it with a **new commit**:

```powershell
git add .
git commit -m "Lesson 4: add a fourth card"
git push
```

---

## Final checklist

- [ ] I created the `lesson-4` folder with `index.html` and `style.css`
- [ ] I used `box-sizing: border-box` on `*`
- [ ] My `.card` has padding, border, margin and round corners
- [ ] My nav links look like buttons
- [ ] My main area is centered with `max-width`
- [ ] I used a Google Font and at least three text properties
- [ ] I did `git add`, `git commit` and `git push`

---

## New words from today

| Word | Meaning |
|---|---|
| **Box model** | Content, padding, border and margin |
| **border-box** | The width includes padding and border |
| **display** | How a box behaves in the page |
| **inline-block** | In the line, but accepts width and padding |
| **max-width** | The widest a box can be |
| **rem** | A unit based on the base font size |
| **Google Fonts** | Free fonts you can load from the internet |

Great job!