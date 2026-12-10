# Python 1 --- Day 1: Python Fundamentals

**Week 1 · Day 1**\
**Topics:** Python syntax, data types, collections, and functions.

> **Goal:** Become comfortable writing Python programs independently,
> manipulating data, creating reusable functions, and understanding how
> Python handles different types of data.

## Day 1 syllabus

1.  Python syntax and programming fundamentals
2.  Python data types
3.  Python collections and data structures
4.  Python functions
5.  Practical Student Management System
6.  Mastery checklist
7.  Coding assignment
8.  Free learning resources
9.  Self-assessment quiz

------------------------------------------------------------------------

# 1. Python Syntax

Syntax means the rules we follow when writing Python code. Python is
designed to be readable. Unlike C and Java, Python doesn't require
semicolons at the end of every statement or braces around code blocks.

## 1.1 Your first Python program

``` python
print("Hello, World!")
print("Welcome to Python Programming")
```

Output:

``` text
Hello, World!
Welcome to Python Programming
```

`print()` is a built-in Python function used to display information. You
can print text, numbers, variables, expressions, and multiple values.

``` python
name = "Sai"
age = 21

print(name)
print(age)
print("My name is", name, "and I am", age)
print(f"My name is {name} and I am {age} years old.")
```

The final line uses an **f-string**, which is useful for formatting
dynamic messages.

## 1.2 Variables

A variable is a name that refers to a value.

``` python
name = "Sai"
age = 21
cgpa = 8.8
is_student = True
```

Python automatically determines the type. Unlike Java, you don't need to
declare it explicitly.

Java:

``` java
int age = 21;
String name = "Sai";
```

Python:

``` python
age = 21
name = "Sai"
```

### Variable naming rules

Valid:

``` python
student_name = "Sai"
age = 21
total_marks = 450
_private = 10
```

Invalid examples:

``` python
# 1name = "Sai"       # Cannot start with a number
# student-name = 10  # Hyphen is not allowed
# class = "CSE"      # Reserved keyword
```

Python is case-sensitive:

``` python
name = "Sai"
Name = "Ganesh"

print(name)  # Sai
print(Name)  # Ganesh
```

**Best practice:** Use `snake_case` for variable and function names.

## 1.3 Comments and docstrings

Comments explain code and are ignored by Python during execution.

``` python
# This is a comment
name = "Sai"

age = 21  # Student age
```

Docstrings document functions, classes and modules:

``` python
def greet():
    """This function displays a greeting."""
    print("Hello!")
```

## 1.4 Indentation

Python uses indentation to identify code blocks.

``` python
age = 21

if age >= 18:
    print("You are eligible")
    print("You are an adult")

print("Program completed")
```

Python conventionally uses four spaces per indentation level. Incorrect
indentation can cause an `IndentationError`. Java uses braces; Python
uses indentation.

## 1.5 Taking user input

Python uses `input()` to receive information from the user.

``` python
name = input("Enter your name: ")
print("Welcome", name)
```

**Important:** `input()` always returns a string.

``` python
age = input("Enter your age: ")
print(type(age))
```

Convert it when you need a number:

``` python
age = int(input("Enter your age: "))
price = float(input("Enter price: "))
```

## 1.6 Operators

Operators perform operations on values.

### Arithmetic operators

  Operator   Meaning          Example
  ---------- ---------------- ----------------
  `+`        Addition         `10 + 5 = 15`
  `-`        Subtraction      `10 - 5 = 5`
  `*`        Multiplication   `10 * 5 = 50`
  `/`        Division         `10 / 5 = 2.0`
  `//`       Floor division   `10 // 3 = 3`
  `%`        Modulus          `10 % 3 = 1`
  `**`       Exponentiation   `2 ** 3 = 8`

``` python
a = 10
b = 3

print(a + b)
print(a / b)
print(a // b)
print(a % b)
print(a ** b)
```

`/` performs normal division, `//` performs floor division, and `%`
returns the remainder.

### Comparison operators

  Operator   Meaning
  ---------- -----------------------
  `==`       Equal
  `!=`       Not equal
  `>`        Greater than
  `<`        Less than
  `>=`       Greater than or equal
  `<=`       Less than or equal

