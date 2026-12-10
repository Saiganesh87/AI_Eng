# Python 6 --- Git, GitHub, Linux, Logging, and Debugging

> **Day 6 of the Python learning roadmap**\
> Focus: Version control with Git, collaborating through GitHub,
> essential Linux terminal commands, Python logging, debugging, and
> basic testing.

## Learning objectives

By the end of this lesson, you should be able to:

-   Explain version control and why Git is useful.
-   Create a Git repository and make commits.
-   Understand the working directory, staging area, and repository.
-   Use branches and merge changes.
-   Connect a local repository to GitHub and push code.
-   Clone repositories and pull updates.
-   Use essential Linux terminal commands.
-   Add useful logs to a Python application.
-   Read tracebacks and debug common errors.
-   Use breakpoints and Python's `pdb`.
-   Write basic automated tests with `unittest`.

> **Environment note:** Git commands work in PowerShell, Command Prompt,
> Windows Terminal, macOS Terminal, and Linux shells. Linux commands can
> be practiced using WSL on Windows. A few commands differ between
> shells; alternatives are shown where useful.

------------------------------------------------------------------------

# Part 1 --- Git and Version Control

## 1. What Is Version Control?

**Version control** is a system for tracking changes to files over time.

Imagine you are building a Student Management System. You make changes
to your code every day. Sometimes a new change breaks something that
previously worked.

Without version control, you might keep files such as:

``` text
project_final.py
project_final_latest.py
project_final_latest_fixed.py
project_final_really_final.py
```

This becomes confusing.

With version control, you can record meaningful snapshots of your
project, inspect changes, and return to an earlier version when needed.

### Why Git matters

-   Tracks code changes.
-   Helps recover previous versions.
-   Supports branches for independent development.
-   Helps multiple developers collaborate.
-   Integrates with platforms such as GitHub.
-   Is widely used in software engineering teams.

## 2. What Is Git?

**Git** is a distributed version control system.

Distributed means each developer's local repository contains the project
history, rather than relying on one central server for every operation.

Git is a tool you install and run on your computer. GitHub is a web
platform that hosts Git repositories and adds collaboration features.

**Git and GitHub are not the same thing.**

  -----------------------------------------------------------------------
  Git                                 GitHub
  ----------------------------------- -----------------------------------
  Version control software            Online code hosting and
                                      collaboration platform

  Runs locally                        Hosted service

  Tracks changes and history          Stores remote repositories

  Supports commits and branches       Supports pull requests, issues,
                                      reviews, and collaboration
  -----------------------------------------------------------------------

## 3. Install and Check Git

Check whether Git is installed:

``` bash
git --version
```

**Sample output**

``` text
git version 2.48.1
```

The installed version may differ.

If Git is not installed, get it from:

