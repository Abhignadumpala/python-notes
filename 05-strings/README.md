# 5. Strings

## About this topic

How to work with text (**strings**): joining, length, upper/lower case, cutting pieces out, replacing, splitting, and building messages with **f-strings**.

| Part | Topic |
|---|---|
| **Part 1: Concepts** | what a string is · joining · index and slicing · string methods · `in` · f-strings · strings can't change |
| **Part 2: Lab** | parse a log line · exercises |

[← Back to all topics](../README.md) · Previous: [4. Data Types and Numbers](../04-data-types-and-numbers/README.md) · Next: [6. Operators →](../06-operators/README.md)

---

# Part 1: Concepts

## 1. What is a string?

A **string** is **text**: a sequence of characters inside quotes.

```python
name = "web1"            # double quotes
env = 'prod'             # single quotes
message = """Line 1
Line 2"""                # triple quotes = many lines
```

- Single and double quotes work the same.
- Triple quotes (`"""` or `'''`) let the text go over several lines.
- In DevOps almost everything is text: log lines, file names, command output, config values.

**One-liner:** *A string is text inside quotes: single, double, or triple for many lines.*

---

## 2. Joining strings (concatenation)

```python
first = "Hello"
second = "World"
print(first + " " + second)
```

```
Hello World
```

`+` joins strings. You can only join text with text: `"web" + 1` fails; use `"web" + str(1)`.

---

## 3. Index and slicing: getting part of a string

Each character has a **position number (index)**, starting at **0**. Negative numbers count from the end.

```
  P   y   t   h   o   n
  0   1   2   3   4   5      ← index from the start
 -6  -5  -4  -3  -2  -1      ← index from the end
```

| Code | Meaning | Result for `"Python"` |
|---|---|---|
| `text[0]` | first character | `P` |
| `text[-1]` | last character | `n` |
| `text[0:3]` | from 0 up to (not including) 3 | `Pyt` |
| `text[2:]` | from 2 to the end | `thon` |
| `text[:2]` | from the start up to 2 | `Py` |

**Remember:** `[start:end]`, where the **end is not included**.

**One-liner:** *Index starts at 0, `-1` is the last character, and `[start:end]` cuts a piece (end not included).*

---

## 4. String methods (built-in tools for text)

A **method** is a function that belongs to a value; you call it with a dot: `text.upper()`.

| Method | What it does | Example | Result |
|---|---|---|---|
| `len(text)` | number of characters | `len("Python")` | `6` |
| `.upper()` | ALL CAPS | `"error".upper()` | `"ERROR"` |
| `.lower()` | all small | `"ERROR".lower()` | `"error"` |
| `.strip()` | remove spaces at the start and end | `"  web1  ".strip()` | `"web1"` |
| `.replace(a, b)` | replace text | `"dev-db".replace("dev", "prod")` | `"prod-db"` |
| `.split()` | cut into a list (at spaces) | `"a b c".split()` | `['a', 'b', 'c']` |
| `.split(",")` | cut at commas | `"a,b,c".split(",")` | `['a', 'b', 'c']` |
| `"-".join(list)` | glue a list into one string | `"-".join(["us", "east", "1"])` | `"us-east-1"` |
| `.startswith(x)` | starts with x? | `"web1".startswith("web")` | `True` |
| `.endswith(x)` | ends with x? | `"app.log".endswith(".log")` | `True` |

`len()` is written differently (`len(text)`, not `text.len()`) because it works on many types, not only strings.

**One-liner:** *String methods like `upper`, `lower`, `strip`, `replace`, `split`, `join` let you clean and change text easily.*

---

## 5. Is this text inside? (`in`)

```python
log = "2026-11-28 ERROR disk full"
if "ERROR" in log:
    print("Found an error!")
```

```
Found an error!
```

---

## 6. f-strings: building messages

Put an `f` before the quotes and variables inside `{ }`. This is the **easiest and most used** way to build text.

```python
name = "web1"
cpu = 85.567
print(f"Server {name} CPU is {cpu}%")
print(f"Server {name} CPU is {cpu:.1f}%")
```

```
Server web1 CPU is 85.567%
Server web1 CPU is 85.6%
```

- `{cpu:.1f}` = show with **1 decimal**.
- Numbers don't need `str()` inside f-strings.

Older ways you may see in other people's code: `"Server %s" % name` and `"Server {}".format(name)`. They do the same job; use f-strings in new code.

**One-liner:** *f-strings (`f"...{variable}..."`) put variables straight into text; `{x:.1f}` controls decimals.*

---

## 7. Strings can't be changed (immutable)

You can't change one character inside a string:

```python
name = "web1"
name[0] = "W"     # ❌ TypeError: 'str' object does not support item assignment
```

Instead, make a **new** string:

```python
name = "W" + name[1:]
print(name)       # Web1
```

Methods like `.upper()` and `.replace()` also return a **new** string; the original stays the same unless you store the result: `name = name.upper()`.

**One-liner:** *Strings are immutable: you can't change them in place, you create a new string.*

---

# Part 2: Lab

## Parse a log line

```bash
cd ~/python-practice && nano log_parser.py
```

```python
line = "  2026-11-28 10:15:02 ERROR payment-service: connection timeout  "

line = line.strip()
parts = line.split(" ", 3)

date = parts[0]
time = parts[1]
level = parts[2]
message = parts[3]

print(f"Date:    {date}")
print(f"Time:    {time}")
print(f"Level:   {level}")
print(f"Message: {message}")
print(f"Service: {message.split(':')[0]}")

if level == "ERROR":
    print(f"ALERT: {message.upper()}")
```

```bash
python3 log_parser.py
```

**Expected:**

```
Date:    2026-11-28
Time:    10:15:02
Level:   ERROR
Message: payment-service: connection timeout
Service: payment-service
ALERT: PAYMENT-SERVICE: CONNECTION TIMEOUT
```

`split(" ", 3)` cuts at the first 3 spaces only, so the message keeps its own spaces. This is how monitoring scripts read log files.

---

## Exercises

1. From `"web-server-01"`, print only `01` using slicing.
2. Change `"dev-database"` to `"prod-database"`.
3. Turn `"web1,web2,db1"` into a list.
4. With `name = "db1"` and `status = "stopped"`, print `db1 is stopped` using an f-string.

<details>
<summary>Answers</summary>

1. `print("web-server-01"[-2:])`
2. `print("dev-database".replace("dev", "prod"))`
3. `print("web1,web2,db1".split(","))` → `['web1', 'web2', 'db1']`
4. `print(f"{name} is {status}")`

</details>

## Common errors

| Error | Why | Fix |
|---|---|---|
| `IndexError: string index out of range` | Index bigger than the text, e.g. `"web"[5]` | Check `len()` first |
| `TypeError: can only concatenate str (not "int") to str` | `"web" + 1` | `"web" + str(1)` or an f-string |
| `TypeError: 'str' object does not support item assignment` | Tried to change one character | Make a new string |
| f-string prints `{name}` literally | Forgot the `f` before the quotes | `f"...{name}..."` |

## What I learned

- A **string** is text in quotes. Index starts at **0**; `-1` is the last character.
- `[start:end]` slices (end not included).
- Methods: `upper`, `lower`, `strip`, `replace`, `split`, `join`, `startswith`, `endswith`; `len()` counts.
- `"x" in text` checks if text contains something.
- **f-strings** are the best way to build messages.
- Strings are **immutable**: methods return new strings.

[← Back to all topics](../README.md) · Next: [6. Operators →](../06-operators/README.md)
