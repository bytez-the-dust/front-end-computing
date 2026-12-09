# Lesson 10: Make Decisions (Final Project)

**Objective:** use JavaScript to make decisions, read what the user types, and switch styles. Then build your final mini project: the **Game Hub**.

> **Tip:** you are reading this file in VS Code. Press **Ctrl + Shift + V** to see it in a nicer, formatted view.

> **Call me if you need help at any time!**

---

## What you will learn

- `if` and `else`
- Reading what the user types in an `input`
- Turning CSS classes on and off with `classList`
- Working with many elements using `querySelectorAll` and `forEach`
- Building tabs like the ones in your first Music Player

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

1. In the Explorer, create a folder called **`lesson-10`**.
2. Inside it, create **`index.html`**, **`style.css`** and **`script.js`**.
3. Copy the HTML below into `index.html` and save with **Ctrl + S**.
4. Connect `style.css` inside `<head>`, and `script.js` at the **bottom** of `<body>`.
5. Copy the CSS below into `style.css`.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Game Hub</title>
</head>
<body>

    <header>
        <h1>Game Hub</h1>
        <button id="themeBtn">Dark mode</button>
    </header>

    <main>

        <section class="panel">
            <h2>Guess the number</h2>
            <p>I am thinking of a number between 1 and 10.</p>
            <input type="number" id="guessInput" min="1" max="10">
            <button id="guessBtn">Guess</button>
            <p id="result"></p>
        </section>

        <section class="panel">
            <h2>Game info</h2>

            <div class="tab-buttons">
                <button class="tab-btn" data-target="about">About</button>
                <button class="tab-btn" data-target="rules">Rules</button>
                <button class="tab-btn" data-target="tips">Tips</button>
            </div>

            <div class="tab-content" id="about">
                <p>Game Hub is a place to play small games.</p>
            </div>
            <div class="tab-content" id="rules">
                <p>Type a number and press Guess. Be fair and have fun!</p>
            </div>
            <div class="tab-content" id="tips">
                <p>Start with 5. It splits the numbers in half.</p>
            </div>
        </section>

    </main>

    <footer>
        <p>Game Hub, Year 8 project</p>
    </footer>

</body>
</html>
```

```css
* {
    box-sizing: border-box;
}

:root {
    --bg: #f4f4f8;
    --text: #222222;
    --panel: #ffffff;
    --accent: #6c5ce7;
}

body.dark {
    --bg: #1b1b2f;
    --text: #f1f1f1;
    --panel: #2c2c4a;
}

body {
    font-family: Arial, sans-serif;
    margin: 0;
    background-color: var(--bg);
    color: var(--text);
    transition: all 0.3s ease;
}

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px;
    background-color: var(--accent);
    color: white;
}

header button {
    background-color: white;
    color: var(--accent);
}

main {
    max-width: 700px;
    margin: 0 auto;
    padding: 20px;
}

.panel {
    background-color: var(--panel);
    padding: 20px;
    border-radius: 12px;
    margin-bottom: 20px;
}

button {
    padding: 10px 20px;
    background-color: var(--accent);
    color: white;
    border: none;
    border-radius: 8px;
    font-size: 1rem;
    cursor: pointer;
}

input {
    padding: 10px;
    border: 2px solid var(--accent);
    border-radius: 8px;
    font-size: 1rem;
}

.tab-buttons {
    display: flex;
    gap: 10px;
    margin-bottom: 15px;
}

.tab-content {
    display: none;
}

.tab-content.active {
    display: block;
}

footer {
    text-align: center;
    padding: 20px;
}
```

The page looks nice, but nothing works yet. Time for JavaScript!

---

## Part 2: `if` and `else`

An `if` lets the program **choose**.

```js
let score = 12;

if (score >= 10) {
    console.log("Level up!");
} else {
    console.log("Keep trying!");
}
```

Read it: **if** the score is 10 or more, print "Level up!". **Otherwise**, print "Keep trying!".

To compare values, use these symbols:

| Symbol | Meaning |
|---|---|
| `===` | Is **equal** to |
| `!==` | Is **not** equal to |
| `>` / `<` | Bigger than / smaller than |
| `>=` / `<=` | Bigger **or equal** / smaller **or equal** |

For three or more options, add `else if`:

```js
if (score > 20) {
    console.log("Expert");
} else if (score > 10) {
    console.log("Player");
} else {
    console.log("Beginner");
}
```

> **Careful!** One `=` stores a value. **Three** `===` compare two values.

**Challenge.** What does this print?

```js
let age = 13;
if (age >= 13) {
    console.log("Welcome!");
} else {
    console.log("Sorry!");
}
```

<details>
<summary>Check your answer</summary>

`Welcome!` because 13 is bigger **or equal** to 13.
</details>

---

## Part 3: Read what the user types

Use `.value` to get what is inside an input. It always comes as **text**, so use `Number()` to turn it into a number.

```js
const guessInput = document.getElementById("guessInput");
const guess = Number(guessInput.value);
```

### Your turn: Guess the number

Write this in `script.js`:

```js
const secret = 7;
const guessInput = document.getElementById("guessInput");
const guessBtn = document.getElementById("guessBtn");
const result = document.getElementById("result");

function checkGuess() {
    const guess = Number(guessInput.value);

    if (guess === secret) {
        result.textContent = "Correct! You win!";
    } else if (guess < secret) {
        result.textContent = "Too low. Try again.";
    } else {
        result.textContent = "Too high. Try again.";
    }
}