-   [Git official website](https://git-scm.com/)
-   [Git for Windows](https://git-scm.com/install/windows)

After installation, open a new terminal and run `git --version` again.

## 4. Configure Git for the First Time

Set the name and email that should appear in your commits:

``` bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Check the configuration:

``` bash
git config --global --list
```

**Sample output**

``` text
user.name=Your Name
user.email=you@example.com
```

Use an email address associated with your GitHub account if you want
commits to be linked to that account. You may also use a GitHub-provided
private `noreply` email address.

These values identify the author recorded in commits. They are not your
GitHub login credentials.

## 5. Create Your First Git Repository

Create a project directory:

``` bash
mkdir git-practice
cd git-practice
```

Initialize Git:

``` bash
git init
```

**Typical output**

``` text
Initialized empty Git repository in .../git-practice/.git/
```

Git creates a hidden `.git` directory containing repository data and
history.

Check the status:

``` bash
git status
```

**Typical output**

``` text
On branch main

No commits yet

nothing to commit
```

The initial branch may be named `master` on some older configurations.

## 6. The Three Main Areas in Git

Understanding these areas is essential.

`<escape>`{=html} Working Directory → Staging Area → Local Repository
`</escape>`{=html}

1.  **Working directory:** the files you are currently editing.
2.  **Staging area:** the changes selected for the next commit.
3.  **Local repository:** the committed project history stored by Git.

A typical workflow:

``` text
Edit files
   |
   v
git add
   |
   v
Staging area
   |
   v
git commit
   |
   v
Local repository
```

## 7. Stage and Commit Changes

Create a file named `main.py`:

``` python
print("Hello, Git!")
```

Check the status:

``` bash
git status
```

Git should show `main.py` as an untracked file.

Stage it:

``` bash
git add main.py
```

Check the status again:

``` bash
git status
```

The file should now appear under changes to be committed.

Commit it:

``` bash
git commit -m "Add initial Python program"
```

**Typical output**

``` text
[main abc1234] Add initial Python program
 1 file changed, 1 insertion(+)
 create mode 100644 main.py
```

The commit hash and exact output will differ.

### What does a commit mean?

A **commit** is a recorded snapshot of the staged changes, along with
metadata such as the author, time, and commit message.

Good commit messages describe the change:

``` text
Add student model
Fix marks validation
Add JSON persistence
Update project documentation
```

Avoid vague messages such as:

``` text
update
changes
final
done
```

## 8. Important Git Commands

  Command                          Purpose
  -------------------------------- ---------------------------------------------
  `git init`                       Initialize a repository
  `git status`                     Show working tree and staging status
  `git add file.py`                Stage one file
  `git add .`                      Stage changes under the current directory
  `git commit -m "message"`        Create a commit
  `git log`                        View commit history
  `git diff`                       Show unstaged changes
  `git diff --staged`              Show staged changes
  `git restore file.py`            Discard unstaged changes to a tracked file
  `git restore --staged file.py`   Unstage a file
  `git rm file.py`                 Remove a tracked file and stage the removal
  `git mv old.py new.py`           Rename or move a tracked file

**Warning:** `git restore` can discard work. Inspect your changes before
running it. Do not use destructive commands on work you need to keep.

### Example: Inspect commit history

``` bash
git log --oneline
```

**Sample output**

``` text
abc1234 Add initial Python program
```

### Example: See what changed

Modify `main.py`:

``` python
print("Hello, Git!")
print("Learning version control.")
```

Run:

``` bash
git diff
```

**Sample output**

``` diff
+print("Learning version control.")
```

The exact diff includes file headers and context lines.

Stage the change and inspect the staged diff:

``` bash
git add main.py
git diff --staged
```

## 9. Create a `.gitignore` File

Some files should not be committed, such as virtual environments,
caches, local secrets, and generated files.

Create a file named `.gitignore` in the project root:

``` gitignore
# Virtual environments
.venv/
venv/

# Python cache files
__pycache__/
*.py[cod]

# Environment variables and secrets
.env

# Test and coverage output
.pytest_cache/
.coverage
htmlcov/

# Editor and operating-system files
.vscode/
.DS_Store
Thumbs.db
```

**Explanation**

-   `.venv/` excludes a local virtual environment.
-   `__pycache__/` excludes Python bytecode cache folders.
-   `.env` excludes a common local environment-variable file.
-   `.pytest_cache/` excludes pytest's cache.

Do not commit passwords, API keys, tokens, or private credentials. A
`.gitignore` rule does not remove a file that Git is already tracking.
If a secret was committed, removing it from the latest version is not
enough; rotate the exposed credential and follow the repository's
history-cleanup process.

------------------------------------------------------------------------

# Part 2 --- Branches and Collaboration

## 10. What Is a Branch?

A **branch** is a movable reference to a line of commits.

Branches let you develop a feature or fix separately without immediately
changing the main development line.

For example:

``` text
main
  |
  A ---- B ---- E
         \
          C ---- D
          feature-search
```

This is a simplified illustration. `feature-search` contains commits
made for a separate feature.

## 11. Create and Switch Branches

List branches:

``` bash
git branch
```

Create a branch:

``` bash
git branch feature-search
```

Switch to it:

``` bash
git switch feature-search
```

Or create and switch in one command:

``` bash
git switch -c feature-search
```

Older Git tutorials may use:

``` bash
git checkout -b feature-search
```

`git switch` is the more focused command for changing branches.

## 12. Work on a Feature Branch

While on `feature-search`, create `search.py`:

``` python
def search_student(students, roll_number):
    for student in students:
        if student["roll_number"] == roll_number:
            return student

    return None
```

Stage and commit it:

``` bash
git add search.py
git commit -m "Add student search function"
```

Switch back to the main branch:

``` bash
git switch main
```

The new file may not be present on `main` yet because it was committed
on the feature branch.

## 13. Merge a Branch

To bring the feature into `main`:

``` bash
git switch main
git merge feature-search
```

**Typical output**

``` text
Updating ...
Fast-forward
 search.py | ...
```

The output depends on the repository history. Git may create a merge
commit instead of a fast-forward merge.

### Delete a merged branch

After confirming the feature has been merged:

``` bash
git branch -d feature-search
```

Use `-d` for a safe deletion of a merged branch. `-D` forces deletion
and can discard a branch reference to unmerged work; avoid it unless you
are certain.

## 14. Merge Conflicts

A **merge conflict** happens when Git cannot automatically combine
changes.

For example, two branches edit the same part of a file differently.

Git may insert conflict markers:

``` text
<<<<<<< HEAD
print("Hello from main")
=======
print("Hello from feature")
>>>>>>> feature-search
```

To resolve it:

1.  Open the conflicted file.
2.  Decide what the final code should be.
3.  Remove the conflict markers.
4.  Save the file.
5.  Run tests.
6.  Stage the resolved file.
7.  Complete the merge commit if Git requires one.

Commands:

``` bash
git status
git add main.py
git commit
```

The final `git commit` is used when the merge has not already been
completed automatically.

------------------------------------------------------------------------

# Part 3 --- GitHub

## 15. What Is GitHub?

GitHub is a platform for hosting Git repositories and collaborating on
software.

Common GitHub features:

-   Remote repositories.
-   Pull requests.
-   Issues and project boards.
-   Code review.
-   Actions for automation and CI/CD.
-   Releases and documentation.
-   Collaboration across teams.

Official site: <https://github.com/>

## 16. Create a Remote Repository

1.  Sign in to GitHub.
2.  Select **New repository**.
3.  Enter a repository name, for example `python-student-management`.
4.  Choose public or private.
5.  If you already have a local project, consider creating the remote
    repository without a README, license, or `.gitignore` to avoid an
    unrelated initial-history merge.
6.  Create the repository.

GitHub displays a remote URL similar to:

``` text
https://github.com/USERNAME/python-student-management.git
```

Use the actual URL shown for your repository.

## 17. Connect Your Local Repository to GitHub

From the local project directory:

``` bash
git remote add origin https://github.com/USERNAME/python-student-management.git
```

Rename the current branch to `main` if necessary:

``` bash
git branch -M main
```

Push the branch:

``` bash
git push -u origin main
```

**Explanation**

-   `remote add origin` records the remote repository under the name
    `origin`.
-   `branch -M main` renames the current branch to `main`.
-   `push` sends local commits to the remote.
-   `-u` sets the upstream tracking relationship, so future pushes can
    often use `git push`.

GitHub authentication may require a browser-based sign-in, credential
manager, or SSH setup. Do not put a personal access token directly into
a command that may be saved in shell history.

## 18. Clone a Repository

`git clone` downloads a remote repository and its history.

``` bash
git clone https://github.com/USERNAME/python-student-management.git
```

Then enter the folder:

``` bash
cd python-student-management
```

You now have a local copy of the repository.

## 19. Push and Pull Changes

After editing and committing local changes:

``` bash
git add .
git commit -m "Improve student validation"
git push
```

To fetch and integrate changes from the tracked remote branch:

``` bash
git pull
```

A more explicit command is:

``` bash
git pull origin main
```

A useful distinction:

-   `git fetch` downloads remote updates without integrating them into
    your current branch.
-   `git pull` fetches and then integrates changes according to the
    configured pull strategy.

If other people are working on the same repository, check the remote
updates before pushing.

## 20. Pull Requests

A **pull request (PR)** is a GitHub collaboration feature used to
propose changes from one branch into another.

Typical workflow:

1.  Create a feature branch.
2.  Make changes.
3.  Commit the changes.
4.  Push the branch to GitHub.
5.  Open a pull request.
6.  Explain the change and link relevant issues.
7.  Review code and run checks.
8.  Merge when approved.

For personal projects, pull requests are also useful for practicing
professional development workflows.

------------------------------------------------------------------------

# Part 4 --- Essential Linux Commands

## 21. What Is Linux?

Linux is an operating-system kernel used in many servers, cloud
environments, development machines, and embedded systems.

Even if you use Windows, Linux commands are valuable because Python
backend services and AI applications are frequently developed or
deployed in Linux-based environments.

On Windows, you can practice using:

-   Windows Subsystem for Linux (WSL).
-   A Linux virtual machine.
-   A remote Linux server.
-   Git Bash for many common shell commands.

WSL documentation: <https://learn.microsoft.com/windows/wsl/>

## 22. Navigation Commands

  Command       Purpose
  ------------- ------------------------------------------------------
  `pwd`         Print the current directory
  `ls`          List directory contents
  `ls -la`      List all files, including hidden files, with details
  `cd folder`   Enter a directory
  `cd ..`       Move to the parent directory
  `cd ~`        Go to the home directory
  `clear`       Clear the terminal display

### Example

``` bash
pwd
ls -la
cd projects
pwd
```

**Sample output**

``` text
/home/user
...
/home/user/projects
```

The paths and file listings depend on your system.

## 23. File and Directory Commands

  Command                   Purpose
  ------------------------- ----------------------------------------------
  `mkdir folder`            Create a directory
  `touch file.txt`          Create an empty file or update its timestamp
  `cat file.txt`            Display file contents
  `less file.txt`           View a file page by page
  `cp source destination`   Copy a file
  `mv old new`              Move or rename a file
  `rm file.txt`             Delete a file
  `rmdir folder`            Remove an empty directory

**Warning:** `rm` deletes files. Be especially careful with recursive
and force options such as `rm -rf`. Verify the path before running
destructive commands.

### Example

``` bash
mkdir practice
cd practice
touch notes.txt
echo "Learning Linux commands" > notes.txt
cat notes.txt
```

**Output**

``` text
Learning Linux commands
```

The `>` operator redirects output and overwrites the target file. Use
`>>` to append instead.

## 24. Search and Process Commands

  -----------------------------------------------------------------------
  Command                             Purpose
  ----------------------------------- -----------------------------------
  `grep "text" file.txt`              Search for text in a file

  `find . -name "*.py"`               Find matching files under the
                                      current directory

  `head file.txt`                     Display the first lines

  `tail file.txt`                     Display the last lines

  `tail -f app.log`                   Follow new log entries

  `ps`                                Show processes

  `top`                               Interactive process monitor

  `kill PID`                          Send a signal to a process

  `whoami`                            Show the current user
  -----------------------------------------------------------------------

### Example: Search Python files

``` bash
find . -name "*.py"
```

### Example: Search for an error message

``` bash
grep "ERROR" app.log
```

### Example: Watch a log file

``` bash
tail -f app.log
```

Press `Ctrl+C` to stop following the file.

## 25. Permissions and Environment Commands

  -----------------------------------------------------------------------
  Command                             Purpose
  ----------------------------------- -----------------------------------
  `chmod`                             Change file permissions

  `chown`                             Change file owner

  `df -h`                             Show disk space

  `du -sh folder`                     Show directory size

  `free -h`                           Show memory usage on Linux

  `env`                               Display environment variables

  `export KEY=value`                  Set an environment variable in the
                                      current shell session
  -----------------------------------------------------------------------

Do not use `sudo` automatically. It runs commands with elevated
privileges and should be used only when necessary and understood.

### Example: Set an environment variable

``` bash
export APP_ENV=development
echo "$APP_ENV"
```

**Output**

``` text
development
```

This variable is normally limited to the current shell session and its
child processes.

### Windows PowerShell equivalent

``` powershell
$env:APP_ENV = "development"
Write-Output $env:APP_ENV
```

------------------------------------------------------------------------

# Part 5 --- Python Logging

## 26. What Is Logging?

**Logging** records events that happen while a program runs.

You may want to know:

-   When the application started.
-   Which operation was performed.
-   Whether a record was saved.
-   Why an operation failed.
-   Which error occurred and where.

`print()` is useful for simple output, but logging provides levels,
timestamps, formatting, and output destinations.

Python includes the built-in `logging` module.

## 27. Logging Levels

  Level        Purpose
  ------------ --------------------------------------------------------
  `DEBUG`      Detailed diagnostic information
  `INFO`       Normal application events
  `WARNING`    Something unexpected, but the application can continue
  `ERROR`      An operation failed
  `CRITICAL`   A serious failure may prevent continued operation

The default logging threshold is generally `WARNING`, so `DEBUG` and
`INFO` messages may not appear unless configured.

## 28. Basic Logging

### Example 1: Use logging levels

``` python
import logging

logging.basicConfig(level=logging.DEBUG)

logging.debug("Debugging information")
logging.info("Application started")
logging.warning("Low disk space")
logging.error("Unable to save student")
logging.critical("Application cannot continue")
```

**Output**

``` text
DEBUG:root:Debugging information
INFO:root:Application started
WARNING:root:Low disk space
ERROR:root:Unable to save student
CRITICAL:root:Application cannot continue
```

Formatting may differ if logging was already configured in the
environment.

## 29. Configure Logging with Timestamps

### Example 2: Add a useful log format

``` python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

logging.info("Student application started")
logging.warning("Student record is incomplete")
```

**Sample output**

``` text
2026-12-10 10:30:00,000 - INFO - Student application started
2026-12-10 10:30:00,001 - WARNING - Student record is incomplete
```

The timestamp is illustrative and will reflect the time when you run the
program.

## 30. Write Logs to a File

### Example 3: Save logs in `app.log`

``` python
import logging

logging.basicConfig(
    filename="app.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s",
    encoding="utf-8"
)

logging.info("Application started")
logging.info("Student added successfully")
logging.error("Student record could not be loaded")

print("Log entries written.")
```

**Terminal output**

``` text
Log entries written.
```

**Example `app.log` contents**

``` text
2026-12-10 10:30:00,000 - INFO - Application started
2026-12-10 10:30:00,001 - INFO - Student added successfully
2026-12-10 10:30:00,002 - ERROR - Student record could not be loaded
```

The timestamps are illustrative.

`basicConfig()` normally configures the root logger only once. In a
notebook or long-running interactive session, earlier logging
configuration may already be active. In a standalone script, configure
logging near the application entry point.

## 31. Log Exceptions with Tracebacks

Use `logging.exception()` inside an exception handler to log the error
and its traceback.

### Example 4: Log a file error

``` python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(levelname)s - %(message)s"
)

try:
    with open("missing.txt", "r", encoding="utf-8") as file:
        content = file.read()

except FileNotFoundError:
    logging.exception("Could not open the input file")
```

**Typical output**

``` text
ERROR - Could not open the input file
Traceback (most recent call last):
...
FileNotFoundError: ...
```

The full traceback includes the file and line where the error occurred.

Do not log passwords, API keys, access tokens, or sensitive personal
data.

## 32. Use a Named Logger

For larger applications, create a logger for each module rather than
placing all messages under the root logger.

``` python
import logging

logger = logging.getLogger(__name__)


def add_student(name):
    logger.info("Adding student: %s", name)
```

Configure the logging system in the application's entry point:

``` python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s"
)
```

Using `logger.info("Student: %s", name)` lets the logging system format
the message only when needed.

------------------------------------------------------------------------

# Part 6 --- Debugging Python

## 33. What Is Debugging?

**Debugging** is the process of finding, understanding, and fixing
defects in a program.

A useful debugging process:

1.  Reproduce the problem.
2.  Read the complete error message.
3.  Identify the file and line mentioned in the traceback.
4.  Inspect relevant variables and program state.
5.  Find the cause rather than just hiding the symptom.
6.  Apply a focused fix.
7.  Run the program and tests again.

## 34. Understand a Traceback

Consider:

``` python
def divide(a, b):
    return a / b


