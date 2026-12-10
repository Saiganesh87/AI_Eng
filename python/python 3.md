# Python 3 --- Exception Handling, Files, and JSON

> **Day 3 of the Python learning roadmap**\
> Focus: Handling errors safely, raising exceptions, creating custom
> exceptions, reading and writing files, working with JSON, and adding
> reliable persistence to the Student Management System.

## Learning objectives

By the end of this lesson, you should be able to:

-   Explain the difference between syntax errors and exceptions.
-   Use `try`, `except`, `else`, and `finally`.
-   Catch specific exceptions and avoid hiding programming errors.
-   Raise built-in exceptions with `raise`.
-   Define and use custom exception classes.
-   Open, read, write, and append files safely.
-   Use context managers with `with`.
-   Read and write JSON using `json.load()` and `json.dump()`.
-   Handle missing, empty, and invalid JSON files.
-   Save and load student records so data remains available after the
    program exits.

> **How to use this README:** Run each example in a Python 3
> environment. The outputs shown are expected outputs for the code as
> written. File examples create files in your current working directory
> unless a path is specified.

------------------------------------------------------------------------

## 1. Errors and Exceptions

An **error** is a problem that prevents a program from working as
intended.

Two useful categories:

1.  **Syntax errors:** Python cannot parse the code.
2.  **Exceptions:** The code is syntactically valid, but an error occurs
    while it runs.

### Example 1: Syntax error

``` python
if 10 > 5
    print("Ten is greater")
```

**Result**

``` text
SyntaxError: expected ':'
```

The colon is missing after the `if` condition. Python cannot start
executing this code.

### Example 2: Runtime exception

``` python
number = 10
result = number / 0
print(result)
```

**Result**

``` text
ZeroDivisionError: division by zero
```

The syntax is valid, but division by zero is not allowed.

### Common built-in exceptions

  Exception             Typical cause
  --------------------- -------------------------------------------------
  `ZeroDivisionError`   Dividing a number by zero
  `ValueError`          Correct type, but an invalid value
  `TypeError`           Operation used with an unsuitable type
  `NameError`           Using a name that has not been defined
  `IndexError`          List or tuple index is out of range
  `KeyError`            Dictionary key does not exist
  `FileNotFoundError`   A requested file does not exist
  `PermissionError`     Insufficient permission to access a file
  `JSONDecodeError`     Text is not valid JSON
  `AttributeError`      An object does not have the requested attribute

## 2. Exception Handling with `try` and `except`

Use `try` for code that might raise an exception. Use `except` to handle
a particular exception.

### Example 3: Handle division by zero

``` python
try:
    number = int(input("Enter a number: "))
    result = 100 / number
    print("Result:", result)

except ZeroDivisionError:
    print("You cannot divide by zero.")
```

**Sample run 1**

``` text
Enter a number: 0
You cannot divide by zero.
```

**Sample run 2**

``` text
Enter a number: 4
Result: 25.0
```

**Explanation**

-   Python first executes the `try` block.
-   If `100 / number` raises `ZeroDivisionError`, Python skips the rest
    of the `try` block and executes the matching `except`.
-   If no matching exception occurs, the `except` block is skipped.

### Example 4: Handle more than one exception

``` python
try:
    number = int(input("Enter a number: "))
    result = 100 / number
    print("Result:", result)

except ValueError:
    print("Please enter a valid integer.")

except ZeroDivisionError:
    print("Zero is not allowed.")
```

**Sample run: invalid input**

``` text
Enter a number: hello
Please enter a valid integer.
```

**Sample run: zero**

``` text
Enter a number: 0
Zero is not allowed.
```

**Sample run: valid input**

``` text
Enter a number: 5
Result: 20.0
```

Use separate `except` blocks when different errors need different
responses.

### Example 5: Catch multiple exception types together

``` python
try:
    number = int(input("Enter a number: "))
    print(100 / number)

except (ValueError, ZeroDivisionError):
    print("Enter a valid non-zero integer.")
```

This is useful when the same recovery action is appropriate for multiple
exception types.

### Important: Avoid a bare `except`

This works, but is usually a poor habit:

``` python
try:
    result = 10 / 0
except:
    print("Something went wrong.")
```

