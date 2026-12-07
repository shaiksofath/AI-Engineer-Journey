# 🚀 AI ENGINEER JOURNEY — WEEK 2
## Python Intermediate Fundamentals (Days 8–14)

🎯 **GOAL:** Strengthen Python programming skills and prepare for Data Science, Machine Learning and AI development.

⏰ **DAILY STUDY PLAN (4 HOURS)**
- Python learning: 90 minutes
- Java DSA: 60 minutes
- Hands-on project: 60 minutes
- Revision and notes: 30 minutes

---

# 📅 DAY 8 — EXCEPTION HANDLING

## 1. What is an Exception?
An exception is an error that occurs during program execution and interrupts the normal flow of the program.

Examples:
- Dividing a number by zero.
- Accessing an invalid list index.
- Converting invalid text into an integer.
- Opening a file that does not exist.

## 2. Types of Errors
- Syntax Error: Violation of Python syntax rules.
- Runtime Error: Error that occurs while the program is executing.
- Logical Error: Program executes but produces an incorrect result.

## 3. Exception Handling
Exception handling allows us to handle errors without abruptly terminating the program.

### Important keywords
- `try`: Contains code that may cause an exception.
- `except`: Handles the exception.
- `else`: Executes when no exception occurs.
- `finally`: Executes whether an exception occurs or not.
- `raise`: Manually generates an exception.

### Syntax
```python
try:
    # risky code
except ExceptionType:
    # handle error
else:
    # executes if no error
finally:
    # always executes
```

### Example 1: Division
```python
try:
    a = int(input("Enter first number: "))
    b = int(input("Enter second number: "))
    print(a / b)
except ZeroDivisionError:
    print("Cannot divide by zero")
except ValueError:
    print("Enter valid numbers")
finally:
    print("Program completed")
```

**Output (if divisor is 0):**
```text
Enter first number: 10
Enter second number: 0
Cannot divide by zero
Program completed
```

### Example 2: Custom Exception
```python
marks = int(input("Enter marks: "))

if marks < 0 or marks > 100:
    raise ValueError("Marks must be between 0 and 100")

print("Valid marks:", marks)
```

### Practice Problems
1. Create a division calculator with exception handling.
2. Handle invalid age input.
3. Handle invalid list indexing.
4. Create a custom exception for invalid marks.
5. Create a program that repeatedly asks for valid input.

---

# 📅 DAY 9 — FILE HANDLING

## 1. What is File Handling?
File handling is the process of creating, reading, writing, updating and managing files using Python.

It allows programs to store data permanently.

## 2. File Opening Syntax
```python
file = open("filename.txt", "mode")
```

## 3. File Modes

| Mode | Meaning |
|------|---------|
| r | Read |
| w | Write (overwrites existing content) |
| a | Append |
| x | Create a new file |
| rb | Read binary |
| wb | Write binary |

## 4. Reading a File
- `read()`: Reads the entire content.
- `readline()`: Reads one line.
- `readlines()`: Reads all lines into a list.

Example:
```python
file = open("students.txt", "r")
print(file.read())
file.close()
```

## 5. Writing to a File
```python
file = open("students.txt", "w")
file.write("Sofath - 90\n")
file.write("Rahul - 85")
file.close()
```

## 6. Appending Data
```python
file = open("students.txt", "a")
file.write("\nArun - 95")
file.close()
```

## 7. Using with open()
The `with` statement automatically closes the file after the operation.

```python
with open("students.txt", "r") as file:
    data = file.read()
    print(data)
```

### Practice Problems
1. Create a file and store your personal details.
2. Read and display the file contents.
3. Append five student records.
4. Count the number of words and lines.
5. Create a simple file-based login system.

---

# 📅 DAY 10 — MODULES AND PACKAGES

## 1. What is a Module?
A module is a Python file containing reusable functions, variables and classes.

Examples: `math`, `random`, `datetime`.

## 2. Importing Modules
```python
import math

print(math.sqrt(25))
print(math.factorial(5))
```

**Output:**
```text
5.0
120
```

## 3. Different Import Methods

### Import entire module
```python
import math
print(math.pi)
```

### Import specific function
```python
from math import sqrt
print(sqrt(36))
```

### Using an alias
```python
import numpy as np
```

## 4. Important Built-in Modules

| Module | Purpose |
|--------|---------|
| math | Mathematical operations |
| random | Random number generation |
| datetime | Date and time |
| os | Operating system interaction |
| statistics | Statistical calculations |
| collections | Specialized data structures |

## 5. Creating Your Own Module

Create `calculator.py`:
```python
def add(a, b):
    return a + b

def multiply(a, b):
    return a * b
```

Create `main.py`:
```python
import calculator

print(calculator.add(10, 20))
print(calculator.multiply(5, 4))
```

**Output:**
```text
30
20
```

## 6. What is a Package?
A package is a collection of related Python modules organized in a directory.

## 7. pip
pip is Python's package installer.

Example:
```bash
pip install numpy
pip install pandas
pip install matplotlib
```

### Practice Problems
1. Generate random numbers using random.
2. Calculate factorial using math.
3. Create your own calculator module.
4. Use datetime to display today's date.
5. Create a package with two related modules.

---

# 📅 DAY 11 — PYTHON COMPREHENSIONS

## 1. What is Comprehension?
Comprehensions provide a shorter and cleaner way to create lists, dictionaries and sets from existing iterables.

## 2. List Comprehension

Normal approach:
```python
squares = []

for i in range(1, 6):
    squares.append(i * i)

print(squares)
```