def calculate():
    return divide(10, 0)


print(calculate())
```

**Error**

``` text
Traceback (most recent call last):
  ...
  File "main.py", line 6, in calculate
    return divide(10, 0)
  File "main.py", line 2, in divide
    return a / b
ZeroDivisionError: division by zero
```

**How to read it**

-   `Traceback` starts the error report.
-   The stack frames show the sequence of function calls.
-   The final line gives the exception type and message.
-   The deepest relevant frame often points to the operation that
    failed.

Line numbers and paths may differ if you save the code in another file.

## 35. Debug with Print Statements

For a small problem, temporarily print variable values:

``` python
def calculate_average(marks):
    print("Received marks:", marks)

    total = sum(marks)
    print("Total:", total)

    average = total / len(marks)
    print("Average:", average)

    return average


print(calculate_average([80, 90, 100]))
```

**Output**

``` text
Received marks: [80, 90, 100]
Total: 270
Average: 90.0
90.0
```

Print debugging is quick, but remove unnecessary diagnostic prints from
production code or replace them with appropriate logging.

## 36. Use Python's `breakpoint()`

Python provides the built-in `breakpoint()` function.

### Example 5: Pause execution and inspect variables

``` python
def calculate_total(price, quantity):
    subtotal = price * quantity

    breakpoint()

    tax = subtotal * 0.18
    return subtotal + tax


