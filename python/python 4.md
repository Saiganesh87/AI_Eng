# Python 4 --- Modules, Packages, Virtual Environments, and pip

> **Day 4 of the Python learning roadmap**\
> Focus: Organizing Python code into reusable modules and packages,
> understanding imports, using `__name__ == "__main__"`, creating
> virtual environments, and managing dependencies with `pip`.

## Learning objectives

By the end of this lesson, you should be able to:

-   Explain why modules and packages are useful.
-   Import complete modules and selected functions.
-   Create and use your own Python modules.
-   Organize code into packages with `__init__.py`.
-   Understand `__name__` and the `if __name__ == "__main__":` pattern.
-   Create, activate, and deactivate a virtual environment.
-   Install, inspect, and uninstall packages using `pip`.
-   Record project dependencies in `requirements.txt`.
-   Organize the Student Management System into multiple files.

> Examples use Python 3. Commands are shown for Windows PowerShell and,
> where useful, macOS/Linux. Run terminal commands from the project
> directory unless stated otherwise.

------------------------------------------------------------------------

## 1. Why Do We Need Modules?

As a program grows, keeping every class and function in one file becomes
difficult. It is harder to find code, test individual parts, and reuse
functionality.

A **module** is a Python file (`.py`) containing code such as functions,
classes, and variables.

For example:

``` text
project/
│
├── main.py
├── calculator.py
└── messages.py
```

Here, `calculator.py` and `messages.py` are modules that can be imported
by `main.py`.

### Benefits of modules

1.  **Reusability:** use the same function in multiple programs.
2.  **Organization:** keep related functionality together.
3.  **Maintainability:** smaller files are easier to understand and
    update.
4.  **Testing:** individual modules can be tested independently.
5.  **Collaboration:** team members can work on separate parts of a
    project.

## 2. Importing Modules

Python includes many built-in modules. You can use them with the
`import` statement.

### Example 1: Import a complete module

``` python
import math

print(math.sqrt(25))
print(math.pi)
print(math.factorial(5))
```

**Output**

``` text
5.0
3.141592653589793
120
```

**Explanation**

-   `import math` loads the `math` module.
-   Use `math.function_name()` to access its functions.
-   `sqrt()` calculates a square root.
-   `pi` is a constant.
-   `factorial()` calculates a factorial.

### Example 2: Import selected names

``` python
from math import sqrt, pi

print(sqrt(81))
print(pi)
```

**Output**

``` text
9.0
3.141592653589793
```

You can use `sqrt()` and `pi` directly because they were imported by
name.

### Example 3: Use an alias

``` python
import math as m

print(m.sqrt(144))
print(m.ceil(4.2))
```

**Output**

``` text
12.0
5
```

`as m` gives the imported module a shorter local name.

### Example 4: Import all names (usually avoid this)

``` python
from math import *

print(sqrt(49))
print(floor(4.9))
```

**Output**

``` text
7.0
4
```

Although this works, `from module import *` is usually discouraged. It
can make it unclear where a name came from and can cause naming
conflicts. Prefer `import math` or explicitly import the names you need.

## 3. Create Your Own Python Module

Let's create a module containing reusable calculator functions.

### Step 1: Create `calculator.py`

``` python
def add(a, b):
    return a + b


def subtract(a, b):
    return a - b


def multiply(a, b):
    return a * b


def divide(a, b):
    if b == 0:
        raise ValueError("Cannot divide by zero.")
    return a / b
```

### Step 2: Create `main.py` in the same folder

``` python
import calculator

print(calculator.add(10, 5))
print(calculator.subtract(10, 5))
print(calculator.multiply(10, 5))
print(calculator.divide(10, 5))
```

### Folder structure

``` text
calculator_project/
│
├── main.py
└── calculator.py
```

### Run the program

Open a terminal in `calculator_project` and run:

``` powershell
python main.py
```

**Output**

``` text
15
5
50
2.0
```

**Explanation**

Python can find `calculator.py` because it is in the same project
directory as `main.py`. The import makes its functions available through
the `calculator` name.

### Example 5: Import one function from your module

``` python
from calculator import add, multiply

print(add(20, 30))
print(multiply(4, 5))
```

**Output**

``` text
50
20
```

## 4. The `__name__` Variable

Every Python module has a special variable named `__name__`.

-   When a file is run directly, its `__name__` is set to `"__main__"`.
-   When a file is imported as a module, its `__name__` is usually set
    to the module's import name.

