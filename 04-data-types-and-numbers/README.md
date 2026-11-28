# 4. Data Types and Numbers

## About this topic

What a **data type** is, the main types in Python, how to check and convert them, and how to work with **numbers** (`int` and `float`).

| Part | Topic |
|---|---|
| **Part 1: Concepts** | what a data type is · main types · `type()` · converting types · int and float · number functions |
| **Part 2: Lab** | disk usage calculator · exercises |

[← Back to all topics](../README.md) · Previous: [3. Variables and Keywords](../03-variables-and-keywords/README.md) · Next: [5. Strings →](../05-strings/README.md)

---

# Part 1: Concepts

## 1. What is a data type?

A **data type** tells Python **what kind of value** something is: text, a whole number, a decimal number, true/false, a list...

- The type decides **what you can do** with the value: you can add numbers, and make text upper case.
- Python finds the type **by itself** from the value.
- Different types behave differently: `"80" + "80"` = `"8080"` (text joined), `80 + 80` = `160` (maths).

**Analogy:** data types are like **containers in a kitchen**: a bottle for liquids, a box for eggs, a jar for sugar. Each holds one kind of thing and is used differently.

**One-liner:** *A data type is the kind of value (text, number, true/false, list...) and decides what you can do with it.*

---

## 2. Main data types

| Type | Name | Example | Used for |
|---|---|---|---|
| `int` | Integer (whole number) | `80`, `-5` | Ports, counts |
| `float` | Decimal number | `3.14`, `85.5` | CPU %, prices |
| `str` | String (text) | `"web1"` | Names, messages |
| `bool` | Boolean | `True`, `False` | Yes/no: is it running? |
| `list` | List (ordered, changeable) | `["web1", "db1"]` | Many items (topic 8) |
| `tuple` | Tuple (ordered, NOT changeable) | `("eu-north-1", "us-east-1")` | Fixed items (topic 8) |
| `dict` | Dictionary (key → value) | `{"name": "web1", "port": 80}` | Config, JSON (topic 10) |
| `set` | Set (unique items) | `{"web1", "db1"}` | Remove duplicates (topic 10) |
| `NoneType` | None | `None` | "No value yet" |

Less common: `complex` (`2 + 3j`, maths), `bytes` (`b"Hello"`, raw data), `frozenset` (a set that can't change).

---

## 3. Check a type with type()

```python
print(type("web1"))
print(type(80))
print(type(85.5))
print(type(True))
```

```
<class 'str'>
<class 'int'>
<class 'float'>
<class 'bool'>
```

---

## 4. Converting types

| Function | Converts to | Example | Result |
|---|---|---|---|
| `int()` | whole number | `int("8080")` | `8080` |
| `float()` | decimal | `float("2.5")` | `2.5` |
| `str()` | text | `str(80)` | `"80"` |
| `bool()` | True/False | `bool(0)` | `False` |

```python
port = "8080"          # text, e.g. read from a file
print(int(port) + 1)   # 8081  → maths works after converting
print(port + "1")      # 80801 → text is joined, not added
```

- `int(3.9)` gives `3`. It **cuts off** the decimal, it does not round.
- `int("abc")` fails with `ValueError`, because it isn't a number.

**Why it matters in DevOps:** values from files, environment variables and command-line arguments always come in as **text**. Convert them before doing maths.

**One-liner:** *`int()`, `float()`, `str()`, `bool()` convert between types; input from files and the terminal is always text first.*

---

## 5. Numbers: int and float

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `+` | add | `10 + 3` | `13` |
| `-` | subtract | `10 - 3` | `7` |
| `*` | multiply | `10 * 3` | `30` |
| `/` | divide (always gives a float) | `10 / 3` | `3.3333333333333335` |
| `//` | divide, whole number only | `10 // 3` | `3` |
| `%` | remainder | `10 % 3` | `1` |
| `**` | power | `2 ** 10` | `1024` |

Useful number functions:

| Function | Example | Result |
|---|---|---|
| `round(x, n)` | `round(3.14159, 2)` | `3.14` |
| `abs(x)` | `abs(-7)` | `7` |
| `max()` / `min()` | `max(10, 85, 40)` | `85` |

**Small surprise:** `0.1 + 0.2` gives `0.30000000000000004`. Computers store decimals in binary, so tiny errors happen. Use `round()` when you show the result.

**One-liner:** *`int` = whole numbers, `float` = decimals; `/` always gives a float, `//` gives the whole part, `%` the remainder.*

---

# Part 2: Lab

## Disk usage calculator

```bash
cd ~/python-practice && nano disk.py
```

```python
total_gb = 50
used_gb = 37.5

free_gb = total_gb - used_gb
used_percent = used_gb / total_gb * 100

print("Total:", total_gb, "GB")
print("Used:", used_gb, "GB")
print("Free:", free_gb, "GB")
print("Used %:", round(used_percent, 1))
print("Type of used_percent:", type(used_percent))
```

```bash
python3 disk.py
```

**Expected:**

```
Total: 50 GB
Used: 37.5 GB
Free: 12.5 GB
Used %: 75.0
Type of used_percent: <class 'float'>
```

---

## Exercises

1. What type is each? `"80"`, `80`, `80.0`, `False`, `None`
2. You read `"3"` (text) from a file. Make it a number and multiply by 2.
3. 125 log files must go into folders of 10. How many **full** folders, and how many files are **left over**?

<details>
<summary>Answers</summary>

1. `str`, `int`, `float`, `bool`, `NoneType`
2. `print(int("3") * 2)` → `6`
3. `125 // 10` → `12` full folders, `125 % 10` → `5` left over

</details>

## Common errors

| Error | Why | Fix |
|---|---|---|
| `TypeError: can only concatenate str (not "int") to str` | `"Port: " + 80` mixes text and number | `"Port: " + str(80)`, or `print("Port:", 80)` |
| `ValueError: invalid literal for int() with base 10: 'abc'` | Converting text that isn't a number | Check the value first |
| `ZeroDivisionError: division by zero` | Divided by `0` | Check the number isn't 0 before dividing |

## What I learned

- A **data type** = the kind of value. Main ones: `int`, `float`, `str`, `bool`, `list`, `tuple`, `dict`, `set`, `None`.
- `type(x)` shows the type.
- `int()`, `float()`, `str()` convert. Text from files and the terminal must be converted before maths.
- `/` gives a float, `//` the whole part, `%` the remainder, `**` the power.

[← Back to all topics](../README.md) · Next: [5. Strings →](../05-strings/README.md)
