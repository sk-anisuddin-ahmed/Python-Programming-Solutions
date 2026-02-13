# Loops - Problems

## Problem 001
Print all 3-digit numbers such that the sum of the cubes of their digits equals the number itself.
Example: 153 → 1³ + 5³ + 3³ = 153

**Solution:**
```python
for num in range(100, 1000):
    temp = num
    sum_cubes = 0
    while temp > 0:
        digit = temp % 10
        sum_cubes += digit ** 3
        temp //= 10
    if sum_cubes == num:
        print(num)
```

---

## Problem 002
For a given number, print its multiplication table from 1 to 10, but don't use the `*` operator.

**Solution:**
```python
n = int(input())
for i in range(1, 11):
    result = 0
    for j in range(i):
        result += n
    print(f"{n} x {i} = {result}")
```

---

## Problem 003
Using only loops, print all prime numbers between 2 and n (n is user input).

**Solution:**
```python
n = int(input())
for num in range(2, n + 1):
    is_prime = True
    for i in range(2, int(num ** 0.5) + 1):
        if num % i == 0:
            is_prime = False
            break
    if is_prime:
        print(num)
```

---

## Problem 004
For a given number of rows, print the following number pyramid pattern:
```
1
1 2
1 2 3
...
1 2 ... n
```

**Solution:**
```python
n = int(input())
for i in range(1, n + 1):
    for j in range(1, i + 1):
        print(j, end=" ")
    print()
```

---

## Problem 005
Take an integer input and print its digits in reverse order (don't use slicing or strings).

**Solution:**
```python
num = int(input())
while num > 0:
    print(num % 10, end="")
    num //= 10
print()
```

---

## Problem 006
Check if the input number reads the same backward as forward, using only loops and arithmetic.

**Solution:**
```python
num = int(input())
original = num
reversed_num = 0
while num > 0:
    digit = num % 10
    reversed_num = reversed_num * 10 + digit
    num //= 10
if original == reversed_num:
    print("Palindrome")
else:
    print("Not a Palindrome")
```

---

## Problem 007
Ask for two numbers and compute their Greatest Common Divisor (GCD) using repeated subtraction or division with loops.

**Solution:**
```python
a = int(input())
b = int(input())
while b != 0:
    a, b = b, a % b
print(f"GCD: {a}")
```

---

## Problem 008
Print a hollow square pattern of size n (n ≥ 3).
Example for n = 5:
```
*****
*   *
*   *
*   *
*****
```

**Solution:**
```python
n = int(input())
for i in range(n):
    for j in range(n):
        if i == 0 or i == n - 1 or j == 0 or j == n - 1:
            print("*", end="")
        else:
            print(" ", end="")
    print()
```

---

## Problem 009
Take an integer and, using only loops, sum its digits repeatedly until only a single digit remains.
Example: 9875 → 9+8+7+5=29 → 2+9=11 → 1+1=2

**Solution:**
```python
num = int(input())
while num >= 10:
    digit_sum = 0
    while num > 0:
        digit_sum += num % 10
        num //= 10
    num = digit_sum
print(num)
```

---

## Problem 010
Input a number and count how many digits it contains, using only arithmetic and loops.

**Solution:**
```python
num = int(input())
if num == 0:
    count = 1
else:
    count = 0
    while num > 0:
        count += 1
        num //= 10
print(f"Digits: {count}")
```

---

## Problem 011
Take a number as input and calculate its factorial using loops (no recursion).

**Solution:**
```python
n = int(input())
factorial = 1
for i in range(1, n + 1):
    factorial *= i
print(f"{n}! = {factorial}")
```

---

## Problem 012
For n rows, print a right-aligned triangle pattern:
```
    *
   **
  ***
 ****
*****
```

**Solution:**
```python
n = int(input())
for i in range(1, n + 1):
    print(" " * (n - i) + "*" * i)
```

---

## Problem 013
Print the sum of all odd numbers from 1 up to n (inclusive), using loops only.

**Solution:**
```python
n = int(input())
total = 0
for i in range(1, n + 1, 2):
    total += i
print(f"Sum of odd numbers: {total}")
```

---

## Problem 014
Check if a given number is a perfect number (sum of divisors excluding itself), using only loops.

**Solution:**
```python
num = int(input())
divisor_sum = 0
for i in range(1, num):
    if num % i == 0:
        divisor_sum += i
if divisor_sum == num:
    print("Perfect number")
else:
    print("Not a perfect number")
```

---

## Problem 015
Print all numbers from n down to 1 using a single loop.

**Solution:**
```python
n = int(input())
for i in range(n, 0, -1):
    print(i)
```

---

## Problem 016
Input an integer and count how many times 0 appears in it (no strings or lists).

**Solution:**
```python
num = int(input())
if num == 0:
    count = 1
else:
    count = 0
    while num > 0:
        if num % 10 == 0:
            count += 1
        num //= 10
print(f"Zero count: {count}")
```

---

## Problem 017
Using only loops and arithmetic, compute the sum of all numbers below 1000 that are multiples of 3 or 5.

**Solution:**
```python
total = 0
for i in range(1, 1000):
    if i % 3 == 0 or i % 5 == 0:
        total += i
print(f"Sum: {total}")
```

---

## Problem 018
Input a number and find its smallest divisor greater than 1 (using only loops).

**Solution:**
```python
num = int(input())
for i in range(2, num + 1):
    if num % i == 0:
        print(f"Smallest divisor: {i}")
        break
```

---

## Problem 019
For n rows, print the following double triangle pattern:
```
*
**
***
**
*
```

**Solution:**
```python
n = int(input())
# Upper half
for i in range(1, n + 1):
    print("*" * i)
# Lower half
for i in range(n - 1, 0, -1):
    print("*" * i)
```

---

## Problem 020
Input n and print the nth Fibonacci number using only variable updates and a loop (no lists, no recursion).

**Solution:**
```python
n = int(input())
if n <= 0:
    print("Invalid input")
elif n == 1:
    print(0)
elif n == 2:
    print(1)
else:
    a, b = 0, 1
    for _ in range(n - 2):
        a, b = b, a + b
    print(b)
```
