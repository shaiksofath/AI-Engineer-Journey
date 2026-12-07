
# 🚀 WEEK 3 – PYTHON FOR AI ENGINEERS

## 🎯 WEEKLY OBJECTIVE
By the end of this week, I should be able to:
- Understand Object-Oriented Programming in Python.
- Create classes and objects.
- Understand inheritance, polymorphism and encapsulation.
- Read and write files using Python.
- Handle errors using exception handling.
- Understand NumPy arrays and basic operations.
- Build a mini-project using Python.

---

# 📅 DAY 1 – INTRODUCTION TO OOP

## 1. 📌 Object-Oriented Programming (OOP)

### 📖 Definition
OOP is a programming approach that organizes code using classes and objects.

It helps us write reusable, organized and maintainable code.

### ⭐ Four Main OOP Concepts
1. Encapsulation
2. Inheritance
3. Polymorphism
4. Abstraction

## 2. 📌 Class

### 📖 Definition
A class is a blueprint used to create objects.

### 💻 Example
```python
class Student:
    name = "Sofath"
    age = 20

    def display(self):
        print(self.name)
        print(self.age)

s1 = Student()
s1.display()
```

### Output
```text
Sofath
20
```

## 3. 📌 Object

### 📖 Definition
An object is an instance of a class.

```python
class Car:
    brand = "BMW"

car1 = Car()
car2 = Car()

print(car1.brand)
print(car2.brand)
```

## 4. 📌 Attributes and Methods

- Attributes: Variables inside a class.
- Methods: Functions inside a class.

```python
class Employee:
    company = "Google"

    def work(self):
        print("Employee is working")

e1 = Employee()
print(e1.company)
e1.work()
```

## 5. 📌 Instance Attributes

Instance attributes belong to individual objects.

```python
class Student:
    def display(self, name):
        self.name = name
        print(self.name)

s1 = Student()
s1.display("Sofath")
```

### ⭐ Important Points
- Class = Blueprint.
- Object = Instance of a class.
- Attributes = Data.
- Methods = Behaviour.
- Python uses `self` to refer to the current object.
- Unlike Java, Python does not require you to declare variable types.

### 📝 Practice
1. Create a Student class with name and age.
2. Create a Car class with brand and model.
3. Create an Employee class with name and salary.
4. Create two objects from the same class.

---

# 📅 DAY 2 – CONSTRUCTORS AND INHERITANCE

## 1. 📌 Constructor (__init__)

### 📖 Definition
A constructor initializes an object when it is created.

Python uses the `__init__()` method.

### 💻 Example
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

### Output
```text
Sofath 20
```

## 2. 📌 self Keyword

`self` refers to the current object.

```python
class Student:
    def __init__(self, name):
        self.name = name

    def show(self):
        print(self.name)

s1 = Student("Sofath")
s1.show()
```

## 3. 📌 Inheritance

### 📖 Definition
Inheritance allows one class to acquire the properties and methods of another class.

### 💻 Example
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

### Output
```text
Eating
Barking
```

## 4. 📌 Types of Inheritance

1. Single Inheritance – One child inherits one parent.
2. Multiple Inheritance – One child inherits multiple parents.
3. Multilevel Inheritance – A class inherits from another child class.
4. Hierarchical Inheritance – Multiple child classes inherit one parent.

### Example: Multiple Inheritance
```python
class Father:
    def skills1(self):
        print("Programming")

class Mother:
    def skills2(self):
        print("Communication")

class Child(Father, Mother):
    pass

c = Child()
c.skills1()
c.skills2()
```

### ⭐ Important Points
- `__init__()` initializes an object.
- `self` refers to the current object.
- Inheritance promotes code reuse.
- Python supports multiple inheritance.
- Use `super()` to access parent-class functionality.

### 📝 Practice
1. Create a Person class and inherit it into Student.
2. Create an Animal class and inherit it into Dog.
3. Implement multiple inheritance.
4. Create a multilevel inheritance example.

---

# 📅 DAY 3 – ENCAPSULATION, POLYMORPHISM AND ABSTRACTION

## 1. 📌 Encapsulation

### 📖 Definition
Encapsulation combines data and methods inside a class and controls how data is accessed.

### 💻 Example
```python
class Bank:
    def __init__(self):
        self.__balance = 1000

    def get_balance(self):
        return self.__balance

b = Bank()
print(b.get_balance())
```

### Output
```text
1000
```

Note: Double underscore triggers name mangling in Python. It does not provide absolute private access like Java's `private`.

## 2. 📌 Polymorphism

### 📖 Definition
Polymorphism means one interface can have different behaviours.

### 💻 Example
```python
class Dog:
    def sound(self):
        print("Bark")

class Cat:
    def sound(self):
        print("Meow")

for animal in [Dog(), Cat()]:
    animal.sound()
```

### Output
```text
Bark
Meow
```

## 3. 📌 Method Overriding

### 📖 Definition
When a child class provides its own implementation of a parent class method, it is called method overriding.

```python
class Animal:
    def sound(self):
        print("Animal sound")

class Dog(Animal):
    def sound(self):
        print("Dog barks")

d = Dog()
d.sound()
```

