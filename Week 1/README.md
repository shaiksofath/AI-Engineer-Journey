
# 🚀 AI ENGINEER JOURNEY – WEEK 1
## 🐍 Python Fundamentals

🎯 **Goal:** Build a strong Python foundation for AI, Machine Learning and Generative AI.

⏳ **Duration:** 7 Days  
📚 **Daily Study:** 4 Hours

---

# 📅 DAY 1 – PYTHON BASICS

## 1. What is Python?
Python is a high-level, interpreted, general-purpose programming language.

### Features
- Easy to learn and understand.
- Simple syntax.
- Interpreted language.
- Supports Object-Oriented Programming.
- Large collection of libraries.
- Used in AI, ML and Data Science.

### Applications
- 🤖 Artificial Intelligence
- 🧠 Machine Learning
- 📊 Data Science
- 🌐 Web Development
- ⚙️ Automation
- ✨ Generative AI

## 2. Python Syntax

Syntax means the rules used to write a program.

```python
print("Hello World")
```

Output:
```text
Hello World
```

Python uses indentation (spaces) to define code blocks.

```python
if 10 > 5:
    print("10 is greater")
```

## 3. Variables

A variable is a name used to store data in memory.

```python
name = "Sofath"
age = 20
cgpa = 9.01

print(name)
print(age)
print(cgpa)
```

Output:
```text
Sofath
20
9.01
```

### Variable Naming Rules
- Must start with a letter or underscore.
- Cannot start with a number.
- Cannot contain spaces.
- Python is case-sensitive.
- Cannot use Python keywords.

## 4. Data Types

A data type defines the type of value stored in a variable.

| Data Type | Description | Example |
|---|---|---|
| int | Integer | 10 |
| float | Decimal | 10.5 |
| str | Text | "Python" |
| bool | True/False | True |
| complex | Complex number | 2+3j |

```python
a = 10
b = 10.5
c = "Python"
d = True
e = 2 + 3j

print(type(a))
print(type(b))
print(type(c))
print(type(d))
print(type(e))
```

## 5. Type Conversion

Changing one data type into another is called type conversion.

```python
a = "10"

print(int(a))
print(float(a))
print(str(100))
```

Common functions:
- `int()` – Integer conversion.
- `float()` – Float conversion.
- `str()` – String conversion.
- `bool()` – Boolean conversion.

## 6. Input and Output

`print()` displays information.

`input()` accepts information from the user.

```python
name = input("Enter your name: ")
print("Welcome", name)
```

Important: `input()` returns a string by default.

```python
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

print("Sum:", a + b)
```

## 7. Comments

Comments explain code and are ignored by Python.

```python
# This is a comment
print("Learning Python")
```

### 📝 Day 1 Practice
1. Print your name, age and college.
2. Read two numbers and display their sum.
3. Calculate the area of a rectangle.
4. Convert Celsius into Fahrenheit.
5. Find the data type of different variables.

---

# 📅 DAY 2 – OPERATORS AND CONDITIONAL STATEMENTS

## 1. Operators

Operators are symbols used to perform operations on variables and values.

### A. Arithmetic Operators

| Operator | Meaning | Example |
|---|---|---|
| + | Addition | 10 + 5 = 15 |
| - | Subtraction | 10 - 5 = 5 |
| * | Multiplication | 10 * 5 = 50 |
| / | Division | 10 / 5 = 2.0 |
| // | Floor division | 10 // 3 = 3 |
| % | Modulus | 10 % 3 = 1 |
| ** | Exponent | 2 ** 3 = 8 |

```python
a = 10
b = 3

print(a + b)
print(a - b)
print(a * b)
print(a / b)
print(a // b)
print(a % b)
print(a ** b)
```

### B. Comparison Operators

These compare two values and return True or False.

- `==` Equal to
- `!=` Not equal to
- `>` Greater than
- `<` Less than
- `>=` Greater than or equal to
- `<=` Less than or equal to

```python
a = 10
b = 5

print(a > b)
print(a == b)
print(a != b)
```

### C. Logical Operators

- `and` – Both conditions must be true.
- `or` – At least one condition must be true.
- `not` – Reverses the result.

```python
age = 20

print(age > 18 and age < 30)
print(age < 18 or age > 60)
print(not age > 18)
```

