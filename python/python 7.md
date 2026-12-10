# Python Day 7 --- Week 1 Revision & Final Mini-Project

## Goal

Build a complete **Student Management System** using only Python's
standard library. This project combines the skills from Days 1--6:

-   Variables, data types, operators, conditions, loops and collections
-   Functions, arguments, return values and comprehensions
-   Classes, objects, encapsulation, properties and methods
-   Exceptions and custom exceptions
-   File handling, JSON and `pathlib`
-   Modules, packages, virtual environments and `pip`
-   Type hints, decorators, generators and context managers
-   Git, GitHub, Linux basics, logging, debugging and unit testing

By the end, the application should let a user add, list, search, update
and delete students; persist records in JSON; validate input; log
important events; and run automated tests.

------------------------------------------------------------------------

## 1. Week 1 revision map

  -----------------------------------------------------------------------
  Day                     Main topics             Where they appear in
                                                  this project
  ----------------------- ----------------------- -----------------------
  1                       Variables, conditions,  CLI menu, student
                          loops, collections,     records, validation
                          functions               

  2                       Classes, objects, OOP,  `Student`,
                          inheritance,            `StudentManager`
                          encapsulation           

  3                       Exceptions, files, JSON Storage layer and
                                                  custom errors

  4                       Modules, packages,      Project structure and
                          venv, pip               imports

  5                       Type hints, decorators, Typed methods,
                          generators, context     generator listing,
                          managers                logging decorator

  6                       Git, Linux, logging,    Git workflow, log file,
                          debugging, testing      `unittest`
  -----------------------------------------------------------------------

### Quick revision prompts

Try to explain these without looking at your notes:

1.  What is the difference between a list and a tuple?
2.  What does a function's `return` statement do?
3.  What is the difference between a class and an object?
4.  Why should a program catch a specific exception rather than every
    exception?
5.  What is the purpose of `with open(...)`?
6.  What is the difference between `json.dump()` and `json.dumps()`?
7.  Why use `if __name__ == "__main__":`?
8.  What is a virtual environment?
9.  What is the difference between an iterable and an iterator?
10. What does a generator's `yield` statement do?
11. Why use `logging` instead of relying only on `print()`?
12. What is the purpose of a unit test?

------------------------------------------------------------------------

## 2. Project requirements

### Functional requirements

The program must:

-   Add a student with a name, unique roll number and marks.
-   Reject blank names, duplicate roll numbers and marks outside 0--100.
-   List all students.
-   Search for a student by roll number.
-   Update a student's marks.
-   Delete a student.
-   Calculate each student's average and grade.
-   Save changes to a JSON file.
-   Load existing records when the program starts.
-   Log important events and errors.
-   Have automated tests for the model, manager and storage.

### Grade rule used in this project

      Average Grade
  ----------- -------
      90--100 A
    80--89.99 B
    70--79.99 C
    60--69.99 D
     Below 60 F

This is an example grading policy for the project, not a universal
academic grading standard.

------------------------------------------------------------------------

## 3. Project structure

Create this structure:

``` text
student_management/
├── .gitignore
├── README.md
├── main.py
├── data/
│   └── students.json
├── logs/
└── student_app/
    ├── __init__.py
    ├── exceptions.py
    ├── models.py
    ├── storage.py
    └── manager.py
└── tests/
    ├── __init__.py
    ├── test_models.py
    ├── test_manager.py
    └── test_storage.py
```

The application creates the `data/` and `logs/` directories when needed.
You can begin with an empty `students.json` containing `[]`, or let the
storage class create it.

### File responsibilities

-   `exceptions.py`: application-specific exception classes.
-   `models.py`: the `Student` class and its validation.
-   `storage.py`: JSON loading and saving.
-   `manager.py`: student operations and business rules.
-   `main.py`: user interface, logging setup and application entry
    point.
-   `tests/`: automated tests.

------------------------------------------------------------------------

## 4. Create and activate a virtual environment

Open a terminal in the directory where you want the project.

``` bash
mkdir student_management
cd student_management
python -m venv .venv
```

### Windows PowerShell

``` powershell
.venv\Scripts\Activate.ps1
```

### Windows Command Prompt

``` cmd
.venv\Scripts\activate.bat
```

### macOS or Linux

