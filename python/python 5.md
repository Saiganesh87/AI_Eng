# Python 5 --- Type Hints, Decorators, Iterators, Generators, and Context Managers

> **Day 5 of the Python learning roadmap**\
> Focus: Writing clearer Python with type hints, understanding flexible
> function arguments, creating decorators, working with iterators and
> generators, and managing resources with context managers.

## Learning objectives

By the end of this lesson, you should be able to:

-   Add type hints to variables, function parameters, and return values.
-   Use common types from `typing`, including `Optional`, `Union`,
    `TypedDict`, and generics.
-   Understand `*args` and `**kwargs`.
-   Write and apply decorators.
-   Explain the difference between iterables and iterators.
-   Create iterators with `iter()` and `next()`.
-   Write generators using `yield`.
-   Understand generator expressions.
-   Use context managers with `with`.
-   Create a simple custom context manager.
-   Apply these concepts to a small Student Management System extension.

> **Important:** Python type hints are primarily for documentation,
> editor support, and static analysis. Python does not automatically
> enforce them at runtime.

------------------------------------------------------------------------

## 1. Type Hints --- What and Why?

A **type hint** is an annotation that communicates the expected type of
a variable, parameter, or return value.

Without type hints:

``` python
def add(a, b):
    return a + b


print(add(10, 20))
```

**Output**

``` text
30
```

The function works, but someone reading it cannot immediately tell what
kinds of values are expected.

### Example 1: Add parameter and return type hints

``` python
def add(a: int, b: int) -> int:
    return a + b


result: int = add(10, 20)
print(result)
```

**Output**

``` text
30
```

**Explanation**

-   `a: int` indicates that `a` is expected to be an integer.
-   `b: int` indicates that `b` is expected to be an integer.
-   `-> int` indicates the expected return type.
-   `result: int` annotates the variable.

These annotations do not force the function to receive integers. For
example, Python may still allow `add("Hello ", "Python")` and return a
string. A type checker can flag that call as inconsistent with the
annotations.

### Example 2: Type hints for different data types

``` python
name: str = "Sai"
age: int = 20
cgpa: float = 8.8
is_student: bool = True
skills: list[str] = ["Python", "Java", "SQL"]

print(name)
print(age)
print(cgpa)
print(is_student)
print(skills)
```

**Output**

``` text
Sai
20
8.8
True
['Python', 'Java', 'SQL']
```

For Python 3.9 and later, built-in collection types such as `list[str]`
and `dict[str, int]` can be used directly in annotations.

### Example 3: Type hints for functions

``` python
def calculate_average(marks: list[float]) -> float:
    return sum(marks) / len(marks)


scores: list[float] = [80.0, 90.0, 85.0]

print(calculate_average(scores))
```

**Output**

``` text
85.0
```

A useful improvement is to handle an empty list:

``` python
def calculate_average(marks: list[float]) -> float:
    if not marks:
        return 0.0

    return sum(marks) / len(marks)


print(calculate_average([]))
print(calculate_average([80.0, 90.0]))
```

**Output**

``` text
0.0
85.0
```

## 2. Common Types from `typing`

The `typing` module provides tools for describing more complex types.

### Example 4: `Optional`

`Optional[str]` means a value can be a string or `None`.

``` python
from typing import Optional


def find_student(roll_number: int) -> Optional[str]:
    students = {
        101: "Sai",
        102: "Anu"
    }

    return students.get(roll_number)


print(find_student(101))
print(find_student(999))
```

**Output**

``` text
Sai
None
```

In modern Python, the equivalent annotation can be written as
`str | None`.

### Example 5: `Union`

`Union[int, float]` means a value may be an integer or a float.

``` python
from typing import Union


def calculate_total(price: Union[int, float], quantity: int) -> float:
    return float(price * quantity)


print(calculate_total(99.5, 3))
print(calculate_total(100, 2))
```

**Output**

``` text
298.5
200.0
```

In modern Python, you can write `int | float` instead of
`Union[int, float]`.

### Example 6: Type hints for dictionaries

``` python
student: dict[str, int] = {
    "maths": 90,
    "python": 95,
    "java": 88
}

print(student)
print(student["python"])
```

**Output**