### D. Assignment Operators

| Operator | Example | Equivalent |
|---|---|---|
| = | a = 10 | Assign 10 |
| += | a += 5 | a = a + 5 |
| -= | a -= 5 | a = a - 5 |
| *= | a *= 2 | a = a * 2 |
| /= | a /= 2 | a = a / 2 |

### E. Membership Operators

- `in`
- `not in`

```python
name = "Python"

print("P" in name)
print("z" not in name)
```

## 2. Conditional Statements

Conditional statements execute code based on conditions.

### A. if Statement

```python
age = 20

if age >= 18:
    print("Eligible to vote")
```

### B. if-else Statement

```python
num = 7

if num % 2 == 0:
    print("Even")
else:
    print("Odd")
```

### C. if-elif-else Statement

Used when multiple conditions need to be checked.

```python
marks = 85

if marks >= 90:
    print("Grade A")
elif marks >= 75:
    print("Grade B")
elif marks >= 50:
    print("Grade C")
else:
    print("Fail")
```

### D. Nested if

An if statement inside another if statement.

```python
age = 20
has_id = True

if age >= 18:
    if has_id:
        print("Entry allowed")
    else:
        print("ID required")
else:
    print("Not eligible")
```

### 📝 Day 2 Practice
1. Check whether a number is positive, negative or zero.
2. Check even or odd.
3. Find the largest of three numbers.
4. Check whether a year is a leap year.
5. Create a simple calculator.
6. Calculate grades based on marks.
7. Check voting eligibility.

---

# 📅 DAY 3 – LOOPS AND ITERATION

## 1. What is a Loop?

A loop is used to execute a block of code repeatedly.

Python provides two main loops:
1. for loop
2. while loop

## 2. for Loop

A for loop is used to iterate over a sequence.

```python
for i in range(1, 6):
    print(i)
```

Output:
```text
1
2
3
4
5
```

### Understanding range()

`range(start, stop, step)`

- start – Starting value.
- stop – Ending boundary (excluded).
- step – Increment or decrement.

```python
for i in range(2, 11, 2):
    print(i)
```

Output:
```text
2
4
6
8
10
```

## 3. while Loop

A while loop executes as long as its condition is true.

```python
i = 1

while i <= 5:
    print(i)
    i += 1
```

Output:
```text
1
2
3
4
5
```

## 4. Loop Control Statements

### break
Terminates the loop immediately.

```python
for i in range(1, 6):
    if i == 3:
        break
    print(i)
```

Output:
```text
1
2
```

### continue
Skips the current iteration.

```python
for i in range(1, 6):
    if i == 3:
        continue
    print(i)
```

Output:
```text
1
2
4
5
```

### pass
A placeholder statement that does nothing.

```python
for i in range(5):
    pass
```

## 5. Nested Loops

A loop inside another loop is called a nested loop.

```python
for i in range(1, 4):
    for j in range(1, 4):
        print(i, j)
```

### 📝 Day 3 Practice
1. Print numbers from 1 to 100.
2. Print multiplication tables.
3. Find factorial of a number.
4. Find sum of digits.
5. Reverse a number.
6. Check whether a number is prime.
7. Print star patterns.

---

# 📅 DAY 4 – STRINGS

## 1. What is a String?

A string is a sequence of characters enclosed in single or double quotes.

```python
name = "Sofath"
language = 'Python'

print(name)
print(language)
```

## 2. String Indexing

Indexing means accessing individual characters.

```python
word = "Python"

print(word[0])
print(word[1])
print(word[-1])
```

Output:
```text
P
y
n
```

Positive indexing starts from 0.

Negative indexing starts from -1.

## 3. String Slicing

Slicing extracts a portion of a string.

Syntax:
`string[start:stop:step]`

```python
word = "Python"

print(word[0:3])
print(word[2:6])
print(word[::-1])
```

Output:
```text
Pyt
thon
nohtyP
```

## 4. String Immutability

Strings are immutable, meaning their characters cannot be changed directly after creation.

```python
word = "Python"
# word[0] = "J"  # This causes an error
```

## 5. Important String Methods

| Method | Purpose |
|---|---|
| upper() | Converts to uppercase |
| lower() | Converts to lowercase |
| title() | Capitalizes each word |
| strip() | Removes surrounding whitespace |
| replace() | Replaces characters or text |
| split() | Splits into a list |
| join() | Joins strings |
| find() | Finds a substring |
| count() | Counts occurrences |
| startswith() | Checks starting text |

