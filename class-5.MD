# Lesson 5: Flexbox and Images

**Objective:** put elements side by side, center anything, and make images fit their boxes.

> **Tip:** you are reading this file in VS Code. Press **Ctrl + Shift + V** to see it in a nicer, formatted view.

> **Call me if you need help at any time!**

---

## What you will learn

- How to make images behave inside boxes
- What **Flexbox** is
- `justify-content`, `align-items` and `gap`
- `flex-direction` and `flex-wrap`
- How to make boxes share space with `flex: 1`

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

1. In the Explorer, create a folder called **`lesson-5`**.
2. Inside it, create **`index.html`** and **`style.css`**.
3. Copy the code below into `index.html` and save with **Ctrl + S**.
4. Connect `style.css` to your page with the `<link>` tag.
5. From Lesson 4, add these two rules to `style.css`:

```css
* {
    box-sizing: border-box;
}

main {
    max-width: 900px;
    margin: 0 auto;
}
```

> You need **internet** to see the pictures.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Live Music Club</title>
</head>
<body>

    <header>
        <h1>Live Music Club</h1>
        <nav>
            <a href="#">Home</a>
            <a href="#">Shows</a>
            <a href="#">Contact</a>
        </nav>
    </header>

    <section class="hero">
        <h2>Feel the music</h2>
    </section>

    <main>
        <div class="cards">

            <div class="card">
                <img src="https://images.unsplash.com/photo-1470225620780-dba8ba36b745?w=800" alt="A live music show">
                <h3>Friday Night</h3>
                <p>Local bands play loud and proud.</p>
            </div>

            <div class="card">
                <img src="https://images.unsplash.com/photo-1493225457124-a3eb161ffa5f?w=800" alt="A live music show">
                <h3>Saturday Show</h3>
                <p>A big stage with big lights.</p>
            </div>

            <div class="card">
                <img src="https://images.unsplash.com/photo-1459749411175-04bf5292ceea?w=800" alt="A live music show">
                <h3>Sunday Jam</h3>
                <p>Bring a friend and sing along.</p>
            </div>

        </div>
    </main>

    <footer>
        <p>Live Music Club, Year 8 project</p>
    </footer>

</body>
</html>
```

The pictures are huge and everything is stacked. Let's fix that!

---

## Part 2: Images in CSS

Big pictures break pages. Two rules keep them under control:

```css
img {
    max-width: 100%;
    height: auto;
}
```

- `max-width: 100%` means: **never wider** than the box it is in
- `height: auto` keeps the **proportions**

For a picture with a **fixed height**, use `object-fit`:

```css
.card img {
    width: 100%;
    height: 200px;
    object-fit: cover;
    border-radius: 10px;
}
```

| `object-fit` | What it does |
|---|---|
| `fill` | Stretches the picture (it looks squashed). This is the default |
| `cover` | Fills the box and **crops** the extra. No stretching |
| `contain` | Shows the **whole** picture, with empty space if needed |

### Your turn

Add both rules above to `style.css`. The pictures now fit nicely!

**Challenge.** Which property stops a picture from looking stretched when you give it a fixed width and height?

<details>
<summary>Check your answer</summary>

`object-fit: cover` (or `contain`).
</details>

---

## Part 3: What is Flexbox?

**Flexbox** is a tool to place boxes **in a line**, side by side or one under the other.

You need two things:

- A **container**: the parent that gets `display: flex`
- **Items**: the direct children inside it

```html
<div class="row">
    <div>1</div>
    <div>2</div>
    <div>3</div>