``` bash
source .venv/bin/activate
```

Verify Python:

``` bash
python --version
```

This project uses only the Python standard library, so no third-party
package installation is required.

------------------------------------------------------------------------

## 5. Implement the application

### 5.1 `student_app/exceptions.py`

``` python
class StudentError(Exception):
    """Base exception for student application errors."""


class InvalidStudentError(StudentError):
    """Raised when student information is invalid."""


class InvalidMarksError(InvalidStudentError):
    """Raised when marks are outside the allowed range."""


class DuplicateRollNumberError(StudentError):
    """Raised when a roll number already exists."""


class StudentNotFoundError(StudentError):
    """Raised when a requested student does not exist."""


class StorageError(StudentError):
    """Raised when student data cannot be safely loaded or saved."""
```

**Why create custom exceptions?**

They make errors meaningful to the rest of your program. The CLI can
tell the user that a student was not found without confusing that
situation with a file-system failure.

### 5.2 `student_app/models.py`

``` python
from dataclasses import dataclass
from typing import Any

from .exceptions import InvalidMarksError, InvalidStudentError


@dataclass
class Student:
    name: str
    roll_number: str
    marks: list[float]

    def __post_init__(self) -> None:
        self.name = self.name.strip()
        self.roll_number = self.roll_number.strip()

        if not self.name:
            raise InvalidStudentError("Student name cannot be empty.")

        if not self.roll_number:
            raise InvalidStudentError("Roll number cannot be empty.")

        if not isinstance(self.marks, list) or not self.marks:
            raise InvalidStudentError("Provide at least one mark.")

        cleaned_marks: list[float] = []

        for mark in self.marks:
            if isinstance(mark, bool) or not isinstance(mark, (int, float)):
                raise InvalidMarksError("Marks must be numeric.")

            numeric_mark = float(mark)

            if not 0 <= numeric_mark <= 100:
                raise InvalidMarksError("Each mark must be between 0 and 100.")

            cleaned_marks.append(numeric_mark)

        self.marks = cleaned_marks

    @property
    def average(self) -> float:
        return sum(self.marks) / len(self.marks)

    @property
    def grade(self) -> str:
        average = self.average

        if average >= 90:
            return "A"
        if average >= 80:
            return "B"
        if average >= 70:
            return "C"
        if average >= 60:
            return "D"
        return "F"

    def update_marks(self, marks: list[float]) -> None:
        # Reuse the same validation rules as student creation.
        validated = Student(self.name, self.roll_number, marks)
        self.marks = validated.marks

    def to_dict(self) -> dict[str, Any]:
        return {
            "name": self.name,
            "roll_number": self.roll_number,
            "marks": self.marks,
        }

    @classmethod
    def from_dict(cls, data: dict[str, Any]) -> "Student":
        try:
            return cls(
                name=data["name"],
                roll_number=data["roll_number"],
                marks=data["marks"],
            )
        except (KeyError, TypeError) as exc:
            raise InvalidStudentError("Student record has an invalid structure.") from exc
```

**Concepts used:**

-   `@dataclass` reduces repetitive initialization code.
-   `__post_init__` validates data after dataclass initialization.
-   `@property` exposes calculated values like attributes.
-   `@classmethod` provides an alternate constructor.
-   Type hints document expected input and output types.

Type hints help tools and readers, but Python does not automatically
enforce every annotation at runtime. The explicit checks above perform
the validation.

### 5.3 `student_app/storage.py`

