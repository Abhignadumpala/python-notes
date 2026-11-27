# Python Notes: From Zero to DevOps Automation

Simple, easy Python notes for beginners, with a DevOps and cloud focus. Every topic starts with a **definition**, explains the idea with **diagrams and tables**, and ends with a **hands-on lab** and **exercises** you can run yourself.

## About these notes

**Python** = a free, open-source, easy-to-read programming language. DevOps and cloud engineers use it to automate AWS (boto3, Lambda), work with JSON/YAML and APIs, and replace long Bash scripts.

| # | Topic | What you learn | Lab |
|---|---|---|---|
| 1 | [Introduction](01-introduction/README.md) | what Python is, why it is popular, Python 2 vs 3, shell vs script, Python in DevOps | check Python, Python shell, first script |
| 2 | [The print() Function](02-print-function/README.md) | what print() is, strings, arguments, functions, `\n` and `\t`, many values, `sep` and `end` | small server report script |

**Interview questions:** [interview-questions.md](interview-questions.md)

## How to use these notes

Read the topics **in order**: each one builds on the one before.

Every topic follows the same structure:

| Section | What's inside |
|---|---|
| **About this topic** | one line + what is covered |
| **Part 1: Concepts** | definitions, diagrams, tables, examples (nothing to run) |
| **Part 2: Lab** | step by step, one command per box, with **What it does** and **Expected** |
| **Exercises** | small tasks to try yourself, answers hidden |
| **What I learned** | the short summary |

**Tip:** type every example yourself instead of copying it. Making (and fixing) small mistakes is how Python sticks.

## Lab setup

All labs run on **one Linux machine** with Python 3 (your laptop, or an EC2 instance with Amazon Linux 2023). Labs that use AWS (boto3, Lambda) say so at the top.

```bash
python3 --version
```

## Quick reference

| Command | What it does |
|---|---|
| `python3 --version` | shows the installed Python version |
| `python3` | opens the interactive shell (`>>>`), `exit()` to leave |
| `python3 file.py` | runs a Python script |
| `print("a", "b", sep="-", end="\n")` | prints values; `sep` = between them, `end` = after them |
