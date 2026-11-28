# 2. The print() Function

## About this topic

How to show output on the screen with `print()`: printing text, many lines, many values, and changing the output with `sep` and `end`.

| Part | Topic |
|---|---|
| **Part 1: Concepts** | what print() is · parts of a print line · what a function is · how Python runs a function · new lines (`\n`) · many values · `sep` · `end` |
| **Part 2: Lab** | print text · print many lines · use `sep` and `end` · a small server report · exercises |

[← Back to all topics](../README.md) · Previous: [1. Introduction](../01-introduction/README.md) · Next: [3. Variables and Keywords →](../03-variables-and-keywords/README.md)

## Table of Contents

**Part 1: Concepts**
1. [What is print()?](#1-what-is-print)
2. [Parts of a print line](#2-parts-of-a-print-line)
3. [What is a function?](#3-what-is-a-function)
4. [How Python runs a function](#4-how-python-runs-a-function)
5. [Printing many lines](#5-printing-many-lines)
6. [Printing many values](#6-printing-many-values)
7. [sep: what goes between values](#7-sep-what-goes-between-values)
8. [end: what goes at the end](#8-end-what-goes-at-the-end)

**Part 2: Lab**
- [Step 1: Print text](#step-1-print-text)
- [Step 2: Print many lines](#step-2-print-many-lines)
- [Step 3: Use sep and end](#step-3-use-sep-and-end)
- [Step 4: Small server report script](#step-4-small-server-report-script)
- [Exercises](#exercises)
- [Common errors](#common-errors)

[What I learned](#what-i-learned)

---

# Part 1: Concepts

## 1. What is print()?

**`print()`** is a built-in Python function that **shows something on the screen** (the terminal).

- **Built-in:** it comes with Python. You don't need to install or import anything.
- **Shows exactly what you give it:** whatever is inside the brackets is printed.
- **Most used function:** you use it to show results, messages and to check what your code is doing.

**Analogy:** `print()` is like a **loudspeaker**. Whatever you put into it, it announces out loud on the screen.

```
 print("Hello")  ─────►  screen:  Hello
```

**One-liner:** *`print()` is a built-in function that shows text or values on the screen.*

---

## 2. Parts of a print line

```
   print  (  "Hello future Python programmer!"  )
   ─────  ─  ─────────────────────────────────  ─
     │    │                 │                   │
     │    │                 │                   └── closing bracket
     │    │                 └── the text (a "string"), inside quotes
     │    └── opening bracket
     └── function name
```

| Part | Example | Meaning |
|---|---|---|
| Function name | `print` | Which function to run |
| Brackets | `( )` | Everything inside is given to the function |
| String | `"Hello"` | Text inside quotes |

**What is a string?** Any text inside quotes is called a **string**. Quotes tell Python *"this is just text, not code"*. You can use double quotes `"Hello"` or single quotes `'Hello'`, both work the same.

The value you give to a function inside the brackets is called an **argument**. In `print("Hello")`, the argument is `"Hello"`.

**One-liner:** *A print line = function name + brackets + the value (argument) to show; text must be in quotes.*

---

## 3. What is a function?

A **function** is a **named block of code that does one job**. You "call" it by writing its name with brackets.

- `print()` → shows something on the screen.
- Python has many built-in functions, e.g. `len()` (counts length), `input()` (reads what the user types).
- Later you will write **your own functions** too.

**Analogy:** a function is like a **coffee machine**. You put something in (coffee beans = argument), press the button (call it), and it does its job (makes coffee = prints text). You don't need to know how it works inside.

```
   argument          function           result
  "Hello"  ──────►  ┌─────────┐  ──────►  Hello (on screen)
                    │ print() │
                    └─────────┘
```

**One-liner:** *A function is a named piece of code that does one job; you call it with its name and brackets.*

---

## 4. How Python runs a function

When Python reaches `print("Hello")`, it does these steps:

```
 1. Is "print" a real function?           ✅ yes, it's built in
 2. Are the arguments OK?                 ✅ one string, fine
 3. Jump into the print function's code
 4. Do the job                            → shows: Hello
 5. Come back and run the next line of your program
```

If step 1 fails (e.g. you type `prnt`), Python stops with an error: `NameError: name 'prnt' is not defined`.

**One-liner:** *Python checks the function name and arguments, runs the function's code, then comes back to your next line.*

---

## 5. Printing many lines

Two ways:

**Way 1: call print() many times.** Each `print()` starts on a new line.

```python
print("Hello")
print("future Python programmer!")
```

**Way 2: use `\n` inside the text.** `\n` means **"new line here"**.

```python
print("Hello\nfuture Python programmer!")
```

Both show:

```
Hello
future Python programmer!
```

Other useful special characters:

| Code | Meaning | Example | Output |
|---|---|---|---|
| `\n` | New line | `print("a\nb")` | a and b on two lines |
| `\t` | Tab (big space) | `print("Name\tStatus")` | `Name    Status` |
| `\"` | A quote inside the text | `print("He said \"hi\"")` | `He said "hi"` |

`print()` with nothing inside prints an **empty line**.

**One-liner:** *Each `print()` starts a new line, and `\n` inside the text also makes a new line.*

---

## 6. Printing many values

Put several values inside one `print()`, separated by **commas**. Python joins them with a **space**.

```python
print("Hello", "future", "Python", "programmer!")
```

```
Hello future Python programmer!
```

You can mix text and numbers:

```python
print("Servers:", 3)
```

```
Servers: 3
```

**One-liner:** *Values separated by commas are printed on one line with a space between them.*

---

## 7. sep: what goes between values

`sep` (short for **separator**) changes what goes **between** the values. The default is a **space**.

```python
print("web1", "web2", "db1", sep=", ")
```

```
web1, web2, db1
```

```python
print("Hello", "future", "Python", "programmer!", sep="-")
```

```
Hello-future-Python-programmer!
```

```
 print("a", "b", "c")             →  a b c      (default sep=" ")
 print("a", "b", "c", sep="-")    →  a-b-c
 print("a", "b", "c", sep=", ")   →  a, b, c
```

**One-liner:** *`sep` sets what goes between the values; the default is a space.*

---

## 8. end: what goes at the end

`end` changes what is printed **at the end** of the line. The default is `\n` (a new line). That's why every `print()` starts on a new line.

Change it, and the next `print()` continues on the **same line**:

```python
print("Hello!", end="")
print("Python is a great language")
```

```
Hello!Python is a great language
```

```python
print("Loading", end="...")
print("done")
```

```
Loading...done
```

`sep` and `end` together:

```python
print("Hi", "Hello", sep="! ", end="❤️\n")
```

```
Hi! Hello❤️
```

| Keyword | Controls | Default |
|---|---|---|
| `sep` | What goes **between** values | `" "` (space) |
| `end` | What goes **at the end** | `"\n"` (new line) |

`sep` and `end` are called **keyword arguments**, because you write them with their name: `sep="-"`, `end=""`. They always go **after** the normal values.

**One-liner:** *`end` sets what is printed after the values; the default is a new line, so `end=""` keeps the next print on the same line.*

---

# Part 2: Lab

No AWS needed. Use the Python shell (`python3`) for Steps 1–3 and a script for Step 4.

## Step 1: Print text

```bash
python3
```

```python
print("Hello future Python programmer!")
```

**Expected:** `Hello future Python programmer!`

```python
print('Single quotes also work')
```

**Expected:** `Single quotes also work`

```python
print("Servers:", 3)
```

**Expected:** `Servers: 3`

---

## Step 2: Print many lines

```python
print("Line 1\nLine 2\nLine 3")
```

**Expected:**

```
Line 1
Line 2
Line 3
```

```python
print("Name\tStatus")
```

**Expected:** `Name    Status` (with a tab space between)

---

## Step 3: Use sep and end

```python
print("web1", "web2", "db1", sep=", ")
```

**Expected:** `web1, web2, db1`

```python
print("2026", "11", "27", sep="-")
```

**Expected:** `2026-11-27`

```python
print("us", "east", "1", sep="-")
```

**Expected:** `us-east-1`

Leave the shell with `exit()`.

---

## Step 4: Small server report script

```bash
cd ~/python-practice
```

```bash
nano report.py
```

Type this:

```python
print("===== Server Report =====")
print("Region:", "us-east-1")
print("Servers:", "web1", "web2", "db1", sep=" ")
print()
print("Name\tStatus")
print("web1\trunning")
print("web2\trunning")
print("db1\tstopped")
print()
print("Checking servers", end="...")
print("done")
```

Save and exit (`Ctrl + O`, Enter, `Ctrl + X`), then run it:

```bash
python3 report.py
```

**Expected:**

```
===== Server Report =====
Region: us-east-1
Servers: web1 web2 db1

Name    Status
web1    running
web2    running
db1     stopped

Checking servers...done
```

This is the kind of output a real DevOps script prints after checking servers. Later the names and statuses will come from AWS instead of being typed by hand.

---

## Exercises

1. Print your name and your city on **two lines** using **one** `print()`.
2. Print `a`, `b`, `c` so the output is `a|b|c`.
3. Print `Deploying` and `done` on the **same line** using two `print()` calls, so it shows `Deploying... done`.
4. Print this exactly: `Status: "OK"`

<details>
<summary>Answers</summary>

1. `print("Abhigna\nLamego")`
2. `print("a", "b", "c", sep="|")`
3. ```python
   print("Deploying", end="... ")
   print("done")
   ```
4. `print("Status: \"OK\"")` or `print('Status: "OK"')`

</details>

---

## Common errors

| Error | Why | Fix |
|---|---|---|
| `NameError: name 'Hello' is not defined` | Text without quotes: `print(Hello)` | `print("Hello")` |
| `NameError: name 'prnt' is not defined` | Function name typed wrong | `print` |
| `SyntaxError: unterminated string literal` | Quote not closed: `print("Hello)` | Close the quote: `print("Hello")` |
| `SyntaxError: '(' was never closed` | Bracket not closed: `print("Hello"` | Add `)` |
| `SyntaxError: Missing parentheses in call to 'print'` | Old style: `print "Hello"` | `print("Hello")` |
| `SyntaxError: positional argument follows keyword argument` | `sep` / `end` written before a value | Put `sep=` and `end=` last |
| `Print("Hi")` → `NameError` | Python is case-sensitive | Use small letters: `print` |

---

## What I learned

- **`print()`** is a built-in function that shows values on the screen. No import needed.
- Text must be inside **quotes** (`"..."` or `'...'`). Text in quotes is called a **string**.
- A value given to a function is an **argument**.
- **`\n`** makes a new line, **`\t`** makes a tab.
- Many values with **commas** are printed with a **space** between them.
- **`sep`** changes what goes **between** values (default space).
- **`end`** changes what goes **at the end** (default new line). `end=""` keeps the next print on the same line.

[← Back to all topics](../README.md) · Previous: [1. Introduction](../01-introduction/README.md) · Next: [3. Variables and Keywords →](../03-variables-and-keywords/README.md)
