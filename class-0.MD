# Lesson 0: Your First Day with Git

**Objective:** move around in PowerShell, create **your own branch**, and download the latest lessons.

> **Tip:** you are reading this file in VS Code. Press **Ctrl + Shift + V** to see it in a nicer, formatted view.

> **Call me if you need help at any time!**

---

## What you will learn

- How to move around folders in **PowerShell**
- How to create and remove folders
- What **VS Code** and a **branch** are (a quick reminder)
- How to create **your own** branch (only once!)
- The difference between `git fetch` and `git pull`
- How to bring back files you deleted by mistake

---

## Quick reminders

### What is VS Code?

**VS Code** (Visual Studio Code) is the program where we **write code**. It has three main areas:

| Area | Where | What it does |
|---|---|---|
| **Explorer** | Left side | Shows your folders and files |
| **Editor** | Middle | Where you read and write your files |
| **Terminal** | Bottom | Where you type commands (like PowerShell) |

To open a folder: **File → Open Folder...**

### What is a branch?

A **branch** is **your own copy** of the project, with your nickname on it.

- You can change things without breaking anyone else's work.
- **`main`** is the teacher's branch. **Never** work there!
- Every student has a different branch.

Think of it like this: the class has one big notebook (`main`), and each student gets a **photocopy** to write on (their branch).

---

## Part 1: Open PowerShell

**PowerShell** is a window where you type commands. The computer does what you write.

1. Press the **Windows key**.
2. Type **PowerShell**.
3. Press **Enter**.

You will see a window with a blinking line. That is where you type.

---

## Part 2: Where am I?

The text on the left of the blinking line is your **path**. It is the address of the folder you are in.

To print it:

```powershell
pwd
```

**Challenge.** Which command shows the folder you are in?

<details>
<summary>Check your answer</summary>

`pwd`
</details>

---

## Part 3: Moving around

### Go into a folder: `cd`

`cd` means **change directory**. It moves you into a folder.

```powershell
cd C:\Turma\frontendcomputing
```

### Go back one folder: `cd ..`

Two dots mean **the folder above**.

```powershell
cd ..
```

### See what is inside: `ls`

`ls` means **list**. It shows the files and folders around you.

```powershell
ls
```

### Don't type the whole name: use **Tab**

Type the first letters of a folder, then press the **Tab** key. PowerShell finishes the name for you!

```powershell
cd C:\Tu
```

Now press **Tab**. It becomes `cd C:\Turma`. Press **Tab** again to see the next folder that matches.

> This way you find folders **without** typing `ls` every time.

### Clean the screen: `cls`

Too much text? Clean it:

```powershell
cls
```

> `cls` only cleans the screen. It does not delete your work.

**Challenge.**

1. Which command goes **back** one folder?
2. Which command **lists** what is inside a folder?
3. Which key finishes a name for you?

<details>
<summary>Check your answers</summary>

1. `cd ..`
2. `ls`
3. **Tab**
</details>

---

## Part 4: Create and remove folders

### Create a folder: `mkdir`

```powershell
mkdir test
ls
```

You will see a new folder called `test`.

### Remove a folder: `rmdir`

```powershell
rmdir test
ls
```

The `test` folder is gone.

> **Careful!** `rmdir` has no Recycle Bin. A folder you made yourself **cannot** come back. Only files saved with Git have a safety net (see Part 8).

**Challenge.** Write the commands to create a folder called `games` and then remove it.

<details>
<summary>Check your answer</summary>

```powershell
mkdir games
rmdir games
```
</details>

---

## Part 5: Shortcuts

| Shortcut | What it does |
|---|---|
| **Tab** | Finishes the name of a folder or file |
| **Up arrow (↑)** | Brings back the **last command** you typed |
| **Down arrow (↓)** | Goes forward in your old commands |
| **Esc** | Erases the line you are typing |
| **Ctrl + C** | Stops a command that is stuck |
| `cls` | Cleans the screen |
| `code .` | Opens the current folder in VS Code |

> The dot in `code .` means **this folder**.

**Challenge.** You typed a long command and want to use it again. What do you press?

<details>
<summary>Check your answer</summary>

The **Up arrow (↑)**.
</details>

---

