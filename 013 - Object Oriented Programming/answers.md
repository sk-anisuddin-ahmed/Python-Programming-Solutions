# Object Oriented Programming - Challenges

## OOP Concepts Introduction

Object-Oriented Programming (OOP) is a programming paradigm that organizes code into objects containing data and behavior. Python supports all major OOP concepts:

### Core Concepts

| Concept | Description |
|---------|-------------|
| **Class** | A blueprint for creating objects. Defines attributes and methods. |
| **Object** | An instance of a class with its own data. |
| **Encapsulation** | Bundling data and methods together, hiding internal details using private attributes (`__attribute`). |
| **Inheritance** | Creating new classes from existing ones, inheriting attributes and methods. |
| **Polymorphism** | Different classes can have methods with the same name but different implementations. |
| **Abstraction** | Hiding complex implementation details and showing only essential features. |

### Key Python OOP Features

- **`__init__`** - Constructor method to initialize object attributes
- **`self`** - Reference to the current instance
- **`@property`** - Create getter/setter methods
- **`@staticmethod`** - Methods that don't access instance data
- **`@classmethod`** - Methods that work with class-level data
- **`@abstractmethod`** - Define methods that subclasses must implement

---

## Problem 001: Create a simple class
Create a class `Person` with attributes `name` and `age`.

**Input:**
```python
p = Person("Alice", 25)
```

**Output:**
```
Name: Alice, Age: 25
```

**Solution:**
```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age
    
    def display(self):
        print(f"Name: {self.name}, Age: {self.age}")

p = Person("Alice", 25)
p.display()
```

---

## Problem 002: Class with method
Create a `Rectangle` class with methods to calculate area and perimeter.

**Input:**
```python
r = Rectangle(5, 3)
```

**Output:**
```
Area: 15
Perimeter: 16
```

**Solution:**
```python
class Rectangle:
    def __init__(self, length, width):
        self.length = length
        self.width = width
    
    def area(self):
        return self.length * self.width
    
    def perimeter(self):
        return 2 * (self.length + self.width)

r = Rectangle(5, 3)
print(f"Area: {r.area()}")
print(f"Perimeter: {r.perimeter()}")
```

---

## Problem 003: Class with default values
Create a `Car` class with default color as "White".

**Input:**
```python
car1 = Car("Toyota")
car2 = Car("Honda", "Red")
```

**Output:**
```
Toyota - White
Honda - Red
```

**Solution:**
```python
class Car:
    def __init__(self, brand, color="White"):
        self.brand = brand
        self.color = color
    
    def display(self):
        print(f"{self.brand} - {self.color}")

car1 = Car("Toyota")
car2 = Car("Honda", "Red")
car1.display()
car2.display()
```

---

## Problem 004: Class variable vs Instance variable
Demonstrate the difference between class and instance variables.

**Input:**
```python
s1 = Student("Alice")
s2 = Student("Bob")
```

**Output:**
```
School: ABC High
Total Students: 2
```

**Solution:**
```python
class Student:
    school = "ABC High"
    count = 0
    
    def __init__(self, name):
        self.name = name
        Student.count += 1

s1 = Student("Alice")
s2 = Student("Bob")
print(f"School: {Student.school}")
print(f"Total Students: {Student.count}")
```

---

## Problem 005: Inheritance
Create a `Dog` class that inherits from `Animal` class.

**Input:**
```python
dog = Dog("Buddy")
```

**Output:**
```
Buddy makes a sound
Buddy barks
```

**Solution:**
```python
class Animal:
    def __init__(self, name):
        self.name = name
    
    def speak(self):
        print(f"{self.name} makes a sound")

class Dog(Animal):
    def bark(self):
        print(f"{self.name} barks")

dog = Dog("Buddy")
dog.speak()
dog.bark()
```

---

## Problem 006: Method overriding
Override parent class method in child class.

**Input:**
```python
cat = Cat("Whiskers")
dog = Dog("Rex")
```

**Output:**
```
Whiskers meows
Rex barks
```