A bare `except` can catch exceptions you did not intend to handle,
including exceptions used to interrupt a program. Prefer specific
exception types. If you need a broad fallback, use
`except Exception as error:` and log or report the error appropriately.

## 3. `else` and `finally`

Python supports two optional parts of a `try` statement:

-   `else`: runs only when the `try` block completes without an
    exception.
-   `finally`: runs whether an exception happened or not. It is commonly
    used for cleanup.

### Example 6: Using `try`, `except`, `else`, and `finally`

``` python
try:
    number = int(input("Enter a number: "))
    result = 100 / number

except ValueError:
    print("Invalid input. Enter an integer.")

except ZeroDivisionError:
    print("Cannot divide by zero.")

else:
    print("Calculation successful.")
    print("Result:", result)

finally:
    print("Program execution finished.")
```

**Sample run: valid input**

``` text
Enter a number: 4
Calculation successful.
Result: 25.0
Program execution finished.
```

**Sample run: invalid input**

``` text
Enter a number: abc
Invalid input. Enter an integer.
Program execution finished.
```

**Execution flow**

  --------------------------------------------------------------------------
  Situation      `try`          `except`       `else`         `finally`
  -------------- -------------- -------------- -------------- --------------
  No exception   Runs           Skipped        Runs           Runs

  Matching       Runs until     Runs           Skipped        Runs
  exception      error                                        

  Unmatched      Runs until     Skipped        Skipped        Runs, then
  exception      error                                        exception
                                                              propagates
  --------------------------------------------------------------------------

`finally` is useful for cleanup, but for files Python's `with` statement
is usually simpler and safer.

## 4. Raising Exceptions with `raise`

Sometimes your program detects invalid data before Python raises an
error. You can raise an exception yourself with `raise`.

### Example 7: Validate age

``` python
def register_user(age):
    if age < 0:
        raise ValueError("Age cannot be negative.")

    print("Registration successful.")


register_user(20)
```

**Output**

``` text
Registration successful.
```

Calling `register_user(-5)` raises:

``` text
ValueError: Age cannot be negative.
```

### Example 8: Catch an exception raised by your own function

``` python
def withdraw(balance, amount):
    if amount <= 0:
        raise ValueError("Withdrawal amount must be positive.")

    if amount > balance:
        raise ValueError("Insufficient balance.")

    return balance - amount


try:
    new_balance = withdraw(5000, 6000)
    print("New balance:", new_balance)

except ValueError as error:
    print("Transaction failed:", error)
```

**Output**

``` text
Transaction failed: Insufficient balance.
```

**Explanation**

-   `raise ValueError(...)` creates and raises an exception.
-   `as error` stores the exception object in a variable.
-   `print(error)` displays its message.
-   The function does not return a new balance when validation fails.

### Re-raising an exception

Inside an `except` block, use `raise` by itself to raise the same
exception again:

``` python
try:
    number = int("abc")
except ValueError:
    print("Logging the invalid conversion.")
    raise
```

**Output**

``` text
Logging the invalid conversion.
ValueError: invalid literal for int() with base 10: 'abc'
```

The exact error wording can vary slightly by Python version.

## 5. Creating Custom Exceptions

A **custom exception** is an exception class that you define for an
error specific to your application.

Custom exceptions make application errors easier to understand and
handle.

### Example 9: Define and raise a custom exception

``` python
class InsufficientBalanceError(Exception):
    pass


def withdraw(balance, amount):
    if amount > balance:
        raise InsufficientBalanceError("Not enough money in the account.")

    return balance - amount


try:
    balance = withdraw(1000, 1500)
    print("Remaining balance:", balance)

except InsufficientBalanceError as error:
    print("Withdrawal failed:", error)
```

**Output**

``` text
Withdrawal failed: Not enough money in the account.
```

**Explanation**

-   `InsufficientBalanceError` inherits from Python's `Exception` class.
-   `pass` means the class has no additional implementation yet.
-   The function raises this application-specific error when the balance
    is insufficient.
-   The caller can catch this error separately from unrelated
    exceptions.

### Example 10: Multiple custom exceptions

