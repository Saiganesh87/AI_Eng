# Python 2 --- Object-Oriented Programming (OOP)

> **Day 2 of the Python learning roadmap**\
> Focus: Classes, objects, constructors, attributes, methods,
> inheritance, encapsulation, polymorphism, and abstraction.

## Learning objectives

By the end of this lesson, you should be able to:

-   Explain why object-oriented programming is useful.
-   Create classes and objects.
-   Initialize objects with `__init__`.
-   Distinguish instance attributes from class attributes.
-   Use instance, class, and static methods correctly.
-   Reuse and extend behavior through inheritance.
-   Protect internal state with encapsulation and properties.
-   Use polymorphism to write flexible code.
-   Define interfaces with abstract base classes.
-   Build a small, practical OOP project.

## 1. What is Object-Oriented Programming?

Object-Oriented Programming (OOP) is a programming approach in which
code is organized around **objects**. An object combines:

-   **Data (attributes):** information the object stores.
-   **Behavior (methods):** actions the object can perform.

For example, a `Student` object might store a name, roll number, and
marks. It might also provide methods to display its details or calculate
its average.

### Why use OOP?

Without OOP, a program can become difficult to manage when many related
variables and functions are spread throughout the code. OOP groups
related data and behavior together.

Common benefits:

1.  **Organization:** related data and functions live together.
2.  **Reusability:** classes can be reused and extended.
3.  **Maintainability:** changes can be isolated to the relevant class.
4.  **Modeling:** real-world concepts can be represented naturally.
5.  **Flexibility:** polymorphism allows different objects to share a
    common interface.

Python supports OOP, but you do not need to use classes for every small
program. Use them when they make the design clearer.

## 2. Classes and Objects

A **class** is a blueprint. An **object** is an instance created from
that blueprint.

### Example 1: Create a class and an object

``` python
class Student:
    def study(self):
        print("The student is studying.")


student1 = Student()
student1.study()
```

**Output**

``` text
The student is studying.
```

**Explanation**

-   `class Student:` defines a class named `Student`.
-   `study` is a method defined inside the class.
-   `student1 = Student()` creates an object (an instance) of the class.
-   `student1.study()` calls the method on that object.
-   `self` refers to the current instance. Python supplies it
    automatically when you call an instance method through an object.

### Example 2: Create multiple objects

``` python
class Student:
    def introduce(self):
        print("Hello! I am a student.")


student1 = Student()
student2 = Student()

student1.introduce()
student2.introduce()
```

**Output**

``` text
Hello! I am a student.
Hello! I am a student.
```

Both objects are created from the same class. They are separate
instances.

## 3. Constructors --- `__init__`

A constructor-like initializer lets you set up an object when it is
created. In Python, `__init__` is the initializer method. Python creates
the instance first, then calls `__init__` to initialize it.

### Example 3: Initialize object data

``` python
class Student:
    def __init__(self, name, roll_number):
        self.name = name
        self.roll_number = roll_number

    def display(self):
        print("Name:", self.name)
        print("Roll number:", self.roll_number)


student1 = Student("Sai", 101)
student1.display()
```

**Output**

``` text
Name: Sai
Roll number: 101
```

**Explanation**

-   `__init__` runs automatically when `Student("Sai", 101)` creates an
    instance.
-   `name` and `roll_number` are parameters passed by the caller.
-   `self.name` and `self.roll_number` store values on this particular
    object.
-   `self` is not a Python keyword; it is the conventional name for the
    instance parameter.

### Example 4: Default values in `__init__`

``` python
class Laptop:
    def __init__(self, brand, ram=8):
        self.brand = brand
        self.ram = ram

    def display(self):
        print(f"Brand: {self.brand}, RAM: {self.ram} GB")


laptop1 = Laptop("Dell")
laptop2 = Laptop("Lenovo", 16)

laptop1.display()
laptop2.display()
```

**Output**

``` text
Brand: Dell, RAM: 8 GB
Brand: Lenovo, RAM: 16 GB
```

The `ram` parameter defaults to `8` if the caller does not supply a
value.

## 4. Instance Attributes and Class Attributes

An **instance attribute** belongs to one particular object. A **class
attribute** is defined on the class and is shared through the class
unless an instance overrides it.