Comprehension approach:
```python
squares = [i * i for i in range(1, 6)]
print(squares)
```

**Output:**
```text
[1, 4, 9, 16, 25]
```

Syntax:
```python
[expression for item in iterable]
```

## 3. Conditional List Comprehension
```python
even = [i for i in range(1, 11) if i % 2 == 0]
print(even)
```

**Output:**
```text
[2, 4, 6, 8, 10]
```

## 4. Dictionary Comprehension
```python
squares = {i: i*i for i in range(1, 6)}
print(squares)
```

**Output:**
```text
{1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
```

## 5. Set Comprehension
```python
numbers = [1, 2, 2, 3, 3, 4]
unique = {i for i in numbers}
print(unique)
```

**Output:**
```text
{1, 2, 3, 4}
```

## 6. Nested Comprehension
```python
matrix = [[i*j for j in range(1, 4)] for i in range(1, 4)]
print(matrix)
```

### Practice Problems
1. Generate squares from 1 to 20.
2. Extract even numbers from a list.
3. Create a dictionary of numbers and their cubes.
4. Remove duplicates using set comprehension.
5. Convert a list of names into uppercase.
6. Extract words longer than five characters.

---

# 📅 DAY 12 — ITERATORS AND GENERATORS

## 1. What is an Iterable?
An iterable is an object that can be traversed one element at a time.

Examples:
- Lists
- Tuples
- Strings
- Dictionaries
- Sets

## 2. What is an Iterator?
An iterator is an object that produces values one at a time using `next()`.

Important functions:
- `iter()`: Creates an iterator.
- `next()`: Retrieves the next element.

Example:
```python
numbers = [10, 20, 30]

it = iter(numbers)

print(next(it))
print(next(it))
print(next(it))
```

**Output:**
```text
10
20
30
```

Calling `next()` after the last element raises `StopIteration`.

## 3. What is a Generator?
A generator is a special type of iterator that produces values lazily using the `yield` keyword.

Example:
```python
def numbers():
    yield 1
    yield 2
    yield 3

for i in numbers():
    print(i)
```

**Output:**
```text
1
2
3
```

## 4. yield vs return

| yield | return |
|-------|--------|
| Produces values one at a time | Returns a final result |
| Pauses and resumes function | Ends function execution |
| Used in generators | Used in normal functions |

## 5. Why Generators Matter in AI/ML
Large datasets can consume significant memory.

Generators can produce data in batches or one item at a time rather than loading everything into memory at once.

### Practice Problems
1. Create an iterator for a list.
2. Generate numbers from 1 to 10 using yield.
3. Generate even numbers using a generator.
4. Create a Fibonacci generator.
5. Create a generator that reads a large text file line by line.

---

# 📅 DAY 13 — PYTHON PROBLEM SOLVING + MINI PROJECT

## Part A: Problem Solving

Solve these problems without looking at solutions first.

1. Find the second-largest number in a list.
2. Count the frequency of each character in a string.
3. Remove duplicates from a list.
4. Find common elements between two lists.
5. Check whether a string is a palindrome.
6. Find the most frequent element in a list.
7. Sort a dictionary by its values.
8. Find missing numbers in a sequence.
9. Count vowels and consonants.
10. Generate Fibonacci numbers using a generator.

## Part B: Mini Project — STUDENT RECORD MANAGEMENT SYSTEM

🎯 **Objective:** Build a Python application that stores and manages student information using file handling and functions.

### Features
1. Add student records.
2. View all students.
3. Search student by ID.
4. Update student marks.
5. Delete student records.
6. Calculate average marks.
7. Display highest-scoring student.
8. Save records permanently in a JSON file.

### Concepts Used
- Variables and data types
- Lists and dictionaries
- Functions
- Loops and conditions
- File handling
- Exception handling
- Modules
- JSON data storage

### Suggested project structure
```text
student-management/
│
├── main.py
├── operations.py
├── students.json
└── README.md
```

### Expected application menu
```text
===== STUDENT MANAGEMENT SYSTEM =====

1. Add Student
2. View Students
3. Search Student
4. Update Marks
5. Delete Student
6. Calculate Average
7. Show Topper
8. Exit

Enter your choice:
```

🎯 **Deliverable:** A working command-line application with persistent student records.

---

# 📅 DAY 14 — REVISION + ASSESSMENT

## Part A: Concept Revision

Revise:
- Exception handling
- try, except, else, finally, raise
- File handling and file modes
- Reading and writing files
- Modules and packages
- pip and imports
- List comprehensions
- Dictionary comprehensions
- Set comprehensions
- Iterators and generators
- yield vs return

## Part B: Practical Assessment

Complete the following without referring to notes:

1. Write a program using try-except.
2. Read and write data into a file.
3. Create and import your own module.
4. Generate squares using list comprehension.
5. Create a dictionary using dictionary comprehension.
6. Write a generator for even numbers.
7. Build a word-frequency counter.
8. Complete your Student Management System.

## Part C: Self Assessment

Rate yourself from 1 to 5:
- Exception handling: __/5
- File handling: __/5
- Modules: __/5
- Comprehensions: __/5
- Iterators: __/5
- Generators: __/5
- Problem solving: __/5
- Project development: __/5

---

# 🏆 WEEK 2 COMPLETION CHECKLIST

- [ ] Day 8 — Exception Handling
- [ ] Day 9 — File Handling
- [ ] Day 10 — Modules and Packages
- [ ] Day 11 — Comprehensions
- [ ] Day 12 — Iterators and Gener
