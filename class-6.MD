# Lesson 6: Grid and Responsive Design

**Objective:** build layouts with rows and columns, and make your page look good on any screen, from phones to big monitors.

> **Tip:** you are reading this file in VS Code. Press **Ctrl + Shift + V** to see it in a nicer, formatted view.

> **Call me if you need help at any time!**

---

## What you will learn

- What **CSS Grid** is and when to use it instead of Flexbox
- Columns with `fr` and `repeat()`
- The **viewport** tag for phones
- **Media queries**: different styles for different screen sizes
- A shortcut: `auto-fit` and `minmax()`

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

1. In the Explorer, create a folder called **`lesson-6`**.
2. Inside it, create **`index.html`** and **`style.css`**.
3. Copy the code below into `index.html` and save with **Ctrl + S**.
4. Connect `style.css` to your page with the `<link>` tag.
5. Add these rules to `style.css`:

```css
* {
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
}

main {
    max-width: 900px;
    margin: 0 auto;
}

.item {
    background-color: lightyellow;
    border: 2px solid orange;
    border-radius: 10px;
    padding: 20px;
}
```

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Food Truck</title>
</head>
<body>

    <header>
        <h1>Food Truck</h1>
        <nav>
            <a href="#">Menu</a>
            <a href="#">Find us</a>
            <a href="#">Contact</a>
        </nav>
    </header>

    <main>
        <h2>Today's Menu</h2>

        <div class="menu">
            <div class="item">
                <h3>Cheese Burger</h3>
                <p>$5</p>
            </div>
            <div class="item">
                <h3>Veggie Wrap</h3>
                <p>$4</p>
            </div>
            <div class="item">
                <h3>Hot Dog</h3>
                <p>$3</p>
            </div>
            <div class="item">
                <h3>Fries</h3>
                <p>$2</p>
            </div>
            <div class="item">
                <h3>Lemonade</h3>
                <p>$2</p>
            </div>
            <div class="item">
                <h3>Ice Cream</h3>
                <p>$3</p>
            </div>
        </div>
    </main>

    <footer>
        <p>Food Truck, Year 8 project</p>
    </footer>