### Example 5: Compare instance and class attributes

``` python
class Employee:
    company = "OpenTech"  # Class attribute

    def __init__(self, name, salary):
        self.name = name      # Instance attribute
        self.salary = salary  # Instance attribute


employee1 = Employee("Anu", 50000)
employee2 = Employee("Ravi", 60000)

print(employee1.name)
print(employee2.name)
print(employee1.company)
print(employee2.company)
```

**Output**

``` text
Anu
Ravi
OpenTech
OpenTech
```

**Explanation**

-   `company` is defined directly inside the class body, so it is a
    class attribute.
-   `name` and `salary` are assigned through `self`, so each object gets
    its own values.
-   Both objects can read `company` from the class.

### Important: Avoid changing shared mutable class attributes by accident

``` python
class Team:
    members = []  # Shared list: usually not what you want

    def add_member(self, name):
        self.members.append(name)


team1 = Team()
team2 = Team()

team1.add_member("Asha")
print(team2.members)
```

**Output**

``` text
['Asha']
```

Both instances refer to the same class-level list. If each team should
have its own list, initialize it on `self`:

``` python
class Team:
    def __init__(self):
        self.members = []

    def add_member(self, name):
        self.members.append(name)


team1 = Team()
team2 = Team()

team1.add_member("Asha")
print(team1.members)
print(team2.members)
```

**Output**

``` text
['Asha']
[]
```

**Rule:** use class attributes for data genuinely shared by all
instances (for example, a common company name or a constant). Use
instance attributes for per-object data.

## 5. Instance Methods, Class Methods, and Static Methods

Python classes commonly use three kinds of methods.

  -----------------------------------------------------------------------
  Method type             First parameter         Typical purpose
  ----------------------- ----------------------- -----------------------
  Instance method         `self`                  Read or modify one
                                                  object's state

  Class method            `cls`                   Work with the class or
                                                  provide alternative
                                                  constructors

  Static method           None required           Utility related to the
                                                  class, but not needing
                                                  object or class state
  -----------------------------------------------------------------------

### Example 6: All three method types

``` python
class Employee:
    company = "OpenTech"

    def __init__(self, name, salary):
        self.name = name
        self.salary = salary

    # Instance method
    def display(self):
        print(f"{self.name} earns {self.salary}")

    # Class method
    @classmethod
    def change_company(cls, new_name):
        cls.company = new_name

    # Static method
    @staticmethod
    def is_valid_salary(amount):
        return amount > 0


employee = Employee("Maya", 45000)

employee.display()

Employee.change_company("NextGen")
print(Employee.company)

print(Employee.is_valid_salary(45000))
print(Employee.is_valid_salary(-100))
```

**Output**

``` text
Maya earns 45000
NextGen
True
False
```

**Explanation**

-   `display(self)` uses the current object's `name` and `salary`.
-   `change_company(cls, new_name)` changes the class attribute.
    `@classmethod` tells Python to pass the class as `cls`.
-   `is_valid_salary(amount)` does not need object or class state, so it
    is a static method. `@staticmethod` prevents Python from
    automatically passing `self` or `cls`.

### Example 7: A class method as an alternative constructor

``` python
class Student:
    def __init__(self, name, marks):
        self.name = name
        self.marks = marks

    @classmethod
    def from_string(cls, text):
        name, marks = text.split(",")
        return cls(name, int(marks))


student = Student.from_string("Kiran,92")
print(student.name)
print(student.marks)
```

**Output**

``` text
Kiran
92
```

`from_string` is an alternative way to create a `Student`. It returns an
instance by calling `cls(...)`.

## 6. Inheritance

**Inheritance** allows a child class (subclass) to reuse and extend a
parent class (base class).

### Example 8: Basic inheritance

``` python
class Animal:
    def eat(self):
        print("This animal eats food.")


class Dog(Animal):
    def bark(self):
        print("The dog barks.")


dog = Dog()
dog.eat()   # Inherited from Animal
dog.bark()  # Defined in Dog
```

**Output**

``` text
This animal eats food.
The dog barks.
```

`Dog` inherits the `eat` method from `Animal`, and adds its own `bark`
method.