## 4. 📌 Abstraction

### 📖 Definition
Abstraction hides implementation details and exposes only essential functionality.

Python supports abstraction through the `abc` module.

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass

class Circle(Shape):
    def area(self):
        return 3.14 * 5 * 5

c = Circle()
print(c.area())
```

### ⭐ Important Points
- Encapsulation = Data protection and controlled access.
- Inheritance = Code reuse.
- Polymorphism = Different behaviours through a common interface.
- Abstraction = Hiding implementation details.
- Overriding = Redefining a parent method.

### 📝 Practice
1. Create a Bank class with a balance.
2. Create Dog and Cat classes with different sounds.
3. Implement method overriding.
4. Create an abstract Shape class.

---

# 📅 DAY 4 – FILE HANDLING

## 1. 📌 File Handling

### 📖 Definition
File handling allows Python programs to create, read, write and modify files.

### 💻 Creating and Writing a File
```python
file = open("data.txt", "w")
file.write("Welcome to Python")
file.close()
```

## 2. 📌 File Opening Modes

| Mode | Meaning |
|---|---|
| r | Read |
| w | Write (overwrites existing content) |
| a | Append |
| x | Create a new file |
| r+ | Read and write |
| w+ | Write and read (overwrites) |
| a+ | Append and read |

## 3. 📌 Reading a File

```python
file = open("data.txt", "r")
content = file.read()
print(content)
file.close()
```

## 4. 📌 Reading Methods

- `read()` – Reads the complete file.
- `readline()` – Reads one line.
- `readlines()` – Returns all lines as a list.

## 5. 📌 Appending Data

```python
file = open("data.txt", "a")
file.write("\nLearning AI Engineering")
file.close()
```

## 6. 📌 with Statement

### 📖 Definition
The `with` statement automatically closes a file after its block finishes.

```python
with open("data.txt", "r") as file:
    content = file.read()
    print(content)
```

### ⭐ Important Points
- Always prefer `with open()` for safe file handling.
- `w` overwrites existing content.
- `a` adds content at the end.
- `r` reads existing content.
- FileNotFoundError occurs when a file cannot be found.

### 📝 Practice
1. Create a file and write your name.
2. Read the contents of a file.
3. Append a new line.
4. Count the number of lines in a file.
5. Store five student names in a file.

---

# 📅 DAY 5 – EXCEPTION HANDLING

## 1. 📌 Exception

### 📖 Definition
An exception is an error that occurs during program execution and interrupts the normal flow.

Examples:
- ZeroDivisionError
- ValueError
- TypeError
- IndexError
- KeyError
- FileNotFoundError

## 2. 📌 try and except

### 📖 Definition
`try` contains code that may cause an error. `except` handles that error.

```python
try:
    a = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero")
```

## 3. 📌 else

The `else` block executes when no exception occurs.

```python
try:
    a = 10 / 2
except ZeroDivisionError:
    print("Error")
else:
    print(a)
```

## 4. 📌 finally

The `finally` block executes whether an exception occurs or not.

```python
try:
    print("Program running")
except:
    print("Error occurred")
finally:
    print("Program completed")
```

## 5. 📌 raise Keyword

Used to manually raise an exception.

```python
age = 15

if age < 18:
    raise ValueError("Age must be 18 or above")
```

## 6. 📌 Custom Exception

```python
class InvalidAgeError(Exception):
    pass

age = 15

if age < 18:
    raise InvalidAgeError("Invalid age")
```

### ⭐ Important Points
- `try` = Test risky code.
- `except` = Handle an exception.
- `else` = Runs when there is no exception.
- `finally` = Runs regardless of an exception.
- `raise` = Manually generate an exception.
- Avoid using a bare `except` when a specific exception can be handled.

### 📝 Practice
1. Handle division by zero.
2. Handle invalid integer input.
3. Handle a missing file.
4. Check whether a number is positive.
5. Create a custom exception for insufficient bank balance.

---

# 📅 DAY 6 – NUMPY BASICS

## 1. 📌 NumPy

### 📖 Definition
NumPy (Numerical Python) is a Python library used for fast numerical calculations and working with arrays.

It is widely used in Data Science and Machine Learning.

### Installation
```bash
pip install numpy
```

### Import
```python
import numpy as np
```

## 2. 📌 NumPy Array

### 📖 Definition
An array is a collection of elements, usually of the same data type.

```python
import numpy as np

arr = np.array([10, 20, 30, 40])

print(arr)
```

Output:
```text
[10 20 30 40]
```

## 3. 📌 Array Dimensions

```python
arr = np.array([10, 20, 30])
print(arr.ndim)
```

Output:
```text
1
```

- 1D = One-dimensional array.
- 2D = Rows and columns.
- 3D = Collection of 2D arrays.

## 4. 📌 Shape and Data Type

```python
arr = np.array([[1, 2], [3, 4]])

print(arr.shape)
print(arr.dtype)
```

Output:
```text
(2, 2)
int64
```

The exact integer dtype can vary by system.

## 5. 📌 Indexing and Slicing

```python
arr = np.array([10, 20, 30, 40])