``` python
a = 10
b = 20

print(a == b)  # False
print(a != b)  # True
print(a < b)   # True
```

Don't confuse `=` (assignment) and `==` (comparison).

### Logical operators

  Operator   Meaning
  ---------- -------------------------------------
  `and`      Both conditions must be true
  `or`       At least one condition must be true
  `not`      Reverses the Boolean result

``` python
age = 21
has_id = True

print(age >= 18 and has_id)
print(age < 18 or has_id)
print(not has_id)
```

### Assignment operators

``` python
x = 10
x += 5   # x = x + 5
x -= 2   # x = x - 2
x *= 3   # x = x * 3
x /= 2   # x = x / 2
```

### Membership operators

Check whether an element exists in a collection.

``` python
skills = ["Python", "Java", "SQL"]

print("Python" in skills)       # True
print("C++" not in skills)      # True
```

### Identity operators

`is` and `is not` check whether two references point to the same object.

``` python
a = [1, 2, 3]
b = a
c = [1, 2, 3]

print(a == c)  # True: equal values
print(a is b)  # True: same object
print(a is c)  # False: different objects
```

## 1.7 Conditional statements

Conditions allow programs to make decisions.

### `if`

``` python
age = 21

if age >= 18:
    print("Eligible to vote")
```

### `if-else`

``` python
age = 16

if age >= 18:
    print("Adult")
else:
    print("Minor")
```

### `if-elif-else`

``` python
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

### Nested `if`

``` python
age = 21
has_id = True

if age >= 18:
    if has_id:
        print("Entry allowed")
    else:
        print("ID required")
else:
    print("Entry denied")
```

## 1.8 Loops

Loops execute code repeatedly.

### `for` loop

``` python
for i in range(5):
    print(i)
```

Output: `0 1 2 3 4`

`range()` supports `range(start, stop, step)`:

``` python
for i in range(2, 11, 2):
    print(i)  # 2, 4, 6, 8, 10
```

### `while` loop

``` python
count = 1

while count <= 5:
    print(count)
    count += 1
```

### `break`, `continue` and `pass`

`break` stops a loop:

``` python
for i in range(10):
    if i == 5:
        break
    print(i)
```

`continue` skips the current iteration:

``` python
for i in range(5):
    if i == 2:
        continue
    print(i)
```

`pass` does nothing and acts as a placeholder:

``` python
if True:
    pass
```

------------------------------------------------------------------------

# 2. Python Data Types

A data type tells Python what kind of value a variable contains.

## 2.1 Numeric types

### Integer --- `int`

Whole numbers:

``` python
age = 21
temperature = -5
count = 100
```

### Float --- `float`

Decimal numbers:

``` python
price = 99.99
cgpa = 8.8
percentage = 85.5
```

### Complex --- `complex`

Numbers with real and imaginary parts:

``` python
z = 3 + 4j

print(z.real)  # 3.0
print(z.imag)  # 4.0
```

## 2.2 String --- `str`

Strings represent text.

``` python
name = "Sai"
course = 'Computer Science'
message = """Welcome
to Python
Programming"""
```

Strings are **immutable**: individual characters cannot be changed in
place.

### String indexing

``` python
name = "Python"

print(name[0])   # P
print(name[1])   # y
print(name[-1])  # n
```

Indexing starts at zero. Negative indexes start from the end.

### String slicing

Syntax: `string[start:stop:step]`

``` python
text = "Programming"

print(text[0:4])   # Prog
print(text[4:])    # ramming
print(text[:5])    # Progr
print(text[::2])   # Pormig
print(text[::-1])  # gnimmargorP
```

The stop index is excluded.

### Important string methods

``` python
name = "  python programming  "

print(name.upper())
print(name.lower())
print(name.title())
print(name.strip())
print(name.replace("python", "AI"))
print(name.split())
```

Other useful methods:

``` python
text = "Python Programming"

print(text.startswith("Python"))
print(text.endswith("Programming"))
print(text.find("Program"))
print(text.count("m"))
print(text.isalpha())
```

### String formatting

``` python
name = "Sai"
age = 21

print(f"{name} is {age} years old.")
print("{} is {} years old.".format(name, age))
```

Prefer f-strings in modern Python code.

## 2.3 Boolean --- `bool`

Boolean values are either `True` or `False`.

``` python
is_active = True
is_completed = False

