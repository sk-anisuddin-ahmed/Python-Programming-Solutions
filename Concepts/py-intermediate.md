# Python Intermediate Concepts

---

## 1. Expressions

An **expression** combines operators and operands to produce a value. Python evaluates expressions by precedence.

### 1.1 Common Expression Types

| Type | Description | Example |
| --- | --- | --- |
| Arithmetic | Numeric operations | `10 * 3 + 5` → `35` |
| Relational | Comparison returning bool | `5 > 3` → `True` |
| Logical | Boolean operations | `True and False` → `False` |
| Bitwise | Binary operations on integers | `12 >> 2` → `3` |

```python
result = 10 + 3 * 4     # 22 (* before +)
is_greater = (5 + 3) >= (10 - 2)  # True
check = (5 > 3) and (2 < 4)  # True
a = 12        # binary: 1100
x = a >> 2    # 3
y = a << 1    # 24
```

### 1.2 Operator Precedence (High to Low)

| Order | Operators |
| --- | --- |
| 1 | `()` |
| 2 | `**` |
| 3 | `+x`, `-x`, `~x` |
| 4 | `*`, `/`, `//`, `%` |
| 5 | `+`, `-` |
| 6 | `<<`, `>>` |
| 7 | `&` |
| 8 | `^` |
| 9 | `\|` |
| 10 | `==`, `!=`, `<`, `<=`, `>`, `>=`, `is`, `in` |
| 11 | `not` |
| 12 | `and` |
| 13 | `or` |

```python
x = 2 + 3 * 4      # 14
x = (2 + 3) * 4    # 20
x = 2 ** 3 ** 2    # 512 (right-to-left)
x = 10 - 4 - 2     # 4 (left-to-right)
```

> **Tip:** Use parentheses for clarity even when not strictly required.

---

## 2. Conditional Statements

Control program flow based on boolean conditions. Python uses indentation to define blocks.

### 2.1 `if`, `elif`, `else`

```python
score = 75
if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "F"
print(grade)  # C
```

### 2.2 Nested `if`

```python
age = 70
is_member = True
if age >= 60:
    if is_member:
        print("30% senior discount!")
    else:
        print("20% senior discount.")
```

> **Tip:** Avoid deep nesting by using early returns or helper functions.

### 2.3 `match-case` (Python 3.10+)

```python
cmd = "start"
match cmd:
    case "start":
        print("Starting...")
    case "stop" | "quit":
        print("Stopping...")
    case _:
        print("Unknown command")
```

```python
point = (0, 5)
match point:
    case (0, 0):
        print("Origin")
    case (0, y):
        print(f"On Y-axis at y={y}")
    case (x, 0):
        print(f"On X-axis at x={x}")
    case (x, y):
        print(f"Point at ({x}, {y})")
```

---

## 3. Loops and Iteration

Use `while` for condition-based loops and `for` to iterate over iterables.

### 3.1 `while`

```python
count = 0
while count < 3:
    print(count)
    count += 1
```

```python
while True:
    user = input("Enter 'q' to quit: ")
    if user == "q":
        break
```

### 3.2 `for` and `range`

```python
for fruit in ["apple", "banana", "cherry"]:
    print(fruit)

for ch in "abc":
    print(ch)

for i in range(3):
    print(i)
```

```python
range(5)
range(2, 5)
range(0, 10, 2)
range(5, 0, -1)
```

### 3.3 `enumerate` and dict iteration

```python
fruits = ["apple", "banana", "cherry"]
for i, fruit in enumerate(fruits):
    print(f"{i}: {fruit}")

d = {"a": 1, "b": 2}
for key, val in d.items():
    print(f"{key}={val}")
```

### 3.4 Loop Control

| Statement | Effect |
| --- | --- |
| `break` | Exit the loop immediately |
| `continue` | Skip to the next iteration |
| `pass` | Do nothing (placeholder) |

```python
for i in range(5):
    if i == 2:
        continue
    if i == 4:
        break
    print(i)
```

### 3.5 `else` with loops

```python
for i in range(3):
    print(i)
else:
    print("Done")
```

