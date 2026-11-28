# 3. Variables and Keywords

## About this topic

How to store values in **variables**, how to name them well, where a variable can be used (**scope**), and which words Python reserves for itself (**keywords**).

| Part | Topic |
|---|---|
| **Part 1: Concepts** | what a variable is · naming rules · changing a value · scope (local vs global) · keywords |
| **Part 2: Lab** | web server config with variables · exercises |

[← Back to all topics](../README.md) · Previous: [2. print()](../02-print-function/README.md) · Next: [4. Data Types and Numbers →](../04-data-types-and-numbers/README.md)

---

# Part 1: Concepts

## 1. What is a variable?

A **variable** is a **name that stores a value**, so you can use the value later.

```python
server_name = "web1"
port = 80
print(server_name, port)
```

```
web1 80
```

- `=` means **"store this value in this name"**. It does not mean "equal to" here.
- The name is on the **left**, the value on the **right**.
- No need to say the type: Python sees `"web1"` is text and `80` is a number.

**Analogy:** a variable is a **labelled box**. The label is the name (`port`), and inside the box is the value (`80`).

```
  port            server_name
 ┌──────┐         ┌────────┐
 │  80  │         │ "web1" │
 └──────┘         └────────┘
```

**One-liner:** *A variable is a name that stores a value; `=` puts the value into the name.*

---

## 2. Changing a value

You can put a new value in the same box. The old one is replaced.

```python
port = 80
port = 443
print(port)
```

```
443
```

---

## 3. Naming rules and good names

| Rule | ✅ OK | ❌ Not OK |
|---|---|---|
| Start with a letter or `_` | `port`, `_tmp` | `1port` |
| Only letters, numbers, `_` | `max_connections` | `max-connections`, `max connections` |
| Not a keyword | `my_class` | `class` |
| Case-sensitive | `Port` and `port` are **different** names | |

**Good habits (best practice):**
- Use **small letters with underscores** (`snake_case`): `user_name`, `total_items`.
- Use **meaningful names**: `num_of_servers = 10` is better than `a = 10`.

**One-liner:** *Variable names use letters, numbers and `_`, can't start with a number, can't be a keyword, and should be snake_case and meaningful.*

---

## 4. Scope: where can a variable be used?

**Scope** = the part of the code where a variable is visible.

| Scope | Created | Can be used | Lives until |
|---|---|---|---|
| **Global** | Outside any function | Everywhere in the file | The program ends |
| **Local** | Inside a function | Only inside that function | The function finishes |

```python
region = "eu-north-1"        # global

def show():
    env = "dev"              # local
    print(region, env)       # ✅ both work here

show()
print(region)                # ✅ works
print(env)                   # ❌ NameError: name 'env' is not defined
```

**Analogy:** a global variable is a **notice on the office wall**: everyone can read it. A local variable is a **note on your own desk**: only you can see it, and it's thrown away when you leave.

(Functions come in topic 11; for now just remember: a variable made inside a function stays inside it.)

**One-liner:** *Global variables work everywhere; local variables (made inside a function) only work inside that function.*

---

## 5. Keywords

**Keywords** are words Python **reserves for itself**. They have a special meaning, so you **can't use them as variable names**.

| Group | Keywords |
|---|---|
| Values | `True`, `False`, `None` |
| Logic | `and`, `or`, `not`, `is`, `in` |
| Decisions | `if`, `elif`, `else` |
| Loops | `for`, `while`, `break`, `continue` |
| Functions | `def`, `return`, `lambda` |
| Errors | `try`, `except`, `finally`, `raise` |
| Imports | `import`, `from`, `as` |
| Others | `class`, `with`, `global`, `nonlocal`, `pass` |

- Keywords are **case-sensitive**: `True` is a keyword, `true` is not.
- See the full list in the shell: `import keyword` then `print(keyword.kwlist)`.

**One-liner:** *Keywords are reserved words like `if`, `for`, `def`, `True`; you can't use them as variable names.*

---

# Part 2: Lab

## Web server config with variables

```bash
cd ~/python-practice && nano server_config.py
```

```python
server_name = "my_server"
port = 80
is_https_enabled = False
max_connections = 1000

print("Server Name:", server_name)
print("Port:", port)
print("HTTPS Enabled:", is_https_enabled)
print("Max Connections:", max_connections)

# switch to HTTPS
port = 443
is_https_enabled = True

print("--- updated ---")
print("Port:", port)
print("HTTPS Enabled:", is_https_enabled)
```

```bash
python3 server_config.py
```

**Expected:**

```
Server Name: my_server
Port: 80
HTTPS Enabled: False
Max Connections: 1000
--- updated ---
Port: 443
HTTPS Enabled: True
```

This is how DevOps scripts keep settings in one place: change the variable once, and every line that uses it gets the new value.

---

## Exercises

1. Make variables `region = "eu-north-1"` and `instance_type = "t3.micro"`, and print `eu-north-1 t3.micro`.
2. Which names are **not** allowed? `server1`, `1server`, `server-name`, `_server`, `for`
3. Set `count = 5`, then change it to `6`, then print it.

<details>
<summary>Answers</summary>

1. ```python
   region = "eu-north-1"
   instance_type = "t3.micro"
   print(region, instance_type)
   ```
2. `1server` (starts with a number), `server-name` (has `-`), `for` (keyword)
3. ```python
   count = 5
   count = 6
   print(count)   # 6
   ```

</details>

## Common errors

| Error | Why | Fix |
|---|---|---|
| `NameError: name 'port' is not defined` | Used before creating it, or spelled differently (`Port`) | Create it first; check the spelling and capitals |
| `SyntaxError: invalid syntax` on `class = "x"` | Used a keyword as a name | Pick another name, e.g. `class_name` |
| `SyntaxError: invalid decimal literal` on `1server = ...` | Name starts with a number | `server1` |

## What I learned

- A **variable** stores a value: `name = value`.
- A new value **replaces** the old one.
- Names: letters, numbers, `_`; not starting with a number; not a keyword; **snake_case** and meaningful.
- **Global** = everywhere, **local** = only inside its function.
- **Keywords** (`if`, `for`, `def`, `True`...) are reserved.

[← Back to all topics](../README.md) · Next: [4. Data Types and Numbers →](../04-data-types-and-numbers/README.md)