### Example 9: Overriding a parent method

A child class can provide its own implementation of a method inherited
from its parent. This is called **method overriding**.

``` python
class Animal:
    def sound(self):
        print("Animal makes a sound.")


class Dog(Animal):
    def sound(self):
        print("Dog barks.")


animal = Animal()
dog = Dog()

animal.sound()
dog.sound()
```

**Output**

``` text
Animal makes a sound.
Dog barks.
```

The `Dog` implementation replaces the inherited behavior when `sound()`
is called on a `Dog` object.

### Example 10: Using `super()`

Use `super()` to call a method from the next class in the method
resolution order. A common use is extending a parent's initializer.

``` python
class Person:
    def __init__(self, name):
        self.name = name

    def display(self):
        print("Name:", self.name)


class Student(Person):
    def __init__(self, name, roll_number):
        super().__init__(name)
        self.roll_number = roll_number

    def display(self):
        super().display()
        print("Roll number:", self.roll_number)


student = Student("Sai", 101)
student.display()
```

**Output**

``` text
Name: Sai
Roll number: 101
```

**Explanation**

-   `Student(Person)` declares `Person` as a base class.
-   `super().__init__(name)` runs the parent initializer so that
    `self.name` is initialized.
-   `super().display()` calls the parent implementation before the child
    prints its extra information.

### Types of inheritance

Commonly described patterns include:

1.  **Single:** one child inherits from one parent.
2.  **Multilevel:** a class inherits from a child class, forming a
    chain.
3.  **Hierarchical:** multiple child classes inherit from one parent.
4.  **Multiple:** one child inherits from more than one parent.
5.  **Hybrid:** a combination of inheritance patterns.

Example of multiple inheritance:

``` python
class Camera:
    def take_photo(self):
        print("Photo captured.")


class Phone:
    def make_call(self):
        print("Calling...")


class SmartPhone(Camera, Phone):
    pass


device = SmartPhone()
device.take_photo()
device.make_call()
```

**Output**

``` text
Photo captured.
Calling...
```

Python uses the **method resolution order (MRO)** to decide where to
look for inherited methods. You can inspect it with:

``` python
print(SmartPhone.mro())
```

**Output**

``` text
[<class '__main__.SmartPhone'>, <class '__main__.Camera'>, <class '__main__.Phone'>, <class 'object'>]
```

The exact module prefix in the output can differ depending on where you
run the code.

## 7. Encapsulation

**Encapsulation** means grouping data and the methods that operate on
it, while controlling how internal state is accessed or changed.

Python does not enforce private instance variables in the same way as
some languages. Instead, it uses naming conventions and mechanisms such
as properties.

### Naming conventions

-   `name`: public attribute.
-   `_balance`: internal-use convention; callers should generally treat
    it as non-public.
-   `__balance`: name-mangled attribute. Python changes its internal
    name to reduce accidental name clashes; this is not absolute
    security or true privacy.

### Example 11: Validate changes with a property

``` python
class BankAccount:
    def __init__(self, owner, balance):
        self.owner = owner
        self._balance = balance

    @property
    def balance(self):
        return self._balance

    def deposit(self, amount):
        if amount <= 0:
            print("Deposit must be greater than zero.")
            return

        self._balance += amount
        print("Deposit successful.")

    def withdraw(self, amount):
        if amount <= 0:
            print("Withdrawal must be greater than zero.")
        elif amount > self._balance:
            print("Insufficient balance.")
        else:
            self._balance -= amount
            print("Withdrawal successful.")


account = BankAccount("Sai", 5000)

print("Balance:", account.balance)
account.deposit(1500)
account.withdraw(2000)
account.withdraw(10000)
print("Final balance:", account.balance)
```

**Output**

``` text
Balance: 5000
Deposit successful.
Withdrawal successful.
Insufficient balance.
Final balance: 4500
```

**Explanation**

-   `_balance` communicates that the value is intended for internal use.
-   `@property` allows the balance to be read using `account.balance`,
    like an attribute.
-   The deposit and withdrawal methods validate input before changing
    the balance.
-   There is no public setter, so callers cannot assign to
    `account.balance` directly.

### Example 12: A property with a setter