print(calculate_total(100, 2))
```

When execution reaches `breakpoint()`, the debugger pauses and opens an
interactive prompt in a normal terminal.

Common `pdb` commands:

  Command        Purpose
  -------------- --------------------------
  `p variable`   Print a variable
  `n`            Execute the next line
  `s`            Step into a function
  `c`            Continue execution
  `l`            Show nearby source lines
  `q`            Quit the debugger

For example, at the debugger prompt:

``` text
(Pdb) p subtotal
200
(Pdb) n
(Pdb) p tax
36.0
(Pdb) c
236.0
```

The exact prompt and display can vary.

Remove or disable debugging breakpoints before deploying the
application.

## 37. Use `pdb` from the Command Line

You can also run a Python script under the debugger:

``` bash
python -m pdb main.py
```

This starts the script with the Python debugger.

Official documentation: <https://docs.python.org/3/library/pdb.html>

## 38. Debugging in VS Code

If you use Visual Studio Code:

1.  Open the project folder.
2.  Install or enable the Python extension.
3.  Open the Python file.
4.  Click beside a line number to set a breakpoint.
5.  Open the Run and Debug panel.
6.  Start debugging.
7.  Inspect variables in the Variables panel.
8.  Use Step Over, Step Into, and Continue.

Useful official guide: [VS Code Python
debugging](https://code.visualstudio.com/docs/python/debugging)

------------------------------------------------------------------------

# Part 7 --- Basic Automated Testing

## 39. Why Test Code?

A test checks whether code behaves as expected.

Manual testing is useful, but automated tests can be run repeatedly
after changes. They help catch regressions.

Python includes the `unittest` framework in its standard library.

## 40. Write Your First Unit Test

Create `calculator.py`:

``` python
def add(a, b):
    return a + b