### Example 6: Check `__name__`

Create `identity.py`:

``` python
print("The value of __name__ is:", __name__)
```

Run it directly:

``` powershell
python identity.py
```

**Output**

``` text
The value of __name__ is: __main__
```

Now create `main.py`:

``` python
import identity

print("Main file is running.")
```

Run:

``` powershell
python main.py
```

**Output**

``` text
The value of __name__ is: identity
Main file is running.
```

The module's top-level print statement runs during import, and its
`__name__` is `identity`.

## 5. Why Use `if __name__ == "__main__":`?

This condition lets a file provide reusable functions while keeping its
standalone program execution separate from importing it.

### Example 7: A reusable module with a main guard

Create `greetings.py`:

``` python
def greet(name):
    return f"Hello, {name}!"


def main():
    print(greet("Sai"))


if __name__ == "__main__":
    main()
```

Run the file directly:

``` powershell
python greetings.py
```

**Output**

``` text
Hello, Sai!
```

Now create `app.py`:

``` python
import greetings

print(greetings.greet("Anu"))
```

Run:

``` powershell
python app.py
```

**Output**

``` text
Hello, Anu!
```

The `main()` function in `greetings.py` does not run during the import
because the condition is false in that context.

**Remember:** The main guard is not required in every Python file. It is
useful when a file should be both importable and runnable as a script.

## 6. Packages

A **package** organizes related modules into a directory hierarchy.

For example:

``` text
my_project/
│
├── main.py
│
└── utilities/
    ├── __init__.py
    ├── calculator.py
    └── messages.py
```

Here:

-   `utilities` is a package.
-   `calculator.py` and `messages.py` are modules inside that package.
-   `__init__.py` can be used to mark and initialize a regular package.

Modern Python also supports namespace packages without `__init__.py`,
but a regular `__init__.py` package is a clear structure for learning
and many applications.

### Step 1: Create `utilities/calculator.py`

``` python
def add(a, b):
    return a + b


def multiply(a, b):
    return a * b
```

### Step 2: Create `utilities/messages.py`

``` python
def welcome(name):
    return f"Welcome, {name}!"
```

### Step 3: Create `utilities/__init__.py`

It can be empty:

``` python
# utilities package
```

### Step 4: Import from the package in `main.py`

``` python
from utilities.calculator import add, multiply
from utilities.messages import welcome

print(add(10, 20))
print(multiply(5, 6))
print(welcome("Sai"))
```

**Output**

``` text
30
30
Welcome, Sai!
```

### Alternative: Import the module

``` python
from utilities import calculator

print(calculator.add(7, 8))
```

**Output**

``` text
15
```

## 7. Absolute and Relative Imports

An **absolute import** starts from the package's top-level import name.

``` python
from utilities.calculator import add
```

A **relative import** uses dots to refer to modules within the current
package.

For example, inside `utilities/report.py`:

``` python
from .calculator import add


def total_with_tax(amount, tax):
    return add(amount, tax)
```

The single dot means "from the current package."

Relative imports are intended for code running as part of a package.
Running `report.py` directly as a standalone script may fail because
Python does not know its package context. Prefer running the application
from its project root as a module when needed.

## 8. Useful Built-in Modules

Python's standard library contains many modules. You do not need to
install these separately.

  Module          Common use
  --------------- -----------------------------------------
  `math`          Mathematical functions
  `random`        Random selections and numbers
  `datetime`      Dates and times
  `os`            Operating-system interfaces
  `pathlib`       File-system paths
  `json`          JSON parsing and serialization
  `sys`           Python runtime and command-line details
  `statistics`    Basic statistical calculations
  `collections`   Specialized container types
  `logging`       Application logs

### Example 8: Use `datetime`

``` python
from datetime import datetime

now = datetime.now()

print(now.strftime("%d-%m-%Y"))
```

**Sample output**

``` text
10-12-2026
```

The actual output depends on the date and time when you run it.

### Example 9: Use `random`

``` python
import random

number = random.randint(1, 10)
print(number)
```

**Sample output**

``` text
7
```

The output can be any integer from 1 through 10.

------------------------------------------------------------------------

## 9. What Is a Virtual Environment?

A **virtual environment** is an isolated Python environment for a
project. It allows each project to have its own installed third-party
packages.

Imagine two projects:

-   Project A needs version 1 of a library.
-   Project B needs version 2 of the same library.

Installing both versions into one shared environment can cause
conflicts. Separate virtual environments help avoid this.