## Part 6: Branches

Go to the class folder first:

```powershell
cd C:\Turma\frontendcomputing
```

To see your branches:

```powershell
git branch
```

The one with an asterisk (`*`) is the branch you are on right now.

```
* main
```

Right now you are on **`main`**. That is the teacher's branch. **Never** work here!

**Challenge.** You type `git branch` and see this:

```
  main
* maria
```

Which branch are you on?

<details>
<summary>Check your answer</summary>

`maria`. The asterisk (`*`) is next to it.
</details>

### Create your own branch

> **Do this only in your FIRST class.** After today, your branch already exists!

`git switch -c` means **create a new branch and go to it**. Use your **nickname**.

```powershell
git switch -c maria
```

Rules for your branch name:

- all **lowercase**
- **no spaces**
- one nickname that is **only yours**

Check it worked:

```powershell
git branch
```

The asterisk (`*`) must now be next to **your nickname**.

**STOP:** if the asterisk is still next to `main`, call your teacher.

**Challenge.** Write the command to create a branch called `leo`.

<details>
<summary>Check your answer</summary>

```powershell
git switch -c leo
```
</details>

> **Next classes:** your branch already exists, so use `git switch` **without** `-c`:
>
> ```powershell
> git switch maria
> ```

---

## Part 7: Get the lessons

**GitHub** is the website where the project lives. Its nickname in Git is **`origin`**.

### Look: `git fetch`

`git fetch origin` is like **looking in the mailbox**. Git checks what is new on GitHub, but it does **not** change your files. It is safe.

```powershell
git fetch origin
```

### Download: `git pull`

`git pull` is like **taking the mail out of the box**. Git downloads what is new **and** puts it in your files.

```powershell
git pull origin main
```

Read it like a sentence: **pull** from **origin** (GitHub), the branch called **main**.

Now open the folder in VS Code and look at the Explorer. You should see the lesson files!

| Command | What it does | Changes my files? |
|---|---|---|
| `git fetch origin` | Looks at what is new on GitHub | **No** |
| `git pull origin main` | Looks **and** brings the new lessons to my branch | **Yes** |

**Challenge.** Which command is safe to use just to **look**, without changing your files?

<details>
<summary>Check your answer</summary>

`git fetch origin`
</details>

---

## Part 8: Safety net: bring back deleted files

Did you delete a lesson folder by mistake? Don't panic! Git remembers it.

**Step 1.** See what happened:

```powershell
git status
```

You will see the missing files marked as **deleted**.

**Step 2.** Bring them back:

```powershell
git restore .
```

The dot means **everything**. The folders and files come back exactly as they were.

> This only works for files that Git already knows. Folders you created with `mkdir` and never saved with Git are gone for good.

**Challenge.** Which command brings back deleted files?

<details>
<summary>Check your answer</summary>

```powershell
git restore .
```
</details>

---

## Part 9: Your routine for every class

From now on, every class starts like this:

```powershell
cd C:\Turma\frontendcomputing
git switch maria
git branch
git pull origin main
```

1. **cd**: go to the folder
2. **git switch**: go to my branch
3. **git branch**: check the asterisk
4. **git pull**: get the new lessons

---

## Final checklist

- [ ] I opened PowerShell
- [ ] I used `cd`, `cd ..` and `ls` to move around
- [ ] I used **Tab** to finish a name
- [ ] I created and removed a folder with `mkdir` and `rmdir`
- [ ] I created my branch with `git switch -c`
- [ ] The asterisk (`*`) is next to **my nickname**
- [ ] I used `git fetch origin` and `git pull origin main`
- [ ] I know how to use `git restore .`

---

## New words from today

| Word | Meaning |
|---|---|
| **PowerShell** | A window where you type commands |
| **Path** | The address of a folder |
| **cd** | Move to another folder |
| **ls** | List what is inside a folder |
| **mkdir / rmdir** | Create / remove a folder |
| **Branch** | Your own copy of the project |
| **main** | The teacher's branch (never work here!) |
| **origin** | The nickname of the project on GitHub |
| **Fetch** | Look at what is new on GitHub |
| **Pull** | Download what is new and update my files |
| **Restore** | Bring back files you deleted |

Great job!