def divide(a, b):
    if b == 0:
        raise ValueError("Cannot divide by zero.")

    return a / b
```

Create `test_calculator.py`:

``` python
import unittest

from calculator import add, divide


class TestCalculator(unittest.TestCase):

    def test_add(self):
        self.assertEqual(add(10, 20), 30)

    def test_divide(self):
        self.assertEqual(divide(10, 2), 5)

    def test_divide_by_zero(self):
        with self.assertRaises(ValueError):
            divide(10, 0)


if __name__ == "__main__":
    unittest.main()
```

Run:

``` bash
python -m unittest -v
```

**Expected output**

``` text
test_add ... ok
test_divide ... ok
test_divide_by_zero ... ok

----------------------------------------------------------------------
Ran 3 tests

OK
```

The exact formatting depends on the Python version and terminal.

### Common `unittest` assertions

  Assertion                      Purpose
  ------------------------------ -----------------------------------
  `assertEqual(a, b)`            Check equality
  `assertNotEqual(a, b)`         Check inequality
  `assertTrue(value)`            Check that a value is true
  `assertFalse(value)`           Check that a value is false
  `assertIsNone(value)`          Check for `None`
  `assertIn(item, collection)`   Check membership
  `assertRaises(Error)`          Check that an exception is raised

## 41. Test Student Validation

Suppose you have a `Student` class:

``` python
class Student:
    def __init__(self, name, marks):
        if not name:
            raise ValueError("Name cannot be empty.")

        if not marks:
            raise ValueError("At least one mark is required.")

        if any(mark < 0 or mark > 100 for mark in marks):
            raise ValueError("Marks must be between 0 and 100.")

        self.name = name
        self.marks = marks

    def average(self):
        return sum(self.marks) / len(self.marks)