Example:

```python
text = "hello python"

print(text.upper())
print(text.title())
print(text.replace("python", "world"))
print(text.count("o"))
```

## 6. f-Strings

f-strings insert variable values directly into strings.

```python
name = "Sofath"
age = 20

print(f"My name is {name} and I am {age} years old")
```

### 📝 Day 4 Practice
1. Reverse a string.
2. Check whether a string is a palindrome.
3. Count vowels and consonants.
4. Count words in a sentence.
5. Find character frequency.
6. Remove spaces from a string.

---

# 📅 DAY 5 – PYTHON COLLECTIONS

Python provides four important collection data types:
1. List
2. Tuple
3. Set
4. Dictionary

## 1. List

A list stores multiple values in a single variable.

Features:
- Ordered.
- Mutable (changeable).
- Allows duplicate values.
- Supports indexing.

```python
numbers = [10, 20, 30, 40]

print(numbers)
print(numbers[0])
```

### List Methods

```python
numbers = [10, 20, 30]

numbers.append(40)
numbers.insert(1, 15)
numbers.remove(20)
numbers.pop()
numbers.sort()
numbers.reverse()

print(numbers)
```

Important methods:
- append()
- insert()
- remove()
- pop()
- sort()
- reverse()
- index()
- count()
Python Collections (Arrays)
There are four collection data types in the Python programming language:

List is a collection which is ordered and changeable. Allows duplicate members.
Tuple is a collection which is ordered and unchangeable. Allows duplicate members.
Set is a collection which is unordered, unchangeable*, and unindexed. No duplicate members.
Dictionary is a collection which is ordered** and changeable. No duplicate members.
## 2. Tuple

A tuple stores multiple values and is immutable.

```python
numbers = (10, 20, 30)

print(numbers[0])
print(numbers)
```

Features:
- Ordered.
- Immutable.
- Allows duplicates.
- Supports indexing.

## 3. Set

A set stores unique elements.

```python
numbers = {10, 20, 20, 30}

print(numbers)
```

Output:
```text
{10, 20, 30}
```

### Set Operations

```python
a = {1, 2, 3}
b = {3, 4, 5}

print(a.union(b))
print(a.intersection(b))
print(a.difference(b))
```

Important methods:
- add()
- remove()
- union()
- intersection()
- difference()

## 4. Dictionary

A dictionary stores data in key-value pairs.

```python
student = {
    "name": "Sofath",
    "age": 20,
    "marks": 90
}

print(student["name"])
print(student["marks"])
```

### Dictionary Methods

```python
student = {
    "name": "Sofath",
    "marks": 90
}

print(student.keys())
print(student.values())
print(student.items())

student["age"] = 20
student.update({"marks": 95})

print(student)
```

Important methods:
- keys()
- values()
- items()
- get()
- update()
- pop()

## 5. Collection Comparison

| Feature | List | Tuple | Set | Dictionary |
|---|---|---|---|---|
| Ordered | Yes | Yes | No | Yes |
| Mutable | Yes | No | Yes | Yes |
| Duplicates | Yes | Yes | No | Keys: No |
| Syntax | [] | () | {} | {key:value} |

### 📝 Day 5 Practice
1. Find maximum and minimum in a list.
2. Remove duplicates from a list.
3. Find the second-largest element.
4. Count the frequency of elements using a dictionary.
5. Find common elements between two sets.
6. Create a student marks dictionary.

---

# 📅 DAY 6 – FUNCTIONS AND OOP

## 1. Functions

A function is a reusable block of code designed to perform a particular task.

### Function Syntax

```python
def function_name():
    # statements
    pass
```

### Example

```python
def greet():
    print("Hello Sofath")

greet()
```

## 2. Parameters and Return

Parameters receive values, and return sends a result back to the caller.

```python
def add(a, b):
    return a + b

result = add(10, 20)
print(result)
```

Output:
```text
30
```

## 3. Types of Arguments

### Positional Arguments

```python
def student(name, age):
    print(name, age)

student("Sofath", 20)
```

### Keyword Arguments

```python
student(age=20, name="Sofath")
```

### Default Arguments