### Why use virtual environments?

1.  Keep project dependencies isolated.
2.  Avoid conflicts between package versions.
3.  Make projects easier to reproduce.
4.  Avoid installing every package globally.
5.  Keep project setup cleaner for collaboration.

Python includes the `venv` module for creating virtual environments.

## 10. Create a Virtual Environment

First create a project directory:

``` powershell
mkdir python_day4
cd python_day4
```

Create a virtual environment named `.venv`:

``` powershell
python -m venv .venv
```

**What happens?**

Python creates a `.venv` directory containing the environment's Python
executable and supporting files.

Suggested structure:

``` text
python_day4/
│
└── .venv/
    ├── Include/
    ├── Lib/
    ├── Scripts/
    └── pyvenv.cfg
```

The exact contents vary by operating system and Python version.

## 11. Activate a Virtual Environment

### Windows PowerShell

``` powershell
.venv\Scripts\Activate.ps1
```

### Windows Command Prompt

``` cmd
.venv\Scripts\activate.bat
```

### macOS/Linux

``` bash
source .venv/bin/activate
```

After activation, your terminal prompt commonly displays the environment
name:

``` text
(.venv) PS C:\Projects\python_day4>
```

The prompt is an indicator that the environment is active.

### If PowerShell blocks activation

On some Windows systems, PowerShell's execution policy may prevent the
activation script from running.

You can use the current-user policy option if appropriate for your
machine:

``` powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Review your organization's device policies before changing execution
settings. Alternatively, use Command Prompt activation or invoke the
environment's Python executable directly:

``` powershell
.\.venv\Scripts\python.exe --version
```

## 12. Check Which Python Is Active

With the virtual environment activated, run:

``` powershell
python --version
python -c "import sys; print(sys.executable)"
```

**Sample output**

``` text
Python 3.13.1
C:\Projects\python_day4\.venv\Scripts\python.exe
```

The version and path depend on your installation. The important point is
that the executable path should point inside `.venv`.

On Windows, you can also run:

``` powershell
where.exe python
```

On macOS/Linux:

``` bash
which python
```

## 13. Deactivate a Virtual Environment

When you finish working in the environment:

``` powershell
deactivate
```

The `(.venv)` marker should disappear from your terminal prompt.

Deactivation does not delete the environment. You can activate it again
later.

## 14. What Is pip?

`pip` is Python's package installer. It installs and manages third-party
packages from package indexes such as the Python Package Index (PyPI).

A **package** is reusable software that you can install into your Python
environment.

Examples include:

-   `requests` --- HTTP requests.
-   `fastapi` --- API development.
-   `numpy` --- numerical computing.
-   `pandas` --- data analysis.
-   `pytest` --- testing.

Use `python -m pip` so that pip runs under the Python interpreter you
selected. This helps avoid installing a package into a different Python
installation.

## 15. Common pip Commands

Run these commands while your intended virtual environment is activated.

### Check pip version

``` powershell
python -m pip --version
```

**Sample output**

``` text
pip 25.0.1 from ... (python 3.13)
```

Exact version and path will vary.

### Install a package

``` powershell
python -m pip install requests
```

**Typical result**

``` text
Successfully installed requests-...
```

The exact version and output depend on the current package release and
environment.

### Install a specific version

``` powershell
python -m pip install requests==2.32.3
```

This asks pip to install that exact version, subject to Python
compatibility and package availability.

### Upgrade a package

``` powershell
python -m pip install --upgrade requests
```

### Uninstall a package

``` powershell
python -m pip uninstall requests
```

pip asks for confirmation before uninstalling.

### List installed packages

``` powershell
python -m pip list
```

### Show details about a package

``` powershell
python -m pip show requests
```

### Check dependency consistency

``` powershell
python -m pip check
```

This checks whether installed packages have compatible declared
dependencies.

## 16. Test an Installed Package

After installing `requests`, create `test_requests.py`:

``` python
import requests

response = requests.get("https://example.com", timeout=10)