</div>
```

```css
.row {
    display: flex;
}
```

The three boxes are now **side by side**.

> The `display: flex` goes on the **parent**, never on the children.

### Your turn

Make the `<nav>` a flex container:

```css
nav {
    display: flex;
}
```

The links are now side by side.

**Challenge.** In `<div class="row"><p>A</p><p>B</p></div>`, which element gets `display: flex`?

<details>
<summary>Check your answer</summary>

The `div` with class `row`, because it is the parent.

```css
.row {
    display: flex;
}
```
</details>

---

## Part 4: Align your items

A flex container has **two directions**:

- **Main axis:** the direction of the line (horizontal, by default)
- **Cross axis:** the opposite direction (vertical, by default)

| Property | Works on | Common values |
|---|---|---|
| `justify-content` | The **main** axis | `flex-start`, `center`, `flex-end`, `space-between` |
| `align-items` | The **cross** axis | `stretch`, `flex-start`, `center`, `flex-end` |
| `gap` | Space **between** items | `20px` |

`space-between` pushes the first item to the start, the last item to the end, and shares the rest.

```css
.row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 20px;
}
```

### Your turn

1. Make the `<header>` a flex container.
2. Use `justify-content: space-between;` so the title is on the left and the nav is on the right.
3. Use `align-items: center;` so they sit in the middle, vertically.
4. Give the `nav` a `gap` of `15px`.

**Challenge.** Which property moves items along the **main** axis, and which along the **cross** axis?

<details>
<summary>Check your answer</summary>

Main axis: `justify-content`. Cross axis: `align-items`.
</details>

---

## Part 5: Direction and wrap

```css
.row {
    display: flex;
    flex-direction: column;
    flex-wrap: wrap;
}
```

| Property | Values | What it does |
|---|---|---|
| `flex-direction` | `row` (default) | Items side by side |
| | `column` | Items **one under the other** |
| `flex-wrap` | `nowrap` (default) | All items stay in **one line** |
| | `wrap` | Items go to the **next line** when there is no space |

> With `flex-direction: column`, the axes swap: `justify-content` now works **vertically**.

### Your turn

Make `.cards` a flex container with a `gap` of `20px` and `flex-wrap: wrap`.

**Challenge.** What does `flex-wrap: wrap` do when the items do not fit in one line?

<details>
<summary>Check your answer</summary>

The items that do not fit move to the next line.
</details>

---

## Part 6: Share the space with `flex: 1`

`flex: 1` tells an item: "grow and take your fair share of the free space".

```css
.card {
    flex: 1;
    min-width: 250px;
}
```

- `flex: 1` on all cards makes them **equal** in width
- `min-width: 250px` means a card is **never narrower** than 250px. When there is no space, the card wraps to the next line

### Your turn

1. Add the `.card` rule above to `style.css`.
2. Give the `.card` a `padding`, a `border` and a `border-radius`.
3. Make your browser window narrower. The cards wrap!

**Challenge.** Three cards have `flex: 1`. One of them changes to `flex: 2`. What happens?

<details>
<summary>Check your answer</summary>

That card gets **twice** the space of each of the others.
</details>

---

## Part 7: Center anything

Centering is easy with Flexbox. Use it on the hero:

```css
.hero {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 200px;
    background-color: navy;
    color: white;
}
```

The text is in the **exact center** of the box, horizontally and vertically.

### Your turn

Add the `.hero` rule to `style.css`. Try other colours and heights!

**Challenge.** Write the three lines of CSS that center the content of a box, both ways.

<details>
<summary>Check your answer</summary>

```css
display: flex;
justify-content: center;
align-items: center;
```
</details>

---

## Part 8: Find the bug

Each piece of CSS has **one mistake**. Find it and fix it.

```css
/* a: I want the cards side by side with space between them */
.cards {
    justify-content: space-between;
    gap: 20px;
}

/* b: I want to center the cards inside .cards */
.card {
    justify-content: center;
}

/* c */
nav {
    display: flex;
    align-items: space-between;
}

/* d: the picture looks squashed */
.card img {
    width: 100%;
    height: 200px;
}
```

<details>
<summary>Check your answers</summary>

```css
/* a: display: flex is missing */
.cards {
    display: flex;
    justify-content: space-between;
    gap: 20px;
}

/* b: justify-content goes on the container (the parent) */
.cards {
    display: flex;
    justify-content: center;
}

/* c: space-between belongs to justify-content. For align-items use center */
nav {
    display: flex;
    align-items: center;
}

/* d: object-fit is missing */
.card img {
    width: 100%;
    height: 200px;
    object-fit: cover;
}
```
</details>

---

## Part 9: Send your work to GitHub

```powershell
git add .
git commit -m "Lesson 5: flexbox and images"
git push
```

**Show your screen to your teacher.**

---

## Bonus mission: a column of cards

1. Add a **fourth** card. Watch how the cards wrap.
2. Change `.cards` to `flex-direction: column;`. What happens?
3. Change it back to `row`.
4. Make the `footer` a flex container that centers its text.

When it works, send it with a **new commit**:

```powershell
git add .
git commit -m "Lesson 5: add a fourth card"
git push
```

---

## Final checklist

- [ ] I created the `lesson-5` folder with `index.html` and `style.css`
- [ ] My pictures fit their boxes with `object-fit`
- [ ] My header has the title on the left and the nav on the right
- [ ] My cards sit side by side and wrap when the window is narrow
- [ ] My hero text is centered
- [ ] I did `git add`, `git commit` and `git push`

---

## New words from today

| Word | Meaning |
|---|---|
| **Flexbox** | A tool to place boxes in a line |
| **Container** | The parent with `display: flex` |
| **Item** | A direct child of the container |
| **Main axis** | The direction of the line |
| **Cross axis** | The opposite direction |
| **gap** | Space between items |
| **wrap** | Items go to the next line when there is no space |
| **object-fit** | How a picture fills its box |

Great job!