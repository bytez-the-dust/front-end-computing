# Lesson 8: Effects and Variables

**Objective:** bring your page to life with shadows, gradients, smooth movements, and colours you can change in one place.

> **Tip:** you are reading this file in VS Code. Press **Ctrl + Shift + V** to see it in a nicer, formatted view.

> **Call me if you need help at any time!**

---

## What you will learn

- `box-shadow` and `text-shadow`
- Gradients with `linear-gradient`
- Smooth changes with `transition`
- Movement with `transform`
- **CSS variables** with `var()`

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

1. In the Explorer, create a folder called **`lesson-8`**.
2. Inside it, create **`index.html`** and **`style.css`**.
3. Copy the HTML below into `index.html` and save with **Ctrl + S**.
4. Connect `style.css` to your page with the `<link>` tag.
5. Copy the CSS below into `style.css`. It is your **starting point**.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Level Up Games</title>
</head>
<body>

    <header>
        <h1>Level Up Games</h1>
    </header>

    <main>
        <div class="cards">

            <div class="card">
                <h2>Space Runner</h2>
                <p>Run and jump through space.</p>
                <a class="btn" href="#">Play now</a>
            </div>

            <div class="card">
                <h2>Pixel Quest</h2>
                <p>Find the hidden treasure.</p>
                <a class="btn" href="#">Play now</a>
            </div>

            <div class="card">
                <h2>Turbo Karts</h2>
                <p>Race against your friends.</p>
                <a class="btn" href="#">Play now</a>
            </div>

        </div>
    </main>

    <footer>
        <p>Level Up Games, Year 8 project</p>
    </footer>

</body>
</html>
```

```css
* {
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    margin: 0;
    background-color: #f4f4f8;
}

header,
footer {
    padding: 20px;
    text-align: center;
    color: white;
    background-color: #333333;
}

main {
    max-width: 900px;
    margin: 0 auto;
    padding: 20px;
}

.cards {
    display: flex;
    gap: 20px;
    flex-wrap: wrap;
}

.card {
    flex: 1;
    min-width: 250px;
    padding: 20px;
    background-color: white;
    border-radius: 12px;
}

.btn {
    display: inline-block;
    padding: 10px 20px;
    background-color: #6c5ce7;
    color: white;
    text-decoration: none;
    border-radius: 8px;
}
```

---

## Part 2: Shadows

```css
.card {
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
}