```python
for i in range(3):
    if i == 1:
        break
    print(i)
else:
    print("Done")  # not executed
```

### 3.6 Iterator Protocol (Conceptual)

```python
nums = [10, 20, 30]
it = iter(nums)
print(next(it))
```

---

## 4. Regular Expressions (Regex)

Pattern-based string searching and manipulation with the `re` module.

### 4.1 Core Functions

| Function | Use |
| --- | --- |
| `re.search` | First match anywhere |
| `re.match` | Match at start |
| `re.findall` | All matches as list |
| `re.finditer` | All matches as iterator |
| `re.sub` | Replace matches |
| `re.split` | Split by pattern |
| `re.compile` | Precompile pattern |

```python
import re

text = "cat bat rat mat"
matches = re.findall(r"[cbr]at", text)
result = re.sub(r"at", "ow", text)
parts = re.split(r"\s+", text)
```

### 4.2 Groups and Match Objects

```python
import re

text = "Email: user@example.com"
m = re.search(r"(\w+)@(\w+)\.(\w+)", text)
if m:
    print(m.group())
    print(m.group(1))
    print(m.span())
```

### 4.3 Metacharacters (Quick Map)

| Symbol | Meaning |
| --- | --- |
| `.` | Any char except newline |
| `^`, `$` | Start, end |
| `*`, `+`, `?` | Repetition |
| `{n}`, `{n,m}` | Exact / range |
| `[]`, `[^]` | Character class / negated |
| `\|` | OR |
| `()` | Grouping |

### 4.4 Special Sequences

| Sequence | Meaning |
| --- | --- |
| `\d`, `\D` | Digit / non-digit |
| `\w`, `\W` | Word / non-word |
| `\s`, `\S` | Whitespace / non-whitespace |
| `\b` | Word boundary |

### 4.5 Flags

| Flag | Description |
| --- | --- |
| `re.I` | Case-insensitive |
| `re.M` | Multiline anchors |
| `re.S` | Dot matches newline |
| `re.X` | Verbose regex |

### 4.6 Common Patterns

```python
import re

email = r"^[\w\.-]+@[\w\.-]+\.\w+$"
url = r"https?://[\w\.-]+(?:/[\w\.-]*)*"
digits = re.findall(r"\d+", "abc123def456")
clean = re.sub(r"\s+", " ", "too   many   spaces")
```

> **Tip:** Use raw strings `r"..."` to avoid escaping backslashes.

---

## 5. File Handling

Use `with open()` to safely read and write files.

### 5.1 Open and Close

```python
with open("data.txt", "r") as file:
    content = file.read()
```

### 5.2 Modes

| Mode | Description |
| --- | --- |
| `r` | Read |
| `w` | Write (truncate) |
| `a` | Append |
| `x` | Exclusive create |
| `r+` | Read/write |
| `w+` | Write/read |
| `a+` | Append/read |

Add `b` for binary mode: `rb`, `wb`, `ab`.

### 5.3 Reading and Writing

```python
with open("data.txt", "r") as f:
    content = f.read()

with open("output.txt", "w") as f:
    f.write("Hello, World!\n")
```

```python
with open("data.txt", "r") as f:
    for line in f:
        print(line.strip())
```

### 5.4 File Position

```python
with open("data.txt", "r") as f:
    print(f.read(5))
    print(f.tell())
    f.seek(0)
```

### 5.5 Errors

```python
try:
    with open("missing.txt", "r") as f:
        content = f.read()
except FileNotFoundError:
    print("File not found")
```

### 5.6 Paths with `pathlib`

```python
from pathlib import Path

p = Path("folder/file.txt")
if p.exists():
    content = p.read_text()
```

### 5.7 Common Operations

```python
import os
import shutil

os.remove("file.txt")
os.rename("old.txt", "new.txt")
shutil.copy("src.txt", "dst.txt")
```

---

## 6. Object-Oriented Programming (OOP)

Python supports encapsulation, inheritance, polymorphism, and abstraction.

### 6.1 Classes and Instances

```python
class Dog:
    species = "Canis familiaris"

    def __init__(self, name, age):
        self.name = name
        self.age = age

    def bark(self):
        return f"{self.name} says woof!"

dog = Dog("Buddy", 3)
print(dog.bark())
```