``` python
class StudentError(Exception):
    pass


class InvalidMarksError(StudentError):
    pass


class DuplicateRollNumberError(StudentError):
    pass


def validate_marks(marks):
    if any(mark < 0 or mark > 100 for mark in marks):
        raise InvalidMarksError("Marks must be between 0 and 100.")


try:
    validate_marks([80, 95, 120])

except InvalidMarksError as error:
    print("Invalid student record:", error)
```

**Output**

``` text
Invalid student record: Marks must be between 0 and 100.
```

The common parent `StudentError` lets the application catch all
student-related errors together if needed.

------------------------------------------------------------------------

## 6. Working with Files

Programs often need to save information beyond the lifetime of a running
process. Python provides the built-in `open()` function for file
operations.

### File opening syntax

``` python
file = open("filename.txt", "mode")
```

Common modes:

  -----------------------------------------------------------------------
  Mode                                Meaning
  ----------------------------------- -----------------------------------
  `"r"`                               Read; file must exist

  `"w"`                               Write; creates a file or overwrites
                                      existing contents

  `"a"`                               Append; creates a file if it does
                                      not exist and adds to the end

  `"x"`                               Create a new file; fails if it
                                      already exists

  `"b"`                               Binary mode modifier, e.g. `"rb"`

  `"t"`                               Text mode modifier; default
  -----------------------------------------------------------------------

You can combine modes, such as `"rb"` or `"w+"`. Be careful: `"w"`
truncates an existing file.

### Example 11: Write to a text file

``` python
file = open("notes.txt", "w")
file.write("Learning Python file handling.\n")
file.write("This is Day 3.")
file.close()

print("File written successfully.")
```

**Output**

``` text
File written successfully.
```

**File contents (`notes.txt`)**

``` text
Learning Python file handling.
This is Day 3.
```

`write()` writes text to the file. The `\n` character creates a new
line.

### Example 12: Read a text file

Assuming `notes.txt` contains the text written in Example 11:

``` python
file = open("notes.txt", "r")
content = file.read()
file.close()

print(content)
```

**Output**

``` text
Learning Python file handling.
This is Day 3.
```

Useful reading methods:

-   `read()`: reads the remaining content as one string.
-   `readline()`: reads one line.
-   `readlines()`: returns the remaining lines as a list.

### Example 13: Read line by line

``` python
with open("notes.txt", "r", encoding="utf-8") as file:
    for line in file:
        print(line.strip())
```

**Output**

``` text
Learning Python file handling.
This is Day 3.
```

`strip()` removes surrounding whitespace, including the newline at the
end of each line.

## 7. Context Managers --- The `with` Statement

The `with` statement is the recommended way to work with files.

It ensures that the file is closed when the block exits, including when
an exception occurs.

### Example 14: Write and read using `with`

``` python
with open("message.txt", "w", encoding="utf-8") as file:
    file.write("Hello from Python!\n")
    file.write("Files are useful.")

with open("message.txt", "r", encoding="utf-8") as file:
    content = file.read()

print(content)
```

**Output**

``` text
Hello from Python!
Files are useful.
```

**Why prefer `with`?**

-   It closes the file automatically.
-   It makes resource handling clearer.
-   It reduces the risk of leaving files open after an error.

Use `encoding="utf-8"` for predictable text encoding across systems.

## 8. Appending and Checking Files

### Example 15: Append new content

``` python
with open("activity.txt", "w", encoding="utf-8") as file:
    file.write("Day 1: Python basics\n")

with open("activity.txt", "a", encoding="utf-8") as file:
    file.write("Day 2: OOP\n")
    file.write("Day 3: Files and JSON\n")

with open("activity.txt", "r", encoding="utf-8") as file:
    print(file.read())
```

**Output**

``` text
Day 1: Python basics
Day 2: OOP
Day 3: Files and JSON
```

### Example 16: Handle a missing file

``` python
try:
    with open("unknown.txt", "r", encoding="utf-8") as file:
        print(file.read())

except FileNotFoundError:
    print("The requested file does not exist.")
```

**Output**

``` text
The requested file does not exist.
```

### Example 17: Check whether a file exists

``` python
from pathlib import Path

file_path = Path("notes.txt")

if file_path.exists():
    print("File exists.")
else:
    print("File does not exist.")
```

**Output when `notes.txt` exists**

``` text
File exists.
```

