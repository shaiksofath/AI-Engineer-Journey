
# 🐍 AI ENGINEER ROADMAP – WEEK 3
# OOP + FILE HANDLING + EXCEPTION HANDLING + NUMPY

🎯 WEEK 3 GOAL:
Write Python programs independently using OOP,
File Handling, Exception Handling and NumPy basics.

==================================================
📅 DAY 1 – OBJECT ORIENTED PROGRAMMING (OOP)
==================================================

📌 1. What is OOP?

📖 DEFINITION:
OOP stands for Object Oriented Programming.
It is a programming approach based on classes and objects.
It helps organize code and reuse code.

⭐ IMPORTANT:
- OOP makes code reusable and organized.
- Python supports OOP.
- Java also follows OOP principles.

------------------------------------------

📌 2. Class

📖 DEFINITION:
A class is a blueprint or template used to create objects.

💻 QUICK EXAMPLE:

class Student:
    name = "Sofath"
    age = 20

⭐ IMPORTANT:
- A class is a blueprint.
- It defines attributes and methods.
- Use the class keyword to create a class.

------------------------------------------

📌 3. Object

📖 DEFINITION:
An object is an instance of a class.
It represents a real-world entity.

💻 QUICK EXAMPLE:

class Student:
    name = "Sofath"

s1 = Student()
print(s1.name)

⭐ IMPORTANT:
- An object is created from a class.
- Multiple objects can be created from one class.
- Each object can have its own instance data.

------------------------------------------

📌 4. Attributes and Methods

📖 DEFINITION:
Attributes are variables belonging to a class or object.
Methods are functions defined inside a class.

💻 QUICK EXAMPLE:

class Student:
    name = "Sofath"

    def display(self):
        print("Welcome Sofath")

s1 = Student()
print(s1.name)
s1.display()

⭐ IMPORTANT:
- Attributes store data.
- Methods perform actions.
- Methods are defined using def.

------------------------------------------

📌 5. Instance Attributes vs Class Attributes

📖 DEFINITION:
Class attributes are shared through the class.
Instance attributes belong to individual objects.

💻 QUICK EXAMPLE:

class Student:
    college = "MBU"

    def __init__(self, name):
        self.name = name

s1 = Student("Sofath")
s2 = Student("Rahul")

print(s1.name)
print(s2.name)
print(s1.college)

⭐ IMPORTANT:
- college is a class attribute.
- name is an instance attribute.
- Instance attributes can differ between objects.

💻 DAY 1 PRACTICE:
1. Create a Student class with name and age.
2. Create a Car class with brand and price.
3. Create a Calculator class with add and subtract methods.
4. Create three objects of the same class.

==================================================
📅 DAY 2 – CONSTRUCTOR, SELF AND INHERITANCE
==================================================

📌 1. Constructor (__init__)

📖 DEFINITION:
A constructor-like initializer initializes an object
when it is created. Python uses the __init__() method
for this purpose.

💻 QUICK EXAMPLE:

class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age

s1 = Student("Sofath", 20)

print(s1.name)
print(s1.age)

⭐ IMPORTANT:
- __init__() is automatically called after object creation.
- It initializes object attributes.
- It can accept parameters.
- It is not technically the object-creation method;
  __new__() handles object creation.

------------------------------------------

📌 2. self Keyword

📖 DEFINITION:
self refers to the current object of a class.
It is used to access instance attributes and methods.

💻 QUICK EXAMPLE:

class Student:
    def display(self):
        print("Hello Sofath")

s1 = Student()
s1.display()

⭐ IMPORTANT:
- self refers to the current instance.
- It is the first parameter of ordinary instance methods.
- self is a convention, not a reserved keyword.

------------------------------------------

📌 3. Inheritance

📖 DEFINITION:
Inheritance allows one class to acquire attributes
and methods from another class.

💻 QUICK EXAMPLE:

class Animal:
    def sound(self):
        print("Animal makes sound")

class Dog(Animal):
    pass

d = Dog()
d.sound()

⭐ IMPORTANT:
- Parent class = Base class.
- Child class = Derived class.
- Supports code reusability.
- Python uses parentheses to specify a parent class.

------------------------------------------

📌 4. Types of Inheritance

📖 DEFINITION:
Inheritance has different structures that describe
how parent and child classes are connected.

💻 QUICK EXAMPLES:

# Single Inheritance
class A:
    pass

class B(A):
    pass

# Multiple Inheritance
class A:
    pass

class B:
    pass

class C(A, B):
    pass

# Multilevel Inheritance
class A:
    pass

class B(A):
    pass

class C(B):
    pass

# Hierarchical Inheritance
class A:
    pass

class B(A):
    pass

class C(A):
    pass

⭐ IMPORTANT:
1. Single = One parent, one child.
2. Multiple = One child, multiple parents.
3. Multilevel = Chain of inheritance.
4. Hierarchical = One parent, multiple children.

💻 DAY 2 PRACTICE:
1. Create an Employee class using a constructor.
2. Create a Parent and Child class.
3. Create Vehicle and Car classes.
4. Demonstrate all four types of inheritance.

==================================================
📅 DAY 3 – ENCAPSULATION, POLYMORPHISM
             AND ABSTRACTION
==================================================

📌 1. Encapsulation

📖 DEFINITION:
Encapsulation means combining data and methods inside
a class and controlling access to the data.

💻 QUICK EXAMPLE:

class Bank:
    def __init__(self, balance):
        self.__balance = balance

    def show_balance(self):
        print(self.__balance)

b = Bank(5000)
b.show_balance()

⭐ IMPORTANT:
- Public: name
- Protected convention: _name
- Private/name mangling: __name
- Double underscore uses name mangling.
- It helps control access to data.

------------------------------------------

📌 2. Polymorphism

📖 DEFINITION:
Polymorphism means one interface can have different
behaviours depending on the object.

💻 QUICK EXAMPLE:

class Dog:
    def sound(self):
        print("Bark")

class Cat:
    def sound(self):
        print("Meow")

for animal in [Dog(), Cat()]:
    animal.sound()

⭐ IMPORTANT:
- Poly = Many.
- Morphism = Forms.
- Same method name can produce different behaviours.
- Python supports polymorphism through duck typing.

------------------------------------------

📌 3. Method Overriding

📖 DEFINITION:
When a child class provides its own implementation
of a method already defined in its parent class,
it is called method overriding.

💻 QUICK EXAMPLE:

class Animal:
    def sound(self):
        print("Animal sound")

class Dog(Animal):
    def sound(self):
        print("Dog barks")

d = Dog()
d.sound()

⭐ IMPORTANT:
- Occurs between parent and child classes.
- Child method takes precedence when called on child object.
- Used to customize inherited behaviour.

------------------------------------------

📌 4. Abstraction

📖 DEFINITION:
Abstraction means hiding implementation details
and showing only essential features.

💻 QUICK EXAMPLE:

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

⭐ IMPORTANT:
- Python supports abstraction using the abc module.
- ABC is the Abstract Base Class.
- @abstractmethod defines an abstract method.
- A concrete child class must implement abstract methods.

💻 DAY 3 PRACTICE:
1. Create a Bank Account class.
2. Create Dog and Cat classes with sound methods.
3. Create Shape, Circle and Rectangle classes.
4. Demonstrate method overriding.
5. Create an abstract class with an abstract method.

==================================================
📅 DAY 4 – FILE HANDLING
==================================================

📌 1. What is File Handling?

📖 DEFINITION:
File handling is used to create, read, write,
append and manage information stored in files.

------------------------------------------

📌 2. File Modes

📖 DEFINITION:
File modes specify how a file should be opened.

💻 QUICK EXAMPLE:

file = open("sample.txt", "r")
file.close()

⭐ IMPORTANT:

r = Read
w = Write (overwrites existing content)
a = Append (adds content at the end)
x = Create (fails if file already exists)
r+ = Read and write
w+ = Write and read (overwrites)
a+ = Append and read

------------------------------------------

📌 3. Writing into a File

📖 DEFINITION:
The write() method stores text inside a file.

💻 QUICK EXAMPLE:

with open("sample.txt", "w") as file:
    file.write("Hello Sofath")

⭐ IMPORTANT:
- w mode creates a file if it doesn't exist.
- Existing contents are overwritten.

------------------------------------------

📌 4. Reading a File

📖 DEFINITION:
The read() method reads the contents of a file.

💻 QUICK EXAMPLE:

with open("sample.txt", "r") as file:
    data = file.read()
    print(data)

⭐ IMPORTANT:
- r mode is used for reading.
- File should exist.

------------------------------------------

📌 5. Appending to a File

📖 DEFINITION:
Appending means adding new information without
removing existing content.

💻 QUICK EXAMPLE:

with open("sample.txt", "a") as file:
    file.write("\nWelcome to Week 3")

⭐ IMPORTANT:
- a mode preserves existing contents.
- New data is added at the end.

------------------------------------------

📌 6. File Reading Methods

📖 DEFINITION:
Python provides different methods to read file content.

💻 QUICK EXAMPLE:

with open("sample.txt", "r") as file:
    print(file.read())
    # Reads entire remaining content

with open("sample.txt", "r") as file:
    print(file.readline())
    # Reads one line

with open("sample.txt", "r") as file:
    print(file.readlines())
    # Returns lines as a list

⭐ IMPORTANT:
read() = Entire remaining content.
readline() = One line.
readlines() = List of lines.

------------------------------------------

📌 7. with open()

📖 DEFINITION:
The with statement manages a file automatically
and closes it after the block finishes.

💻 QUICK EXAMPLE:

with open("sample.txt", "r") as file:
    print(file.read())

⭐ IMPORTANT:
- Automatically closes the file.
- Preferred over manually opening and closing files.

------------------------------------------

📌 8. FileNotFoundError

📖 DEFINITION:
This exception occurs when Python cannot find
the requested file.

💻 QUICK EXAMPLE:

try:
    with open("missing.txt", "r") as file:
        print(file.read())

except FileNotFoundError:
    print("File not found")

⭐ IMPORTANT:
- Commonly occurs when reading a missing file.
- Handle it using try and except.

💻 DAY 4 PRACTICE:
1. Create a text file.
2. Store your name and college details.
3. Read and display file contents.
4. Append new information.
5. Count the number of lines.
6. Handle FileNotFoundError.

==================================================
📅 DAY 5 – EXCEPTION HANDLING
==================================================

📌 1. Exception Handling

📖 DEFINITION:
Exception handling is a mechanism used to handle
runtime errors without unexpectedly terminating
the program.

------------------------------------------

📌 2. try and except

📖 DEFINITION:
try contains risky code.
except handles exceptions raised in the try block.

💻 QUICK EXAMPLE:

try:
    a = int(input("Enter number: "))
    b = int(input("Enter divisor: "))
    print(a / b)

except ZeroDivisionError:
    print("Cannot divide by zero")

except ValueError:
    print("Enter valid numbers")

⭐ IMPORTANT:
- Put risky code inside try.
- Handle expected errors using except.
- Multiple except blocks are allowed.

------------------------------------------

📌 3. else

📖 DEFINITION:
else executes when no exception occurs in try.

💻 QUICK EXAMPLE:

try:
    num = int(input("Enter number: "))

except ValueError:
    print("Invalid input")

else:
    print("Valid number:", num)

⭐ IMPORTANT:
else executes only if try completes without an exception.

------------------------------------------

📌 4. finally