</body>
</html>
```

---

## Part 2: Flexbox or Grid?

| | Flexbox | Grid |
|---|---|---|
| Works in | **One** direction (a row **or** a column) | **Rows and columns** at the same time |
| Best for | Menus, headers, centering | Page layouts, galleries, card collections |

Use **Flexbox** for a line of things. Use **Grid** for a table-like layout.

---

## Part 3: Your first grid

Like Flexbox, Grid has a **container** (the parent) and **items** (the children).

```css
.menu {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 20px;
}
```

- `display: grid` turns the parent into a grid
- `grid-template-columns` says **how many columns** and how wide
- `fr` means **fraction** of the free space. `1fr 1fr 1fr` = 3 equal columns
- `gap` is the space between boxes

There is a shorter way to write it:

```css
grid-template-columns: repeat(3, 1fr);
```

| Value | Result |
|---|---|
| `repeat(3, 1fr)` | 3 equal columns |
| `1fr 2fr` | 2 columns. The second is **twice** as wide |
| `200px 1fr` | A fixed column of 200px, and the rest for the other |

### Your turn

Make `.menu` a grid with **3 equal columns** (use `repeat`) and a `gap` of `20px`.

**Challenge.** Write the CSS for a grid with **4 equal columns**.

<details>
<summary>Check your answer</summary>

```css
display: grid;
grid-template-columns: repeat(4, 1fr);
```
</details>

---

## Part 4: Items that take more space

An item can take **more than one column** with `grid-column: span 2;`.

```css
.featured {
    grid-column: span 2;
}
```

### Your turn

1. In your HTML, add `featured` to the first item: `<div class="item featured">`.
2. Add the `.featured` rule to `style.css`.
3. Give it a different `background-color`.

> An element can have **two classes** at once. Separate them with a space.

**Challenge.** What does `grid-column: span 3;` do?

<details>
<summary>Check your answer</summary>

The item takes the space of **3 columns**.
</details>

---

## Part 5: The viewport tag

Phones pretend to be big screens, so pages look tiny. This tag in the `<head>` stops that:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

It says: "use the **real width** of the device".

### Your turn

1. Add the `meta` tag inside `<head>`, under the `charset` line.
2. Test the page as a phone:
   - Press **F12** in the browser.
   - Press **Ctrl + Shift + M** to turn on the device mode.
   - Choose a phone from the list at the top.

> No device mode? Just make the browser window narrower with your mouse.

**Challenge.** What does the viewport tag fix?

<details>
<summary>Check your answer</summary>

It makes the page use the real width of the phone, so it does not look tiny.
</details>

---

## Part 6: Media queries

A **media query** applies CSS **only** when the screen matches a condition.

```css
@media (max-width: 700px) {
    .menu {
        grid-template-columns: 1fr;
    }
}
```

Read it like a sentence: **if** the screen is **700px wide or smaller**, **then** the menu has 1 column.

The pieces:

- `@media` starts the query
- `(max-width: 700px)` is the condition
- Inside the `{ }` are normal CSS rules

> Write media queries **after** your normal rules. If you write them before, the normal rules win!

### Your turn

Add to the **bottom** of `style.css`:

1. A media query for `max-width: 900px` that makes the menu have **2** columns.
2. A media query for `max-width: 600px` that makes the menu have **1** column.

Test them with the device mode or by shrinking the window.

**Challenge.** Write a media query that makes every `h1` have `font-size: 1.5rem` on screens of **500px or less**.

<details>
<summary>Check your answer</summary>

```css
@media (max-width: 500px) {
    h1 {
        font-size: 1.5rem;
    }
}
```
</details>

---

## Part 7: A shortcut: `auto-fit`

This single line makes a grid that adapts **by itself**:

```css
.menu {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 20px;
}
```

- `minmax(200px, 1fr)`: each column is **at least** 200px and shares the free space
- `auto-fit`: puts **as many columns as fit**

### Your turn

1. Keep your old code safe: select the old `.menu` rule and the two media queries, and press **Ctrl + /** to turn them into comments.
2. Add the new `.menu` rule above.
3. Resize the window. No media queries needed!

**Challenge.** In `minmax(250px, 1fr)`, what does `250px` mean?

<details>
<summary>Check your answer</summary>

Each column is never narrower than 250px.
</details>

---

## Part 8: A responsive header

Flexbox also works with media queries. On small screens, put the title above the nav:

```css
header {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

@media (max-width: 600px) {
    header {
        flex-direction: column;
        gap: 10px;
    }
}
```

### Your turn

1. Make the `header` a flex container like the example.
2. Add the media query so it becomes a column on small screens.
3. Give the `nav` `display: flex;` and a `gap` of `15px`.

---

## Part 9: Find the bug

Each piece of code has **one mistake**. Find it and fix it.

```css
/* a */
@media (max-width 700px) {
    .menu {
        grid-template-columns: 1fr;
    }
}

/* b */
.menu {
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}
```

```css
/* c: the menu stays with 3 columns on phones */
@media (max-width: 700px) {
    .menu {
        grid-template-columns: 1fr;
    }
}

.menu {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
}
```

```html
<!-- d: on a phone, the page looks tiny -->
<head>
    <meta charset="UTF-8">
    <title>Food Truck</title>
</head>
```

<details>
<summary>Check your answers</summary>

```css
/* a: the colon is missing */
@media (max-width: 700px) {
    .menu {
        grid-template-columns: 1fr;
    }
}

/* b: display: grid is missing */
.menu {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

/* c: the media query is BEFORE the normal rule, so the normal rule wins. Move it to the bottom */
.menu {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
}

@media (max-width: 700px) {
    .menu {
        grid-template-columns: 1fr;
    }
}
```

```html
<!-- d: the viewport tag is missing -->
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Food Truck</title>
</head>
```
</details>

---

## Part 10: Send your work to GitHub

```powershell
git add .
git commit -m "Lesson 6: grid and responsive design"
git push
```

**Show your screen to your teacher.**

---

## Bonus mission: a sidebar layout

1. Create a new `div` called `layout` with two children: `<aside>` (a side menu) and `<section>` (the content).
2. Make `.layout` a grid with `grid-template-columns: 200px 1fr;` and a `gap`.
3. Add a media query so that on screens of `600px` or less, the layout has only **1 column**.

When it works, send it with a **new commit**:

```powershell
git add .
git commit -m "Lesson 6: add a sidebar layout"
git push
```

---

## Final checklist

- [ ] I created the `lesson-6` folder with `index.html` and `style.css`
- [ ] My menu is a grid with 3 columns and a gap
- [ ] I added the viewport tag
- [ ] I wrote at least one media query
- [ ] I tested my page in the device mode (or with a narrow window)
- [ ] My header changes on small screens
- [ ] I did `git add`, `git commit` and `git push`

---

## New words from today

| Word | Meaning |
|---|---|
| **Grid** | A tool for layouts with rows and columns |
| **fr** | A fraction of the free space |
| **repeat()** | Repeats a column size many times |
| **Responsive** | A page that adapts to any screen size |
| **Viewport** | The visible area of the screen |
| **Media query** | CSS that only applies on some screen sizes |
| **Breakpoint** | The screen width where the layout changes |

Great job!