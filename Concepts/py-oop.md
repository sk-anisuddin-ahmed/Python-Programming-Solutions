# Python Object-Oriented Programming (OOP)
## OOP Concepts (Theory)

Object-Oriented Programming (OOP) is a programming paradigm that organizes code into objects containing data and behavior. Python supports all major OOP concepts.

**Core concepts:**

| Concept | Description |
| --- | --- |
| Class | A blueprint for creating objects. Defines attributes and methods. |
| Object | An instance of a class with its own data. |
| Encapsulation | Bundling data and methods together, hiding internal details using private attributes (`__attribute`). |
| Inheritance | Creating new classes from existing ones, inheriting attributes and methods. |
| Polymorphism | Different classes can have methods with the same name but different implementations. |
| Abstraction | Hiding complex implementation details and showing only essential features. |

**Key Python OOP features:**
- `__init__`: constructor method to initialize object attributes.
- `self`: reference to the current instance.
- `@property`: create getter and setter methods.
- `@staticmethod`: method that does not access instance data.
- `@classmethod`: method that works with class-level data.
- `@abstractmethod`: define methods that subclasses must implement.

---

## 1. OOP Overview

OOP models real-world entities as objects. Each object has data (state) and functions (behavior). You create objects from classes and then call methods on them.

```python
class Car:
    def __init__(self, brand, model):
        self.brand = brand
        self.model = model

    def full_name(self):
        return f"{self.brand} {self.model}"

c = Car("Toyota", "Corolla")
print(c.full_name())  # Toyota Corolla
```

**Explanation:** The class defines what a car has (brand, model) and what it can do (full_name). The object `c` stores its own data and uses the method to combine it.

---

## 2. Classes and Objects

**Definition:** A class is a blueprint. An object is a real instance created from it. Each object keeps its own data in instance attributes.

```python
class Person:
    species = "Homo sapiens"  # class attribute

    def __init__(self, name, age):
        self.name = name       # instance attribute
        self.age = age

    def greet(self):
        return f"Hi, I am {self.name}"

p = Person("Asha", 23)
print(p.greet())
```

**Explanation:** `species` is shared across all people, but each person has a different `name` and `age`. This is why class and instance attributes are different.

---

## 3. Class vs Instance Attributes

**Explanation:**
- Class attributes belong to the class and are shared.
- Instance attributes belong to each object.

```python
class Counter:
    total_created = 0

    def __init__(self):
        Counter.total_created += 1
        self.value = 0

c1 = Counter()
c2 = Counter()
print(Counter.total_created)  # 2
```

**Explanation:** `total_created` counts all objects, so it belongs to the class. `value` is unique per object, so it belongs to `self`.

---

## 4. Methods

**Theory:**
- Instance methods work on a specific object (`self`).
- Class methods work on the class (`cls`).
- Static methods are utility functions inside a class.

### 4.1 Instance Method

```python
class BankAccount:
    def __init__(self, balance=0):
        self.balance = balance

    def deposit(self, amount):
        self.balance += amount

acc = BankAccount(100)
acc.deposit(50)
print(acc.balance)  # 150
```

**Explanation:** `deposit` changes the account's balance, so it must be an instance method and use `self`.

### 4.2 Class Method

```python
class User:
    count = 0

    def __init__(self, name):
        self.name = name
        User.count += 1

    @classmethod
    def total_users(cls):
        return cls.count

u1 = User("Neel")
print(User.total_users())  # 1
```

**Explanation:** `total_users` reads the class variable `count`, so it is a class method.

### 4.3 Static Method

```python
class MathTools:
    @staticmethod
    def is_even(n):
        return n % 2 == 0

print(MathTools.is_even(10))  # True
```

**Explanation:** `is_even` uses only its input, so a static method is enough.

---

## 5. Encapsulation and Access Control

**Explanation:** Encapsulation keeps internal details hidden and exposes safe operations. Python uses naming conventions to signal access intent.

| Convention | Meaning | Example |
| --- | --- | --- |
| Public | no underscore | `name` |
| Protected | single underscore | `_age` |
| Private | double underscore | `__salary` |

```python
class Employee:
    def __init__(self, name, salary):
        self.name = name
        self._department = "IT"
        self.__salary = salary

    def get_salary(self):
        return self.__salary

e = Employee("Ravi", 50000)
print(e.name)
print(e.get_salary())
```

**Explanation:** Use public attributes freely. For private data, expose a method (like `get_salary`) so you control how it is read.

---

## 6. Properties

**Explanation:** Properties let you validate or control access while still using attribute-style access.