age = 21
is_adult = age >= 18

print(is_adult)  # True
```

Some values are false in conditional contexts:

-   `False`
-   `None`
-   `0`
-   `0.0`
-   `""`
-   `[]`
-   `{}`
-   `set()`

Most other values are truthy.

## 2.4 None --- `NoneType`

`None` represents the absence of a value.

``` python
result = None

print(result)
print(type(result))
```

It is commonly used when a value is missing or not yet available.

## 2.5 Type conversion

Type conversion changes one data type into another.

``` python
age = "21"
age = int(age)

print(age)
print(type(age))
```

  Function    Conversion
  ----------- ------------------------------------------------------
  `int()`     Convert to integer
  `float()`   Convert to float
  `str()`     Convert to string
  `bool()`    Convert to Boolean
  `list()`    Convert to list
  `tuple()`   Convert to tuple
  `set()`     Convert to set
  `dict()`    Construct a dictionary from suitable key-value pairs

``` python
number = 100

text = str(number)
decimal = float(number)

print(type(text))
print(type(decimal))
```

Not every conversion is possible: `int("hello")` raises `ValueError`.

## 2.6 Mutable vs immutable types

**Mutable:** An object can be modified after creation.

Examples: list, dictionary, set.

**Immutable:** An object cannot be modified after creation.

Examples: integer, float, Boolean, string, tuple, frozenset.

Mutable list example:

``` python
numbers = [10, 20, 30]
numbers.append(40)
print(numbers)
```

Immutable string example:

``` python
name = "Python"
name = name + " Programming"
print(name)
```

Python creates a new string rather than modifying the original string
object.

This matters when understanding function arguments, shared references,
and bugs caused by modifying lists.

------------------------------------------------------------------------

# 3. Python Collections

Collections allow you to store multiple values in a single variable.

  ----------------------------------------------------------------------------
  Collection     Ordered?       Mutable?       Duplicates?    Example
  -------------- -------------- -------------- -------------- ----------------
  List           Yes            Yes            Allowed        `[10, 20, 30]`

  Tuple          Yes            No             Allowed        `(10, 20, 30)`

  Set            No positional  Yes            Not allowed    `{10, 20, 30}`
                 order                                        

  Dictionary     Insertion      Yes            Keys must be   `{"age": 21}`
                 order                         unique         
                 preserved                                    
  ----------------------------------------------------------------------------

## 3.1 List

A list stores elements in an ordered and changeable collection.

``` python
skills = ["Python", "Java", "SQL", "React"]

print(skills)
print(skills[0])
print(skills[-1])
```

Lists can store different data types:

``` python
data = ["Sai", 21, 8.8, True]
```

### Important list methods

``` python
numbers = [10, 20, 30]

numbers.append(40)       # Add one element
numbers.insert(1, 15)    # Insert at index 1
numbers.extend([50, 60]) # Add multiple elements

numbers.remove(20)       # Remove first matching value
numbers.pop()            # Remove and return last element
numbers.pop(0)           # Remove element at index 0

numbers.sort()           # Sort in place
numbers.reverse()        # Reverse in place

print(numbers)
```

Other operations:

``` python
numbers = [10, 20, 30, 40]

print(len(numbers))
print(max(numbers))
print(min(numbers))
print(sum(numbers))
print(20 in numbers)
```

### List slicing

``` python
numbers = [10, 20, 30, 40, 50]

print(numbers[1:4])
print(numbers[:3])
print(numbers[::2])
print(numbers[::-1])
```

### Nested lists

``` python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

print(matrix[0][0])  # 1
print(matrix[1][2])  # 6
```

### List copying

``` python
a = [1, 2, 3]
b = a

b.append(4)
print(a)  # [1, 2, 3, 4]
```

Both variables refer to the same list.

To make a shallow copy:

``` python
a = [1, 2, 3]
b = a.copy()

b.append(4)

print(a)  # [1, 2, 3]
print(b)  # [1, 2, 3, 4]
```

For nested mutable objects, `copy.deepcopy()` may be needed.

## 3.2 Tuple

A tuple is an ordered, immutable collection.

``` python
coordinates = (10, 20)