```

Tests:

``` python
import unittest

from student import Student


class TestStudent(unittest.TestCase):

    def test_average(self):
        student = Student("Sai", [80, 90, 100])
        self.assertEqual(student.average(), 90)

    def test_empty_name(self):
        with self.assertRaises(ValueError):
            Student("", [80, 90])

    def test_invalid_marks(self):
        with self.assertRaises(ValueError):
            Student("Anu", [80, 120])


if __name__ == "__main__":
    unittest.main()
```

Run the tests from the project root:

``` bash
python -m unittest -v
```

------------------------------------------------------------------------

# Part 8 --- Practical Project: Improve Student Management System

## 42. Project Requirements

Use the project from earlier days and add:

-   Git version control.
-   A `.gitignore` file.
-   Separate modules for models, manager, and storage.
-   Logging for important events and failures.
-   Unit tests for student validation and average calculation.
-   A README with setup and run instructions.

### Suggested folder structure

``` text
student_management/
│
├── .git/
├── .venv/
├── .gitignore
├── README.md
├── requirements.txt
├── main.py
│
├── data/
│   └── students.json
│
├── logs/
│   └── app.log
│
├── student_app/
│   ├── __init__.py
│   ├── models.py
│   ├── manager.py
│   └── storage.py
│
└── tests/
    ├── __init__.py
    └── test_student.py
```

The `.git/` and `.venv/` directories are generated locally. `.git/` is
Git's repository data; `.venv/` is the local Python environment. Do not
manually create either directory as a substitute for the relevant
commands.

## 43. Configure Logging in the Application

At the beginning of `main.py`:

``` python
import logging
from pathlib import Path

Path("logs").mkdir(exist_ok=True)

logging.basicConfig(
    filename="logs/app.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(name)s - %(message)s",
    encoding="utf-8"
)

logger = logging.getLogger(__name__)