``` python
import json
import os
from pathlib import Path

from .exceptions import InvalidStudentError, StorageError
from .models import Student


class StudentStorage:
    def __init__(self, file_path: str | Path) -> None:
        self.file_path = Path(file_path)

    def load(self) -> list[Student]:
        if not self.file_path.exists():
            return []

        try:
            with self.file_path.open("r", encoding="utf-8") as file:
                raw_data = json.load(file)

            if not isinstance(raw_data, list):
                raise StorageError("The JSON root must be a list.")

            students: list[Student] = []
            seen_roll_numbers: set[str] = set()

            for record in raw_data:
                if not isinstance(record, dict):
                    raise StorageError("A student record is not a JSON object.")

                student = Student.from_dict(record)

                if student.roll_number in seen_roll_numbers:
                    raise StorageError("Duplicate roll number found in saved data.")

                seen_roll_numbers.add(student.roll_number)
                students.append(student)

            return students

        except (json.JSONDecodeError, OSError, InvalidStudentError) as exc:
            raise StorageError(f"Could not load student data: {exc}") from exc

    def save(self, students: list[Student]) -> None:
        self.file_path.parent.mkdir(parents=True, exist_ok=True)
        temporary_path = self.file_path.with_suffix(
            self.file_path.suffix + ".tmp"
        )

        data = [student.to_dict() for student in students]

        try:
            with temporary_path.open("w", encoding="utf-8") as file:
                json.dump(data, file, indent=4)
                file.write("\n")
                file.flush()
                os.fsync(file.fileno())

            # Replace the old file only after the temporary file is written.
            temporary_path.replace(self.file_path)

        except OSError as exc:
            try:
                temporary_path.unlink(missing_ok=True)
            except OSError:
                pass
            raise StorageError(f"Could not save student data: {exc}") from exc
```

**Important safety behavior:** if the existing JSON is malformed,
`load()` raises a clear `StorageError`. It does not silently treat
corrupt data as an empty student list. That prevents a later save from
accidentally replacing data that could not be read.

The temporary-file replacement reduces the risk of leaving a partially
written JSON file. Exact crash-durability guarantees can vary by
operating system and filesystem.

### 5.4 `student_app/manager.py`

``` python
import logging
from collections.abc import Iterator

from .exceptions import DuplicateRollNumberError, StudentNotFoundError
from .models import Student
from .storage import StudentStorage

logger = logging.getLogger(__name__)


class StudentManager:
    def __init__(self, storage: StudentStorage) -> None:
        self.storage = storage
        self.students = storage.load()

    def add_student(self, student: Student) -> None:
        if any(
            existing.roll_number == student.roll_number
            for existing in self.students
        ):
            raise DuplicateRollNumberError(
                f"Roll number {student.roll_number} already exists."
            )

        self.students.append(student)
        self.storage.save(self.students)
        logger.info("Added student %s", student.roll_number)

    def list_students(self) -> Iterator[Student]:
        # Generator: yields one student at a time.
        yield from self.students

    def find_student(self, roll_number: str) -> Student:
        for student in self.students:
            if student.roll_number == roll_number.strip():
                return student

        raise StudentNotFoundError(
            f"No student found with roll number {roll_number}."
        )

    def update_marks(self, roll_number: str, marks: list[float]) -> None:
        student = self.find_student(roll_number)
        student.update_marks(marks)
        self.storage.save(self.students)
        logger.info("Updated marks for %s", roll_number)

    def delete_student(self, roll_number: str) -> None:
        student = self.find_student(roll_number)
        self.students.remove(student)
        self.storage.save(self.students)
        logger.info("Deleted student %s", roll_number)
```

**Why separate the manager from the CLI?**

The manager contains application rules. It can be reused by a
command-line interface, a web API or a desktop application without
rewriting those rules.

### 5.5 `student_app/__init__.py`

``` python
"""Student management application package."""
```

### 5.6 `main.py`