``` python
class Product:
    def __init__(self, price):
        self.price = price

    @property
    def price(self):
        return self._price

    @price.setter
    def price(self, value):
        if value < 0:
            raise ValueError("Price cannot be negative.")
        self._price = value


product = Product(500)
print(product.price)

product.price = 750
print(product.price)
```

**Output**

``` text
500
750
```

If you try `product.price = -10`, Python raises:

``` text
ValueError: Price cannot be negative.
```

Properties let you preserve a simple attribute-style interface while
validating assignments.

## 8. Polymorphism

**Polymorphism** means that different object types can be used through a
common interface, with each type providing its own behavior.

### Example 13: Same method name, different behavior

``` python
class Dog:
    def sound(self):
        return "Bark"


class Cat:
    def sound(self):
        return "Meow"


class Cow:
    def sound(self):
        return "Moo"


animals = [Dog(), Cat(), Cow()]

for animal in animals:
    print(animal.sound())
```

**Output**

``` text
Bark
Meow
Moo
```

The loop does not need to check whether an object is a `Dog`, `Cat`, or
`Cow`. It simply calls `sound()`.

### Example 14: Polymorphism through a shared interface

``` python
class PDFReport:
    def export(self):
        print("Exporting PDF report.")


class CSVReport:
    def export(self):
        print("Exporting CSV report.")


def export_report(report):
    report.export()


export_report(PDFReport())
export_report(CSVReport())
```

**Output**

``` text
Exporting PDF report.
Exporting CSV report.
```

This style is often described as **duck typing**: if an object supports
the operation your code needs, your code can use it. The object does not
necessarily need to inherit from a particular base class.

## 9. Abstraction

**Abstraction** means exposing the essential operations while hiding
implementation details. In Python, the `abc` module provides abstract
base classes.

An abstract method declares an operation that concrete subclasses are
expected to implement. A class with unimplemented abstract methods
cannot be instantiated.

### Example 15: Abstract base class

``` python
from abc import ABC, abstractmethod


class Shape(ABC):
    @abstractmethod
    def area(self):
        pass


class Rectangle(Shape):
    def __init__(self, width, height):
        self.width = width
        self.height = height

    def area(self):
        return self.width * self.height


class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return 3.14 * self.radius ** 2


rectangle = Rectangle(5, 4)
circle = Circle(3)

print("Rectangle area:", rectangle.area())
print("Circle area:", circle.area())
```

**Output**

``` text
Rectangle area: 20
Circle area: 28.26
```

**Explanation**

-   `ABC` is the base class for abstract base classes.
-   `@abstractmethod` marks `area()` as an operation subclasses must
    implement.
-   `Rectangle` and `Circle` each provide their own `area()`
    implementation.
-   You cannot create `Shape()` directly because its abstract method has
    not been implemented.

### Example 16: What happens if a subclass does not implement the abstract method?

``` python
from abc import ABC, abstractmethod


class Payment(ABC):
    @abstractmethod
    def pay(self, amount):
        pass


class CardPayment(Payment):
    pass


payment = CardPayment()
```

**Result**

``` text
TypeError: Can't instantiate abstract class CardPayment
with abstract method pay
```

The wording may appear on one line or wrap differently depending on the
Python version and terminal.

## 10. The Four Pillars of OOP

The four commonly taught pillars are:

  -----------------------------------------------------------------------
  Pillar                  Meaning                 Python example
  ----------------------- ----------------------- -----------------------
  Encapsulation           Keep data and related   Properties and
                          behavior together;      validation methods
                          control access to state 

  Inheritance             Reuse and extend an     `class Dog(Animal)`
                          existing class          

  Polymorphism            Common operations can   Different `sound()` or
                          have type-specific      `export()` methods
                          behavior                

  Abstraction             Define essential        `ABC` and
                          operations while hiding `@abstractmethod`
                          implementation details  
  -----------------------------------------------------------------------

**Remember:** `__init__`, class attributes, and method types are
important OOP concepts, but they are not additional pillars.

## 11. Practical Project --- Student Management System

This project combines classes, objects, constructors, instance
attributes, methods, encapsulation, and basic validation.

### Project requirements