print(coordinates[0])
print(coordinates[1])
```

You cannot modify its elements:

``` python
coordinates = (10, 20)
# coordinates[0] = 100  # TypeError
```

### Tuple methods

``` python
numbers = (10, 20, 30, 20)

print(numbers.count(20))
print(numbers.index(30))
```

### Tuple unpacking

``` python
student = ("Sai", 21, "CSE")

name, age, branch = student

print(name)
print(age)
print(branch)
```

A single-element tuple requires a trailing comma: `a = (10,)`. Without
the comma, `(10)` is an integer expression in parentheses.

**When to use tuples:** fixed coordinates, fixed configuration values,
returning multiple values from a function, and data that should not be
modified.

## 3.3 Set

A set stores unique elements.

``` python
numbers = {10, 20, 30, 10, 20}
print(numbers)
```

The result contains only unique values. Sets do not support indexing.

### Set methods

``` python
skills = {"Python", "Java"}

skills.add("SQL")
skills.update(["React", "FastAPI"])

skills.remove("Java")
skills.discard("C++")

print(skills)
```

-   `remove()` raises `KeyError` if an element doesn't exist.
-   `discard()` doesn't raise an error if it doesn't exist.

### Set operations

``` python
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}
```

  Operation                      Result
  ------------------------------ ----------------------
  Union `A \| B`                 `{1, 2, 3, 4, 5, 6}`
  Intersection `A & B`           `{3, 4}`
  Difference `A - B`             `{1, 2}`
  Symmetric difference `A ^ B`   `{1, 2, 5, 6}`

These operations are useful for finding common items, removing
duplicates and comparing datasets.

## 3.4 Dictionary

A dictionary stores information as key-value pairs. It is one of the
most important Python structures for backend development.

``` python
student = {
    "name": "Sai",
    "age": 21,
    "branch": "CSE",
    "cgpa": 8.8
}
```

Access values:

``` python
print(student["name"])
print(student["cgpa"])
```

Use `get()` for a safe lookup:

``` python
print(student.get("name"))
print(student.get("city", "Not provided"))
```

### Add and update values

``` python
student["city"] = "Vijayawada"
student["cgpa"] = 9.0

print(student)
```

### Remove values

``` python
student.pop("age")
del student["branch"]

print(student)
```

### Important dictionary methods

``` python
student = {
    "name": "Sai",
    "age": 21,
    "cgpa": 8.8
}

print(student.keys())
print(student.values())
print(student.items())
```

### Iterating through a dictionary

``` python
for key, value in student.items():
    print(key, value)
```

### Nested dictionaries

``` python
students = {
    "student1": {
        "name": "Sai",
        "cgpa": 8.8
    },
    "student2": {
        "name": "Rahul",
        "cgpa": 9.1
    }
}

print(students["student1"]["name"])
```

**Real-world use:** APIs frequently exchange JSON data that maps
naturally to Python dictionaries and lists.

## 3.5 Choosing the right collection

  Requirement                           Collection
  ------------------------------------- ------------
  Store an ordered, editable sequence   List
  Store a fixed, immutable sequence     Tuple
  Store unique values                   Set
  Store records as key-value pairs      Dictionary

## 3.6 Comprehensions

Comprehensions are concise ways to create collections.

### List comprehension

Normal approach:

``` python
squares = []

for i in range(1, 6):
    squares.append(i * i)

print(squares)
```

List comprehension:

``` python
squares = [i * i for i in range(1, 6)]
print(squares)
```

Output: `[1, 4, 9, 16, 25]`

With a condition:

``` python
even_numbers = [
    i for i in range(1, 11)
    if i % 2 == 0
]

print(even_numbers)
```

Nested list comprehension:

``` python
matrix = [[i * j for j in range(1, 4)] for i in range(1, 4)]
print(matrix)
```

### Other comprehensions

``` python
# Set comprehension
squares = {x * x for x in range(5)}

# Dictionary comprehension
square_map = {x: x * x for x in range(5)}

# Generator expression
square_gen = (x * x for x in range(5))
```

A generator expression produces values lazily instead of creating the
entire collection immediately.

------------------------------------------------------------------------

# 4. Python Functions

A function is a reusable block of code designed to perform a specific
task.

Functions help you avoid repeated code, organize applications, test
individual parts, build modular backend systems, and reuse logic across
projects.

## 4.1 Creating a function

Syntax:

``` python
def function_name():
    # Function body
    pass
