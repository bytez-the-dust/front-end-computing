# Lesson 7: Forms

**Objective:** build a sign-up form with different kinds of fields, and style it so it looks professional.

> **Tip:** you are reading this file in VS Code. Press **Ctrl + Shift + V** to see it in a nicer, formatted view.

> **Call me if you need help at any time!**

---

## What you will learn

- The `<form>`, `<label>` and `<input>` tags
- Input types: text, email, password, number, date
- `textarea`, `select`, radio buttons and checkboxes
- `required` and `placeholder`
- How to style forms, including the `:focus` state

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

1. In the Explorer, create a folder called **`lesson-7`**.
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
    max-width: 500px;
    margin: 0 auto;
    padding: 20px;
}
```

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Game Night</title>
</head>
<body>

    <header>
        <h1>Game Night</h1>
    </header>

    <main>
        <h2>Sign up</h2>

        <!-- Your form goes here -->

    </main>

    <footer>
        <p>Game Night, Year 8 project</p>
    </footer>

</body>
</html>
```

---

## Part 2: Your first field

A **form** collects information from the person using your page. Every field needs three things: a **label**, an **input**, and a **link** between them.

```html
<form>
    <div class="field">
        <label for="name">Your name</label>
        <input type="text" id="name" name="name" placeholder="Type your name">
    </div>
</form>
```

| Part | Its job |
|---|---|
| `<form>` | Holds all the fields |
| `<label>` | The text that tells what to type |
| `for="name"` | Connects the label to the input with `id="name"` |
| `type="text"` | The kind of field |
| `id` | The name used **by the label and by CSS** |
| `name` | The name of the information when the form is sent |
| `placeholder` | A light hint inside the empty field |

> The `for` of the label and the `id` of the input must be **exactly the same**. Then, clicking the label puts the cursor in the field.

> The `<input>` tag has **no closing tag**, like `<img>`.

### Your turn

Replace the comment in `<main>` with the form above. Click the label **Your name** in the browser. The cursor jumps into the field!

**Challenge.** An input has `id="email"`. What must the `for` of its label be?

<details>
<summary>Check your answer</summary>

```html
<label for="email">
```
</details>

---

## Part 3: Input types

The `type` changes what the field accepts.

| Type | Use |
|---|---|
| `text` | A short text, like a name |
| `email` | An email. The browser checks for an `@` |
| `password` | A secret. The letters become dots |
| `number` | Only numbers. Use `min` and `max` |
| `date` | A calendar to pick a date |

```html
<input type="email" id="email" name="email" placeholder="you@example.com" required>

<input type="number" id="age" name="age" min="7" max="18">
```

`required` means the form **cannot be sent** while this field is empty.

### Your turn

Add three more fields inside the `<form>`, each inside its own `<div class="field">`:

1. **Email**, with `type="email"` and `required`
2. **Age**, with `type="number"`, `min="7"` and `max="18"`
3. **Password**, with `type="password"` and `required`

**Challenge.** Write an input for a birthday.

<details>
<summary>Check your answer</summary>

```html
<label for="birthday">Birthday</label>
<input type="date" id="birthday" name="birthday">
```
</details>

---

## Part 4: More kinds of fields

### A big text box: `textarea`

```html
<label for="message">Message</label>
<textarea id="message" name="message" rows="4"></textarea>
```

### A drop-down list: `select`

```html
<label for="game">Favourite game</label>
<select id="game" name="game">
    <option value="space">Space Runner</option>
    <option value="pixel">Pixel Quest</option>
    <option value="karts">Turbo Karts</option>
</select>
```

### Radio buttons: choose **one**

All the radio buttons of the same question share the **same `name`**.

```html
<p>Platform:</p>
<input type="radio" id="pc" name="platform" value="pc">
<label for="pc" class="choice">PC</label>

<input type="radio" id="console" name="platform" value="console">
<label for="console" class="choice">Console</label>
```

### Checkbox: yes or no

```html
<input type="checkbox" id="agree" name="agree" required>
<label for="agree" class="choice">I agree to the rules</label>
```

### The send button

```html
<button type="submit">Join now</button>
```

> There is no server yet, so the page just reloads. But the browser still checks the `required` fields. Try to send an empty form!

### Your turn

Add to your form:

1. A **Message** `textarea`
2. A **Favourite game** `select` with three options
3. A **Platform** question with three radio buttons (PC, Console, Mobile). Use the same `name` for all
4. An **I agree** checkbox with `required`
5. A **Join now** button at the end

Test: can you choose two radio buttons at the same time? (You should not!)

**Challenge.** Why do radio buttons of the same question need the same `name`?