guessBtn.addEventListener("click", checkGuess);
```

Test it. Can you win in 3 tries?

**Challenge.** Why do we need `Number(...)` around `guessInput.value`?

<details>
<summary>Check your answer</summary>

Because `.value` is always **text**. `"7"` is not the same as `7`, so the comparison would fail.
</details>

---

## Part 4: Switch classes with `classList`

With JavaScript you can **add** or **remove** a CSS class. The CSS does the styling.

```js
element.classList.add("active");      // adds the class
element.classList.remove("active");   // removes the class
element.classList.toggle("active");   // adds it if missing, removes it if present
```

> Write the class name **without the dot**: `"active"`, not `".active"`.

Your CSS already has a `body.dark` rule that changes the variables. You only need to turn the class on and off.

### Your turn: Dark mode

```js
const themeBtn = document.getElementById("themeBtn");

function switchTheme() {
    document.body.classList.toggle("dark");
}

themeBtn.addEventListener("click", switchTheme);
```

Click the button. The whole page changes with **one line** of JavaScript, thanks to the CSS variables from Lesson 8!

**Challenge.** What is the difference between `classList.add("dark")` and `classList.toggle("dark")`?

<details>
<summary>Check your answer</summary>

`add` always adds the class. `toggle` adds it if the element does not have it, and removes it if it does.
</details>

---

## Part 5: Many elements at once

`getElementById` finds **one** element. To find **many**, use `querySelectorAll` with a CSS selector. Then go through them one by one with `forEach`.

```js
const tabButtons = document.querySelectorAll(".tab-btn");

tabButtons.forEach(function (button) {
    console.log(button.textContent);
});
```

`forEach` runs the function **once for each element**. The `button` is the current one.

Open the console. You will see **About**, **Rules** and **Tips**.

**Challenge.** What does `document.querySelectorAll(".card")` return?

<details>
<summary>Check your answer</summary>

**All** the elements with `class="card"`, as a list.
</details>

---

## Part 6: Build the tabs

Look at your HTML. Each button has `data-target`, the `id` of the content it should show:

```html
<button class="tab-btn" data-target="about">About</button>
<div class="tab-content" id="about">...</div>
```

In JavaScript, you read it with `button.dataset.target`.

The plan for each click:

1. **Hide** all contents (remove `active`)
2. **Show** the content of the clicked button (add `active`)

### Your turn

```js
const tabButtons = document.querySelectorAll(".tab-btn");
const tabContents = document.querySelectorAll(".tab-content");

tabButtons.forEach(function (button) {
    button.addEventListener("click", function () {

        tabContents.forEach(function (content) {
            content.classList.remove("active");
        });

        const target = document.getElementById(button.dataset.target);
        target.classList.add("active");
    });
});
```

Click the three tabs. They work like the buttons of your first Music Player!

> Your CSS hides every `.tab-content` and only shows the one with `.active`. JavaScript only moves the class around.

**Challenge.** Why do we remove `active` from **all** the contents before adding it to one?

<details>
<summary>Check your answer</summary>

Otherwise the previous tabs would stay open. Removing it from all guarantees that **only one** is shown.
</details>

---

## Part 7: Find the bug

Each piece of JavaScript has **one mistake**. Find it and fix it. Check the **console**!

```js
// a: it always says "Correct!"
if (guess = secret) {
    result.textContent = "Correct!";
}

// b: it never says "Correct!", even when I type 7
const guess = guessInput.value;
if (guess === 7) {
    result.textContent = "Correct!";
}

// c: it gives an error
const tabs = document.querySelectorAll(".tab-btn");
tabs.addEventListener("click", showTab);

// d: dark mode does nothing
document.body.classList.toggle(".dark");
```

<details>
<summary>Check your answers</summary>

```js
// a: one = stores a value. Use === to compare
if (guess === secret) {
    result.textContent = "Correct!";
}

// b: .value is text. Convert it with Number()
const guess = Number(guessInput.value);
if (guess === 7) {
    result.textContent = "Correct!";
}

// c: a list has no addEventListener. Use forEach
tabs.forEach(function (tab) {
    tab.addEventListener("click", showTab);
});

// d: the class name goes without the dot
document.body.classList.toggle("dark");
```
</details>

---

## Part 8: Send your work to GitHub

```powershell
git add .
git commit -m "Lesson 10: Game Hub final project"
git push
```

**Show your screen to your teacher.**

---

## Bonus mission: upgrade your Game Hub

1. Make the secret number **random**:

```js
const secret = Math.floor(Math.random() * 10) + 1;
```

2. Count the **attempts** with a `let` variable, and show: "You won in 4 tries!"
3. Add a **fourth tab** called "Credits". You need to change the HTML only. Why does the JavaScript work without changes?
4. Add a **Play again** button.

<details>
<summary>Check the answer to question 3</summary>

Because the JavaScript uses `querySelectorAll` and `forEach`. It works for **any number** of tabs.
</details>

When it works, send it with a **new commit**:

```powershell
git add .
git commit -m "Lesson 10: upgrade Game Hub"
git push
```

---

## Final checklist

- [ ] I created the `lesson-10` folder with `index.html`, `style.css` and `script.js`
- [ ] My Guess the number game gives the right clues
- [ ] My dark mode button works
- [ ] My three tabs show and hide their contents
- [ ] I used `if`, `else`, `classList` and `forEach`
- [ ] I did `git add`, `git commit` and `git push`

---

## New words from today

| Word | Meaning |
|---|---|
| **if / else** | A way to make the program choose |
| **===** | Compares two values |
| **.value** | What the user typed in an input |
| **Number()** | Turns text into a number |
| **classList** | The list of classes of an element |
| **toggle** | Adds a class if missing, removes it if present |
| **querySelectorAll** | Finds all the elements that match a selector |
| **forEach** | Runs a function for each element of a list |
| **data-target** | A custom attribute that stores extra information |

---

You built a real website with HTML, CSS and JavaScript. 