``` python
import logging
from pathlib import Path

from student_app.exceptions import StudentError
from student_app.manager import StudentManager
from student_app.models import Student
from student_app.storage import StudentStorage


BASE_DIR = Path(__file__).resolve().parent
DATA_FILE = BASE_DIR / "data" / "students.json"
LOG_FILE = BASE_DIR / "logs" / "app.log"


def configure_logging() -> None:
    LOG_FILE.parent.mkdir(parents=True, exist_ok=True)

    logging.basicConfig(
        level=logging.INFO,
        format="%(asctime)s | %(levelname)s | %(name)s | %(message)s",
        handlers=[
            logging.FileHandler(LOG_FILE, encoding="utf-8"),
            logging.StreamHandler(),
        ],
    )


def read_marks() -> list[float]:
    raw = input("Enter marks separated by commas: ")
    try:
        return [float(value.strip()) for value in raw.split(",")]
    except ValueError as exc:
        raise ValueError("Enter numeric marks separated by commas.") from exc


def display_student(student: Student) -> None:
    print(
        f"{student.roll_number} | {student.name} | "
        f"Marks: {student.marks} | Average: {student.average:.2f} | "
        f"Grade: {student.grade}"
    )


def run() -> None:
    configure_logging()

    try:
        manager = StudentManager(StudentStorage(DATA_FILE))
    except StudentError:
        logging.exception("Application could not load student records.")
        print("Could not load student records. Check logs/app.log.")
        return

    while True:
        print("\n===== STUDENT MANAGEMENT SYSTEM =====")
        print("1. Add student")
        print("2. List students")
        print("3. Search student")
        print("4. Update marks")
        print("5. Delete student")
        print("0. Exit")

        choice = input("Choose an option: ").strip()

        try:
            if choice == "1":
                name = input("Name: ")
                roll_number = input("Roll number: ")
                marks = read_marks()
                manager.add_student(Student(name, roll_number, marks))
                print("Student added successfully.")

            elif choice == "2":
                students = list(manager.list_students())
                if not students:
                    print("No students found.")
                for student in students:
                    display_student(student)

            elif choice == "3":
                roll_number = input("Roll number: ")
                display_student(manager.find_student(roll_number))

            elif choice == "4":
                roll_number = input("Roll number: ")
                marks = read_marks()
                manager.update_marks(roll_number, marks)
                print("Marks updated successfully.")

            elif choice == "5":
                roll_number = input("Roll number: ")
                manager.delete_student(roll_number)
                print("Student deleted successfully.")

            elif choice == "0":
                print("Goodbye!")
                break

            else:
                print("Invalid menu choice. Try again.")

        except (StudentError, ValueError) as exc:
            logging.warning("User operation failed: %s", exc)
            print(f"Error: {exc}")


if __name__ == "__main__":
    run()
```

The CLI catches expected application and input errors. Unexpected
programming errors should still be investigated during development
rather than hidden by a broad `except Exception`.

------------------------------------------------------------------------

## 6. Add automated tests

Python includes `unittest`; no extra testing package is needed.

### 6.1 `tests/__init__.py`

``` python
"""Automated tests for the student management application."""
```

### 6.2 `tests/test_models.py`

``` python
import unittest

from student_app.exceptions import InvalidMarksError, InvalidStudentError
from student_app.models import Student


class StudentModelTests(unittest.TestCase):
    def test_average_and_grade(self):
        student = Student("Asha", "S101", [90, 80, 100])
        self.assertAlmostEqual(student.average, 90)
        self.assertEqual(student.grade, "A")

    def test_name_is_trimmed(self):
        student = Student("  Ravi  ", "S102", [75])
        self.assertEqual(student.name, "Ravi")

    def test_empty_name_is_rejected(self):
        with self.assertRaises(InvalidStudentError):
            Student(" ", "S103", [80])

    def test_out_of_range_marks_are_rejected(self):
        with self.assertRaises(InvalidMarksError):
            Student("Meera", "S104", [101])

    def test_update_marks(self):
        student = Student("Arun", "S105", [50, 60])
        student.update_marks([80, 90])
        self.assertEqual(student.marks, [80.0, 90.0])


if __name__ == "__main__":
    unittest.main()
```

### 6.3 `tests/test_manager.py`

``` python
import tempfile
import unittest
from pathlib import Path

from student_app.exceptions import (
    DuplicateRollNumberError,
    StudentNotFoundError,
)
from student_app.manager import StudentManager
from student_app.models import Student
from student_app.storage import StudentStorage


class StudentManagerTests(unittest.TestCase):
    def setUp(self):
        self.temp_dir = tempfile.TemporaryDirectory()
        file_path = Path(self.temp_dir.name) / "students.json"
        self.manager = StudentManager(StudentStorage(file_path))

    def tearDown(self):
        self.temp_dir.cleanup()

    def test_add_and_find_student(self):
        student = Student("Asha", "S201", [90, 80])
        self.manager.add_student(student)
        found = self.manager.find_student("S201")
        self.assertEqual(found.name, "Asha")

    def test_duplicate_roll_number_is_rejected(self):
        self.manager.add_student(Student("Asha", "S202", [90]))
        with self.assertRaises(DuplicateRollNumberError):
            self.manager.add_student(Student("Ravi", "S202", [80]))

    def test_missing_student_is_rejected(self):
        with self.assertRaises(StudentNotFoundError):
            self.manager.find_student("UNKNOWN")

    def test_delete_student(self):
        self.manager.add_student(Student("Meera", "S203", [75]))
        self.manager.delete_student("S203")
        self.assertEqual(list(self.manager.list_students()), [])


if __name__ == "__main__":
    unittest.main()
```

