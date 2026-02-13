# Functions - Problems

## Problem 001
Write a function `print_details(name, age)` that prints a sentence using both parameters.

**Sample data:**
```python
print_details("Alice", 25)
```

**Expected output:**
```
Name: Alice, Age: 25
```

**Solution:**
```python
def print_details(name, age):
    print(f"Name: {name}, Age: {age}")

print_details("Alice", 25)
```

---

## Problem 002
Write a function `multiply(x, y)` that returns the product of its two arguments.

**Sample data:**
```python
result = multiply(4, 5)
print(result)
```

**Expected output:**
```
20
```

**Solution:**
```python
def multiply(x, y):
    return x * y

result = multiply(4, 5)
print(result)
```

---

## Problem 003
Write a function `greet_person(name, greeting)` that prints a personalized message like "Hello, John!" using the arguments.

**Sample data:**
```python
greet_person("John", "Hi")
```

**Expected output:**
```
Hi, John!
```

**Solution:**
```python
def greet_person(name, greeting):
    print(f"{greeting}, {name}!")

greet_person("John", "Hi")
```

---

## Problem 004
Write a function `area_of_circle(radius)` that returns the area (πr²) of a circle for the given radius.

**Sample data:**
```python
print(area_of_circle(3))
```

**Expected output:**
```
28.274333882308138
```

**Solution:**
```python
import math

def area_of_circle(radius):
    return math.pi * radius ** 2

print(area_of_circle(3))
```

---

## Problem 005
Write a function `is_negative(number)` that returns `True` if the number is negative, else `False`.

**Sample data:**
```python
print(is_negative(-7))
print(is_negative(0))
```

**Expected output:**
```
True
False
```

**Solution:**
```python
def is_negative(number):
    return number < 0

print(is_negative(-7))
print(is_negative(0))
```

---

## Problem 006
Write a function `grade(score)` that returns 'A' if score ≥ 90, 'B' if 80 ≤ score < 90, 'C' if 70 ≤ score < 80, and 'F' for anything less.

**Sample data:**
```python
print(grade(85))
print(grade(72))
print(grade(50))
```

**Expected output:**
```
B
C
F
```

**Solution:**
```python
def grade(score):
    if score >= 90:
        return 'A'
    elif score >= 80:
        return 'B'
    elif score >= 70:
        return 'C'
    else:
        return 'F'

print(grade(85))
print(grade(72))
print(grade(50))
```

---

## Problem 007
Write a function `sign(num)` that returns 'Positive' if num > 0, 'Negative' if num < 0, and 'Zero' if num == 0.

**Sample data:**
```python
print(sign(10))
print(sign(-4))
print(sign(0))
```

**Expected output:**
```
Positive
Negative
Zero
```

**Solution:**
```python
def sign(num):
    if num > 0:
        return 'Positive'
    elif num < 0:
        return 'Negative'
    else:
        return 'Zero'

print(sign(10))
print(sign(-4))
print(sign(0))
```

---

## Problem 008
Write a function `power(base, exponent=2)` that returns `base` raised to `exponent` (default is square).

**Sample data:**
```python
print(power(3))
print(power(2, 5))
```

**Expected output:**
```
9
32
```

**Solution:**
```python
def power(base, exponent=2):
    return base ** exponent

print(power(3))
print(power(2, 5))
```

---

## Problem 009
Write a function `introduction(name, country='India')` that prints a message introducing the person and their country.

**Sample data:**
```python
introduction("Sara")
introduction("Alex", "USA")
```

**Expected output:**
```
My name is Sara and I am from India.
My name is Alex and I am from USA.
```

**Solution:**
```python
def introduction(name, country='India'):
    print(f"My name is {name} and I am from {country}.")

introduction("Sara")
introduction("Alex", "USA")
```

---

## Problem 010
Write a function `calculate(a, b)` that returns both the sum and difference of `a` and `b`.

**Sample data:**
```python
s, d = calculate(10, 3)
print("Sum:", s)
print("Difference:", d)
```

**Expected output:**
```
Sum: 13
Difference: 7
```

**Solution:**
```python
def calculate(a, b):
    return a + b, a - b

s, d = calculate(10, 3)
print("Sum:", s)
print("Difference:", d)
```

---

## Problem 011
Write a function `string_stats(s)` that returns the number of vowels, consonants, and digits in the string `s`.

**Sample data:**
```python
print(string_stats("Hello123"))
```

**Expected output:**
```
(2, 3, 3)
```

**Solution:**
```python
def string_stats(s):
    vowels = 0
    consonants = 0
    digits = 0
    for char in s.lower():
        if char in 'aeiou':
            vowels += 1
        elif char.isalpha():
            consonants += 1
        elif char.isdigit():
            digits += 1
    return (vowels, consonants, digits)

print(string_stats("Hello123"))
```

---

## Problem 012
Write a function `factorial(n)` that uses recursion to calculate the factorial of a number.

**Sample data:**
```python
print(factorial(5))
```

**Expected output:**
```
120
```

**Solution:**
```python
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)

print(factorial(5))
```

---

## Problem 013
Write a recursive function `sum_list(lst)` to return the sum of all elements in a list.

**Sample data:**
```python
print(sum_list([1, 2, 3, 4]))
```

**Expected output:**
```
10
```

**Solution:**
```python
def sum_list(lst):
    if len(lst) == 0:
        return 0
    return lst[0] + sum_list(lst[1:])

print(sum_list([1, 2, 3, 4]))
```

---

## Problem 014
Write a recursive function `reverse_string(s)` that returns the reversed string.

**Sample data:**
```python
print(reverse_string("python"))
```

**Expected output:**
```
nohtyp
```

**Solution:**
```python
def reverse_string(s):
    if len(s) <= 1:
        return s
    return reverse_string(s[1:]) + s[0]

print(reverse_string("python"))
```

---

## Problem 015
Write a recursive function `fibonacci(n)` that returns the `n`th Fibonacci number.

**Sample data:**
```python
print(fibonacci(6))
```

**Expected output:**
```
8
```

**Solution:**
```python
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

print(fibonacci(6))
```

---

## Problem 016
Write a function `min_max(numbers)` that returns both the smallest and largest number in a list (use returning multiple values).

**Sample data:**
```python
small, large = min_max([8, 3, 5, 2, 10])
print("Smallest:", small)
print("Largest:", large)
```

**Expected output:**
```
Smallest: 2
Largest: 10
```

**Solution:**
```python
def min_max(numbers):
    smallest = numbers[0]
    largest = numbers[0]
    for num in numbers:
        if num < smallest:
            smallest = num
        if num > largest:
            largest = num
    return smallest, largest

small, large = min_max([8, 3, 5, 2, 10])
print("Smallest:", small)
print("Largest:", large)
```
