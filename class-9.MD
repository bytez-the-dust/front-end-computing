# Lesson 9: Meet JavaScript

**Objective:** make your page react to clicks using JavaScript: variables, functions, the DOM and events.

> **Tip:** you are reading this file in VS Code. Press **Ctrl + Shift + V** to see it in a nicer, formatted view.

> **Call me if you need help at any time!**

---

## What you will learn

- What **JavaScript** is and how to connect it to your page
- Variables: `let` and `const`
- Functions
- The **DOM**: how JavaScript finds and changes elements
- **Events**: doing something when the user clicks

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

1. In the Explorer, create a folder called **`lesson-9`**.
2. Inside it, create **three** files: **`index.html`**, **`style.css`** and **`script.js`**.
3. Copy the HTML below into `index.html` and save with **Ctrl + S**.
4. Connect `style.css` with the `<link>` tag, inside `<head>`.
5. Connect `script.js` with this line, at the **bottom** of `<body>`, just before `</body>`:

```html
<script src="script.js"></script>
```

> Why at the **bottom**? The browser reads the page from top to bottom. The JavaScript needs the buttons and texts to **exist** before it can use them.

6. Copy the CSS below into `style.css`.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Magic Button</title>
</head>
<body>

    <header>
        <h1>Magic Button</h1>
    </header>

    <main>
        <h2 id="message">Hello, visitor!</h2>
        <p id="counter">Clicks: 0</p>
        <button id="magicBtn">Click me</button>
    </main>

    <footer>
        <p>Magic Button, Year 8 project</p>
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
    text-align: center;
}

header,
footer {
    padding: 20px;
    background-color: #333333;
    color: white;
}

main {
    padding: 40px 20px;
}

button {
    padding: 12px 24px;
    background-color: #6c5ce7;
    color: white;
    border: none;
    border-radius: 8px;
    font-size: 1rem;
    cursor: pointer;
}
```

---

## Part 2: What is JavaScript?

- **HTML** is the skeleton
- **CSS** is the clothes
- **JavaScript** is the **brain**: it makes things **happen**

JavaScript lives in `script.js`. Lines that start with `//` are **comments**.

The simplest command prints a message in the **console**, a secret screen for programmers:

```js
// This is a comment
console.log("JavaScript works!");
```

### Your turn

1. Write the `console.log` line above in `script.js` and save with **Ctrl + S**.
2. In the browser, press **F12** and click the **Console** tab.
3. Press **F5**. Your message appears in the console!

> The console is also where JavaScript shows **errors** in red. Always check it when something does not work.

**Challenge.** Write the JavaScript that prints "Hello, world!" in the console.

<details>
<summary>Check your answer</summary>

```js
console.log("Hello, world!");
```
</details>

---

## Part 3: Variables

A **variable** is a box with a name that stores a value.

```js
let score = 0;
const player = "Alex";

score = score + 1;
console.log(player + " has " + score + " points");
```

| Keyword | Meaning |
|---|---|
| `let` | A variable that **can change** later |
| `const` | A variable that **cannot change** |

Three kinds of values:

| Kind | Example |
|---|---|
| Text (always in quotes) | `"Hello"` |
| Number | `42` |
| True or false | `true`, `false` |

> The `=` does **not** mean "equal". It means "store this value in the box".

> The `+` between texts **joins** them.

### Your turn

In `script.js`, create a `const` with your name and a `let` with your age. Use `console.log` to print a sentence with both.

**Challenge.** What does this print?

```js
let x = 2;
x = x + 3;
console.log(x);
```

<details>
<summary>Check your answer</summary>

`5`
</details>

---

## Part 4: Functions

A **function** is a group of instructions with a name. You write it **once** and use it **many times**.

```js
function sayHi() {
    console.log("Hi!");
}

sayHi();
sayHi();
```

- `function` creates the function
- The instructions go inside `{ }`
- `sayHi();` **runs** it (with the parentheses)

A function can receive information, called a **parameter**:

```js
function greet(name) {
    console.log("Hello, " + name + "!");
}

greet("Sam");
greet("Luna");
```

### Your turn

Write a function called `greet` like the example. Run it with two different names.

**Challenge.** Write a function called `double` that receives a number `n` and prints `n * 2`.

<details>
<summary>Check your answer</summary>

```js
function double(n) {
    console.log(n * 2);
}
```
</details>

---

## Part 5: The DOM

The **DOM** is how JavaScript sees your HTML page: a tree of elements it can find and change.

**Find** an element by its `id`:

```js
const message = document.getElementById("message");
```

**Change** its text and style:

```js
message.textContent = "You are awesome!";
message.style.color = "tomato";
message.style.backgroundColor = "yellow";
```

- `textContent` is the text inside the element
- `style.color` changes the CSS. In JavaScript, `background-color` becomes `backgroundColor` (no dash, capital letter)

> JavaScript is **case sensitive**: `textContent` works, `textcontent` does not.

### Your turn

In `script.js`, find the `message` element and change its text and colour. Refresh the browser.

**Challenge.** Write the JavaScript that finds the element with `id="title"` and changes its text to "New title".

<details>
<summary>Check your answer</summary>

```js
const title = document.getElementById("title");
title.textContent = "New title";
```
</details>

---

## Part 6: Events

An **event** is something that happens: a click, a key press... With `addEventListener` you tell the page: "when this happens, run this function".

```js
const magicBtn = document.getElementById("magicBtn");
const message = document.getElementById("message");

function changeText() {
    message.textContent = "You clicked the button!";
}

magicBtn.addEventListener("click", changeText);
```

Read it like a sentence: the button **listens** for a **click**, and then runs `changeText`.

> Write `changeText` **without** parentheses. With `changeText()` the function would run **immediately**, not on the click.

### Your turn

1. Delete the old lines that changed the `message` when the page loaded.
2. Write the code above. Click the button!
3. Inside the function, also change the colour of the message.

**Challenge.** Complete the line so that `saveBtn` runs the function `save` when clicked.

```js
saveBtn.____________("click", ____________);
```

<details>
<summary>Check your answer</summary>

```js
saveBtn.addEventListener("click", save);
```
</details>

---

## Part 7: A click counter

Now combine a variable and a function:

```js
const counter = document.getElementById("counter");
let count = 0;

function addOne() {
    count = count + 1;
    counter.textContent = "Clicks: " + count;
}

magicBtn.addEventListener("click", addOne);
```

Each click makes `count` bigger and **shows** the new value on the page.

> A shorter way to write `count = count + 1;` is `count++;`

### Your turn

1. Add the counter code to your `script.js`. Both functions (`changeText` and `addOne`) can listen to the same button.
2. Use `count++;` instead of `count = count + 1;`.

**Challenge.** Why do we use `let` for `count` and not `const`?

<details>
<summary>Check your answer</summary>

Because the value of `count` **changes** with each click. A `const` cannot change.
</details>

---

## Part 8: Find the bug

Each piece of JavaScript has **one mistake**. Find it and fix it. Check the **console** for clues!

```js
// a: the element is not found
const btn = document.getElementById(magicBtn);

// b: the function runs when the page loads, not on click
btn.addEventListener("click", changeText());

// c: nothing changes on the page
message.textcontent = "Hello";

// d: this gives an error
const count = 0;
count = count + 1;
```

<details>
<summary>Check your answers</summary>

```js
// a: the id must be in quotes
const btn = document.getElementById("magicBtn");

// b: no parentheses after the function name
btn.addEventListener("click", changeText);

// c: JavaScript is case sensitive
message.textContent = "Hello";

// d: a const cannot change. Use let
let count = 0;
count = count + 1;
```
</details>

---

## Part 9: Send your work to GitHub

```powershell
git add .
git commit -m "Lesson 9: my first JavaScript"
git push
```

**Show your screen to your teacher.**

---

## Bonus mission: more magic

1. Add a **Reset** button that sets `count` back to `0` and updates the text.
2. Add a button that changes the **background colour of the whole page**. Hint: `document.body.style.backgroundColor = "lightblue";`
3. Make the message change colour **every time** you click, using a list of colours. Ask your teacher for a hint!

When it works, send it with a **new commit**:

```powershell
git add .
git commit -m "Lesson 9: add reset and colour buttons"
git push
```

---

## Final checklist

- [ ] I created the `lesson-9` folder with `index.html`, `style.css` and `script.js`
- [ ] My `<script>` line is at the bottom of `<body>`
- [ ] I used `console.log` and checked the console
- [ ] I used `let` and `const`
- [ ] I wrote a function and used `addEventListener`
- [ ] My counter goes up when I click the button
- [ ] I did `git add`, `git commit` and `git push`

---

## New words from today

| Word | Meaning |
|---|---|
| **JavaScript** | The language that makes a page react |
| **Console** | The screen where JavaScript prints messages and errors |
| **Variable** | A named box that stores a value |
| **let / const** | A variable that can change / cannot change |
| **Function** | A group of instructions with a name |
| **Parameter** | Information a function receives |
| **DOM** | How JavaScript sees the HTML page |
| **Event** | Something that happens, like a click |
| **textContent** | The text inside an element |

Great job!