### 6.4 `tests/test_storage.py`

``` python
import json
import tempfile
import unittest
from pathlib import Path

from student_app.exceptions import StorageError
from student_app.models import Student
from student_app.storage import StudentStorage


class StudentStorageTests(unittest.TestCase):
    def setUp(self):
        self.temp_dir = tempfile.TemporaryDirectory()
        self.file_path = Path(self.temp_dir.name) / "nested" / "students.json"
        self.storage = StudentStorage(self.file_path)

    def tearDown(self):
        self.temp_dir.cleanup()

    def test_missing_file_returns_empty_list(self):
        self.assertEqual(self.storage.load(), [])

    def test_save_and_load(self):
        original = [Student("Asha", "S301", [88, 92])]
        self.storage.save(original)

        loaded = self.storage.load()
        self.assertEqual(len(loaded), 1)
        self.assertEqual(loaded[0].name, "Asha")
        self.assertEqual(loaded[0].marks, [88.0, 92.0])

    def test_corrupt_json_raises_storage_error(self):
        self.file_path.parent.mkdir(parents=True, exist_ok=True)
        self.file_path.write_text("{invalid json", encoding="utf-8")

        with self.assertRaises(StorageError):
            self.storage.load()


if __name__ == "__main__":
    unittest.main()
```

### Run the tests

From the project root:

``` bash
python -m unittest discover -s tests -v
```

You should see each test name and a final summary similar to:

``` text
Ran 12 tests in 0.0Xs

OK
```

The exact test count and runtime depend on any extra tests you add and
your machine.

------------------------------------------------------------------------

## 7. Add `.gitignore`

Create a `.gitignore` file in the project root:

``` gitignore
# Virtual environments
.venv/
venv/

# Python generated files
__pycache__/
*.py[cod]

# Local secrets and environment files
.env
.env.*

# Editor and operating-system files
.vscode/
.idea/
.DS_Store
Thumbs.db

# Logs
logs/*.log

# Temporary files
*.tmp
```

Do not commit passwords, API keys, access tokens or private credentials.
If you later add an environment file, commit a safe `.env.example`
containing placeholder values only.

------------------------------------------------------------------------

## 8. Run the application

From the project root:

``` bash
python main.py
```

Example interaction:

``` text
===== STUDENT MANAGEMENT SYSTEM =====
1. Add student
2. List students
3. Search student
4. Update marks
5. Delete student
0. Exit
Choose an option: 1
Name: Asha
Roll number: S101
Enter marks separated by commas: 90,85,95
Student added successfully.
```

List students:

``` text
Choose an option: 2
S101 | Asha | Marks: [90.0, 85.0, 95.0] | Average: 90.00 | Grade: A
```

Your `data/students.json` should now contain data similar to:

``` json
[
    {
        "name": "Asha",
        "roll_number": "S101",
        "marks": [
            90.0,
            85.0,
            95.0
        ]
    }
]
```

The `logs/app.log` file records application events. Log timestamps and
exact messages will vary.

------------------------------------------------------------------------

## 9. Git and GitHub workflow

Initialize Git from the project root:

``` bash
git init
git status
git add .
git commit -m "Build Python student management system"
```

Create a new, empty repository on GitHub. Copy its repository URL and
connect it:

``` bash
git branch -M main
git remote add origin YOUR_GITHUB_REPOSITORY_URL
git push -u origin main
```

Replace `YOUR_GITHUB_REPOSITORY_URL` with the URL GitHub gives you. Do
not type the placeholder literally.

### Suggested commit sequence

For a meaningful project history, commit in small steps:

``` bash
git add student_app/models.py student_app/exceptions.py
git commit -m "Add student model and custom exceptions"

git add student_app/storage.py
git commit -m "Add JSON persistence"

git add student_app/manager.py main.py
git commit -m "Implement student management operations"

git add tests
git commit -m "Add unit tests"

git add README.md .gitignore
git commit -m "Document project and configure Git ignore rules"
```

If you already committed all files, you do not need to repeat these
commits. The commands illustrate a clean sequence for your next project.