print("Status code:", response.status_code)
print("Content type:", response.headers.get("content-type"))
```

**Typical output**

``` text
Status code: 200
Content type: text/html
```

This example requires an internet connection. The response status and
headers can vary depending on network conditions and the remote server.

## 17. What Is `requirements.txt`?

A `requirements.txt` file records project dependencies so that another
developer can install the packages required by the project.

### Create it from the active environment

``` powershell
python -m pip freeze > requirements.txt
```

This writes installed packages and their versions to `requirements.txt`.

**Example contents**

``` text
certifi==2025.1.31
charset-normalizer==3.4.1
idna==3.10
requests==2.32.3
urllib3==2.3.0
```

These are illustrative versions. Your file may contain different
versions and additional dependencies.

### Install dependencies from `requirements.txt`

On another machine, or in a fresh environment:

``` powershell
python -m pip install -r requirements.txt
```

This asks pip to install the listed requirements.

### Add a dependency manually

A small project might use a file like this:

``` text
requests==2.32.3
```

You can also use version ranges, for example:

``` text
requests>=2.31,<3.0
```

For reproducible learning projects, exact pins can be useful. For
libraries and applications with complex dependency management, consider
dedicated tools as your needs grow.

## 18. Recommended Project Structure

A clean Python project might look like this:

``` text
student_management/
│
├── .venv/
│
├── main.py
├── requirements.txt
├── README.md
│
├── data/
│   └── students.json
│
└── student_app/
    ├── __init__.py
    ├── models.py
    ├── manager.py
    └── storage.py
```

**What belongs where?**

  File or folder       Responsibility
  -------------------- ------------------------------------------------
  `main.py`            Starts the application and handles the menu
  `models.py`          Defines the `Student` class and related models
  `manager.py`         Adds, searches, updates, and deletes students
  `storage.py`         Loads and saves JSON data
  `data/`              Stores application data
  `.venv/`             Local virtual environment; do not commit it
  `requirements.txt`   Records dependencies
  `README.md`          Explains setup and usage
  `__init__.py`        Marks and optionally initializes the package

Do not commit `.venv/` to Git. It is environment-specific and can be
recreated from the project setup instructions and dependency file.

------------------------------------------------------------------------

## 19. Practical Project --- Organize Student Management System into Modules

In Day 3, the Student Management System was written in one file. Now
split its responsibilities into modules.

### Folder structure

``` text
student_management/
│
├── main.py
├── requirements.txt
│
├── data/
│   └── students.json
│
└── student_app/
    ├── __init__.py
    ├── models.py
    ├── manager.py
    └── storage.py
```

This version uses only Python's standard library, so it does not require
third-party packages.

### File 1: `student_app/models.py`

``` python
class Student:
    def __init__(self, name, roll_number, marks):
        self.name = name
        self.roll_number = int(roll_number)
        self._marks = []
        self.set_marks(marks)

    @property
    def marks(self):
        return self._marks.copy()

    def set_marks(self, marks):
        if not isinstance(marks, list) or not marks:
            raise ValueError("At least one mark is required.")

        if any(
            not isinstance(mark, (int, float))
            or isinstance(mark, bool)
            or mark < 0
            or mark > 100
            for mark in marks
        ):
            raise ValueError("Marks must be between 0 and 100.")

        self._marks = list(marks)

    def average(self):
        return sum(self._marks) / len(self._marks)

    def to_dict(self):
        return {
            "name": self.name,
            "roll_number": self.roll_number,
            "marks": self._marks
        }

    @classmethod
    def from_dict(cls, data):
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
```

### File 2: `student_app/storage.py`

``` python
import json
from pathlib import Path

from .models import Student


class StudentStorage:
    def __init__(self, filename):
        self.filename = Path(filename)

    def load(self):
        if not self.filename.exists():
            return []

        with self.filename.open("r", encoding="utf-8") as file:
            data = json.load(file)

        if not isinstance(data, list):
            raise ValueError("Student data must be a JSON list.")

        return [Student.from_dict(item) for item in data]

    def save(self, students):
        self.filename.parent.mkdir(parents=True, exist_ok=True)

        data = [student.to_dict() for student in students]
        temp_file = self.filename.with_suffix(
            self.filename.suffix + ".tmp"
        )

        with temp_file.open("w", encoding="utf-8") as file:
            json.dump(data, file, indent=4)
            file.flush()

        temp_file.replace(self.filename)
```

### File 3: `student_app/manager.py`

``` python
from .models import Student
from .storage import StudentStorage


class StudentManager:
    def __init__(self, filename):
        self.storage = StudentStorage(filename)
        self.students = self.storage.load()

    def add_student(self, name, roll_number, marks):
        if any(
            student.roll_number == int(roll_number)
            for student in self.students
        ):
            raise ValueError("Duplicate roll number.")

        student = Student(name, roll_number, marks)
        self.students.append(student)
        self.storage.save(self.students)

    def find_student(self, roll_number):
        for student in self.students:
            if student.roll_number == int(roll_number):
                return student

        raise ValueError("Student not found.")

    def display_all(self):
        if not self.students:
            print("No student records found.")
            return

        for student in self.students:
            print("-" * 25)
            student.display()