h1 {
    text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
}
```

The four numbers of a shadow:

| Number | Meaning |
|---|---|
| 1st | Move to the **right** (negative = left) |
| 2nd | Move **down** (negative = up) |
| 3rd | **Blur**: how soft the edge is |
| Colour | The colour of the shadow |

`rgba(0, 0, 0, 0.2)` is a colour with **transparency**. The last number goes from `0` (invisible) to `1` (solid).

### Your turn

1. Give the `.card` a `box-shadow`.
2. Give the `h1` a `text-shadow`.
3. Play with the numbers. What happens with a bigger blur?

**Challenge.** In `box-shadow: 0 8px 20px black;`, which number moves the shadow down?

<details>
<summary>Check your answer</summary>

The second one: `8px`.
</details>

---

## Part 3: Gradients

A gradient is a colour that **changes smoothly** into another.

```css
header {
    background: linear-gradient(to right, #6c5ce7, #dd2476);
}

.banner {
    background: linear-gradient(135deg, orange, tomato, gold);
}
```

- `to right`, `to bottom`... or an angle like `135deg`, set the **direction**
- After that, list **two or more colours**, separated by commas

> Gradients go in `background` (or `background-image`), **not** in `background-color`.

### Your turn

Change the `header` background to a gradient with your own colours.

**Challenge.** Write a gradient that goes from `red` at the top to `blue` at the bottom.

<details>
<summary>Check your answer</summary>

```css
background: linear-gradient(to bottom, red, blue);
```
</details>

---

## Part 4: Transitions

By default, changes happen **instantly**. A `transition` makes them **smooth**.

```css
.btn {
    background-color: #6c5ce7;
    transition: all 0.3s ease;
}

.btn:hover {
    background-color: #dd2476;
}
```

```css
transition: all 0.3s ease;
```

| Part | Meaning |
|---|---|
| `all` | Which properties to animate (`all` = everything) |
| `0.3s` | How long it takes (0.3 seconds) |
| `ease` | The speed style (`ease`, `linear`, `ease-in`, `ease-out`) |

> Put the `transition` on the **normal** rule, not on `:hover`. That way it is smooth **both** when the mouse comes in and when it goes out.

### Your turn

1. Add `transition: all 0.3s ease;` to `.btn`.
2. Add a `.btn:hover` rule that changes the `background-color`.
3. Try `0.1s` and `1s`. Which one do you prefer?

**Challenge.** Where must the `transition` go: in `.btn` or in `.btn:hover`?

<details>
<summary>Check your answer</summary>

In `.btn`. Then the movement is smooth when the mouse comes in **and** when it leaves.
</details>

---

## Part 5: Transform

`transform` moves, grows or turns an element **without** breaking the layout.

```css
.card:hover {
    transform: translateY(-8px);
}
```

| Value | What it does |
|---|---|
| `translateY(-8px)` | Moves up 8px (negative = up) |
| `translateX(10px)` | Moves 10px to the right |
| `scale(1.1)` | Grows to 110% |
| `rotate(5deg)` | Turns 5 degrees |

You can use **more than one**, separated by a space:

```css
transform: translateY(-5px) scale(1.05);
```

### Your turn

1. Add `transition: all 0.3s ease;` to `.card`.
2. Add a `.card:hover` rule: it moves **up** and has a **bigger shadow**.
3. Add `transform: scale(1.05);` to `.btn:hover`.

Move your mouse over the cards. They float!

**Challenge.** Write the CSS that makes an element turn 10 degrees when the mouse is over it.

<details>
<summary>Check your answer</summary>

```css
.element:hover {
    transform: rotate(10deg);
}
```
</details>

---

## Part 6: CSS variables

Your page now repeats the same colours many times. If you want to change one, you must change **all of them**. Variables fix this.

**Step 1.** Create the variables once, inside `:root` (it means "the whole page"). The name starts with two dashes `--`.

```css
:root {
    --main-color: #6c5ce7;
    --dark-color: #333333;
    --light-color: #f4f4f8;
}
```

**Step 2.** Use them with `var()`:

```css
.btn {
    background-color: var(--main-color);
}
```

Now change `--main-color` **once** and every place that uses it changes too.

### Your turn

1. Add the `:root` block at the **top** of `style.css`.
2. Replace the repeated colours with `var(...)`:
   - `body` background: `var(--light-color)`
   - `header` and `footer` background: `var(--dark-color)`
   - `.btn` background: `var(--main-color)`
3. Use `var(--main-color)` in your header gradient too.
4. Change `--main-color` to another colour. Everything updates!

**Challenge.** Create a variable called `--radius` with the value `12px`, and use it in `.card`.

<details>
<summary>Check your answer</summary>

```css
:root {
    --radius: 12px;
}

.card {
    border-radius: var(--radius);
}
```
</details>

---

## Part 7: Find the bug

Each piece of CSS has **one mistake**. Find it and fix it.

```css
/* a: the button changes smoothly in, but jumps back instantly */
.btn {
    background-color: purple;
}

.btn:hover {
    background-color: tomato;
    transition: all 0.3s ease;
}

/* b */
.card:hover {
    transform: translateY(-5);
}

/* c */
:root {
    --main_color: #6c5ce7;
}

.btn {
    background-color: var(--main-color);
}

/* d */
header {
    background: linear-gradient(to right #6c5ce7, #dd2476);
}
```

<details>
<summary>Check your answers</summary>

```css
/* a: the transition must be in the normal rule */
.btn {
    background-color: purple;
    transition: all 0.3s ease;
}

.btn:hover {
    background-color: tomato;
}

/* b: the unit is missing */
.card:hover {
    transform: translateY(-5px);
}

/* c: the names must be exactly the same (dash, not underscore) */
:root {
    --main-color: #6c5ce7;
}

/* d: a comma is missing after "to right" */
header {
    background: linear-gradient(to right, #6c5ce7, #dd2476);
}
```
</details>

---

## Part 8: Send your work to GitHub

```powershell
git add .
git commit -m "Lesson 8: effects and variables"
git push
```

**Show your screen to your teacher.**

---

## Bonus mission: a dark theme

1. Add one more variable called `--card-color` with the value `white`. Use it as the `background-color` of the `.card`.
2. Create a **dark theme** by changing **only** the values inside `:root`: dark `--light-color`, dark `--card-color`, and light text.
3. Do you need to change any other rule? Why not?

<details>
<summary>Check your answer</summary>

No. Every rule uses `var()`, so changing the values in `:root` changes the whole page.
</details>

When it works, send it with a **new commit**:

```powershell
git add .
git commit -m "Lesson 8: add a dark theme"
git push
```

---

## Final checklist

- [ ] I created the `lesson-8` folder with `index.html` and `style.css`
- [ ] My cards have a `box-shadow` and my title has a `text-shadow`
- [ ] My header has a gradient
- [ ] My button changes smoothly on hover
- [ ] My cards move up on hover
- [ ] I used at least three CSS variables
- [ ] I did `git add`, `git commit` and `git push`

---

## New words from today

| Word | Meaning |
|---|---|
| **box-shadow** | A shadow around a box |
| **rgba()** | A colour with transparency |
| **Gradient** | A colour that changes smoothly into another |
| **transition** | Makes a change smooth instead of instant |
| **transform** | Moves, grows or turns an element |
| **Variable** | A name that stores a value to use many times |
| **:root** | The whole page, where variables are created |

Great job!