### Useful Git commands to remember

``` bash
git status
git log --oneline
git diff
git add .
git commit -m "Describe the change"
git pull
git push
```

------------------------------------------------------------------------

## 10. Write a project README

Your repository's `README.md` should explain what the application does
and how another developer can run it.

Use this outline:

``` markdown
# Student Management System

A command-line student management application built with Python.

## Features
- Add, list, search, update and delete students
- Validate student information and marks
- Calculate average and grade
- Persist records in JSON
- Log application events
- Automated unit tests

## Requirements
- Python 3.10 or newer

## Setup
1. Clone the repository.
2. Create and activate a virtual environment.
3. Run `python main.py`.

## Run tests
`python -m unittest discover -s tests -v`

## Project structure
Explain the purpose of each module.

## Design decisions
Explain why the application separates models, business logic,
storage and the user interface.

## Limitations and future improvements
- Add a database backend.
- Add user authentication.
- Build a FastAPI interface.
```

Do not claim features that you have not implemented. Add screenshots or
a short demo recording after the project works.

------------------------------------------------------------------------

## 11. Optional Day 7 challenges

Complete these only after the required version works:

1.  Add a feature to find the student with the highest average.
2.  Add sorting by name or average.
3.  Add a search by student name.
4.  Add a confirmation before deleting a record.
5.  Add a CSV export feature using the standard-library `csv` module.
6.  Add pagination to the student listing.
7.  Add a `StudentManager` test for updating marks and reloading from
    disk.
8.  Add a test for a JSON file whose root value is not a list.
9.  Add a command-line argument to select a custom JSON data path.
10. Add a report showing class average and grade distribution.

------------------------------------------------------------------------

## 12. Exercises

Try these before checking the answer key.

### Coding exercises

1.  Write a function that accepts a list of marks and returns the
    average.
2.  Write a function that returns the grade using the grading table in
    this project.
3.  Create a `Student` object and print its name, average and grade.
4.  Reject a student whose roll number is already present.
5.  Save three student dictionaries to JSON and load them again.
6.  Write a function that searches for a roll number and raises
    `StudentNotFoundError` if absent.
7.  Write a generator that yields only students whose average is at
    least 80.
8.  Write a unit test that checks that marks above 100 are rejected.
9.  Use `pathlib.Path` to create a directory if it does not exist.
10. Use Git to create a feature branch, make a change, and merge it into
    `main`.

### Short answer questions

1.  Why is the `Student` class separate from `StudentManager`?
2.  Why should storage code not be mixed into every menu option?
3.  What does `raise ... from exc` preserve?
4.  Why do tests use a temporary directory?
5.  Why should corrupt JSON not silently become an empty list?
6.  What is the benefit of logging to a file?
7.  What does `yield from` do?
8.  Why is `.venv/` usually included in `.gitignore`?

------------------------------------------------------------------------

## 13. Quiz

Choose an answer before checking the key.

1.  Which structure stores key-value pairs?
    -   A. List
    -   B. Dictionary
    -   C. Tuple
    -   D. Set
2.  Which method runs after a dataclass instance is initialized?
    -   A. `__start__`
    -   B. `__main__`
    -   C. `__post_init__`
    -   D. `__load__`
3.  Which JSON function writes Python data to an open file?
    -   A. `json.load()`
    -   B. `json.dump()`
    -   C. `json.loads()`
    -   D. `json.read()`
4.  What does `@property` allow?
    -   A. A method to be accessed like an attribute
    -   B. A method to run in another process
    -   C. A class to become a package
    -   D. A file to be deleted
5.  What does a generator commonly use?
    -   A. `return_all`
    -   B. `yield`
    -   C. `breakpoint`
    -   D. `import`
6.  Which command runs unittest discovery in the project above?
    -   A. `python tests`
    -   B. `python -m unittest discover -s tests -v`
    -   C. `git test`
    -   D. `pip unittest`
7.  Which Git command records a snapshot in local repository history?
    -   A. `git push`
    -   B. `git status`
    -   C. `git commit`
    -   D. `git clone`
8.  Why use a temporary file before replacing a JSON data file?
    -   A. To make JSON smaller
    -   B. To reduce the risk of leaving a partially written destination
        file
    -   C. To encrypt the file
    -   D. To create a Python package