print(arr[0])
print(arr[1:3])
```

Output:
```text
10
[20 30]
```

## 6. 📌 Array Operations

```python
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

print(a + b)
print(a * b)
print(a - b)
```

Output:
```text
[5 7 9]
[4 10 18]
[-3 -3 -3]
```

These operations happen element by element.

## 7. 📌 Mathematical Functions

```python
arr = np.array([10, 20, 30, 40])

print(np.sum(arr))
print(np.mean(arr))
print(np.max(arr))
print(np.min(arr))
print(np.std(arr))
print(np.median(arr))
```

## 8. 📌 Reshape

Changes the dimensions of an array without changing its data.

```python
arr = np.array([1, 2, 3, 4, 5, 6])

new_arr = arr.reshape(2, 3)

print(new_arr)
```

Output:
```text
[[1 2 3]
 [4 5 6]]
```

## 9. 📌 Creating Arrays

```python
np.zeros((2, 3))
np.ones((2, 3))
np.arange(1, 10)
np.linspace(1, 10, 5)
```

- zeros() = Creates an array of zeros.
- ones() = Creates an array of ones.
- arange() = Creates values using a step size.
- linspace() = Creates evenly spaced values.

## 10. 📌 Broadcasting

Broadcasting allows NumPy to perform operations on arrays with compatible shapes.

```python
arr = np.array([1, 2, 3])
print(arr + 10)
```

Output:
```text
[11 12 13]
```

## 11. 📌 Vectorization

Vectorization means performing operations on entire arrays instead of writing explicit Python loops.

```python
arr = np.array([1, 2, 3, 4])
print(arr * 2)
```

## 12. 📌 Random Numbers

```python
np.random.randint(1, 100, size=5)
np.random.rand(3)
```

## 13. 📌 Matrix Operations

```python
a = np.array([[1, 2], [3, 4]])
b = np.array([[5, 6], [7, 8]])

print(a + b)
print(a @ b)
print(a.T)
```

- `+` = Matrix addition.
- `@` = Matrix multiplication.
- `.T` = Transpose.

### ⭐ Important Points
- NumPy is used for numerical computing.
- NumPy arrays are generally faster than Python lists for numerical operations.
- `ndim` = Number of dimensions.
- `shape` = Array dimensions.
- `dtype` = Data type.
- `reshape()` = Changes array shape.
- Broadcasting = Operations between compatible shapes.
- Vectorization = Array-based operations without explicit loops.

### 📝 Practice
1. Create a 1D array with 10 numbers.
2. Create a 2D array with 3 rows and 3 columns.
3. Find sum, mean, maximum and minimum.
4. Multiply two arrays.
5. Reshape a 1D array into a 2D array.
6. Create an array of zeros and ones.
7. Perform matrix multiplication.

---

# 📅 DAY 7 – REVISION AND MINI PROJECT

## 🎯 Mini Project: Student Record Management System

### Project Objective
Build a simple student management system using:
- OOP
- Classes and Objects
- Constructors
- File Handling
- Exception Handling

### Requirements
1. Add student details.
2. Store student name, roll number and marks.
3. Display student details.
4. Save student records in a text file.
5. Read student records from the file.
6. Handle invalid input and missing files.

### Starter Code
```python
class Student:
    def __init__(self, name, roll, marks):
        self.name = name
        self.roll = roll
        self.marks = marks

    def display(self):
        print("Name:", self.name)
        print("Roll:", self.roll)
        print("Marks:", self.marks)


students = []

try:
    n = int(input("Enter number of students: "))

    for i in range(n):
        name = input("Enter name: ")
        roll = input("Enter roll number: ")
        marks = float(input("Enter marks: "))

        s = Student(name, roll, marks)
        students.append(s)

    with open("students.txt", "w") as file:
        for s in students:
            file.write(
                f"{s.name},{s.roll},{s.marks}\n"
            )

    print("Records saved successfully!")

except ValueError:
    print("Please enter valid numerical values.")

for s in students:
    s.display()
```

### Final Assessment
- Explain OOP and its four principles.
- What is the difference between a class and an object?
- What is the purpose of `self`?
- Explain inheritance with an example.
- What is method overriding?
- Explain file opening modes.
- What is exception handling?
- Difference between `except` and `finally`.
- What is NumPy?
- Difference between a Python list and NumPy array.
- Explain array shape and dimensions.
- What is broadcasting?

---

# 🏆 WEEK 3 COMPLETION CHECKLIST

[ ] Understand classes and objects.
[ ] Understand constructors and self.
[ ] Understand inheritance.
[ ] Understand encapsulation.
[ ] Understand polymorphism.
[ ] Understand abstraction.
[ ] Read and write files.
[ ] Handle exceptions.
[ ] Create NumPy arrays.
[ ] Perform NumPy operations.
[ ] Complete the Student Record Management System.

## 🎯 FINAL WEEKLY TARGET

I should be able to write a Python program using OOP, store and retrieve information from files, handle errors and perform basic numerical operations using NumPy.

**Next: WEEK 4 – MATHEMATICS FOR AI (Linear Algebra and Vectors).**