`pathlib` provides an object-oriented way to work with file paths. It is
useful when projects grow beyond a few files.

------------------------------------------------------------------------

## 9. JSON Fundamentals

**JSON** stands for JavaScript Object Notation. It is a text format
commonly used to store and exchange structured data.

It is widely used in:

-   REST APIs.
-   Configuration files.
-   Web applications.
-   Data exchange between frontend and backend.
-   Simple local persistence.

### Python data types and JSON equivalents

  Python            JSON
  ----------------- ---------
  `dict`            Object
  `list`            Array
  `str`             String
  `int` / `float`   Number
  `True`            `true`
  `False`           `false`
  `None`            `null`

JSON object keys must be strings. JSON does not directly support
Python-specific objects such as `set`, custom class instances, or
`datetime` values.

### Example 18: A JSON document

``` json
{
  "name": "Sai",
  "roll_number": 101,
  "active": true,
  "subjects": ["Python", "Machine Learning"],
  "address": null
}
```

This is JSON text. Notice that JSON uses lowercase `true`, `false`, and
`null`, unlike Python's `True`, `False`, and `None`.

## 10. The `json` Module

Python includes a built-in `json` module. You do not need to install it
separately.

Two pairs of functions are important:

  -----------------------------------------------------------------------
  Function                            Purpose
  ----------------------------------- -----------------------------------
  `json.dumps()`                      Convert a Python object to a JSON
                                      string

  `json.loads()`                      Parse a JSON string into a Python
                                      object

  `json.dump()`                       Write a Python object as JSON into
                                      a file-like object

  `json.load()`                       Read JSON from a file-like object
                                      and return a Python object
  -----------------------------------------------------------------------

**Memory tip:** `s` means string. No `s` means a file-like object.

### Example 19: Convert a Python dictionary into a JSON string

``` python
import json

student = {
    "name": "Sai",
    "roll_number": 101,
    "marks": [90, 85, 95],
    "active": True
}

json_text = json.dumps(student, indent=4)

print(json_text)
```

**Output**

``` json
{
    "name": "Sai",
    "roll_number": 101,
    "marks": [
        90,
        85,
        95
    ],
    "active": true
}
```

`indent=4` formats the JSON with four spaces for readability.

### Example 20: Convert a JSON string into a Python object

``` python
import json

json_text = '{"name": "Anu", "age": 20, "active": true}'

student = json.loads(json_text)

print(student)
print(type(student))
print(student["name"])
```

**Output**

``` text
{'name': 'Anu', 'age': 20, 'active': True}
<class 'dict'>
Anu
```

`json.loads()` parses the JSON string and returns a Python dictionary.

## 11. Writing JSON with `json.dump()`

### Example 21: Save a dictionary into a JSON file

``` python
import json

student = {
    "name": "Sai",
    "roll_number": 101,
    "marks": [90, 85, 95]
}

with open("student.json", "w", encoding="utf-8") as file:
    json.dump(student, file, indent=4)

print("Student data saved.")
```

**Output**

``` text
Student data saved.
```

**File contents (`student.json`)**

``` json
{
    "name": "Sai",
    "roll_number": 101,
    "marks": [
        90,
        85,
        95
    ]
}
```

`json.dump(student, file)` writes JSON directly to the open file. The
`"w"` mode replaces previous file contents.

## 12. Reading JSON with `json.load()`

### Example 22: Load data from a JSON file

Using the `student.json` created in Example 21:

``` python
import json

with open("student.json", "r", encoding="utf-8") as file:
    student = json.load(file)

print(student)
print("Name:", student["name"])
print("Average:", sum(student["marks"]) / len(student["marks"]))
```

**Output**

``` text
{'name': 'Sai', 'roll_number': 101, 'marks': [90, 85, 95]}
Name: Sai
Average: 90.0
```

The JSON file is converted back into normal Python data: a dictionary
containing strings, integers, and a list.

## 13. Handling JSON Errors

A JSON file may be missing, empty, or contain invalid JSON. A reliable
application should handle these situations intentionally.

### Example 23: Handle missing and invalid JSON files

