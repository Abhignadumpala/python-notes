# Python Interview Questions

[← Back to all topics](README.md)

## 1. Introduction

### Other Questions

**Q1. What is Python?**
A free, open-source programming language that is easy to read and write. It runs code line by line.

**Q2. Python 2 or Python 3?**
Python 3. Python 2 stopped getting updates in 2020.

**Q3. What is the Python shell?**
The interactive mode you get by typing `python3`. You type one line at the `>>>` prompt and see the result immediately. Good for quick tests; nothing is saved.

**Q4. How do you run a Python script?**
Save the code in a file ending with `.py` and run `python3 file.py`.

**Q5. Why do DevOps engineers use Python?**
To automate work: AWS tasks (list or stop servers, clean up unused resources), reading JSON/YAML config files and sending alerts. Tools like Ansible and the AWS CLI are written in Python.

**Q6. When do you use a shell script and when Python?**
A shell script for small jobs on Linux, like running a few commands or restarting a service. Python when the script must run on both Linux and Windows, when the program is complex, when you call APIs, or when you do a lot of data work (JSON, YAML, CSV). Bash is mainly for Linux (Windows uses PowerShell); Python runs on Linux, Windows and Mac.

**Q7. Shell script vs Ansible vs Python: when do you use which?**
Shell script for small jobs on one Linux machine. Ansible for fetching information and running system tasks (install packages, restart services, collect OS details) on many Linux and Windows machines, written in simple YAML. Python for complex tasks: lots of logic, API calls and data work. Ansible itself is written in Python, and you can write custom Ansible modules in Python.

## 2. The print() Function

### Other Questions

**Q1. What does print() do?**
It's a built-in function that shows values on the screen. No import is needed.

**Q2. What is a string?**
Text inside quotes, single `'...'` or double `"..."`. Quotes tell Python it's data (text), not code.

**Q3. What is an argument?**
The value you give to a function inside the brackets. In `print("Hi")`, `"Hi"` is the argument.

**Q4. How do you print on several lines with one print()?**
Use `\n` (new line) inside the string: `print("Line 1\nLine 2")`.

**Q5. What do `sep` and `end` do?**
`sep` sets what goes between multiple values (default a space). `end` sets what is printed after the values (default a new line `\n`). Example: `print("a", "b", sep="-", end="")` prints `a-b` and stays on the same line.

**Q6. Why does every print() start on a new line?**
Because the default `end` is `\n`. Use `end=""` to keep the next output on the same line.

## 3. Variables and Keywords

### Other Questions

**Q1. What is a variable?**
A name that stores a value, e.g. `port = 80`. You don't declare the type; Python works it out from the value.

**Q2. What are the naming rules?**
Letters, numbers and `_`; can't start with a number; can't be a keyword; case-sensitive. Best practice: snake_case and meaningful names.

**Q3. Local vs global variable?**
A global variable is created outside functions and is visible everywhere. A local variable is created inside a function and exists only while that function runs.

**Q4. What are keywords?**
Reserved words with special meaning (`if`, `for`, `def`, `class`, `True`, `None`...). They can't be used as variable names.

## 4. Data Types and Numbers

### Other Questions

**Q1. Name Python's main data types.**
`int`, `float`, `str`, `bool`, `list`, `tuple`, `dict`, `set`, and `None`.

**Q2. How do you check and convert a type?**
`type(x)` shows it. `int()`, `float()`, `str()`, `bool()` convert.

**Q3. Difference between `/` and `//`?**
`/` always gives a float (`10 / 4 = 2.5`). `//` gives the whole-number part (`10 // 4 = 2`). `%` gives the remainder.

**Q4. Why convert input from files or the terminal?**
It always arrives as text (`str`). `"8080" + 1` fails; `int("8080") + 1` works.

## 5. Strings

### Other Questions

**Q1. Are strings mutable?**
No, they're immutable. Methods like `.upper()` return a new string.

**Q2. How does slicing work?**
`text[start:end]`: index starts at 0, the end is not included, negative numbers count from the end (`text[-1]` is the last character).

**Q3. Name common string methods.**
`upper`, `lower`, `strip`, `replace`, `split`, `join`, `startswith`, `endswith`; `len()` for length.

**Q4. What is an f-string?**
A string with `f` in front, where `{variable}` is replaced by its value: `f"Server {name} is up"`. `{x:.2f}` formats decimals.

## 6. Operators

### Other Questions

**Q1. Difference between `=` and `==`?**
`=` assigns a value; `==` compares two values and gives True/False.

**Q2. Difference between `==` and `is`?**
`==` compares values; `is` checks if two names point to the same object. Use `is` for `None` checks.

**Q3. What do `and`, `or`, `not` do?**
`and` is True when both are True, `or` when at least one is True, `not` flips the value.

**Q4. What are membership operators?**
`in` and `not in`, to check if a value is in a list, string or other collection: `"ERROR" in line`.

## 7. if, elif, else

### Other Questions

**Q1. How does if/elif/else work?**
Python checks the conditions top to bottom and runs only the first block whose condition is True; `else` runs if none are True.

**Q2. Why is indentation important in Python?**
Python uses indentation (4 spaces) instead of brackets to group code. Wrong indentation causes `IndentationError` or wrong behaviour.

**Q3. What are falsy values?**
Values treated as False in a condition: `0`, `0.0`, `""`, `[]`, `{}`, `None`.

**Q4. What is a conditional expression?**
A one-line if: `status = "HIGH" if cpu > 80 else "NORMAL"`.