```

### File 4: `student_app/__init__.py`

``` python
# Student management application package.
```

### File 5: `main.py`

``` python
from student_app.manager import StudentManager


def main():
    manager = StudentManager("data/students.json")

    while True:
        print("\n1. Add student")
        print("2. Display students")
        print("3. Search student")
        print("4. Exit")

        choice = input("Choose an option: ").strip()

        try:
            if choice == "1":
                name = input("Name: ").strip()
                roll_number = int(input("Roll number: "))
                marks = [
                    float(value.strip())
                    for value in input(
                        "Marks separated by commas: "
                    ).split(",")
                ]

                manager.add_student(name, roll_number, marks)
                print("Student saved.")

            elif choice == "2":
                manager.display_all()

            elif choice == "3":
                roll_number = int(input("Roll number: "))
                student = manager.find_student(roll_number)
                student.display()

            elif choice == "4":
                print("Goodbye!")
                break

            else:
                print("Invalid choice.")

        except (ValueError, OSError) as error:
            print("Error:", error)


if __name__ == "__main__":
    main()
```

### File 6: `requirements.txt`

This project uses only the standard library. Therefore, it can have an
empty `requirements.txt` file for now. You do not need to install
`json`, `pathlib`, or other standard-library modules with pip.

### Run the project

Open the terminal in the `student_management` root directory:

``` powershell
python main.py
```

**Sample output**

``` text
1. Add student
2. Display students
3. Search student
4. Exit
Choose an option: 1
Name: Sai
Roll number: 101
Marks separated by commas: 90,85,95
Student saved.