``` python
import json
from pathlib import Path


def load_data(filename):
    path = Path(filename)

    if not path.exists():
        print("Data file not found. Starting with empty data.")
        return []

    try:
        with path.open("r", encoding="utf-8") as file:
            return json.load(file)

    except json.JSONDecodeError:
        print("The JSON file is invalid.")
        return []

    except OSError as error:
        print("Could not read the file:", error)
        return []


students = load_data("students.json")
print("Students:", students)
```

**Output when the file does not exist**

``` text
Data file not found. Starting with empty data.
Students: []
```

**Explanation**

-   `Path.exists()` checks whether the path exists.
-   `json.load()` parses the file.
-   `JSONDecodeError` means the file contents are not valid JSON.
-   `OSError` covers operating-system file errors such as permission and
    read failures.

**Important design decision:** Returning an empty list after invalid
JSON is convenient for a small demonstration, but it can hide data
corruption. In a real application, preserve the original file, report
the problem clearly, and do not overwrite it automatically.

### Example 24: Save JSON safely using a temporary file

For a small local application, one improvement is to write the new data
to a temporary file first and then replace the old file after the write
succeeds.

``` python
import json
from pathlib import Path


def save_json(filename, data):
    path = Path(filename)
    temp_path = path.with_suffix(path.suffix + ".tmp")

    with temp_path.open("w", encoding="utf-8") as file:
        json.dump(data, file, indent=4)
        file.flush()

    temp_path.replace(path)


students = [
    {"name": "Sai", "roll_number": 101},
    {"name": "Anu", "roll_number": 102}
]

save_json("students.json", students)
print("Data saved.")
```

**Output**

``` text
Data saved.
```

This reduces the chance of leaving a partially written main file if
serialization or writing fails. It is not a substitute for backups,
database transactions, or a complete crash-safe storage design.

------------------------------------------------------------------------

## 14. Mini Project --- Student Management System with JSON Persistence

Now combine Day 2 OOP with Day 3 exception handling and file operations.

### Project features

-   Add a student.
-   Validate student name, roll number, and marks.
-   Prevent duplicate roll numbers.
-   Display all students.
-   Search for a student by roll number.
-   Update marks.
-   Delete a student.
-   Save student data to `students.json`.
-   Load saved data when the application starts.
-   Handle missing or invalid data files.

### Project folder structure

``` text
student_management/
│
├── main.py
├── students.py
└── students.json
```

For this lesson, you can also put the complete code below into one file
named `main.py`. The folder structure is a suggested organization for
later refactoring.

### Complete code