def main():
    logger.info("Student Management System started")

    try:
        # Start the application here.
        logger.info("Application is ready")

    except Exception:
        logger.exception("Unexpected application failure")
        raise


if __name__ == "__main__":
    main()
```

In a real application, catch expected errors at the appropriate layer.
Do not use a broad `except Exception` to hide failures. The example logs
an unexpected failure and re-raises it so the error remains visible.

## 44. Git Workflow for the Project

From the project root:

``` bash
git init
git status
git add .
git commit -m "Create student management project"
```

Create a feature branch:

``` bash
git switch -c feature-logging-tests
```

After implementing logging and tests:

``` bash
git add .
git commit -m "Add logging and student tests"
```

Switch back and merge:

``` bash
git switch main
git merge feature-logging-tests
```

Connect to a GitHub repository using the actual URL:

``` bash
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git branch -M main
git push -u origin main
```

If the remote is already configured, do not add it a second time. Check
it with:

``` bash
git remote -v
```

## 45. Project Completion Criteria

Your project is ready for review when:

-   The code is tracked in Git.
-   The `.gitignore` excludes `.venv/`, caches, and secrets.
-   The project is split into meaningful modules.
-   Important operations generate useful logs.
-   Expected errors are handled clearly.
-   Unit tests cover important behavior.
-   The README explains how to set up and run the project.
-   The repository is pushed to GitHub.
-   You can explain your commit history and branch workflow.

------------------------------------------------------------------------

# Part 9 --- Common Mistakes to Avoid

1.  **Committing everything blindly:** inspect `git status` and staged
    changes before committing.
2.  **Committing secrets:** never commit API keys, passwords, tokens, or
    private `.env` files.
3.  **Confusing Git and GitHub:** Git is the version-control tool;
    GitHub hosts repositories and collaboration features.
4.  **Working directly on `main` for every feature:** use feature
    branches when they make work safer and clearer.
5.  **Force-deleting branches casually:** confirm that unmerged work is
    no longer needed.
6.  **Ignoring merge conflicts:** resolve conflict markers, inspect the
    result, and run tests.
7.  **Using `print()` for all application diagnostics:** use logging for
    levels, timestamps, and persistent records.
8.  **Logging sensitive values:** logs can be retained and shared; keep
    them free of secrets and unnecessary personal data.
9.  **Catching exceptions without understanding them:** handle expected
    failures and let unexpected failures remain visible.
10. **Debugging without reproducing the issue:** first find a reliable
    way to make the problem happen.
11. **Testing only the happy path:** include invalid inputs and expected
    exceptions.
12. **Writing tests that depend on execution order:** each test should
    prepare its own required state.

# Part 10 --- Practice Exercises

Try these without copying the examples.

## Beginner

1.  Install Git and check its version.
2.  Configure your Git name and email.
3.  Create a repository for a simple Python program.
4.  Stage and commit a file.
5.  Modify the file and inspect changes with `git diff`.
6.  Create a `.gitignore` that excludes `.venv/` and `__pycache__/`.
7.  Practice `pwd`, `ls`, `cd`, `mkdir`, `touch`, `cat`, and `grep`.
8.  Add `INFO`, `WARNING`, and `ERROR` log messages to a Python script.

## Intermediate

9.  Create a feature branch and merge it into `main`.
10. Create a GitHub repository and push your local project.
11. Clone a repository into a different directory.
12. Add logging to the Student Management System.
13. Write unit tests for average calculation and invalid marks.
14. Use `breakpoint()` to inspect a function's local variables.
15. Create a test that checks whether an expected exception is raised.

## Advanced

16. Create a branch that changes the same line as another branch, then
    practice resolving the merge conflict.
17. Add a rotating log file handler using
    `logging.handlers.RotatingFileHandler`.
18. Organize tests into multiple files and run them with `unittest`.
19. Add tests for missing and invalid JSON files.
20. Create a GitHub pull request from a feature branch.
21. Write a README that includes installation, setup, testing, and usage
    commands.

# Part 11 --- Mini Quiz

Try answering before checking the answer key.

1.  What is version control?
2.  What is the difference between Git and GitHub?
3.  What are the working directory, staging area, and local repository?
4.  What does `git add` do?
5.  What does `git commit` do?
6.  Why use branches?
7.  What is a merge conflict?
8.  What is the purpose of `.gitignore`?
9.  What is the difference between `git fetch` and `git pull`?
10. What does `pwd` do?
11. What is the purpose of `grep`?
12. What are the main Python logging levels?
13. Why is `logging.exception()` useful inside an exception handler?
14. What information does a traceback provide?
15. What does `breakpoint()` do?
16. What is a unit test?
17. What does `assertRaises()` check?

## Answer key

1.  A system for tracking file changes over time.
2.  Git is version-control software; GitHub is a hosting and
    collaboration platform.
3.  The working directory contains current edits, the staging area
    selects changes for a commit, and the local repository stores
    committed history.
4.  It stages changes for the next commit.
5.  It records staged changes as a new snapshot in repository history.
6.  To isolate work such as features and fixes.
7.  A situation where Git cannot automatically combine changes.
8.  To tell Git which untracked files or patterns to ignore.
9.  `fetch` downloads remote updates; `pull` fetches and integrates
    them.
10. It prints the current working directory.
11. It searches text using a pattern.
12. `DEBUG`, `INFO`, `WARNING`, `ERROR`, and `CRITICAL`.
13. It logs the error message and exception traceback.
14. The sequence of calls leading to an error, along with the exception
    type and message.
15. It pauses execution and starts the configured debugger.
16. A test of a small unit of code, such as a function or method.
17. It checks that code inside the context raises the expected
    exception.

# Part 12 --- Day 6 Completion Checklist

-   [ ] I understand what version control is.
-   [ ] I can initialize a Git repository.
-   [ ] I can inspect status and diffs.
-   [ ] I can stage and commit changes.
-   [ ] I can read commit history.
-   [ ] I can create and switch branches.
-   [ ] I can merge a branch.
-   [ ] I understand how to resolve a merge conflict.
-   [ ] I can create a `.gitignore` file.
-   [ ] I can create a GitHub repository and push code.
-   [ ] I can clone and pull a repository.
-   [ ] I know essential Linux navigation and file commands.
-   [ ] I can use `grep`, `find`, and `tail`.
-   [ ] I can configure Python logging.
-   [ ] I can log exceptions with tracebacks.
-   [ ] I can read a Python traceback.
-   [ ] I can use `breakpoint()` or `pdb`.
-   [ ] I can write and run basic `unittest` tests.
-   [ ] I have added logs and tests to my Student Management System.

# Part 13 --- Suggested 3-Hour Study Plan

  Time           Activity
  -------------- -----------------------------------------------
  0--35 min      Git fundamentals, staging, commits, and diffs
  35--60 min     Branches, merge, and conflict concepts
  60--70 min     Break
  70--95 min     GitHub remote, clone, push, pull
  95--115 min    Essential Linux commands
  115--140 min   Python logging
  140--160 min   Tracebacks, breakpoints, and debugging
  160--175 min   Write and run unit tests
  175--180 min   Review and commit project changes

# Part 14 --- Free Learning Resources

-   [Pro Git Book](https://git-scm.com/book/en/v2)
-   [Git Official Reference](https://git-scm.com/docs)
-   [GitHub Skills](https://skills.github.com/)
-   [GitHub Docs --- About
    Git](https://docs.github.com/en/get-started/using-git/about-git)
-   [The Linux Command Line --- Free
    Book](https://linuxcommand.org/tlcl.php)
-   [Linux Journey](https://linuxjourney.com/)
-   [Python Logging HOWTO](https://docs.python.org/3/howto/logging.html)
-   [Python `logging`
    Documentation](https://docs.python.org/3/library/logging.html)
-   [Python `pdb`
    Documentation](https://docs.python.org/3/library/pdb.html)
-   [Python `unittest`
    Documentation](https://docs.python.org/3/library/unittest.html)
-   [Corey Schafer --- Git and GitHub YouTube
    search](https://www.youtube.com/results?search_query=Corey+Schafer+Git+GitHub)
-   [freeCodeCamp --- Git and GitHub Course YouTube
    search](https://www.youtube.com/results?search_query=freeCodeCamp+Git+and+GitHub+course)
-   [freeCodeCamp --- Linux Command Line YouTube
    search](https://www.youtube.com/results?search_query=freeCodeCamp+Linux+command+line+course)

# Part 15 --- What Comes Next: Day 7

Day 7 is the Week 1 review and mini-project day:

-   Review Python fundamentals from Days 1--6.
-   Complete the Student Management System.
-   Add input validation and error handling.
-   Organize the project into modules.
-   Save and load data using JSON.
-   Add logging and unit tests.
-   Track the project with Git.
-   Push it to GitHub.
-   Write a clear README.
-   Review weak topics and prepare for Week 2.

------------------------------------------------------------------------

**Day 6 target:** Work confidently with Git and GitHub, use the terminal
for everyday development tasks, and make your Python project easier to
debug and test. Be able to explain your repository history and
demonstrate at least a few automated tests.
