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