```

Example:

``` python
def greet():
    print("Hello, welcome to Python!")

greet()
```

-   `def` defines the function.
-   `greet` is its name.
-   `()` holds parameters.
-   The indented block is its body.
-   `greet()` calls the function.

## 4.2 Functions with parameters

``` python
def greet(name):
    print(f"Hello, {name}!")

greet("Sai")
greet("Rahul")
```

Here, `name` is a parameter and `"Sai"` is an argument.

## 4.3 Return statement

`return` sends a result back to the caller.

``` python
def add(a, b):
    return a + b

result = add(10, 20)
print(result)
```

Output: `30`

Difference between `print()` and `return`:

``` python
def first():
    print(10)

def second():
    return 10

x = first()
y = second()

print(x)  # None
print(y)  # 10
```

-   `print()` displays something.
-   `return` gives a result back to the calling code.
-   A function without an explicit return statement returns `None`.

## 4.4 Positional arguments

Arguments are assigned according to their position.

``` python
def student(name, age):
    print(name)
    print(age)

student("Sai", 21)
```

## 4.5 Keyword arguments

You can specify parameter names when calling a function.

``` python
def student(name, age):
    print(name, age)

student(age=21, name="Sai")
```

The order doesn't matter when you use keyword arguments, provided you
follow Python's argument-order rules.

## 4.6 Default arguments

You can provide default values for parameters.

``` python
def greet(name="Student"):
    print(f"Hello, {name}")

greet()
greet("Sai")
```

Output:

``` text
Hello, Student
Hello, Sai
```

**Important:** Avoid using mutable objects such as lists and
dictionaries as default arguments.

Problematic:

``` python
def add_item(item, items=[]):
    items.append(item)
    return items
```

The same default list is reused across calls.

Better:

``` python
def add_item(item, items=None):
    if items is None:
        items = []

    items.append(item)
    return items
```

## 4.7 `*args`

`*args` allows a function to accept any number of positional arguments.

``` python
def calculate_sum(*numbers):
    return sum(numbers)

print(calculate_sum(10, 20))
print(calculate_sum(10, 20, 30))
print(calculate_sum(1, 2, 3, 4, 5))
```

Inside the function, `numbers` is a tuple.

## 4.8 `**kwargs`

`**kwargs` allows a function to accept any number of keyword arguments.

``` python
def display_student(**details):
    for key, value in details.items():
        print(key, value)

display_student(
    name="Sai",
    age=21,
    branch="CSE",
    cgpa=8.8
)
```

Inside the function, `details` is a dictionary.

### Difference between `*args` and `**kwargs`

  Feature         `*args`                `**kwargs`
  --------------- ---------------------- --------------------
  Accepts         Positional arguments   Keyword arguments
  Internal type   Tuple                  Dictionary
  Example         `func(1, 2, 3)`        `func(name="Sai")`

## 4.9 Lambda functions

A lambda is a small anonymous function.

Normal function:

``` python
def square(x):
    return x * x
```

Lambda equivalent:

``` python
square = lambda x: x * x
print(square(5))
```

Multiple arguments:

``` python
add = lambda a, b: a + b
print(add(10, 20))
```

Lambda functions are useful for short operations, especially with
`sorted()`, `map()` and `filter()`.

Example:

``` python
students = [
    {"name": "Sai", "marks": 85},
    {"name": "Rahul", "marks": 95},
    {"name": "Anu", "marks": 75}
]

students.sort(key=lambda student: student["marks"])
print(students)
```

## 4.10 `map()`, `filter()` and `reduce()`

These are functional programming tools.

### `map()`

Applies a function to every item:

``` python
numbers = [1, 2, 3, 4]
result = list(map(lambda x: x * 2, numbers))
print(result)
```

Output: `[2, 4, 6, 8]`

### `filter()`

Selects items that satisfy a condition:

``` python
numbers = [1, 2, 3, 4, 5, 6]
result = list(filter(lambda x: x % 2 == 0, numbers))
print(result)
```

Output: `[2, 4, 6]`

### `reduce()`

Combines items into one result:

``` python
from functools import reduce