``` text
{'maths': 90, 'python': 95, 'java': 88}
95
```

### Example 7: `TypedDict` for structured dictionaries

``` python
from typing import TypedDict


class StudentRecord(TypedDict):
    name: str
    roll_number: int
    active: bool


student: StudentRecord = {
    "name": "Sai",
    "roll_number": 101,
    "active": True
}

print(student["name"])
print(student["roll_number"])
```

**Output**

``` text
Sai
101
```

`TypedDict` describes the expected keys and value types of a dictionary
for type checkers. It does not create a special runtime dictionary or
automatically validate incoming data.

## 3. Type Hints with Classes

You can use your own classes as type hints.

### Example 8: A function that accepts a Student object

``` python
class Student:
    def __init__(self, name: str, roll_number: int):
        self.name = name
        self.roll_number = roll_number


def display_student(student: Student) -> None:
    print("Name:", student.name)
    print("Roll number:", student.roll_number)


student1 = Student("Sai", 101)
display_student(student1)
```

**Output**

``` text
Name: Sai
Roll number: 101
```

`None` as a return annotation means the function is not intended to
return a useful value.

### Why type hints matter in backend and AI engineering

Type hints help when:

-   Defining FastAPI request and response models.
-   Describing service and repository interfaces.
-   Working with lists of documents, messages, or model outputs.
-   Making larger codebases easier to navigate.
-   Getting autocomplete and static-analysis feedback in editors.

They improve clarity, but they do not replace input validation. Validate
untrusted data at application boundaries.

------------------------------------------------------------------------

## 4. `*args` --- Variable Positional Arguments

`*args` allows a function to accept any number of additional positional
arguments. Inside the function, `args` is a tuple.

### Example 9: Add any number of values

``` python
def add_numbers(*args):
    print("Received:", args)
    return sum(args)


print(add_numbers(10, 20))
print(add_numbers(10, 20, 30, 40))
```

**Output**

``` text
Received: (10, 20)
30
Received: (10, 20, 30, 40)
100
```

**Explanation**

-   The `*` collects extra positional arguments.
-   The name `args` is a convention; another name can be used.
-   The collected values are stored in a tuple.

### Example 10: Combine normal parameters and `*args`

``` python
def introduce(name: str, *skills: str) -> None:
    print("Name:", name)
    print("Skills:")

    for skill in skills:
        print("-", skill)


introduce("Sai", "Python", "Java", "Machine Learning")
```

**Output**

``` text
Name: Sai
Skills:
- Python
- Java
- Machine Learning
```

The first positional argument is assigned to `name`; the remaining
positional arguments are collected in `skills`.

## 5. `**kwargs` --- Variable Keyword Arguments

`**kwargs` collects additional keyword arguments into a dictionary.

### Example 11: Accept flexible keyword arguments

``` python
def display_profile(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")


display_profile(
    name="Sai",
    age=20,
    role="AI Engineer",
    location="India"
)
```

**Output**

``` text
name: Sai
age: 20
role: AI Engineer
location: India
```

**Explanation**

-   `**` collects keyword arguments.
-   `kwargs` is a dictionary.
-   `.items()` lets you loop over keys and values.

### Example 12: Use normal parameters, `*args`, and `**kwargs` together

``` python
def create_profile(name, *skills, **details):
    print("Name:", name)
    print("Skills:", skills)
    print("Other details:", details)


create_profile(
    "Sai",
    "Python",
    "FastAPI",
    "LangGraph",
    college="SRM AP",
    year=3
)
```

**Output**

``` text
Name: Sai
Skills: ('Python', 'FastAPI', 'LangGraph')
Other details: {'college': 'SRM AP', 'year': 3}
```

A common function parameter order is:

``` python
def function(positional, *args, keyword_only=None, **kwargs):
    pass
```

### Example 13: Unpacking arguments

The same operators can unpack an iterable or mapping when calling a
function.

``` python
def add(a, b, c):
    return a + b + c


numbers = [10, 20, 30]
print(add(*numbers))


details = {
    "a": 5,
    "b": 10,
    "c": 15
}

print(add(**details))
```

**Output**

``` text
60
30
```

------------------------------------------------------------------------

## 6. Decorators --- What Are They?