**Solution:**
```python
class Animal:
    def __init__(self, name):
        self.name = name
    
    def speak(self):
        print(f"{self.name} makes a sound")

class Cat(Animal):
    def speak(self):
        print(f"{self.name} meows")

class Dog(Animal):
    def speak(self):
        print(f"{self.name} barks")

cat = Cat("Whiskers")
dog = Dog("Rex")
cat.speak()
dog.speak()
```

---

## Problem 007: Multiple inheritance
Create a class that inherits from multiple parent classes.

**Input:**
```python
child = Child()
```

**Output:**
```
Method from Father
Method from Mother
```

**Solution:**
```python
class Father:
    def skill_father(self):
        print("Method from Father")

class Mother:
    def skill_mother(self):
        print("Method from Mother")

class Child(Father, Mother):
    pass

child = Child()
child.skill_father()
child.skill_mother()
```

---

## Problem 008: Encapsulation - Private attributes
Create a `BankAccount` class with private balance attribute.

**Input:**
```python
account = BankAccount(1000)
account.deposit(500)
account.withdraw(200)
```

**Output:**
```
Balance: 1300
```

**Solution:**
```python
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance
    
    def deposit(self, amount):
        self.__balance += amount
    
    def withdraw(self, amount):
        if amount <= self.__balance:
            self.__balance -= amount
    
    def get_balance(self):
        return self.__balance

account = BankAccount(1000)
account.deposit(500)
account.withdraw(200)
print(f"Balance: {account.get_balance()}")
```

---

## Problem 009: Property decorator
Use @property to create getter and setter.

**Input:**
```python
c = Circle(5)
c.radius = 10
```

**Output:**
```
Area: 314.159...
```

**Solution:**
```python
import math

class Circle:
    def __init__(self, radius):
        self._radius = radius
    
    @property
    def radius(self):
        return self._radius
    
    @radius.setter
    def radius(self, value):
        if value > 0:
            self._radius = value
    
    @property
    def area(self):
        return math.pi * self._radius ** 2

c = Circle(5)
c.radius = 10
print(f"Area: {c.area}")
```

---

## Problem 010: Static method
Create a utility class with static methods.

**Input:**
```python
MathUtils.add(5, 3)
MathUtils.multiply(4, 7)
```

**Output:**
```
8
28
```

**Solution:**
```python
class MathUtils:
    @staticmethod
    def add(a, b):
        return a + b
    
    @staticmethod
    def multiply(a, b):
        return a * b

print(MathUtils.add(5, 3))
print(MathUtils.multiply(4, 7))
```

---

## Problem 011: Class method
Create a class method to create objects from different formats.

**Input:**
```python
p = Person.from_string("John-25")
```

**Output:**
```
Name: John, Age: 25
```

**Solution:**
```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age
    
    @classmethod
    def from_string(cls, data):
        name, age = data.split("-")
        return cls(name, int(age))
    
    def display(self):
        print(f"Name: {self.name}, Age: {self.age}")

p = Person.from_string("John-25")
p.display()
```

---

## Problem 012: __str__ and __repr__ methods
Implement string representation methods.

**Input:**
```python
book = Book("Python 101", "John Doe")
print(book)
```

**Output:**
```
Book: Python 101 by John Doe
```

**Solution:**
```python
class Book:
    def __init__(self, title, author):
        self.title = title
        self.author = author
    
    def __str__(self):
        return f"Book: {self.title} by {self.author}"
    
    def __repr__(self):
        return f"Book('{self.title}', '{self.author}')"

book = Book("Python 101", "John Doe")
print(book)
```

---

## Problem 013: Operator overloading
Implement addition operator for a custom class.

**Input:**
```python
v1 = Vector(2, 3)
v2 = Vector(5, 7)
v3 = v1 + v2
```

**Output:**
```
Vector(7, 10)
```

**Solution:**
```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)
    
    def __repr__(self):
        return f"Vector({self.x}, {self.y})"

v1 = Vector(2, 3)
v2 = Vector(5, 7)
v3 = v1 + v2
print(v3)
```

---

## Problem 014: Comparison operators
Implement comparison for a class.

**Input:**
```python
e1 = Employee("Alice", 50000)
e2 = Employee("Bob", 60000)
print(e1 < e2)
```

