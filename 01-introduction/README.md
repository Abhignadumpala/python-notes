# 1. Introduction to Python

## About this topic

What Python is, why we use it in DevOps, and how to run your first Python code.

| Part | Topic |
|---|---|
| **Part 1: Concepts** | what Python is · why it is popular · Python 2 vs 3 · shell vs script · Python in DevOps |
| **Part 2: Lab** | check Python · try the Python shell · write and run your first script · exercises |

[← Back to all topics](../README.md) · Next: [2. The print() Function →](../02-print-function/README.md)

## Table of Contents

**Part 1: Concepts**
1. [What is Python?](#1-what-is-python)
2. [Why is Python popular?](#2-why-is-python-popular)
3. [Python 2 vs Python 3](#3-python-2-vs-python-3)
4. [Two ways to run Python: shell vs script](#4-two-ways-to-run-python-shell-vs-script)
5. [Why Python for DevOps?](#5-why-python-for-devops)

**Part 2: Lab**
- [Step 1: Check Python is installed](#step-1-check-python-is-installed)
- [Step 2: Try the Python shell](#step-2-try-the-python-shell)
- [Step 3: Write and run your first script](#step-3-write-and-run-your-first-script)
- [Exercises](#exercises)
- [Common errors](#common-errors)

[What I learned](#what-i-learned)

---

# Part 1: Concepts

## 1. What is Python?

**Python** is a programming language. You write instructions in a file, and Python runs them one line at a time, from top to bottom.

- **Easy to read:** Python code looks almost like English.
- **Free:** anyone can download and use it.
- **Does many jobs:** automation, websites, data, AI, cloud.

**Analogy:** Python is like giving instructions to a helper in simple English: *"Print hello. Then add 2 and 3."* The helper does each step in order.

```
 You write code          Python reads it          You see the result
 ┌───────────────┐       ┌───────────────┐        ┌───────────────┐
 │ print("Hi")   │ ────► │    python3    │ ─────► │ Hi            │
 └───────────────┘       └───────────────┘        └───────────────┘
```

**One-liner:** *Python is a free, easy-to-read programming language that runs your code line by line.*

---

## 2. Why is Python popular?

| Reason | Simple meaning |
|---|---|
| **Easy** | Short, simple code. Good for beginners |
| **Free and open source** | No cost; already installed on most Linux servers |
| **Runs everywhere** | Same code works on Linux, Mac and Windows |
| **Lots of ready-made tools** | Others already wrote code for common jobs; you just use it |

**One-liner:** *Python is popular because it is easy, free, runs everywhere and has lots of ready-made tools.*

---

## 3. Python 2 vs Python 3

| | Python 2 | Python 3 |
|---|---|---|
| Status | Old, stopped in 2020 | Current version ✅ |
| Command | `python` | `python3` |
| Use it? | ❌ No | ✅ Yes |

We always use **Python 3**, and we type **`python3`** to run it.

**One-liner:** *Python 2 is old and stopped; always use Python 3.*

---

## 4. Two ways to run Python: shell vs script

**1. Python shell:** type `python3` and press Enter. You get a `>>>` prompt. Type one line, and you see the answer straight away.

**2. Script:** write your code in a file ending with `.py`, then run it with `python3 file.py`.

| | Python shell | Script (`.py` file) |
|---|---|---|
| How to start | `python3` | `python3 hello.py` |
| You see | `>>>` prompt | the output, then it finishes |
| Is code saved? | ❌ No | ✅ Yes |
| Use it for | Quick tests | Real work you run again |
| How to exit | `exit()` | finishes by itself |

**Analogy:** the shell is like a **calculator**: quick answers, nothing saved. A script is like a **recipe written in a notebook**: saved, so you can use it again.

```
 Python shell                        Script
 ┌────────────────────┐              ┌────────────────────┐
 │ $ python3          │              │ hello.py           │
 │ >>> 2 + 3          │              │  print("Hello")    │
 │ 5                  │              └─────────┬──────────┘
 │ >>> exit()         │                        │ python3 hello.py
 └────────────────────┘                        ▼
   quick test, not saved             Hello   (saved, run any time)
```

**One-liner:** *Use the shell (`>>>`) for quick tests; use a `.py` file for code you want to keep.*

---

## 5. Why Python for DevOps?

DevOps engineers use Python to **automate boring, repeated work**.

| Task | Example |
|---|---|
| Automate AWS | List all EC2 servers, delete unused disks, stop dev servers at night |
| Read config files | Read or change JSON and YAML files |
| Send alerts | Send a message to Slack when something fails |
| Tools you already know | **Ansible** and the **AWS CLI** are written in Python |

### Shell script vs Python: when does Python win?

**Shell scripts** (Bash) are made for Linux. They don't run on a normal Windows machine, which uses PowerShell instead. **Python** runs on **both Linux and Windows** (and Mac). You write the code once and run it anywhere.

Python wins over shell scripts when:

| Situation | Why Python is better |
|---|---|
| **You need Linux and Windows machines** | The same Python script works on both. A Bash script works only on Linux |
| **The program is complex** | Python stays clean and readable as the code grows. Long Bash scripts get messy and hard to fix |
| **You talk to APIs** | Python can easily call AWS, GitHub or Slack APIs and read their replies |
| **You do a lot of data work** | Python easily reads, filters, sorts and changes data (JSON, YAML, CSV, lists). Bash needs extra tools like `jq`, `awk` or `sed` |

```
 Shell script (Bash)                  Python
 ┌─────────────────────────┐          ┌──────────────────────────────┐
 │ ✅ Linux                │          │ ✅ Linux  ✅ Windows  ✅ Mac │
 │ ❌ Windows              │          │                              │
 │ Good for: short command │          │ Good for: complex programs,  │
 │ jobs, quick automation  │          │ APIs, data work              │
 └─────────────────────────┘          └──────────────────────────────┘
```

**Simple rule:**
- **Small job on Linux** (run a few commands, restart a service) → **shell script**.
- **Big job, both Linux and Windows, APIs or data** → **Python**.

**Example:** *"Find all EC2 servers with the tag `env=dev`, stop them, and send a list of them to Slack."* This needs the AWS API, data filtering and a Slack API call, so Python is the right choice.

### What about Ansible?

If you only want to **fetch information or run system tasks** on many machines, **Linux and Windows**, you don't need to write Python. **Ansible** can do it. For example: check disk space, install a package, restart a service, or collect OS details from 50 servers. Ansible connects to Linux over SSH and to Windows over WinRM, and you write simple YAML instead of code.

But for **complex tasks**, like a lot of logic, calling APIs or heavy data work, you need **Python**.

| Tool | Best for | Example |
|---|---|---|
| **Shell script** | Small jobs on one Linux machine | Restart nginx, clean old log files |
| **Ansible** | Fetching info and running system tasks on many Linux and Windows machines | Get the OS version of all servers, install packages, restart services |
| **Python** | Complex programs, APIs, data work | Find unused AWS resources, build a cost report, send alerts to Slack |

```
   simple ◄──────────────────────────────────────────────► complex

   Shell script            Ansible                    Python
   one Linux machine       many Linux + Windows       complex logic,
   quick commands          machines, system tasks     APIs, data work
```

**Fun fact:** Ansible itself is written in Python. When a built-in Ansible module can't do what you need, you can write your own module in Python.

Many DevOps / Cloud job adverts ask for **AWS + Terraform + Python** together.

**One-liner:** *DevOps engineers use Python to automate cloud and server work that is too big for a simple Bash script.*

---

# Part 2: Lab

Works on any Linux machine. No AWS needed, no cost.

## Step 1: Check Python is installed

```bash
python3 --version
```

**What it does:** shows which Python version is installed.
**Expected:** `Python 3.x.x`, e.g. `Python 3.12.3`.

If you see `command not found`, install it:

```bash
sudo apt install -y python3
```

(On Amazon Linux use `sudo dnf install -y python3`.)

---

## Step 2: Try the Python shell

Open the shell:

```bash
python3
```

**Expected:** some version text, then the `>>>` prompt.

Type each line below and press Enter:

```python
2 + 3
```

**Expected:** `5`

```python
print("Hello from Python")
```

**Expected:** `Hello from Python`

```python
"web" + "1"
```

**Expected:** `'web1'` (two pieces of text joined together)

Leave the shell:

```python
exit()
```

**Expected:** you are back at the normal `$` prompt.

---

## Step 3: Write and run your first script

Make a practice folder and go into it:

```bash
mkdir -p ~/python-practice && cd ~/python-practice
```

Create a file:

```bash
nano hello.py
```

Type this inside the file:

```python
print("Hello future Python programmer!")
print("I am learning Python for DevOps")
```

Save and exit: `Ctrl + O`, Enter, then `Ctrl + X`.

Run it:

```bash
python3 hello.py
```

**Expected:**

```
Hello future Python programmer!
I am learning Python for DevOps
```

**Remember:**
- The file name must end with **`.py`**.
- Python runs the lines **from top to bottom**.
- In a script, you only see what you put inside **`print()`**.

---

## Exercises

Try them yourself first, then check the answers.

1. In the shell, find how many hours are in a year: `365 * 24`.
2. In the shell, join `"us-east-"` and `"1"`.
3. Make a file `servers.py` that prints `web1`, `web2` and `db1` on three lines. Run it.

<details>
<summary>Answers</summary>

1. `365 * 24` → `8760`
2. `"us-east-" + "1"` → `'us-east-1'`
3. File `servers.py`:
   ```python
   print("web1")
   print("web2")
   print("db1")
   ```
   Run: `python3 servers.py`

</details>

---

## Common errors

| Error | Why | Fix |
|---|---|---|
| `python: command not found` | Your system only has `python3` | Type `python3` |
| `can't open file 'hello.py'` | You are in the wrong folder | `cd ~/python-practice`, then `ls` to see the file |
| `NameError: name 'Hello' is not defined` | Text without quotes: `print(Hello)` | Use quotes: `print("Hello")` |
| `SyntaxError` on `print "Hello"` | Old Python 2 style | Use brackets: `print("Hello")` |
| Stuck at `...` in the shell | A bracket or quote is not closed | Close it, or press `Ctrl + C` |

---

## What I learned

- **Python** is a free, easy programming language. It runs code line by line, top to bottom.
- Always use **Python 3** with the **`python3`** command.
- **Shell** (`python3`, `>>>`) = quick tests, not saved. **Script** (`.py` file) = saved code, run with `python3 file.py`.
- In a script, use **`print()`** to show output.
- In DevOps, Python is used to **automate AWS, servers and config files**.

[← Back to all topics](../README.md) · Next: [2. The print() Function →](../02-print-function/README.md)