📖 DEFINITION:
finally executes whether an exception occurs or not.

💻 QUICK EXAMPLE:

try:
    print(10 / 2)

except ZeroDivisionError:
    print("Error")

finally:
    print("Program completed")

⭐ IMPORTANT:
- Used for cleanup operations.
- Executes whether an exception occurs or not.

------------------------------------------

📌 5. raise

📖 DEFINITION:
raise is used to manually raise an exception.

💻 QUICK EXAMPLE:

age = 15

if age < 18:
    raise ValueError("Age must be 18 or above")

⭐ IMPORTANT:
- Used for custom validation.
- Can raise built-in or custom exceptions.

------------------------------------------

📌 6. Common Python Exceptions

1. ZeroDivisionError
   Division by zero.

2. ValueError
   Correct type but invalid value.

3. TypeError
   Operation on incompatible types.

4. IndexError
   Invalid list or sequence index.

5. KeyError
   Missing dictionary key.

6. FileNotFoundError
   Requested file does not exist.

7. NameError
   Variable name is not defined.

------------------------------------------

📌 7. Custom Exceptions

📖 DEFINITION:
A custom exception is an exception created by
the programmer for a specific situation.

💻 QUICK EXAMPLE:

class AgeError(Exception):
    pass

age = 15

if age < 18:
    raise AgeError("Age must be 18 or above")

⭐ IMPORTANT:
- Custom exceptions inherit from Exception.
- Useful for application-specific errors.

💻 DAY 5 PRACTICE:
1. Handle division by zero.
2. Handle invalid user input.
3. Create an age validation program.
4. Build a calculator with exception handling.
5. Handle FileNotFoundError.
6. Create your own custom exception.

==================================================
📅 DAY 6 – NUMPY FUNDAMENTALS
==================================================

📌 1. What is NumPy?

📖 DEFINITION:
NumPy stands for Numerical Python.
It is a Python library used for numerical computing.
It provides efficient multidimensional arrays.

⭐ IMPORTANT:
- Used in Data Science and Machine Learning.
- Supports mathematical operations.
- Provides efficient array operations.

------------------------------------------

📌 2. Installing and Importing NumPy

💻 QUICK EXAMPLE:

# Install using terminal:
# pip install numpy

import numpy as np

⭐ IMPORTANT:
np is the common alias for NumPy.

------------------------------------------

📌 3. Creating an Array

📖 DEFINITION:
An array is a collection of elements of the same
data type, organized in one or more dimensions.

💻 QUICK EXAMPLE:

import numpy as np

arr = np.array([10, 20, 30, 40])
print(arr)

⭐ IMPORTANT:
np.array() creates a NumPy array.

------------------------------------------

📌 4. Array Dimensions

📖 DEFINITION:
Dimensions represent the number of axes in an array.

💻 QUICK EXAMPLE:

a = np.array([1, 2, 3])
print(a.ndim)

b = np.array([[1, 2], [3, 4]])
print(b.ndim)

⭐ IMPORTANT:
1D = One-dimensional array.
2D = Two-dimensional array.
3D = Three-dimensional array.
ndim returns the number of dimensions.

------------------------------------------

📌 5. Array Shape

📖 DEFINITION:
Shape represents the number of elements along
each dimension of an array.

💻 QUICK EXAMPLE:

arr = np.array([[1, 2, 3], [4, 5, 6]])

print(arr.shape)

OUTPUT:
(2, 3)

⭐ IMPORTANT:
(2, 3) means 2 rows and 3 columns.

------------------------------------------

📌 6. Data Type

📖 DEFINITION:
dtype tells us the data type of array elements.

💻 QUICK EXAMPLE:

arr = np.array([10, 20, 30])
print(arr.dtype)

⭐ IMPORTANT:
Common types include int64, float64 and bool.
Actual dtype depends on the data and system.

------------------------------------------

📌 7. Array Indexing