**Output:**
```
True
```

**Solution:**
```python
class Employee:
    def __init__(self, name, salary):
        self.name = name
        self.salary = salary
    
    def __lt__(self, other):
        return self.salary < other.salary
    
    def __eq__(self, other):
        return self.salary == other.salary

e1 = Employee("Alice", 50000)
e2 = Employee("Bob", 60000)
print(e1 < e2)
```

---

## Problem 015: Abstract base class
Create an abstract class with abstract methods.

**Input:**
```python
circle = Circle(5)
rectangle = Rectangle(4, 6)
```

**Output:**
```
Circle Area: 78.54
Rectangle Area: 24
```

**Solution:**
```python
from abc import ABC, abstractmethod
import math

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass

class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius
    
    def area(self):
        return math.pi * self.radius ** 2

class Rectangle(Shape):
    def __init__(self, length, width):
        self.length = length
        self.width = width
    
    def area(self):
        return self.length * self.width

circle = Circle(5)
rectangle = Rectangle(4, 6)
print(f"Circle Area: {circle.area():.2f}")
print(f"Rectangle Area: {rectangle.area()}")
```

---

## Problem 016: Polymorphism
Demonstrate polymorphism with different shapes.

**Input:**
```python
shapes = [Circle(3), Square(4), Triangle(3, 4)]
```

**Output:**
```
Circle area: 28.27
Square area: 16
Triangle area: 6.0
```

**Solution:**
```python
import math

class Circle:
    def __init__(self, radius):
        self.radius = radius
    def area(self):
        return math.pi * self.radius ** 2

class Square:
    def __init__(self, side):
        self.side = side
    def area(self):
        return self.side ** 2

class Triangle:
    def __init__(self, base, height):
        self.base = base
        self.height = height
    def area(self):
        return 0.5 * self.base * self.height

shapes = [Circle(3), Square(4), Triangle(3, 4)]
for shape in shapes:
    print(f"{shape.__class__.__name__} area: {shape.area():.2f}")
```

---

## Problem 017: Composition
Create a class using composition (has-a relationship).

**Input:**
```python
laptop = Laptop("Dell", Battery(5000))
```

**Output:**
```
Dell laptop with 5000mAh battery
```

**Solution:**
```python
class Battery:
    def __init__(self, capacity):
        self.capacity = capacity
    
    def info(self):
        return f"{self.capacity}mAh battery"

class Laptop:
    def __init__(self, brand, battery):
        self.brand = brand
        self.battery = battery
    
    def display(self):
        print(f"{self.brand} laptop with {self.battery.info()}")

laptop = Laptop("Dell", Battery(5000))
laptop.display()
```

---

## Problem 018: __len__ and __getitem__ methods
Make a class iterable and support indexing.

**Input:**
```python
playlist = Playlist(["Song1", "Song2", "Song3"])
print(len(playlist))
print(playlist[1])
```

**Output:**
```
3
Song2
```

**Solution:**
```python
class Playlist:
    def __init__(self, songs):
        self.songs = songs
    
    def __len__(self):
        return len(self.songs)
    
    def __getitem__(self, index):
        return self.songs[index]

playlist = Playlist(["Song1", "Song2", "Song3"])
print(len(playlist))
print(playlist[1])
```

---

## Problem 019: Context manager using __enter__ and __exit__
Create a custom context manager.

**Input:**
```python
with Timer():
    sum(range(1000000))
```

**Output:**
```
Time elapsed: 0.05 seconds
```

**Solution:**
```python
import time

class Timer:
    def __enter__(self):
        self.start = time.time()
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        elapsed = time.time() - self.start
        print(f"Time elapsed: {elapsed:.2f} seconds")
        return False

with Timer():
    sum(range(1000000))
```

---

## Problem 020: Dataclass
Use dataclass decorator to create a class.

**Input:**
```python
p = Point(3, 4)
q = Point(3, 4)
print(p == q)
```

**Output:**
```
True
```

**Solution:**
```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int

p = Point(3, 4)
q = Point(3, 4)
print(p == q)
print(p)
```