```python
class Product:
    def __init__(self, price):
        self.price = price

    @property
    def price(self):
        return self._price

    @price.setter
    def price(self, value):
        if value < 0:
            raise ValueError("Price must be non-negative")
        self._price = value

p = Product(100)
p.price = 120
print(p.price)
```

**Explanation:** You can read and write `price` like a normal attribute, but the setter checks for invalid values.

---

## 7. Inheritance

**Explanation:** Inheritance reuses and extends behavior from a parent class. Subclasses can override methods.

```python
class Animal:
    def speak(self):
        return "..."

class Dog(Animal):
    def speak(self):
        return "Woof"

pet = Dog()
print(pet.speak())
```

**Explanation:** `Dog` reuses the structure of `Animal` but changes the `speak` behavior.

---

## 8. Overriding and `super()`

**Explanation:** Overriding replaces a parent method. `super()` lets you reuse parent logic.

```python
class Person:
    def __init__(self, name):
        self.name = name

    def intro(self):
        return f"I am {self.name}"

class Student(Person):
    def __init__(self, name, grade):
        super().__init__(name)
        self.grade = grade

    def intro(self):
        return f"{super().intro()} in grade {self.grade}"

s = Student("Asha", 10)
print(s.intro())
```

**Explanation:** `Student` keeps the parent introduction and adds extra detail using `super()`.

---

## 9. Polymorphism

**Explanation:** Different objects can share the same interface. Python uses duck typing.

```python
class Bird:
    def speak(self):
        return "chirp"

class Duck:
    def speak(self):
        return "quack"

def make_sound(obj):
    return obj.speak()

print(make_sound(Bird()))
print(make_sound(Duck()))
```

**Explanation:** `make_sound` works with any object that has `speak`, even if the classes are different.

---

## 10. Abstraction with ABC

**Explanation:** Abstract base classes define required methods for subclasses. You should not instantiate them directly.

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass

class Circle(Shape):
    def __init__(self, r):
        self.r = r

    def area(self):
        return 3.14 * self.r * self.r

c = Circle(2)
print(c.area())
```

**Explanation:** `Shape` forces every subclass to implement `area`, so all shapes behave consistently.

---

## 11. Magic Methods

**Explanation:** Magic methods customize how objects behave with built-in operations.

```python
class Book:
    def __init__(self, title, pages):
        self.title = title
        self.pages = pages

    def __str__(self):
        return f"{self.title} ({self.pages} pages)"

b = Book("Python 101", 250)
print(b)
```

**Explanation:** Defining `__str__` controls how the object prints, making debugging and logs clearer.

---

## 12. Composition vs Inheritance

**Explanation:** Use composition for has-a relationships, inheritance for is-a relationships.

```python
class Engine:
    def start(self):
        return "engine started"

class Car:
    def __init__(self):
        self.engine = Engine()

    def start(self):
        return self.engine.start()

c = Car()
print(c.start())
```

**Explanation:** `Car` uses an `Engine` object instead of inheriting from it. This is a has-a relationship.

---

## 13. Dataclasses

**Explanation:** Dataclasses reduce boilerplate for data-holding classes.

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int

p = Point(1, 2)
print(p)
```

**Explanation:** Dataclasses auto-generate `__init__` and other methods, so you write less boilerplate.

---

## 14. Type Hints

**Explanation:** Type hints improve readability and tooling support.

```python
from typing import List

class Team:
    def __init__(self, members: List[str]):
        self.members = members

    def add(self, name: str) -> None:
        self.members.append(name)
```

**Explanation:** Type hints document expected types and help editors catch mistakes early.

---

## 15. Common OOP Mistakes

| Mistake | Fix |
| --- | --- |
| Forgetting `self` | Add `self` as first parameter |
| Mutable defaults | Use `None` and create inside `__init__` |
| Overusing inheritance | Prefer composition |
| Skipping `super()` | Call parent method when extending |

```python
class Bad:
    def __init__(self, items=[]):
        self.items = items

class Good:
    def __init__(self, items=None):
        self.items = items if items is not None else []
```

---

## 16. OOP Quick Reference

| Concept | Python Feature | Example |
| --- | --- | --- |
| Class | `class` | `class Car:` |
| Object | Instance | `c = Car()` |
| Constructor | `__init__` | `def __init__(self, x):` |
| Inheritance | `class B(A)` | `class Dog(Animal)` |
| Polymorphism | Duck typing | `obj.speak()` |
| Abstraction | `abc.ABC` | `class Shape(ABC)` |
| Encapsulation | Naming conventions | `_x`, `__x` |
| Properties | `@property` | `@price.setter` |
