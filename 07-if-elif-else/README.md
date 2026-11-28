# 7. Conditions: if, elif, else

## About this topic

How a program **makes decisions**: run some code only when a condition is True, choose between options, and why **indentation** matters.

| Part | Topic |
|---|---|
| **Part 1: Concepts** | if · else · elif · indentation · combining conditions · truthy and falsy · one-line if |
| **Part 2: Lab** | CPU alert script · environment-based settings · exercises |

[← Back to all topics](../README.md) · Previous: [6. Operators](../06-operators/README.md)

---

# Part 1: Concepts

## 1. What is an if statement?

An **if statement** runs a block of code **only when a condition is True**.

- The condition is usually a comparison: `cpu > 90`, `status == "stopped"`.
- `elif` checks more conditions, and `else` catches everything left over.
- Python checks from **top to bottom** and runs **only the first** block that is True.

**Analogy:** a **traffic light**. If it's red → stop. Elif it's yellow → slow down. Else (green) → go. You only do one of them.

```
                ┌──────────────┐
                │  cpu > 90 ?  │
                └──────┬───────┘
              yes      │      no
          ┌────────────┴────────────┐
          ▼                         ▼
   print("CRITICAL")         ┌──────────────┐
                             │  cpu > 70 ?  │
                             └──────┬───────┘
                           yes      │      no
                       ┌────────────┴───────────┐
                       ▼                        ▼
                print("WARNING")          print("OK")
```

**One-liner:** *`if` runs code only when a condition is True; `elif` checks more conditions; `else` runs when none matched.*

---

## 2. if

```python
cpu = 95
if cpu > 90:
    print("CPU is high!")
```

```
CPU is high!
```

The structure:

```
if  condition  :          ← colon at the end
    code to run           ← indented (4 spaces)
```

---

## 3. if + else

```python
status = "stopped"
if status == "running":
    print("All good")
else:
    print("Server is down, restarting...")
```

```
Server is down, restarting...
```

---

## 4. if + elif + else

```python
cpu = 75
if cpu > 90:
    print("CRITICAL")
elif cpu > 70:
    print("WARNING")
else:
    print("OK")
```

```
WARNING
```

- You can have **many** `elif`s, but only **one** `if` (at the start) and at most **one** `else` (at the end).
- **Order matters:** put the strictest condition first. If `cpu > 70` came first, 95 would print WARNING instead of CRITICAL.

---

## 5. Indentation: Python's way of grouping code

Python uses **spaces at the start of a line** (indentation) to know which lines belong to the `if`. Use **4 spaces**.

```python
if cpu > 90:
    print("High CPU")       # inside the if
    print("Sending alert")  # inside the if
print("Check done")         # outside: always runs
```

- Other languages use `{ }`; Python uses indentation.
- Wrong indentation = `IndentationError`, or the code runs in the wrong place.

**One-liner:** *Lines indented under an `if` belong to it; Python uses 4 spaces instead of brackets.*

---

## 6. Combining conditions

Use `and`, `or`, `not` from topic 6:

```python
env = "prod"
cpu = 95
if env == "prod" and cpu > 90:
    print("Page the on-call engineer!")

day = "Sunday"
if day == "Saturday" or day == "Sunday":
    print("No deployments at the weekend")
```

Check a list with `in`:

```python
if env in ["dev", "test"]:
    print("Safe to experiment")
```

---

## 7. Truthy and falsy values

Python treats some values as `False` in an `if`, even if they aren't `False` itself:

| Falsy (act like False) | Truthy (act like True) |
|---|---|
| `0`, `0.0` | any other number |
| `""` (empty text) | any non-empty text |
| `[]`, `{}` (empty list/dict) | a list/dict with items |
| `None` | most other values |

```python
errors = []
if errors:
    print("Found errors")
else:
    print("No errors")      # empty list is falsy
```

```
No errors
```

---

## 8. One-line if (conditional expression)

For simple choices between two values:

```python
cpu = 50
status = "HIGH" if cpu > 80 else "NORMAL"
print(status)   # NORMAL
```

Use it only for short, simple cases; a normal `if/else` is easier to read for anything bigger.

---

# Part 2: Lab

## Step 1: CPU alert script

```bash
cd ~/python-practice && nano cpu_alert.py
```

```python
server = "web1"
cpu = 88

if cpu > 90:
    level = "CRITICAL"
elif cpu > 70:
    level = "WARNING"
else:
    level = "OK"

print(f"{server}: CPU {cpu}% → {level}")

if level != "OK":
    print("Action: send alert to Slack")
```

```bash
python3 cpu_alert.py
```

**Expected:**

```
web1: CPU 88% → WARNING
Action: send alert to Slack
```

Change `cpu` to `95` and `40` and run again to see the other branches.

## Step 2: Settings per environment

```bash
nano env_settings.py
```

```python
env = "prod"

if env == "prod":
    instance_type = "m7i-flex.large"
    replicas = 3
elif env == "staging":
    instance_type = "t3.medium"
    replicas = 2
elif env == "dev":
    instance_type = "t3.micro"
    replicas = 1
else:
    instance_type = None
    replicas = 0
    print(f"Unknown environment: {env}")

print(f"env={env} instance_type={instance_type} replicas={replicas}")
```

```bash
python3 env_settings.py
```

**Expected:**

```
env=prod instance_type=m7i-flex.large replicas=3
```

Real deployment scripts choose sizes and replica counts per environment exactly like this.

---

## Exercises

1. `disk = 85`. Print `Clean up` if disk is above 80, otherwise `Fine`.
2. `age = 15`. Print `Child` (under 13), `Teen` (13–19) or `Adult` (20+).
3. Print `Deploy allowed` only if `env == "dev"` **or** `approved == True`.
4. Why does this always print WARNING for 95?
   ```python
   if cpu > 70:
       print("WARNING")
   elif cpu > 90:
       print("CRITICAL")
   ```

<details>
<summary>Answers</summary>

1. ```python
   if disk > 80:
       print("Clean up")
   else:
       print("Fine")
   ```
2. ```python
   if age < 13:
       print("Child")
   elif age <= 19:
       print("Teen")
   else:
       print("Adult")
   ```
3. ```python
   if env == "dev" or approved:
       print("Deploy allowed")
   ```
4. Python stops at the first True condition. `95 > 70` is True, so it never checks `> 90`. Put the strictest check (`> 90`) first.

</details>

## Common errors

| Error | Why | Fix |
|---|---|---|
| `SyntaxError: expected ':'` | Forgot the colon after the condition | `if cpu > 90:` |
| `IndentationError: expected an indented block` | Line under `if` not indented | Indent with 4 spaces |
| `IndentationError: unindent does not match...` | Mixed 3 and 4 spaces, or tabs and spaces | Use 4 spaces everywhere (editors can do it for you) |
| `SyntaxError` on `if x = 5:` | `=` instead of `==` | `if x == 5:` |
| Wrong branch runs | Conditions in the wrong order | Strictest condition first |

## What I learned

- **`if`** runs code only when the condition is True; **`elif`** checks more; **`else`** catches the rest.
- Only the **first** True block runs, so order matters.
- A **colon** ends the condition line; the block under it is **indented 4 spaces**.
- Combine conditions with `and`, `or`, `not`, `in`.
- `0`, `""`, `[]`, `{}`, `None` count as False.

[← Back to all topics](../README.md)