### Answer key

1.  B --- Dictionary.
2.  C --- `__post_init__`.
3.  B --- `json.dump()`.
4.  A --- It presents a method as an attribute.
5.  B --- `yield`.
6.  B --- The unittest discovery command.
7.  C --- `git commit`.
8.  B --- It reduces the risk of a partial destination write.

------------------------------------------------------------------------

## 14. Suggested 3-hour execution plan

  ------------------------------------------------------------------------
                      Duration Work                  Deliverable
  ---------------------------- --------------------- ---------------------
                        30 min Revise Days 1--6      Identify weak topics
                               using the prompts     

                        25 min Create project        Working project
                               structure and virtual skeleton
                               environment           

                        50 min Implement model,      Core application
                               exceptions, storage   logic
                               and manager           

                        25 min Implement CLI and     Interactive
                               logging               application

                        25 min Add tests and run     Passing test suite
                               them                  

                        15 min Git commit, GitHub    Published repository
                               push and README       

                        10 min Review and note       Week 2 preparation
                               unresolved bugs       
  ------------------------------------------------------------------------

If the complete project takes longer than three hours, prioritize a
working add/list/search flow, safe JSON persistence, and tests. Finish
the remaining features in another session rather than copying code
without understanding it.

------------------------------------------------------------------------

## 15. Week 1 completion checklist

Mark each item only after you can do it yourself.

-   [ ] I can use Python variables, conditions, loops and collections.
-   [ ] I can write functions and explain parameters and return values.
-   [ ] I understand classes, objects, methods and basic OOP.
-   [ ] I can validate input and raise custom exceptions.
-   [ ] I can read and write JSON safely.
-   [ ] I can organize code into modules and packages.
-   [ ] I can create and activate a virtual environment.
-   [ ] I understand type hints, decorators, generators and context
    managers.
-   [ ] I can use Git to commit and push changes.
-   [ ] I can read a traceback and use a debugger.
-   [ ] I can configure logging.
-   [ ] I can write and run unit tests.
-   [ ] My Student Management System runs locally.
-   [ ] My project is pushed to GitHub.
-   [ ] I can explain the role of each project module without reading
    the code.

### Self-assessment

Rate each area from 1 (not confident) to 5 (can use independently):

  Area                                      Rating
  --------------------------------------- --------
  Python fundamentals                           /5
  OOP                                           /5
  Exceptions and JSON                           /5
  Modules and environments                      /5
  Type hints and advanced Python basics         /5
  Git and GitHub                                /5
  Logging and debugging                         /5
  Unit testing                                  /5

Any area rated 1 or 2 should get extra practice next week.

------------------------------------------------------------------------

## 16. Free learning resources

Use the official documentation as your reference:

-   Python tutorial: https://docs.python.org/3/tutorial/
-   Python standard library: https://docs.python.org/3/library/
-   Python `unittest`: https://docs.python.org/3/library/unittest.html
-   Python `logging`: https://docs.python.org/3/library/logging.html
-   Python `pathlib`: https://docs.python.org/3/library/pathlib.html
-   Git documentation: https://git-scm.com/doc
-   GitHub Skills: https://skills.github.com/
-   Linux Journey: https://linuxjourney.com/

------------------------------------------------------------------------

## 17. What comes next --- Week 2

Week 2 moves from standalone Python programs to backend development.

Expected topics:

1.  HTTP fundamentals: requests, responses, methods and status codes.
2.  REST API design and JSON request/response bodies.
3.  FastAPI application structure.
4.  Path parameters, query parameters and request bodies.
5.  Pydantic models and validation.
6.  CRUD endpoints.
7.  Dependency injection and error handling.
8.  Async/await fundamentals.
9.  Swagger/OpenAPI documentation.
10. Build a Student Management REST API using the project ideas from
    this week.

**Important:** Do not rush into frameworks if you cannot explain the
Python code you have written. A good backend developer can structure,
test, debug and maintain ordinary Python code before adding a web
framework.

------------------------------------------------------------------------

## Final Day 7 target

A successful Day 7 is not just reading this document. It means you have
a working Student Management System, can explain its modules, can run
its tests, and have committed it to GitHub.

After completing this project, begin Week 2: **Python Backend
Development with FastAPI**.