A **decorator** is a callable that takes another function (or callable)
and returns a replacement or wrapper callable.

Decorators let you add behavior around a function without changing the
function's main implementation.

Common uses include:

-   Logging.
-   Measuring execution time.
-   Authentication and authorization.
-   Caching.
-   Input checks.
-   Retry behavior.

### Example 14: A simple function decorator

``` python
def my_decorator(func):
    def wrapper():
        print("Before function call")
        func()
        print("After function call")

    return wrapper


@my_decorator
def say_hello():
    print("Hello, Python!")


say_hello()
```

**Output**

``` text
Before function call
Hello, Python!
After function call
```

**Explanation**

The syntax:

``` python
@my_decorator
def say_hello():
    ...
```

is equivalent to:

``` python
def say_hello():
    ...

say_hello = my_decorator(say_hello)
```

When `say_hello()` is called, the wrapper runs.

### Example 15: Decorator that works with arguments

A reusable decorator should generally accept arbitrary positional and
keyword arguments.

``` python
from functools import wraps


def log_call(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}")
        result = func(*args, **kwargs)
        print(f"{func.__name__} finished")
        return result

    return wrapper


@log_call
def add(a, b):
    return a + b


print("Result:", add(10, 20))
```

**Output**

``` text
Calling add
add finished
Result: 30
```

**Important concepts**

-   `*args` and `**kwargs` allow the wrapper to pass through different
    arguments.
-   `return result` preserves the decorated function's return value.
-   `@wraps(func)` preserves useful metadata such as the original
    function's name and docstring.

### Example 16: Measure execution time

``` python
import time
from functools import wraps


def timer(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        end = time.perf_counter()

        print(f"Execution time: {end - start:.6f} seconds")
        return result

    return wrapper


@timer
def calculate_sum():
    return sum(range(1_000_001))


result = calculate_sum()
print("Sum:", result)
```

**Sample output**

``` text
Execution time: 0.025000 seconds
Sum: 500000500000
```

The execution time is only illustrative. It depends on your computer and
current system load.

### Example 17: Decorator with its own argument

A decorator can be configured by using an outer function that returns
the actual decorator.

``` python
from functools import wraps


def repeat(times: int):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for _ in range(times):
                func(*args, **kwargs)

        return wrapper

    return decorator


@repeat(3)
def greet(name):
    print(f"Hello, {name}!")


greet("Sai")
```

**Output**

``` text
Hello, Sai!
Hello, Sai!
Hello, Sai!
```

### Decorator execution layers

For `@repeat(3)`:

1.  `repeat(3)` runs and returns a decorator.
2.  That decorator receives `greet`.
3.  It returns a wrapper.
4.  Calling `greet("Sai")` calls the wrapper.

------------------------------------------------------------------------

## 7. Iterable vs Iterator

These two terms are related but not identical.

### Iterable

An **iterable** is an object that can return an iterator. Lists, tuples,
strings, dictionaries, and sets are common examples.

### Iterator

An **iterator** is an object that produces values one at a time. It
remembers its current position and supports `next()`.

### Example 18: Get an iterator from a list

``` python
numbers = [10, 20, 30]

iterator = iter(numbers)

print(next(iterator))
print(next(iterator))
print(next(iterator))
```

**Output**

``` text
10
20
30
```

Calling `next(iterator)` again raises `StopIteration` because there are
no more values.

### Example 19: Understand `iter()` and `next()`

``` python
names = ["Sai", "Anu", "Ravi"]

iterator = iter(names)

print(next(iterator))
print(next(iterator))
print(next(iterator))
```

**Output**

``` text
Sai
Anu
Ravi
```

`iter(names)` creates an iterator from the list. The iterator returns
values in sequence.

### Example 20: `StopIteration`

``` python
numbers = iter([1, 2])

print(next(numbers))
print(next(numbers))
print(next(numbers, "No more values"))
```

**Output**

``` text
1
2
No more values
```

The second argument to `next()` is a default value returned when the
iterator is exhausted. Without that default, `StopIteration` is raised.

### Iterable vs Iterator summary

  Feature                        Iterable                  Iterator
  ------------------------------ ------------------------- -------------------------------
  Main idea                      Can provide an iterator   Produces values one by one
  Common operation               `iter(obj)`               `next(obj)`
  Examples                       list, tuple, string       iterator returned by `iter()`
  Remembers iteration position   Usually not itself        Yes
  Can be exhausted               Depends on its iterator   Yes