``` python
import json
from pathlib import Path


DATA_FILE = Path("students.json")


# ---------- Custom Exceptions ----------

class StudentError(Exception):
    """Base exception for student-related errors."""


class InvalidMarksError(StudentError):
    """Raised when marks are outside the valid range."""


class DuplicateRollNumberError(StudentError):
    """Raised when a roll number is already registered."""


class StudentNotFoundError(StudentError):
    """Raised when a requested student does not exist."""


# ---------- Student Class ----------

class Student:
    def __init__(self, name, roll_number, marks):
        self.name = name
        self.roll_number = int(roll_number)
        self._marks = []
        self.set_marks(marks)

    @property
    def marks(self):
        # Return a copy so callers cannot modify internal marks directly.
        return self._marks.copy()

    def set_marks(self, marks):
        if not isinstance(marks, list) or not marks:
            raise InvalidMarksError("Enter at least one mark.")

        if any(
            not isinstance(mark, (int, float))
            or isinstance(mark, bool)
            or mark < 0
            or mark > 100
            for mark in marks
        ):
            raise InvalidMarksError("Every mark must be between 0 and 100.")

        self._marks = list(marks)

    def average(self):
        return sum(self._marks) / len(self._marks)

    def to_dict(self):
        """Convert this object into JSON-serializable data."""
        return {
            "name": self.name,
            "roll_number": self.roll_number,
            "marks": self._marks
        }

    @classmethod
    def from_dict(cls, data):
        """Create a Student object from a dictionary."""
        return cls(
            data["name"],
            data["roll_number"],
            data["marks"]
        )

    def display(self):
        print(f"Name: {self.name}")
        print(f"Roll number: {self.roll_number}")
        print(f"Marks: {self._marks}")
        print(f"Average: {self.average():.2f}")


# ---------- Student Manager ----------

class StudentManager:
    def __init__(self, filename):
        self.filename = Path(filename)
        self.students = []
        self.load_students()

    def load_students(self):
        if not self.filename.exists():
            self.students = []
            return

        try:
            with self.filename.open("r", encoding="utf-8") as file:
                data = json.load(file)

            if not isinstance(data, list):
                raise ValueError("The student data must be a JSON list.")

            loaded_students = []
            seen_roll_numbers = set()

            for item in data:
                if not isinstance(item, dict):
                    raise ValueError("Each student record must be an object.")

                student = Student.from_dict(item)

                if student.roll_number in seen_roll_numbers:
                    raise ValueError("Duplicate roll number in data file.")

                seen_roll_numbers.add(student.roll_number)
                loaded_students.append(student)

            self.students = loaded_students

        except (json.JSONDecodeError, KeyError, TypeError, ValueError,
                StudentError) as error:
            raise ValueError(
                f"Could not load student data from {self.filename}: {error}"
            ) from error

        except OSError as error:
            raise OSError(
                f"Could not read {self.filename}: {error}"
            ) from error

    def save_students(self):
        data = [student.to_dict() for student in self.students]
        temp_file = self.filename.with_suffix(
            self.filename.suffix + ".tmp"
        )

        try:
            with temp_file.open("w", encoding="utf-8") as file:
                json.dump(data, file, indent=4)
                file.flush()

            temp_file.replace(self.filename)

        except OSError:
            # Do not silently report a successful save.
            raise

    def add_student(self, student):
        for existing in self.students:
            if existing.roll_number == student.roll_number:
                raise DuplicateRollNumberError(
                    f"Roll number {student.roll_number} already exists."
                )

        self.students.append(student)
        self.save_students()

    def find_student(self, roll_number):
        for student in self.students:
            if student.roll_number == roll_number:
                return student

        raise StudentNotFoundError(
            f"No student found with roll number {roll_number}."
        )

    def update_marks(self, roll_number, marks):
        student = self.find_student(roll_number)
        student.set_marks(marks)
        self.save_students()

    def delete_student(self, roll_number):
        student = self.find_student(roll_number)
        self.students.remove(student)
        self.save_students()

    def display_all(self):
        if not self.students:
            print("No student records found.")
            return

        for student in self.students:
            print("-" * 30)
            student.display()


# ---------- User Interface ----------

def main():
    try:
        manager = StudentManager(DATA_FILE)
    except (ValueError, OSError) as error:
        print("Unable to start safely:", error)
        print("The existing data file has not been replaced.")
        return

    while True:
        print("\n===== STUDENT MANAGEMENT SYSTEM =====")
        print("1. Add student")
        print("2. Display all students")
        print("3. Search student")
        print("4. Update marks")
        print("5. Delete student")
        print("6. Exit")

        choice = input("Enter your choice: ").strip()

        try:
            if choice == "1":
                name = input("Enter name: ").strip()
                if not name:
                    raise ValueError("Name cannot be empty.")

                roll_number = int(input("Enter roll number: "))
                marks_text = input(
                    "Enter marks separated by commas: "
                )
                marks = [
                    float(value.strip())
                    for value in marks_text.split(",")
                ]

                student = Student(name, roll_number, marks)
                manager.add_student(student)
                print("Student added and saved.")

            elif choice == "2":
                manager.display_all()

            elif choice == "3":
                roll_number = int(input("Enter roll number: "))
                student = manager.find_student(roll_number)
                student.display()

            elif choice == "4":
                roll_number = int(input("Enter roll number: "))
                marks_text = input(
                    "Enter new marks separated by commas: "
                )
                marks = [
                    float(value.strip())
                    for value in marks_text.split(",")
                ]

                manager.update_marks(roll_number, marks)
                print("Marks updated and saved.")

            elif choice == "5":
                roll_number = int(input("Enter roll number: "))
                manager.delete_student(roll_number)
                print("Student deleted and data saved.")

            elif choice == "6":
                print("Goodbye!")
                break

            else:
                print("Invalid menu choice.")

        except ValueError as error:
            print("Invalid input:", error)

        except StudentError as error:
            print("Student error:", error)

        except OSError as error:
            print("File operation failed:", error)


if __name__ == "__main__":
    main()
```

### Example run

Assume `students.json` does not exist yet.

