# Learn Python: Beginner to Professional

A practical roadmap for learning Python by writing, running, and improving real programs. Work through the stages in order, and do the exercises before looking for solutions.

## Get started

1. Install a current Python 3 release from [python.org](https://www.python.org/downloads/).
2. Open a terminal and check that Python is available:

   ```bash
   python --version
   ```

   On some macOS and Linux systems, use `python3` instead.
3. Create a folder for your practice and a file named `hello.py`:

   ```python
   print("Hello, Python!")
   ```

4. Run it from that folder with `python hello.py` (or `python3 hello.py`).

You can use any text editor. An editor with Python support will provide useful formatting and error hints as you progress.

## Learning roadmap

### 1. Foundations

Learn how to run a script, use the interactive interpreter, read error messages, and add comments. Practice:

- Values and types: `str`, `int`, `float`, `bool`, and `None`
- Variables, arithmetic, comparisons, and type conversion
- Printing output and getting input with `input()`
- F-strings for readable output

```python
name = input("What is your name? ")
age = int(input("How old are you? "))
print(f"Hello, {name}. Next year you will be {age + 1}.")
```

**Exercises:** convert temperatures between Celsius and Fahrenheit; calculate the total cost of items including tax; ask for a name and display a personalized greeting.

### 2. Decisions and repetition

Learn `if`/`elif`/`else`, `for` and `while` loops, `range()`, and `break`/`continue`. Practice combining conditions with `and`, `or`, and `not`.

**Exercises:** make a number-guessing game, print a multiplication table, and validate input until the user enters an allowed value.

### 3. Collections and functions

Learn when to use lists, tuples, dictionaries, and sets. Practice indexing, slicing, iteration, and common collection methods. Write functions to give your code clear, reusable jobs:

```python
def calculate_total(prices, tax_rate=0.0):
    """Return the sum of prices with tax applied."""
    subtotal = sum(prices)
    return subtotal * (1 + tax_rate)


print(calculate_total([12.50, 7.50], tax_rate=0.1))
```

Study parameters, return values, default arguments, scope, docstrings, and how to split a program into small functions.

**Exercises:** count word frequencies in a sentence; build a contact book using a dictionary; create a command-line calculator with separate functions for each operation.

### 4. Files, errors, and modules

Learn to read and write text and JSON files, handle expected errors with `try`/`except`, and organize reusable code into modules. Use `with` so files are closed reliably:

```python
from pathlib import Path

notes = Path("notes.txt")
notes.write_text("Keep practicing.\n", encoding="utf-8")
print(notes.read_text(encoding="utf-8"))
```

Use exceptions for exceptional situations, validate user input, and avoid silently swallowing errors.

**Exercises:** make a to-do list that saves tasks to JSON; summarize a text file with its line and word counts; handle a missing or invalid file gracefully.

### 5. Object-oriented and idiomatic Python

Learn classes and instances, methods, attributes, inheritance, and composition. Use classes when they make a program's data and behavior easier to understand—not just because a class is possible. Explore comprehensions, iterators, generators, and context managers.

**Project:** build a library tracker with books, lending status, and JSON persistence. Keep the interface, data handling, and business rules in separate functions or modules.

### 6. Testing and professional tools

Build habits that make programs dependable and easier to maintain:

- Write automated tests with the standard-library `unittest` module.
- Use assertions and test normal cases, boundary cases, and invalid input.
- Format consistently (follow [PEP 8](https://peps.python.org/pep-0008/)).
- Use type hints and descriptive names to make interfaces clearer.
- Create isolated project environments with `python -m venv .venv`; activate the environment before installing project packages.
- Record dependencies in a project-specific dependency file and document setup and usage.
- Use Git to make small, understandable commits.
- Read tracebacks from the bottom up, reproduce bugs, and add a test when fixing them.

Example test:

```python
import unittest

from totals import calculate_total


class CalculateTotalTests(unittest.TestCase):
    def test_applies_tax(self):
        self.assertAlmostEqual(calculate_total([10], tax_rate=0.1), 11)


if __name__ == "__main__":
    unittest.main()
```

Run it with `python -m unittest` from the project folder.

### 7. Choose a specialization

After you are comfortable building and testing small programs, choose a direction and learn its tools:

- **Web development:** HTTP, APIs, a web framework, databases, authentication, and deployment.
- **Data analysis:** notebooks, tabular data, visualization, statistics, and reproducible analysis.
- **Automation:** command-line tools, files, APIs, scheduling, and safe handling of credentials.
- **AI and machine learning:** data preparation, evaluation, model limitations, and responsible use.

Learn one area by completing a project end to end. Read the official documentation for the libraries you use, explain the tradeoffs in your README, and make the project easy for someone else to run.

## Capstone ideas

Choose a project that interests you and grow it in small steps:

- Personal expense tracker with categories, summaries, and saved data
- Quiz application with shuffled questions and a score history
- Command-line habit tracker with daily entries and weekly reports
- API-backed application with input validation, error handling, and tests

For each project, write down what it should do, break it into small tasks, implement one task at a time, and test the behavior. Finish with setup instructions, examples, and known limitations.

## How to make progress

1. Study one topic at a time, then close the tutorial and recreate the example from memory.
2. Change the example and predict what will happen before running it.
3. Practice regularly; short, frequent sessions are more useful than copying a large project.
4. When stuck, reduce the problem to a small example and read the complete error message.
5. Revisit earlier projects and improve their tests, structure, and documentation as you learn.

Professional Python development is not a finish line or a single advanced topic. It is the ability to build useful software, verify it, explain it, and improve it safely over time.