A list can be iterated over multiple times by creating a new iterator. A
particular iterator is normally exhausted after its values have been
consumed.

------------------------------------------------------------------------

## 8. Create Your Own Iterator

A custom iterator implements:

-   `__iter__()` --- returns the iterator itself.
-   `__next__()` --- returns the next value or raises `StopIteration`.

### Example 21: A countdown iterator

``` python
class Countdown:
    def __init__(self, start):
        self.current = start

    def __iter__(self):
        return self

    def __next__(self):
        if self.current <= 0:
            raise StopIteration

        value = self.current
        self.current -= 1
        return value


countdown = Countdown(5)

for number in countdown:
    print(number)
```

**Output**

``` text
5
4
3
2
1
```

**Explanation**

-   The object is both iterable and iterator.
-   `for` automatically calls `iter()` and repeatedly calls `next()`.
-   When `__next__()` raises `StopIteration`, the loop ends.

This is useful for learning the iterator protocol. For many practical
cases, a generator is simpler.

------------------------------------------------------------------------

## 9. Generators --- What Are They?

A **generator** is a convenient way to create an iterator. A generator
function uses `yield` to produce values one at a time.

Unlike `return`, `yield` pauses the function while preserving its local
state. The next iteration resumes from that point.

### Example 22: A simple generator

``` python
def count_up_to_five():
    yield 1
    yield 2
    yield 3
    yield 4
    yield 5


for number in count_up_to_five():
    print(number)
```

**Output**

``` text
1
2
3
4
5
```

### Example 23: Generator with a loop

``` python
def generate_numbers(limit):
    for number in range(1, limit + 1):
        yield number


for value in generate_numbers(5):
    print(value)
```

**Output**

``` text
1
2
3
4
5
```

The generator creates each value when requested rather than building a
complete list first.

### Example 24: Generator state is preserved

``` python
def sample_generator():
    print("Starting")
    yield 10

    print("Continuing")
    yield 20

    print("Finished")


gen = sample_generator()

print(next(gen))
print(next(gen))
```

**Output**

``` text
Starting
10
Continuing
20
```

The `Finished` message does not appear because the generator has not
been resumed after the second `yield`.

### Example 25: Compare `return` and `yield`

A function using `return` ends and returns one result:

``` python
def get_numbers():
    return [1, 2, 3]


print(get_numbers())
```

**Output**

``` text
[1, 2, 3]
```

A generator using `yield` produces a sequence lazily:

``` python
def get_numbers():
    yield 1
    yield 2
    yield 3


print(list(get_numbers()))
```

**Output**

``` text
[1, 2, 3]
```

Both examples display the same list, but the generator produces values
on demand. Calling `list()` consumes the generator and stores all its
values in a list.

### Example 26: Generate even numbers

``` python
def even_numbers(limit):
    for number in range(2, limit + 1, 2):
        yield number


print(list(even_numbers(10)))
```

**Output**

``` text
[2, 4, 6, 8, 10]
```

### Example 27: Generator expression

A generator expression looks similar to a list comprehension, but uses
parentheses.

``` python
squares = (number ** 2 for number in range(1, 6))

print(next(squares))
print(next(squares))
print(list(squares))
```

**Output**

``` text
1
4
[9, 16, 25]
```

The first two values were consumed with `next()`. `list(squares)` then
consumed the remaining values.

### Why generators matter

Generators are useful when:

-   Processing large files line by line.
-   Streaming data from an API.
-   Processing records one at a time.
-   Building pipelines.
-   Avoiding the memory cost of creating a large intermediate list.

A generator is not automatically faster in every situation. Its main
benefit is lazy, incremental production of values.

------------------------------------------------------------------------

## 10. Context Managers

A **context manager** manages setup and cleanup around a block of code.

The most familiar example is opening a file with `with`.

``` python
with open("notes.txt", "r", encoding="utf-8") as file:
    content = file.read()
```

The file is closed automatically when the block exits, even if an
exception occurs inside it.

### Example 28: Why use a context manager?

