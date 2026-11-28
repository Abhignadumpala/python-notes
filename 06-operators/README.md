# 6. Operators

## About this topic

**Operators** are symbols that do something with values: maths, comparing, combining True/False, checking if something is in a list, and more.

| Part | Topic |
|---|---|
| **Part 1: Concepts** | arithmetic · assignment · comparison · logical · membership · identity · bitwise · order (precedence) |
| **Part 2: Lab** | server health check · exercises |

[← Back to all topics](../README.md) · Previous: [5. Strings](../05-strings/README.md) · Next: [7. if, elif, else →](../07-if-elif-else/README.md)

---

# Part 1: Concepts

## 1. What is an operator?

An **operator** is a **symbol that does an action** on values. In `5 + 3`, `+` is the operator, and `5` and `3` are the values (operands).

| Type | Symbols | Gives |
|---|---|---|
| Arithmetic | `+ - * / // % **` | a number |
| Assignment | `= += -= *= /=` | stores a value |
| Comparison | `== != > < >= <=` | `True` / `False` |
| Logical | `and or not` | `True` / `False` |
| Membership | `in`, `not in` | `True` / `False` |
| Identity | `is`, `is not` | `True` / `False` |
| Bitwise | `& \| ^ ~ << >>` | a number (works on bits) |

**One-liner:** *Operators are symbols that calculate, compare, combine or check values.*

---

## 2. Arithmetic operators

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `+` | add | `5 + 3` | `8` |
| `-` | subtract | `10 - 7` | `3` |
| `*` | multiply | `4 * 2` | `8` |
| `/` | divide | `10 / 4` | `2.5` |
| `//` | whole-number divide | `10 // 4` | `2` |
| `%` | remainder | `10 % 4` | `2` |
| `**` | power | `2 ** 3` | `8` |

---

## 3. Assignment operators

Short ways to **update** a variable.

| Operator | Same as | Example (`total = 10`) | New `total` |
|---|---|---|---|
| `=` | store | `total = 10` | `10` |
| `+=` | `total = total + 5` | `total += 5` | `15` |
| `-=` | `total = total - 3` | `total -= 3` | `7` |
| `*=` | `total = total * 2` | `total *= 2` | `20` |
| `/=` | `total = total / 4` | `total /= 4` | `2.5` |

Common use: counting. `error_count += 1` every time you find an error.

---

## 4. Comparison (relational) operators

Compare two values. The answer is always `True` or `False`.

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `==` | equal | `5 == 5` | `True` |
| `!=` | not equal | `10 != 7` | `True` |
| `>` | greater than | `90 > 80` | `True` |
| `<` | less than | `3 < 1` | `False` |
| `>=` | greater or equal | `80 >= 80` | `True` |
| `<=` | less or equal | `5 <= 4` | `False` |

**Careful:** `=` stores a value, `==` compares. `if x = 5:` is an error; `if x == 5:` is right.

---

## 5. Logical operators

Combine `True`/`False` results.

| Operator | True when | Example | Result |
|---|---|---|---|
| `and` | **both** are True | `True and False` | `False` |
| `or` | **at least one** is True | `True or False` | `True` |
| `not` | flips it | `not True` | `False` |

```python
cpu = 92
memory = 60
print(cpu > 90 and memory > 90)   # False: only CPU is high
print(cpu > 90 or memory > 90)    # True: at least one is high
```

**Analogy:** `and` = "I'll go out if it's sunny **and** I'm free" (both needed). `or` = "I'll be happy with tea **or** coffee" (either is enough).

---

## 6. Membership operators: `in`, `not in`

Is a value inside a list, string or other collection?

```python
servers = ["web1", "web2", "db1"]
print("db1" in servers)        # True
print("cache1" not in servers) # True
print("ERR" in "ERROR: disk")  # True
```

Very common in DevOps: *is this server in the list? does this log line contain "ERROR"?*

---

## 7. Identity operators: `is`, `is not`

`is` checks whether two names point to the **same object** in memory, not just equal values.