``` text
===== STUDENT MANAGEMENT SYSTEM =====
1. Add student
2. Display all students
3. Search student
4. Update marks
5. Delete student
6. Exit
Enter your choice: 1
Enter name: Sai
Enter roll number: 101
Enter marks separated by commas: 90,85,95
Student added and saved.

===== STUDENT MANAGEMENT SYSTEM =====
1. Add student
2. Display all students
3. Search student
4. Update marks
5. Delete student
6. Exit
Enter your choice: 2
------------------------------
Name: Sai
Roll number: 101
Marks: [90.0, 85.0, 95.0]
Average: 90.00

===== STUDENT MANAGEMENT SYSTEM =====
1. Add student
2. Display all students
3. Search student
4. Update marks
5. Delete student
6. Exit
Enter your choice: 6
Goodbye!
```

### Example `students.json` after adding Sai

``` json
[
    {
        "name": "Sai",
        "roll_number": 101,
        "marks": [
            90.0,
            85.0,
            95.0
        ]
    }
]
```

### How persistence works

1.  When the application starts, `StudentManager` calls
    `load_students()`.
2.  `json.load()` reads the JSON file and returns Python dictionaries
    and lists.
3.  `Student.from_dict()` converts each dictionary into a `Student`
    object.
4.  When a student is added, updated, or deleted, `save_students()`
    converts the objects back to dictionaries.
5.  `json.dump()` writes the data to a temporary file.
6.  The temporary file replaces the main JSON file after the write
    succeeds.
7.  When you close and restart the application, the records are loaded
    again.

### Important limitations

-   JSON is suitable for a small learning project, not a
    high-concurrency production database.
-   This example does not provide file locking. Two copies of the
    program writing at the same time could overwrite one another.
-   Keep backups of important data.
-   The program intentionally stops if existing JSON data is invalid
    rather than silently replacing it with an empty list.
-   For a larger application, consider SQLite or PostgreSQL.

------------------------------------------------------------------------

## 15. Common Mistakes to Avoid

1.  **Using `"w"` when you mean to append:** `"w"` replaces the old
    contents; use `"a"` to append.
2.  **Forgetting to close files:** prefer `with open(...)`.
3.  **Catching every exception:** catch the specific errors you know how
    to handle.
4.  **Putting too much code inside `try`:** keep the protected section
    focused so you do not accidentally catch unrelated errors.
5.  **Confusing `json.load()` and `json.loads()`:** `load` reads from a
    file-like object; `loads` parses a string.
6.  **Confusing `json.dump()` and `json.dumps()`:** `dump` writes to a
    file-like object; `dumps` returns a string.
7.  **Trying to serialize a custom object directly:** convert it into
    dictionaries/lists first, for example with `to_dict()`.
8.  **Assuming a missing file is the same as an empty file:** handle
    `FileNotFoundError` and `JSONDecodeError` separately.
9.  **Silently replacing corrupted data:** preserve the original file
    and report the problem.
10. **Forgetting persistence after changes:** call the save method after
    successful add, update, and delete operations.

## 16. Practice Exercises

Attempt these without copying the examples.

### Beginner

1.  Ask the user for two integers and handle invalid input with
    `ValueError`.
2.  Build a division calculator that handles division by zero.
3.  Write a program using `try`, `except`, `else`, and `finally`.
4.  Create a text file and write five lines into it.
5.  Read a file and count the number of lines.
6.  Append a new task to a file without deleting existing tasks.

### Intermediate

7.  Write a function that raises `ValueError` if a password is shorter
    than eight characters.
8.  Create a custom `InvalidAgeError` exception.
9.  Read a JSON file containing a list of books and display their
    titles.
10. Save a Python dictionary to JSON and load it again.
11. Handle a missing file and invalid JSON separately.
12. Create a `Product` class with `to_dict()` and `from_dict()` methods.

### Advanced

13. Add a search-by-name feature to the Student Management System.
14. Add a feature to export all student records to a second JSON file.
15. Add input validation for duplicate roll numbers and invalid marks.
16. Modify the project so it preserves existing data if loading fails.
17. Add a confirmation step before deleting a student.
18. Add a backup file before replacing the main JSON file.

## 17. Mini Quiz