numbers = [1, 2, 3, 4]
result = reduce(lambda a, b: a + b, numbers)
print(result)
```

Output: `10`

A normal loop or list comprehension is often more readable; use these
tools when they make the intention clearer.

## 4.11 Variable scope

Scope determines where a variable can be accessed.

### Local variable

Created inside a function:

``` python
def greet():
    message = "Hello"
    print(message)

greet()
```

`message` is local to the function.

### Global variable

Created outside a function:

``` python
name = "Sai"

def greet():
    print(name)

greet()
```

### `global` keyword

Used when you want to reassign a global variable inside a function:

``` python
count = 0

def increment():
    global count
    count += 1

increment()
print(count)
```

### `nonlocal` keyword

Used in nested functions to modify a variable in the nearest enclosing
function scope:

``` python
def outer():
    count = 0

    def inner():
        nonlocal count
        count += 1

    inner()
    print(count)

outer()
```

Learn the **LEGB rule**:

-   Local
-   Enclosing
-   Global
-   Built-in

Python searches for a variable in this order.

## 4.12 Recursion

Recursion occurs when a function calls itself.

Factorial: `5! = 5 × 4 × 3 × 2 × 1 = 120`

``` python
def factorial(n):
    if n == 0 or n == 1:
        return 1

    return n * factorial(n - 1)

print(factorial(5))
```

A recursive function needs a base case to stop recursion.

------------------------------------------------------------------------

# 5. Practical Program: Student Management System

Combine variables, conditions, collections, loops and functions into a
small Student Management System.

``` python
students = []


def add_student(name, marks):
    student = {
        "name": name,
        "marks": marks
    }

    students.append(student)
    print("Student added successfully!")


def calculate_average(marks):
    if not marks:
        return 0

    return sum(marks) / len(marks)


def display_students():
    for student in students:
        average = calculate_average(student["marks"])

        print(f"Name: {student['name']}")
        print(f"Marks: {student['marks']}")
        print(f"Average: {average:.2f}")
        print("-" * 30)


add_student("Sai", [85, 90, 88])
add_student("Rahul", [75, 80, 85])