-   Create a `Student` class.
-   Store each student's name, roll number, and marks.
-   Add a method to calculate the average.
-   Add a method to display student details.
-   Create a `StudentManager` class to store and display multiple
    students.
-   Reject marks outside the range 0--100.

### Complete code

``` python
class Student:
    def __init__(self, name, roll_number, marks):
        self.name = name
        self.roll_number = roll_number
        self._marks = []
        self.set_marks(marks)

    @property
    def marks(self):
        return self._marks.copy()

    def set_marks(self, marks):
        if not marks:
            raise ValueError("A student must have at least one mark.")

        if any(mark < 0 or mark > 100 for mark in marks):
            raise ValueError("Marks must be between 0 and 100.")

        self._marks = list(marks)

    def average(self):
        return sum(self._marks) / len(self._marks)

    def grade(self):
        average = self.average()

        if average >= 90:
            return "A"
        elif average >= 75:
            return "B"
        elif average >= 60:
            return "C"
        elif average >= 40:
            return "D"
        return "F"

    def display(self):
        print(f"Name: {self.name}")
        print(f"Roll number: {self.roll_number}")
        print(f"Marks: {self._marks}")
        print(f"Average: {self.average():.2f}")
        print(f"Grade: {self.grade()}")


class StudentManager:
    def __init__(self):
        self.students = []

    def add_student(self, student):
        self.students.append(student)
        print(f"{student.name} added successfully.")

    def display_all(self):
        if not self.students:
            print("No students found.")
            return

        for student in self.students:
            print("-" * 30)
            student.display()


manager = StudentManager()

student1 = Student("Sai", 101, [90, 85, 95])
student2 = Student("Anu", 102, [78, 82, 88])

manager.add_student(student1)
manager.add_student(student2)

print("\nSTUDENT RECORDS")
manager.display_all()
```

### Expected output

``` text
Sai added successfully.
Anu added successfully.

STUDENT RECORDS
------------------------------
Name: Sai
Roll number: 101
Marks: [90, 85, 95]
Average: 90.00
Grade: A
------------------------------
Name: Anu
Roll number: 102
Marks: [78, 82, 88]
Average: 82.67
Grade: B
```

### How the project uses OOP

-   `Student` and `StudentManager` are classes.
-   `student1`, `student2`, and `manager` are objects.
-   `__init__` initializes object data.
-   `name`, `roll_number`, and `_marks` are instance attributes.
-   `average()`, `grade()`, and `display()` are instance methods.
-   `marks` is exposed through a property; the returned list is a copy.
-   `StudentManager` groups operations for managing several students.

**Try extending it:** add search by roll number, update marks, delete a
student, save records to JSON, and load them when the program starts.
JSON persistence connects this lesson to Day 1's file-handling topics.

## 12. Common OOP Mistakes

1.  **Forgetting `self`:** instance methods normally need `self` as
    their first parameter.
2.  **Confusing class and instance attributes:** a class-level mutable
    list can accidentally be shared by all instances.
3.  **Forgetting `super()`:** a child initializer may fail to initialize
    parent data if it replaces the parent's initializer without calling
    it where needed.
4.  **Using inheritance for everything:** composition (one object
    containing another) is often simpler when there is no genuine "is-a"
    relationship.
5.  **Treating `_name` as secure private data:** the underscore is a
    convention, not an access-control barrier.
6.  **Making every method static:** if a method needs an object's state,
    make it an instance method.
7.  **Using `print()` instead of `return` for reusable logic:** return
    values so other code can use them.

## 13. Practice Exercises

Try solving these without looking at the examples first.

### Beginner

1.  Create a `Car` class with `brand`, `model`, and `year`. Add a method
    to display the details.
2.  Create two `Book` objects with different titles and authors.
3.  Create a `Rectangle` class with a constructor and methods to
    calculate area and perimeter.
4.  Create an `Employee` class with a class attribute `company` and
    instance attributes `name` and `salary`.
5.  Create a `Counter` class whose instance method increments and
    displays a count.

### Intermediate

6.  Create a `BankAccount` class with deposit and withdrawal validation.
7.  Create a `Person` parent class and `Teacher` and `Student` child
    classes.
8.  Override a `calculate_salary()` method in two different employee
    subclasses.