Try answering before checking the answers.

1.  What is the difference between a syntax error and an exception?
2.  What is the purpose of `try` and `except`?
3.  When does the `else` block execute?
4.  Does `finally` run when an exception occurs?
5.  How do you raise an exception manually?
6.  Why might you create a custom exception?
7.  What is the difference between file modes `"w"` and `"a"`?
8.  Why is `with open(...)` recommended?
9.  What is the difference between `json.load()` and `json.loads()`?
10. What is the difference between `json.dump()` and `json.dumps()`?
11. What exception is raised when JSON text is invalid?
12. Why do we convert a `Student` object into a dictionary before saving
    it as JSON?

### Answer key

1.  A syntax error prevents Python from parsing code; an exception
    occurs during execution.
2.  `try` contains code that may fail; `except` handles a matching
    exception.
3.  Only when the `try` block completes without an exception.
4.  Yes, `finally` normally executes as control leaves the `try`
    statement, including when an exception is propagating.
5.  Use `raise`, for example `raise ValueError("Invalid value")`.
6.  To represent application-specific error conditions clearly and
    handle them separately.
7.  `"w"` overwrites; `"a"` appends.
8.  It closes the file automatically when the block exits.
9.  `json.load()` reads from a file-like object; `json.loads()` parses a
    string.
10. `json.dump()` writes JSON to a file-like object; `json.dumps()`
    returns a JSON string.
11. `json.JSONDecodeError`.
12. The JSON encoder supports basic JSON-compatible data types, not
    arbitrary custom Python objects by default.

## 18. Day 3 Completion Checklist

-   [ ] I understand syntax errors and runtime exceptions.
-   [ ] I can use `try` and `except`.
-   [ ] I understand `else` and `finally`.
-   [ ] I can raise built-in exceptions with `raise`.
-   [ ] I can create and catch custom exceptions.
-   [ ] I can read, write, and append text files.
-   [ ] I use `with` to manage files.
-   [ ] I understand JSON objects, arrays, strings, numbers, booleans,
    and null.
-   [ ] I can use `json.dump()` and `json.load()`.
-   [ ] I understand `json.dumps()` and `json.loads()`.
-   [ ] I can handle missing files and invalid JSON.
-   [ ] I completed the Student Management System persistence feature.
-   [ ] I can close the program, restart it, and see previously saved
    student records.

## 19. Suggested 3-Hour Study Plan

  Time           Activity
  -------------- ---------------------------------------------------
  0--35 min      Exceptions, `try`, `except`, `else`, `finally`
  35--55 min     `raise` and custom exceptions
  55--65 min     Break
  65--100 min    File modes, reading, writing, appending, `with`
  100--130 min   JSON, `dump`, `load`, `dumps`, `loads`
  130--170 min   Add JSON persistence to Student Management System
  170--180 min   Test errors, restart the program, and review

## 20. Free Learning Resources

-   [Python Tutorial --- Errors and
    Exceptions](https://docs.python.org/3/tutorial/errors.html)
-   [Python Tutorial --- Reading and Writing
    Files](https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files)
-   [Python `open()`
    Documentation](https://docs.python.org/3/library/functions.html#open)
-   [Python `json` Module
    Documentation](https://docs.python.org/3/library/json.html)
-   [Python `pathlib`
    Documentation](https://docs.python.org/3/library/pathlib.html)
-   [Corey Schafer --- Python File Objects YouTube
    search](https://www.youtube.com/results?search_query=Corey+Schafer+Python+file+objects)
-   [freeCodeCamp --- Python Exceptions and File Handling YouTube
    search](https://www.youtube.com/results?search_query=freeCodeCamp+Python+exceptions+file+handling+JSON)

## 21. What Comes Next --- Day 4

Day 4 focuses on organizing Python code into reusable modules and
packages:

-   Importing modules with `import` and `from ... import`.
-   Creating your own modules.
-   Organizing code into packages.
-   Understanding `__name__ == "__main__"`.
-   Creating virtual environments with `venv`.
-   Installing and managing packages with `pip`.
-   Using `requirements.txt`.

------------------------------------------------------------------------

**Day 3 target:** Build a Student Management System that saves records
to JSON, loads them on restart, and handles invalid input and file
errors without losing existing data.