```python
def greet(name="Student"):
    print("Hello", name)

greet()
greet("Sofath")
```

## 4. *args and **kwargs

`*args` accepts multiple positional arguments.

```python
def total(*args):
    print(sum(args))

total(10, 20, 30)
```

`**kwargs` accepts multiple keyword arguments.

```python
def details(**kwargs):
    print(kwargs)

details(name="Sofath", age=20)
```

## 5. Lambda Functions

A lambda is a small anonymous function.

```python
square = lambda x: x * x

print(square(5))
```

Output:
```text
25
```

## 6. Local and Global Variables

A local variable is defined inside a function.

A global variable is defined outside a function.

```python
x = 10

def display():
    y = 20
    print(x)
    print(y)

display()
```

## 7. Object-Oriented Programming (OOP)

OOP is a programming approach based on classes and objects.

### Class

A class is a blueprint for creating objects.

### Object

An object is an instance of a class.

### Example

```python
class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def display(self):
        print(self.name, self.age)

s1 = Student("Sofath", 20)
s1.display()
```

### Important OOP Concepts

**1. Encapsulation**

Wrapping data and methods together inside a class.

**2. Inheritance**

One class acquires the properties and methods of another class.

```python
class Animal:
    def eat(self):
        print("Eating")

class Dog(Animal):
    def bark(self):
        print("Barking")

d = Dog()
d.eat()
d.bark()
```

**3. Polymorphism**

The same method name can behave differently in different classes.

**4. Abstraction**

Hiding internal implementation details and exposing essential functionality.

**5. Method Overriding**

A child class provides its own implementation of a parent class method.

### 📝 Day 6 Practice
1. Create a function to add two numbers.
2. Create a function to check prime numbers.
3. Create a function to calculate factorial.
4. Create a Student class.
5. Create an Employee class.
6. Demonstrate inheritance.
7. Demonstrate method overriding.

---

# 📅 DAY 7 – REVISION AND MINI PROJECT

## 1. Week 1 Revision Checklist

- [ ] Python introduction and syntax.
- [ ] Variables and data types.
- [ ] Type conversion.
- [ ] Input and output.
- [ ] Arithmetic and logical operators.
- [ ] Conditional statements.
- [ ] for and while loops.
- [ ] break, continue and pass.
- [ ] Strings and string methods.
- [ ] Lists, tuples, sets and dictionaries.
- [ ] Functions and arguments.
- [ ] Lambda functions.
- [ ] OOP concepts.

## 2. Mini Project – Student Management System 🎓

### Project Objective

Build a console-based Student Management System using Python.

### Features

1. Add a student.
2. Display all students.
3. Search student by ID.
4. Update student marks.
5. Calculate average marks.
6. Find the highest scorer.
7. Exit the application.

### Concepts Used
- Variables
- Lists
- Dictionaries
- Functions
- Conditions
- Loops
- OOP (optional)

## 3. Final Assessment

Answer these questions by writing Python programs:

1. Find the largest of three numbers.
2. Check whether a number is prime.
3. Find the factorial of a number.
4. Reverse a string.
5. Check whether a string is a palindrome.
6. Find the second-largest element in a list.
7. Count the frequency of elements using a dictionary.
8. Create a Student class.
9. Demonstrate inheritance.
10. Build the Student Management System.

---

# 🎯 WEEK 1 EXPECTED OUTCOMES

By the end of Week 1, I should be able to:

- Write basic Python programs independently.
- Understand Python data types and variables.
- Use conditions and loops.
- Work with strings and collections.
- Create reusable functions.
- Understand basic OOP.
- Build a small console-based project.

---

# 📚 LEARNING RESOURCES

1. Python Official Documentation: https://docs.python.org/3/tutorial/
2. W3Schools Python: https://www.w3schools.com/python/
3. HackerRank Python: https://www.hackerrank.com/domains/python
4. Google Colab: https://colab.research.google.com/

---

# 🚀 MY WEEK 1 COMMITMENT

**Target:** Complete all 7 days with hands-on coding.

**Rule:** Understand the concept → Write code → Run it → Debug it → Practice independently.

**Next Week:** Advanced Python – Exception Handling, File Handling, Modules, Comprehensions, Iterators and Generators.

🔥 One step closer to becoming an AI Engineer!