9.  Create a `Temperature` class with a property that rejects values
    below absolute zero in Celsius (`-273.15`).
10. Create a `Vehicle` base class and `Car` and `Bike` subclasses. Use
    `super()` to initialize shared data.

### Advanced

11. Create an abstract `Notification` class with an abstract `send()`
    method. Implement `EmailNotification` and `SMSNotification`.
12. Create `Shape`, `Circle`, and `Rectangle` classes and calculate
    areas polymorphically.
13. Create a `Library` class that manages multiple `Book` objects. Add
    methods to add, search, and list books.
14. Create a `ShoppingCart` class that stores products, calculates the
    total, and validates quantities.
15. Extend the Student Management System to save and load student data
    using JSON.

## 14. Mini Quiz

Try answering before checking the answer key.

1.  What is the difference between a class and an object?
2.  What is the purpose of `self`?
3.  When is `__init__` called?
4.  What is the difference between an instance attribute and a class
    attribute?
5.  Which decorator is used to define a class method?
6.  Which decorator is used to define a static method?
7.  What is method overriding?
8.  What does `super()` help you do?
9.  What is the purpose of `@property`?
10. What do `ABC` and `@abstractmethod` provide?

### Answer key

1.  A class is a blueprint; an object is an instance of that class.
2.  It refers to the current instance inside an instance method.
3.  It is called automatically to initialize a newly created instance.
4.  An instance attribute belongs to one object; a class attribute is
    defined on the class and can be shared.
5.  `@classmethod`.
6.  `@staticmethod`.
7.  A subclass provides its own implementation of an inherited method.
8.  It accesses the next implementation in the method resolution order,
    commonly to extend parent behavior.
9.  It provides controlled attribute-style access, often with
    validation.
10. They support abstract interfaces and prevent instantiation until
    required abstract methods are implemented.

## 15. Day 2 Completion Checklist

Mark each item only after you can explain it and write a small example
without copying.

-   [ ] I can create a class and instantiate multiple objects.
-   [ ] I understand `self` and `__init__`.
-   [ ] I can distinguish instance attributes from class attributes.
-   [ ] I can write instance, class, and static methods.
-   [ ] I can use single and multiple inheritance.
-   [ ] I understand method overriding and `super()`.
-   [ ] I can validate data using properties.
-   [ ] I can explain polymorphism and duck typing.
-   [ ] I can create an abstract base class.
-   [ ] I have completed the Student Management System.
-   [ ] I have attempted at least 10 practice exercises.

## 16. Suggested 3-Hour Study Plan

  Time           Activity
  -------------- -----------------------------------------------
  0--35 min      Classes, objects, `self`, and `__init__`
  35--65 min     Instance/class attributes and method types
  65--75 min     Break
  75--115 min    Inheritance, overriding, and `super()`
  115--145 min   Encapsulation, polymorphism, and abstraction
  145--175 min   Build the Student Management System
  175--180 min   Explain the concepts aloud and note questions

If a topic takes longer, prioritize understanding and coding over
rushing through every exercise.

## 17. Free Learning Resources

-   [Python Classes --- Official Python
    Tutorial](https://docs.python.org/3/tutorial/classes.html)
-   [Python Data Model --- Official
    Documentation](https://docs.python.org/3/reference/datamodel.html)
-   [Python `abc` Module --- Official
    Documentation](https://docs.python.org/3/library/abc.html)
-   [Corey Schafer --- Python OOP YouTube
    search](https://www.youtube.com/results?search_query=Corey+Schafer+Python+OOP)
-   [freeCodeCamp --- Python OOP YouTube
    search](https://www.youtube.com/results?search_query=freeCodeCamp+Python+OOP+full+course)

## 18. What Comes Next --- Day 3

Day 3 focuses on:

-   Exception handling: `try`, `except`, `else`, and `finally`.
-   Raising exceptions with `raise`.
-   Creating custom exceptions.
-   Reading and writing files.
-   Working with JSON using `json.load()` and `json.dump()`.
-   Building reliable file persistence for the Student Management
    System.

------------------------------------------------------------------------

**Day 2 target:** Do not just memorize the four pillars. Be able to
build a small class-based program, explain why each class exists, and
describe how objects interact.