1. Add student
2. Display students
3. Search student
4. Exit
Choose an option: 2
-------------------------
Name: Sai
Roll number: 101
Marks: [90.0, 85.0, 95.0]
Average: 90.00
```

### What did you learn from this project?

-   `models.py` contains the data model.
-   `storage.py` handles JSON persistence.
-   `manager.py` contains student-management operations.
-   `main.py` handles the user interface.
-   `__init__.py` makes `student_app` a regular package.
-   Relative imports such as `from .models import Student` work because
    the code is imported as part of the package.
-   The `if __name__ == "__main__":` guard makes the entry point clear.

This is a learning-sized structure. Larger applications may separate
validation, configuration, tests, API routes, and database access into
additional modules.

------------------------------------------------------------------------

## 20. Common Mistakes to Avoid

1.  **Naming your file after a standard-library module:** avoid names
    such as `json.py`, `random.py`, `math.py`, or `requests.py`. They
    can shadow the real module.
2.  **Running a package module from the wrong directory:** run commands
    from the project root so Python can resolve imports.
3.  **Using `from module import *`:** explicit imports make dependencies
    easier to understand.
4.  **Forgetting to activate the environment:** packages may be
    installed into a different Python installation.
5.  **Using `pip` from the wrong interpreter:** prefer `python -m pip`.
6.  **Committing `.venv/` to Git:** virtual environments should
    generally be recreated, not shared as repository contents.
7.  **Forgetting to update `requirements.txt`:** record dependencies
    after installing or changing them.
8.  **Putting all application logic in `main.py`:** move reusable
    functionality into focused modules.
9.  **Using relative imports in a script run directly:**
    package-relative imports require package context.
10. **Assuming every package needs pip:** Python's standard library is
    already included with Python.

## 21. Practice Exercises

Try these without copying the examples.

### Beginner

1.  Import `math` and calculate the square root, factorial, and ceiling
    of a number.
2.  Create a module named `temperature.py` with Celsius-to-Fahrenheit
    and Fahrenheit-to-Celsius functions.
3.  Import those functions into `main.py` and display the converted
    values.
4.  Create a module with a `greet()` function and a `main()` function.
    Use the main guard.
5.  Create a package named `utilities` with separate `calculator.py` and
    `messages.py` modules.

### Intermediate

6.  Create a virtual environment for a new project.
7.  Activate it and print `sys.executable` to confirm which Python is
    running.
8.  Install `requests`, inspect it with `pip show`, and uninstall it.
9.  Generate a `requirements.txt` file from an environment.
10. Recreate a fresh environment and install from `requirements.txt`.
11. Refactor the Day 3 Student Management System into `models.py`,
    `manager.py`, and `storage.py`.

### Advanced

12. Add a `config.py` module for application settings.
13. Add a `tests/` directory and write tests for student validation.
14. Create a package with two subpackages and use absolute imports
    between them.
15. Add a `README.md` explaining environment creation, activation,
    dependency installation, and how to run the project.
16. Add `.venv/` and Python cache files to `.gitignore`.

## 22. Mini Quiz

Try answering before checking the answer key.

1.  What is a Python module?
2.  What is a Python package?
3.  What is the difference between `import math` and
    `from math import sqrt`?
4.  What does `__name__` contain when a file runs directly?
5.  Why use `if __name__ == "__main__":`?
6.  What is a virtual environment?
7.  Why should each project have its own environment?
8.  What does `python -m pip install requests` do?
9.  What is the purpose of `requirements.txt`?
10. Why should `.venv/` usually not be committed to Git?
11. What does `__init__.py` do in a regular package?
12. Why should you run package applications from the project root?

### Answer key

1.  A Python file containing reusable code such as functions, classes,
    and variables.
2.  A directory that organizes related modules and subpackages.
3.  `import math` imports the module namespace; `from math import sqrt`
    imports a specific name.
4.  `"__main__"`.
5.  It prevents the standalone entry-point code from running when the
    file is imported.
6.  An isolated Python environment with its own installed packages.
7.  To avoid dependency conflicts and keep each project's dependencies
    separate.
8.  It installs the `requests` package using the pip associated with the
    selected Python interpreter.
9.  It records dependencies so they can be installed in another
    environment.
10. It is environment-specific, can be large, and can be recreated.
11. It marks and can initialize a regular Python package.
12. It helps Python resolve the package and its imports consistently.

## 23. Day 4 Completion Checklist

-   [ ] I understand modules and packages.
-   [ ] I can use `import`, `from ... import`, and aliases.
-   [ ] I can create and import my own module.
-   [ ] I understand `__name__`.
-   [ ] I can use the main guard.
-   [ ] I can create a package with `__init__.py`.
-   [ ] I understand absolute and relative imports.
-   [ ] I can create a virtual environment with `venv`.
-   [ ] I can activate and deactivate it.
-   [ ] I can confirm which Python interpreter is active.
-   [ ] I can install, inspect, upgrade, and uninstall packages with
    pip.
-   [ ] I can create and install from `requirements.txt`.
-   [ ] I refactored the Student Management System into multiple
    modules.
-   [ ] I know why `.venv/` should not be committed to Git.

## 24. Suggested 3-Hour Study Plan

  Time           Activity
  -------------- -------------------------------------------
  0--30 min      Built-in modules and import syntax
  30--55 min     Create your own modules
  55--65 min     Break
  65--90 min     Packages, imports, and main guard
  90--120 min    Create and activate a virtual environment
  120--145 min   pip commands and `requirements.txt`
  145--175 min   Refactor Student Management System
  175--180 min   Review and explain the project structure

## 25. Free Learning Resources

-   [Python Tutorial ---
    Modules](https://docs.python.org/3/tutorial/modules.html)
-   [Python Tutorial ---
    Packages](https://docs.python.org/3/tutorial/modules.html#packages)
-   [Python `venv`
    Documentation](https://docs.python.org/3/library/venv.html)
-   [Python Packaging User Guide](https://packaging.python.org/)
-   [pip User Guide](https://pip.pypa.io/en/stable/user_guide/)
-   [Python `sys` Module](https://docs.python.org/3/library/sys.html)
-   [Corey Schafer --- Python Modules and Packages YouTube
    search](https://www.youtube.com/results?search_query=Corey+Schafer+Python+modules+packages)
-   [freeCodeCamp --- Python Virtual Environments and pip YouTube
    search](https://www.youtube.com/results?search_query=freeCodeCamp+Python+virtual+environments+pip)

## 26. What Comes Next --- Day 5

Day 5 focuses on more advanced Python concepts that are useful in
backend and AI engineering:

-   Type hints and annotations.
-   `*args` and `**kwargs` review.
-   Decorators.
-   Iterators and iterables.
-   Generators and `yield`.
-   Context managers.
-   Practical examples of where these features appear in Python backend
    code.

------------------------------------------------------------------------

**Day 4 target:** Create a clean multi-file Python project, run it
inside a virtual environment, and document its dependencies. Be able to
explain how Python finds and imports your modules.