Without `with`:

``` python
file = open("notes.txt", "w", encoding="utf-8")

try:
    file.write("Learning context managers.")
finally:
    file.close()
```

With `with`:

``` python
with open("notes.txt", "w", encoding="utf-8") as file:
    file.write("Learning context managers.")
```

The second version is shorter and makes resource cleanup easier to
reason about.

## 11. Create a Custom Context Manager with a Class

A class-based context manager implements:

-   `__enter__()` --- runs when entering the `with` block.
-   `__exit__()` --- runs when leaving the block.

### Example 29: A simple custom context manager

``` python
class MyContext:
    def __enter__(self):
        print("Entering the context.")
        return self

    def __exit__(self, exc_type, exc_value, traceback):
        print("Leaving the context.")
        return False


with MyContext() as context:
    print("Inside the context.")
```

**Output**

``` text
Entering the context.
Inside the context.
Leaving the context.
```

**Explanation**

-   `__enter__()` runs first.
-   Its return value is assigned to `context`.
-   The body of the `with` statement executes.
-   `__exit__()` runs when the block exits.
-   Returning `False` means exceptions are not suppressed.

The `__exit__()` method receives exception information if an exception
leaves the block. Returning `True` would suppress that exception, so do
so only when suppression is intentional.

### Example 30: A context manager that handles a resource

``` python
class ManagedFile:
    def __init__(self, filename, mode):
        self.filename = filename
        self.mode = mode
        self.file = None

    def __enter__(self):
        print("Opening file.")
        self.file = open(
            self.filename,
            self.mode,
            encoding="utf-8"
        )
        return self.file

    def __exit__(self, exc_type, exc_value, traceback):
        print("Closing file.")

        if self.file is not None:
            self.file.close()

        return False


with ManagedFile("managed.txt", "w") as file:
    file.write("Custom context manager example.")

print("Done.")
```

**Output**

``` text
Opening file.
Closing file.
Done.
```

The file is closed when the block ends. In ordinary application code,
prefer the built-in `open()` context manager unless a custom
resource-management behavior is needed.

## 12. Create a Context Manager with `contextlib`

Python's `contextlib` module provides a simpler way to write many
context managers using a generator function and `yield`.

### Example 31: Use `@contextmanager`

``` python
from contextlib import contextmanager


@contextmanager
def simple_context():
    print("Setup")
    try:
        yield "Resource is ready"
    finally:
        print("Cleanup")


with simple_context() as message:
    print(message)
```

**Output**

``` text
Setup
Resource is ready
Cleanup
```

**Explanation**

-   Code before `yield` is setup.
-   The value yielded becomes the `as` variable.
-   Code after `yield` runs during cleanup.
-   The `finally` block ensures cleanup also runs when an exception
    leaves the `with` body.

------------------------------------------------------------------------

## 13. Practical Project --- Add Advanced Python Features to Student Management

This small project combines type hints, `*args`, decorators, generators,
and context managers.

### Requirements

-   Store students in memory.
-   Add students with marks.
-   Calculate averages.
-   Use a decorator to log method calls.
-   Use a generator to iterate over students.
-   Use type hints to clarify interfaces.
-   Use a context manager to open a report file safely.

### Complete code

``` python
from functools import wraps
from typing import Iterator


def log_call(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}")
        result = func(*args, **kwargs)
        print(f"Finished {func.__name__}")
        return result

    return wrapper


class Student:
    def __init__(self, name: str, roll_number: int, *marks: float):
        self.name: str = name
        self.roll_number: int = roll_number
        self.marks: tuple[float, ...] = marks

    def average(self) -> float:
        if not self.marks:
            return 0.0

        return sum(self.marks) / len(self.marks)


class StudentManager:
    def __init__(self) -> None:
        self.students: list[Student] = []

    @log_call
    def add_student(self, student: Student) -> None:
        self.students.append(student)

    def get_students(self) -> Iterator[Student]:
        for student in self.students:
            yield student

    def save_report(self, filename: str) -> None:
        with open(filename, "w", encoding="utf-8") as file:
            for student in self.get_students():
                file.write(
                    f"{student.name}, "
                    f"{student.roll_number}, "
                    f"{student.average():.2f}\n"
                )


manager = StudentManager()

student1 = Student("Sai", 101, 90, 85, 95)
student2 = Student("Anu", 102, 80, 90, 85)

manager.add_student(student1)
manager.add_student(student2)

print("\nStudent records:")

for student in manager.get_students():
    print(
        student.name,
        student.roll_number,
        student.average()
    )

manager.save_report("student_report.txt")
print("\nReport saved.")
```