<details>
<summary>Check your answer</summary>

So the browser knows they belong to the same question and lets you choose **only one**.
</details>

---

## Part 5: Style your form

```css
.field {
    margin-bottom: 20px;
}

label {
    display: block;
    margin-bottom: 5px;
    font-weight: bold;
}

input,
select,
textarea {
    width: 100%;
    padding: 10px;
    border: 2px solid #aaa;
    border-radius: 8px;
    font-size: 1rem;
}
```

Now the radio buttons and the checkbox look strange: they are too wide. Fix them with an **attribute selector**. The square brackets pick an input by its `type`:

```css
input[type="radio"],
input[type="checkbox"] {
    width: auto;
}

.choice {
    display: inline;
    font-weight: normal;
}
```

> Why does `.choice` win over `label`? A class is **stronger** than a tag name.

### Your turn

Add all the rules above to `style.css`. Check that all fields have the same width, and that the radio buttons and the checkbox look normal.

**Challenge.** Write the selector that picks only inputs of `type="password"`.

<details>
<summary>Check your answer</summary>

```css
input[type="password"] {
}
```
</details>

---

## Part 6: Focus and the button

When you click inside a field, it is **in focus**. You can style it with `:focus`:

```css
input:focus,
select:focus,
textarea:focus {
    outline: none;
    border-color: dodgerblue;
}
```

Style the button too:

```css
button {
    padding: 12px 24px;
    background-color: dodgerblue;
    color: white;
    border: none;
    border-radius: 8px;
    font-size: 1rem;
    cursor: pointer;
}

button:hover {
    background-color: navy;
}
```

`cursor: pointer` turns the mouse into a hand.

### Your turn

1. Add the `:focus` rule and the button rules to `style.css`.
2. Change the colours to **your own**.
3. Click inside a field. The border changes colour!

**Challenge.** Which CSS pseudo-class styles a field when you click inside it?

<details>
<summary>Check your answer</summary>

`:focus`
</details>

---

## Part 7: Find the bug

Each piece of code has **one mistake**. Find it and fix it.

```html
<!-- a: clicking the label does nothing -->
<label for="email">Email</label>
<input type="email" id="mail" name="email">

<!-- b: I can choose both options -->
<input type="radio" id="easy" name="easy" value="easy">
<input type="radio" id="hard" name="hard" value="hard">

<!-- c: the information will have no name when sent -->
<input type="text" id="nickname">
```

```css
/* d: I want to style only text inputs, but it does not work */
input [type="text"] {
    background-color: lightyellow;
}
```

<details>
<summary>Check your answers</summary>

```html
<!-- a: for and id must match -->
<label for="email">Email</label>
<input type="email" id="email" name="email">

<!-- b: radio buttons of the same question share the same name -->
<input type="radio" id="easy" name="level" value="easy">
<input type="radio" id="hard" name="level" value="hard">

<!-- c: the name attribute is missing -->
<input type="text" id="nickname" name="nickname">
```

```css
/* d: no space! A space means "inside an input" */
input[type="text"] {
    background-color: lightyellow;
}
```
</details>

---

## Part 8: Send your work to GitHub

```powershell
git add .
git commit -m "Lesson 7: sign-up form"
git push
```

**Show your screen to your teacher.**

---

## Bonus mission: a smarter form

1. Add a field with `type="color"` called **Favourite colour**. What does the browser show?
2. Add a field with `type="range"`, `min="0"` and `max="10"` called **How excited are you?**
3. Make **two fields sit side by side** (use `display: flex` and `gap` on a `div` that holds them, like in Lesson 5).

When it works, send it with a **new commit**:

```powershell
git add .
git commit -m "Lesson 7: add more fields"
git push
```

---

## Final checklist

- [ ] I created the `lesson-7` folder with `index.html` and `style.css`
- [ ] Every field has a `label` connected with `for` and `id`
- [ ] My form has text, email, number and password fields
- [ ] My form has a `textarea`, a `select`, radio buttons and a checkbox
- [ ] I used `required` and `placeholder`
- [ ] My fields have the same width and a `:focus` style
- [ ] I did `git add`, `git commit` and `git push`

---

## New words from today

| Word | Meaning |
|---|---|
| **Form** | A group of fields that collects information |
| **Input** | A field where the user types or chooses |
| **Label** | The text that describes a field |
| **placeholder** | A light hint inside an empty field |
| **required** | The field cannot be empty |
| **Radio button** | A round option. You choose only one |
| **Checkbox** | A square option. Yes or no |
| **:focus** | The state of a field you clicked in |
| **Attribute selector** | `input[type="text"]`: picks by an attribute |