### 6.2 Instance, Class, Static Methods

```python
class MyClass:
    class_var = 0

    def __init__(self, value):
        self.instance_var = value

    def instance_method(self):
        return f"instance_var = {self.instance_var}"

    @classmethod
    def class_method(cls):
        return f"class_var = {cls.class_var}"

    @staticmethod
    def static_method(x, y):
        return x + y
```

### 6.3 Encapsulation and Properties

```python
class Circle:
    def __init__(self, radius):
        self._radius = radius

    @property
    def radius(self):
        return self._radius

    @radius.setter
    def radius(self, value):
        if value < 0:
            raise ValueError("Radius cannot be negative")
        self._radius = value

    @property
    def area(self):
        return 3.14159 * self._radius ** 2
```

### 6.4 Inheritance and `super()`

```python
class Animal:
    def __init__(self, name):
        self.name = name

class Dog(Animal):
    def speak(self):
        return f"{self.name} barks"
```

```python
class Vehicle:
    def __init__(self, brand):
        self.brand = brand

class Car(Vehicle):
    def __init__(self, brand, model):
        super().__init__(brand)
        self.model = model
```

### 6.5 Polymorphism (Duck Typing)

```python
class Rectangle:
    def __init__(self, w, h):
        self.w, self.h = w, h
    def area(self):
        return self.w * self.h

class Circle:
    def __init__(self, r):
        self.r = r
    def area(self):
        return 3.14159 * self.r ** 2

shapes = [Rectangle(3, 4), Circle(5)]
for s in shapes:
    print(s.area())
```

### 6.6 Abstract Base Classes

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass
```

### 6.7 Dunder Methods (Selected)

| Method | Purpose |
| --- | --- |
| `__init__` | Constructor |
| `__repr__` | Debug representation |
| `__str__` | User-friendly string |
| `__len__` | Length |
| `__iter__` | Iteration |
| `__eq__` | Equality |

```python
class Vector:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __repr__(self):
        return f"Vector({self.x}, {self.y})"

    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)
```

### 6.8 Dataclasses

```python
from dataclasses import dataclass, field

@dataclass
class Point:
    x: float
    y: float
    label: str = "origin"

@dataclass
class Container:
    items: list = field(default_factory=list)
```

---

## 7. Advanced Functions

### 7.1 Docstrings

```python
def calculate_area(radius: float) -> float:
    """Calculate the area of a circle."""
    return 3.14159 * radius ** 2
```

### 7.2 Closures

```python
def multiplier(factor):
    def multiply(x):
        return x * factor
    return multiply

double = multiplier(2)
print(double(5))
```

### 7.3 Recursion

```python
def factorial(n: int) -> int:
    if n <= 1:
        return 1
    return n * factorial(n - 1)
```

> **Tip:** Python has a recursion limit (about 1000). Prefer iteration for deep recursion.

### 7.4 Type Hints

```python
from typing import List, Dict, Optional, Callable

def process(items: List[int]) -> Dict[str, int]:
    return {"sum": sum(items), "count": len(items)}

def find(data: List[str], key: str) -> Optional[str]:
    return key if key in data else None

def apply(func: Callable[[int], int], value: int) -> int:
    return func(value)
```

### 7.5 `global` and `nonlocal`

```python
count = 0

def increment():
    global count
    count += 1
```

```python
def outer():
    x = 10
    def inner():
        nonlocal x
        x += 5
    inner()
    return x
```

---

## 8. Summary

| Topic | Key Points |
| --- | --- |
| Expressions | Precedence matters; use `()` for clarity. |
| Conditionals | `if`/`elif`/`else` and `match-case` for branching. |
| Loops | `for` over iterables, `while` for conditions; control with `break`/`continue`. |
| Regex | Use `re` functions, raw strings, and flags. |
| File Handling | Prefer `with open()`, understand modes and errors. |
| OOP | Classes, inheritance, properties, and polymorphism. |
| Advanced Functions | Docstrings, closures, recursion, type hints, scope keywords. |