```python
a = [1, 2]
b = a          # b points to the SAME list as a
c = [1, 2]     # a NEW list with equal values
print(a is b)  # True
print(a is c)  # False: different objects
print(a == c)  # True: same values
```

**Rule of thumb:** use `==` to compare values. Use `is` only with `None`: `if result is None:`.

---

## 8. Bitwise operators (just know they exist)

They work on the **binary bits** of numbers. Rarely used in everyday DevOps scripts (mostly networking/subnet maths).

| Operator | Name | Example | Result |
|---|---|---|---|
| `&` | AND | `5 & 3` (0101 & 0011) | `1` |
| `\|` | OR | `10 \| 7` (1010 \| 0111) | `15` |
| `^` | XOR | `5 ^ 3` | `6` |
| `~` | NOT | `~5` | `-6` |
| `<<` | shift left | `1 << 3` | `8` |
| `>>` | shift right | `8 >> 2` | `2` |

---

## 9. Order of operations (precedence)

Like school maths: `*` and `/` happen **before** `+` and `-`.

```python
print(5 + 3 * 2)     # 11, not 16
print((5 + 3) * 2)   # 16, brackets go first
```

Order (highest first): `()` → `**` → `* / // %` → `+ -` → comparisons → `not` → `and` → `or`.

**Tip:** when unsure, **use brackets**. They make the code clear for everyone.

**One-liner:** *Brackets first, then power, then multiply/divide, then add/subtract; use brackets when in doubt.*

---

# Part 2: Lab

## Server health check

```bash
cd ~/python-practice && nano health.py
```

```python
server = "web1"
cpu = 92
memory = 65
disk = 81
allowed_servers = ["web1", "web2", "db1"]

error_count = 0
if cpu > 90:
    error_count += 1
if memory > 90:
    error_count += 1
if disk > 80:
    error_count += 1

print("Server allowed:", server in allowed_servers)
print("CPU high:", cpu > 90)
print("Any problem:", cpu > 90 or memory > 90 or disk > 80)
print("All good:", not (cpu > 90 or memory > 90 or disk > 80))
print("Problems found:", error_count)
print("Average usage:", round((cpu + memory + disk) / 3, 1))
```

```bash
python3 health.py
```

**Expected:**

```
Server allowed: True
CPU high: True
Any problem: True
All good: False
Problems found: 2
Average usage: 79.3
```

---

## Exercises

1. What is `17 % 5`? And `2 ** 5`?
2. Start with `retries = 0` and add 1 three times using `+=`. Print it.
3. `cpu = 75` and `memory = 95`. Write one line that prints `True` if **either** is over 90.
4. What does `10 + 2 * 3` give? How do you get `36`?

<details>
<summary>Answers</summary>

1. `2` and `32`
2. ```python
   retries = 0
   retries += 1
   retries += 1
   retries += 1
   print(retries)   # 3
   ```
3. `print(cpu > 90 or memory > 90)` → `True`
4. `16`; use brackets: `(10 + 2) * 3` → `36`

</details>

## Common errors

| Error | Why | Fix |
|---|---|---|
| `SyntaxError: invalid syntax. Maybe you meant '==' ...` | `if x = 5:` | Use `==` to compare |
| `TypeError: unsupported operand type(s) for +: 'int' and 'str'` | `5 + "3"` | Convert: `5 + int("3")` |
| Wrong result like `11` instead of `16` | Order of operations | Add brackets |

## What I learned

- **Arithmetic** (`+ - * / // % **`) calculates.
- **Assignment** (`+=`, `-=`...) updates a variable; `count += 1` is common.
- **Comparison** (`== != > < >= <=`) gives True/False. `=` stores, `==` compares.
- **Logical**: `and` (both), `or` (either), `not` (flip).
- **Membership**: `in` / `not in`. **Identity**: `is` (same object), use it for `None`.
- Brackets first; use them when unsure.

[← Back to all topics](../README.md) · Next: [7. if, elif, else →](../07-if-elif-else/README.md)