display_students()
```

This application uses lists, dictionaries, functions, parameters, return
values, loops, conditional statements and string formatting. These are
foundational concepts for FastAPI and AI application development.

------------------------------------------------------------------------

# 6. Day 1 Mastery Checklist

-   [ ] Understand Python variables, naming rules and indentation.
-   [ ] Use `print()`, `input()` and comments.
-   [ ] Understand arithmetic, comparison, logical and membership
    operators.
-   [ ] Write `if`, `elif` and `else` statements.
-   [ ] Use `for` loops, `while` loops, `break`, `continue` and `pass`.
-   [ ] Understand `int`, `float`, `str`, `bool`, `None` and type
    conversion.
-   [ ] Perform string indexing, slicing and formatting.
-   [ ] Use list operations, nested lists and list copying.
-   [ ] Understand tuples, unpacking and immutability.
-   [ ] Perform set operations and remove duplicates.
-   [ ] Create, update and iterate through dictionaries.
-   [ ] Write list, set and dictionary comprehensions.
-   [ ] Create functions with parameters and return values.
-   [ ] Understand positional, keyword and default arguments.
-   [ ] Use `*args`, `**kwargs` and lambda functions.
-   [ ] Understand `map()`, `filter()`, `reduce()` and recursion.
-   [ ] Understand local, global and nonlocal scope.

------------------------------------------------------------------------

# 7. Day 1 Coding Assignment

Don't just read the explanation. Write these programs yourself.

## Level 1 --- Fundamentals

1.  Write a program to swap two variables.
2.  Check whether a number is even or odd.
3.  Find the largest of three numbers.
4.  Print the multiplication table of a given number.
5.  Reverse a string without using a built-in reverse method.

## Level 2 --- Collections

6.  Find the second-largest element in a list.
7.  Remove duplicates from a list while preserving order.
8.  Count the frequency of each character in a string using a
    dictionary.
9.  Find common elements between two lists using sets.
10. Sort a list of student dictionaries based on marks.

## Level 3 --- Functions

11. Create a calculator using separate functions for addition,
    subtraction, multiplication and division.
12. Create a function that checks whether a number is prime.
13. Create a function that accepts any number of integers using `*args`
    and returns their average.
14. Create a function that accepts student details using `**kwargs`.
15. Create a recursive function to calculate Fibonacci numbers.

**Practice rule:** Try solving each problem independently before looking
at a solution. Test normal inputs, boundary cases and invalid inputs.

------------------------------------------------------------------------

# 8. Free Learning Resources

  ----------------------------------------------------------------------------------------------------------------------------------------------
  Resource                What to learn           Link
  ----------------------- ----------------------- ----------------------------------------------------------------------------------------------
  Official Python         Syntax, data structures [Open](https://docs.python.org/3/tutorial/)
  Tutorial                and functions           

  Corey Schafer ---       Detailed Python         [YouTube
  Python                  explanations            search](https://www.youtube.com/results?search_query=Corey+Schafer+Python+beginner+tutorial)

  freeCodeCamp Python     Full beginner course    [YouTube search](https://www.youtube.com/results?search_query=freeCodeCamp+Python+full+course)
  Course                                          

  W3Schools Python        Quick examples and      [Open](https://www.w3schools.com/python/)
                          exercises               

  HackerRank Python       Coding practice         [Open](https://www.hackerrank.com/domains/python)
  ----------------------------------------------------------------------------------------------------------------------------------------------

## Suggested reading

Your *Artificial Intelligence with Python* book is not a replacement for
this Python fundamentals lesson. First get comfortable with Python
itself; then use that book during the ML part of your roadmap.

------------------------------------------------------------------------

# 9. Day 1 Self-Assessment Quiz

Try these questions without running the code first.

### Question 1

What is the output?

``` python
x = [1, 2, 3]
y = x
y.append(4)
print(x)
```

-   A. `[1, 2, 3]`
-   B. `[1, 2, 3, 4]`
-   C. `[4]`
-   D. Error

### Question 2

Which collection stores unique values?

-   A. List
-   B. Tuple
-   C. Set
-   D. Dictionary

### Question 3

What does `input()` return by default?

-   A. `int`
-   B. `float`
-   C. `str`
-   D. `bool`

### Question 4

What is the output?

``` python
def add(a, b=5):
    return a + b

print(add(10))
```

-   A. `10`
-   B. `5`
-   C. `15`
-   D. Error

### Question 5

What does `**kwargs` collect?

-   A. A list
-   B. A tuple
-   C. A dictionary
-   D. A set

### Question 6

What does `==` check?

-   A. Object identity
-   B. Value equality
-   C. Variable scope
-   D. Memory address

## Answer key

Try the quiz before checking.

```{=html}
<details>
```
```{=html}
<summary>
```
Show answers and explanations
```{=html}
</summary>
```
1.  **B --- `[1, 2, 3, 4]`**. Both variables reference the same mutable
    list.
2.  **C --- Set**. A set stores unique hashable elements.
3.  **C --- `str`**. `input()` returns a string.
4.  **C --- `15`**. The default value of `b` is 5.
5.  **C --- Dictionary**. Keyword arguments are collected into a
    dictionary.
6.  **B --- Value equality**. `==` checks whether values are equal.

```{=html}
</details>
```

------------------------------------------------------------------------

# 10. Day 1 Completion Criteria

Before moving to Day 2, you should be able to:

-   Explain the difference between a list, tuple, set and dictionary.
-   Explain mutable vs immutable objects.
-   Write functions using parameters and return values.
-   Use `*args` and `**kwargs`.
-   Solve the 15 coding exercises.
-   Build the Student Management System without copying the example.
-   Score at least 5 out of 6 in the self-assessment quiz.

## Next Lesson --- Day 2: Object-Oriented Programming in Python

Topics planned for Day 2:

-   Classes and objects
-   Constructors (`__init__`)
-   Instance and class attributes
-   Instance, class and static methods
-   Inheritance
-   Encapsulation
-   Polymorphism
-   Abstraction

> **Remember:** Don't rush into OOP yet. First make sure you can
> independently write programs using functions, lists, dictionaries,
> loops and conditions. These are the building blocks of OOP, FastAPI,
> machine learning and AI engineering.