### Expected output

``` text
Calling add_student
Finished add_student
Calling add_student
Finished add_student

Student records:
Sai 101 90.0
Anu 102 85.0

Report saved.
```

### Generated file: `student_report.txt`

``` text
Sai, 101, 90.00
Anu, 102, 85.00
```

### Concepts used

  Concept           Where it appears
  ----------------- ------------------------------------------
  Type hints        Method parameters and return types
  `*marks`          Accepts a flexible number of marks
  Decorator         `@log_call` logs method calls
  Generator         `get_students()` yields student objects
  Context manager   `with open(...)` manages the report file
  OOP               `Student` and `StudentManager` classes

**Project improvement tasks**

1.  Add validation to reject marks below 0 or above 100.
2.  Prevent duplicate roll numbers.
3.  Add a `**kwargs` option for optional student details.
4.  Create a generator that yields only students whose average is above
    a threshold.
5.  Add a decorator that measures method execution time.
6.  Save and load the records using JSON, building on Day 3.

------------------------------------------------------------------------

## 14. Common Mistakes to Avoid

1.  **Thinking type hints enforce types:** Python does not automatically
    enforce annotations at runtime.
2.  **Forgetting to return from a decorator wrapper:** the decorated
    function's return value may be lost.
3.  **Forgetting `*args` and `**kwargs` in a general-purpose wrapper:**
    the wrapper may reject valid calls to the original function.
4.  **Not using `functools.wraps`:** function metadata such as its name
    and docstring may be replaced by wrapper metadata.
5.  **Confusing an iterable with an iterator:** an iterable can provide
    an iterator; an iterator produces the next value.
6.  **Using `next()` after exhaustion:** it raises `StopIteration`
    unless a default value is supplied.
7.  **Expecting a generator to restart:** a consumed generator is
    exhausted; call the generator function again to get a new one.
8.  **Using `return` when you intend to yield multiple values over
    time:** use `yield` for generator behavior.
9.  **Forgetting cleanup in a custom context manager:** ensure resources
    are released in `__exit__()` or a `finally` block.
10. **Suppressing exceptions unintentionally:** a context manager's
    `__exit__()` should return `False` when exceptions should propagate.

## 15. Practice Exercises

Try solving these without copying the examples.

### Beginner

1.  Add type hints to a function that accepts two floats and returns
    their product.
2.  Create a function that accepts a list of integers and returns the
    largest value.
3.  Write a function using `*args` to calculate the average of any
    number of values.
4.  Write a function using `**kwargs` to print a user profile.
5.  Create a generator that yields numbers from 1 to 10.
6.  Convert a list comprehension into a generator expression.

### Intermediate

7.  Create a decorator that prints the function name before execution.
8.  Create a decorator that measures execution time.
9.  Create a generator that yields only even numbers from a list.
10. Implement a custom iterator that counts down from a supplied number.
11. Create a class-based context manager that prints setup and cleanup
    messages.
12. Use `@contextmanager` to create a context manager that measures how
    long a block takes.

### Advanced

13. Add type hints to the Student Management System from Day 3.
14. Write a decorator that logs function arguments and return values.
15. Create a generator that reads a large text file one line at a time
    and yields only non-empty lines.
16. Create a generator pipeline that reads numbers, filters even values,
    and squares them.
17. Add a decorator that rejects a function call if a required keyword
    argument is missing.
18. Extend the Student Management System with a generator for students
    above a given average.

## 16. Mini Quiz

Try answering before checking the answer key.

1.  What is a type hint?
2.  Do type hints automatically validate values at runtime?
3.  What is the difference between `*args` and `**kwargs`?
4.  What does a decorator do?
5.  Why is `functools.wraps` useful?
6.  What is an iterable?
7.  What is an iterator?
8.  What does `next()` do?
9.  What happens when an iterator is exhausted?
10. What does `yield` do?
11. How is a generator expression different from a list comprehension?
12. What are `__enter__()` and `__exit__()` used for?
13. What does `@contextmanager` provide?
14. Why should cleanup code be placed in a `finally` block in a
    generator-based context manager?