📖 DEFINITION:
Indexing is used to access individual elements
inside an array.

💻 QUICK EXAMPLE:

arr = np.array([10, 20, 30, 40])

print(arr[0])
print(arr[2])

OUTPUT:
10
30

⭐ IMPORTANT:
- Index starts from 0.
- Negative indexing accesses elements from the end.

------------------------------------------

📌 8. Array Slicing

📖 DEFINITION:
Slicing is used to access a portion of an array.

💻 QUICK EXAMPLE:

arr = np.array([10, 20, 30, 40, 50])

print(arr[1:4])

OUTPUT:
[20 30 40]

⭐ IMPORTANT:
Syntax: array[start:stop:step]
Stop index is excluded.

------------------------------------------

📌 9. Mathematical Operations

📖 DEFINITION:
NumPy supports element-wise mathematical operations
between compatible arrays.

💻 QUICK EXAMPLE:

a = np.array([10, 20, 30])
b = np.array([1, 2, 3])

print(a + b)
print(a - b)
print(a * b)
print(a / b)

OUTPUT:
[11 22 33]
[9 18 27]
[10 40 90]
[10. 10. 10.]

⭐ IMPORTANT:
- Operations happen element by element.
- Compatible shapes are required.

------------------------------------------

📌 10. Statistical Functions

📖 DEFINITION:
NumPy provides functions to calculate statistical
values from arrays.

💻 QUICK EXAMPLE:

arr = np.array([10, 20, 30, 40, 50])

print(np.sum(arr))
print(np.mean(arr))
print(np.max(arr))
print(np.min(arr))
print(np.std(arr))
print(np.median(arr))

⭐ IMPORTANT:
sum = Total.
mean = Average.
max = Largest value.
min = Smallest value.
std = Standard deviation.
median = Middle value after sorting.

------------------------------------------

📌 11. Reshaping Arrays

📖 DEFINITION:
Reshaping changes the dimensions of an array
without changing its elements.

💻 QUICK EXAMPLE:

arr = np.array([1, 2, 3, 4, 5, 6])

new_arr = arr.reshape(2, 3)

print(new_arr)

OUTPUT:
[[1 2 3]
 [4 5 6]]

⭐ IMPORTANT:
- Total number of elements must remain the same.
- 6 elements can become (2, 3) or (3, 2).

------------------------------------------

📌 12. Special Arrays

📖 DEFINITION:
NumPy provides functions to create arrays
with predefined values or sequences.

💻 QUICK EXAMPLE:

print(np.zeros(5))
print(np.ones(5))
print(np.arange(1, 10))
print(np.linspace(1, 10, 5))

⭐ IMPORTANT:
zeros() = Array filled with zeros.
ones() = Array filled with ones.
arange() = Values at a specified step interval.
linspace() = Specified number of equally spaced values.

------------------------------------------

📌 13. Broadcasting

📖 DEFINITION:
Broadcasting allows NumPy to perform operations
between arrays with compatible shapes.

💻 QUICK EXAMPLE:

arr = np.array([10, 20, 30])

print(arr + 5)

OUTPUT:
[15 25 35]

⭐ IMPORTANT:
- A scalar can operate on every array element.
- NumPy checks shape compatibility.
- Incompatible shapes produce an error.

------------------------------------------

📌 14. Vectorization

📖 DEFINITION:
Vectorization means performing operations on
entire arrays without writing explicit Python loops.

💻 QUICK EXAMPLE:

arr = np.array([1, 2, 3, 4])

print(arr * 2)

OUTPUT:
[2 4 6 8]

⭐ IMPORTANT:
- Makes numerical code concise.
- Often faster than ordinary Python loops.
- Widely used in Machine Learning.

------------------------------------------

📌 15. Random Number Generation

📖 DEFINITION:
NumPy random functions generate random values
for simulations and numerical experiments.

💻 QUICK EXAMPLE:

print(np.random.randint(1, 10, size=5))
print(np.random.rand(3))

⭐ IMPORTANT:
- randint() generates random integers.
- rand() generates random values between 0 and 1.
- Set a random seed for reproducibility.

------------------------------------------

📌 16. Copy vs View

📖 DEFINITION:
A copy creates independent array data.
A view shares the original array's underlying data.

💻 QUICK EXAMPLE:

arr = np.array([10, 20, 30])

copy_arr = arr.copy()
view_arr = arr.view()

⭐ IMPORTANT:
- Changing a copy does not change the original.
- Changing a view can affect the original.
- Useful when managing array memory.

------------------------------------------

📌 17. Basic Matrix Operations

📖 DEFINITION:
NumPy supports mathematical operations on matrices,
including matrix multiplication and transpose.

💻 QUICK EXAMPLE:

a = np.array([[1, 2], [3, 4]])
b = np.array([[5, 6], [7, 8]])

print(a.T)
print(a @ b)

⭐ IMPORTANT:
- .T gives transpose.
- @ performs matrix multiplication.
- Matrix dimensions must be compatible.

💻 DAY 6 PRACTICE:
1. Create a 1D array.
2. Create a 2D array.
3. Find mean, maximum and minimum.
4. Add and multiply two arrays.
5. Perform slicing.
6. Reshape an array.
7. Use zeros() and ones().
8. Demonstrate broadcasting.
9. Generate random numbers.
10. Perform matrix multiplication.

==================================================
📅 DAY 7 – REVISION + WEEKLY ASSESSMENT
==================================================

🧠 REVISE:

☐ Class and Object
☐ Attributes and Methods
☐ Class vs Instance Attributes
☐ Constructor
☐ self keyword
☐ Inheritance and its types
☐ Encapsulation
☐ Polymorphism
☐ Method Overriding
☐ Abstraction
☐ File Handling
☐ File Modes
☐ File Reading Methods
☐ Exception Handling
☐ try, except, else, finally
☐ raise
☐ Custom Exceptions
☐ NumPy Arrays
☐ Dimensions and Shape
☐ Indexing and Slicing
☐ Mathematical Operations
☐ Statistical Functions
☐ Reshaping
☐ Broadcasting
☐ Vectorization
☐ Random Arrays
☐ Copy vs View
☐ Matrix Operations

==================================================
🏆 WEEK 3 MINI PROJECT
==================================================

📌 PROJECT: STUDENT RECORD MANAGEMENT SYSTEM

🎯 OBJECTIVE:
Build a Python application to manage student records.

FEATURES:

1. Add student details.
2. Display all students.
3. Search for a student.
4. Store student records in a file.
5. Handle invalid inputs using exceptions.
6. Use classes and objects.
7. Allow multiple student records.

🛠️ TECHNOLOGIES:
Python
OOP
File Handling
Exception Handling

⭐ EXPECTED LEARNING:
- Build a complete small application.
- Organize code using classes.
- Store and retrieve data.
- Handle runtime errors.

==================================================
🎯 WEEK 3 FINAL OUTCOME
==================================================

After completing Week 3, you should be able to:

✅ Write Python programs independently.
✅ Understand all four major OOP principles.
✅ Use classes, objects and inheritance.
✅ Read and write files.
✅ Handle exceptions.
✅ Create and manipulate NumPy arrays.
✅ Perform basic numerical operations.
✅ Build a Student Record Management System.

==================================================
🚀 NEXT WEEK – PHASE 2
==================================================

WEEK 4: MATHEMATICS FOR AI

Topics:
1. Linear Algebra
2. Scalars and Vectors
3. Vector Operations
4. Matrices
5. Matrix Operations

⚠️ IMPORTANT RULE:
Do not jump to Week 4 until Week 3 is completed.

🔥 JAVA + DSA: Continue 60 minutes every day.

END OF WEEK 3 NOTES.