### Answer key

1.  An annotation describing the expected type of a variable, parameter,
    or return value.
2.  No. Type hints are primarily for static analysis, documentation, and
    editor support.
3.  `*args` collects extra positional arguments into a tuple; `**kwargs`
    collects extra keyword arguments into a dictionary.
4.  It wraps or replaces a callable to add behavior.
5.  It preserves metadata from the original function.
6.  An object that can provide an iterator.
7.  An object that produces values one at a time and remembers its
    position.
8.  It requests the next value from an iterator.
9.  It raises `StopIteration`, unless a default is supplied to `next()`.
10. It produces a value and pauses the generator, preserving its state.
11. A generator expression produces values lazily; a list comprehension
    builds a list.
12. They implement setup and cleanup for a class-based context manager.
13. It lets you create a context manager using a generator function.
14. So cleanup runs when the context exits, including when an exception
    occurs in the body.

## 17. Day 5 Completion Checklist

-   [ ] I can add type hints to functions and variables.
-   [ ] I understand that type hints do not automatically enforce types.
-   [ ] I can use `Optional`, `Union`, and `TypedDict`.
-   [ ] I understand `*args` and `**kwargs`.
-   [ ] I can unpack arguments when calling a function.
-   [ ] I can write a basic decorator.
-   [ ] I can write a decorator that supports arbitrary arguments.
-   [ ] I understand why `functools.wraps` is useful.
-   [ ] I can distinguish iterables and iterators.
-   [ ] I can use `iter()` and `next()`.
-   [ ] I understand `StopIteration`.
-   [ ] I can write generator functions with `yield`.
-   [ ] I can create generator expressions.
-   [ ] I understand context managers and the `with` statement.
-   [ ] I can explain `__enter__()` and `__exit__()`.
-   [ ] I have completed the Student Management extension.

## 18. Suggested 3-Hour Study Plan

  Time           Activity
  -------------- ------------------------------------
  0--30 min      Type hints and `typing`
  30--50 min     `*args`, `**kwargs`, and unpacking
  50--60 min     Break
  60--95 min     Decorators and `functools.wraps`
  95--125 min    Iterables, iterators, and `next()`
  125--150 min   Generators and `yield`
  150--170 min   Context managers
  170--180 min   Build and test the mini-project

## 19. Free Learning Resources

-   [Python Tutorial --- Defining
    Functions](https://docs.python.org/3/tutorial/controlflow.html#defining-functions)
-   [Python Typing
    Documentation](https://docs.python.org/3/library/typing.html)
-   [Python Glossary ---
    Iterator](https://docs.python.org/3/glossary.html#term-iterator)
-   [Python Functional Programming ---
    Iterators](https://docs.python.org/3/howto/functional.html#iterators)
-   [Python `functools`
    Documentation](https://docs.python.org/3/library/functools.html)
-   [Python `contextlib`
    Documentation](https://docs.python.org/3/library/contextlib.html)
-   [Corey Schafer --- Python Decorators YouTube
    search](https://www.youtube.com/results?search_query=Corey+Schafer+Python+Decorators)
-   [Corey Schafer --- Python Generators YouTube
    search](https://www.youtube.com/results?search_query=Corey+Schafer+Python+Generators)
-   [Real Python --- Python Type Checking
    Guide](https://realpython.com/python-type-checking/)

## 20. What Comes Next --- Day 6

Day 6 focuses on developer workflow and debugging:

-   Git fundamentals: repository, staging, commits, branches, merge, and
    remote repositories.
-   GitHub workflow: push, pull, clone, and pull requests.
-   Essential Linux terminal commands.
-   Python logging with levels and formatters.
-   Debugging with tracebacks, breakpoints, and `pdb`.
-   Testing basic Python functions.

------------------------------------------------------------------------

**Day 5 target:** Write readable, reusable Python functions; understand
how decorators and generators work; and use context managers to manage
resources safely. Practice explaining each concept with a small example
before moving to Day 6.
