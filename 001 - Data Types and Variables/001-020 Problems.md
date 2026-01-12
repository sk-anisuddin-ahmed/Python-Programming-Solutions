# Data Types and Variables - Problems 001-020

## Problem 001
How does Python handle integer overflow, and what happens if you assign a value greater than what a C/C++ int would allow?

**Solution:**
Python doesn't have integer overflow. It automatically switches from fixed-size integers to arbitrary precision integers when needed. large values can be assigned without errors.
```python
x = 2**100
print(x)
```

## Problem 002
Explain the difference between mutable and immutable data types in Python, with practical examples.

**Solution:**
Immutable types cannot be changed after creation - you create new objects instead. Mutable types can be modified in place.

Immutable: int, float, string, tuple
```python
s = "hello"
s += " world"  # Creates new string object
```

Mutable: list, dict, set
```python
lst = [1, 2, 3]
lst.append(4)  # Modifies existing list object
```

## Problem 003
What is the output and data type of the expression: `3 + 4.0 * 2 // 3`? Explain each step.

**Solution:**
```python
3 + 4.0 * 2 // 3
# Step 1: 4.0 * 2 = 8.0 (float)
# Step 2: 8.0 // 3 = 2.0 (floor division with float)
# Step 3: 3 + 2.0 = 5.0 (int + float = float)
```
Output: 5.0, type: float

## Problem 004
How does Python's dynamic typing affect performance and debugging in large applications?

**Solution:**
Performance: Slower than static typing because Python must check types at runtime. Each operation involves type checking overhead.

Debugging: Harder to catch type-related bugs early. Runtime errors instead of compile-time errors. IDEs can't always provide accurate autocompletion. Solution: Use type hints and tools like mypy.

## Problem 005
Describe the difference between `is` and `==` when comparing variables. Provide an example where they behave differently.

**Solution:**
`==` compares values, `is` compares object identity (memory location).

```python
a = [1, 2, 3]
b = [1, 2, 3]
print(a == b)  # True (same values)
print(a is b)  # False (different objects)

c = a
print(a is c)  # True (same object)
```

## Problem 006
Can you modify a string in place in Python? If not, explain why with reference to data types.

**Solution:**
No, strings are immutable. Any "modification" creates a new string object.

```python
s = "hello"
s[0] = "H"  # TypeError: 'str' object does not support item assignment

# Instead:
s = "H" + s[1:]  # Creates new string
```

## Problem 007
Given the code below, what is the final value and type of x after all assignments?
```python
x = 3
x += 2.0
x = str(x)
x += '1'
```

**Solution:**
```python
x = 3        # x = 3 (int)
x += 2.0     # x = 5.0 (float)
x = str(x)   # x = "5.0" (string)
x += '1'     # x = "5.01" (string)
```
Final: x = "5.01", type: str

## Problem 008
Why does the following code throw an error, and how can you fix it?
```python
age = 20
print("Age: " + age)
```

**Solution:**
Error: Cannot concatenate string with integer. Python doesn't automatically convert types in string concatenation.

Fixes:
```python
print("Age: " + str(age))  # Explicit conversion
print(f"Age: {age}")       # f-string (preferred)
print("Age:", age)         # Comma separator
```

## Problem 009
What is typecasting? Provide examples where implicit and explicit type conversions may cause bugs.

**Solution:**
Typecasting converts one data type to another.

Explicit (manual):
```python
x = int("123")  # string to int
```

Implicit (automatic):
```python
result = 3 + 4.5  # int promoted to float
```

Bug example:
```python
user_input = input("Enter number: ")  # Always returns string
result = user_input + 10  # TypeError if not converted
```

## Problem 010
How does Python treat Boolean values as integers? Show an example where this is useful.

**Solution:**
True = 1, False = 0 in numeric contexts.

```python
print(True + True)  # 2
print(False * 5)    # 0

# Useful for counting:
data = [True, False, True, True, False]
count = sum(data)  # 3 (counts True values)
```

## Problem 011
Explain the concept of interning in Python strings and its effect on variable comparison.

**Solution:**
Python interns (caches) small strings and identifiers for memory efficiency. Same interned strings share memory.

```python
a = "hello"
b = "hello"
print(a is b)  # True (interned)

a = "hello world!"
b = "hello world!"
print(a is b)  # May be False (not always interned)
```

## Problem 012
What is the significance of the `id()` function when working with variables of immutable and mutable types?

**Solution:**
`id()` returns object's memory address. Shows whether variables reference the same object.

```python
# Immutable - new objects created
a = 5
b = 5
print(id(a) == id(b))  # True (small ints are cached)

# Mutable - same object can be shared
lst1 = [1, 2, 3]
lst2 = lst1
print(id(lst1) == id(lst2))  # True
```

## Problem 013
Why can't variable names start with a number in Python? What are some other restrictions on variable names?

**Solution:**
Starting with numbers would create ambiguity in parsing (is "123abc" a number or identifier?).

Restrictions:
- Must start with letter or underscore
- Can contain letters, numbers, underscores
- Cannot be keywords (if, for, class, etc.)
- Case sensitive
- Cannot contain spaces or special characters

## Problem 014
Describe what happens in memory when you do:
```python
a = [1, 2, 3]
b = a
b[0] = 10
print(a)
```

**Solution:**
Both `a` and `b` reference the same list object in memory. Modifying through `b` affects the object that `a` also points to.

```python
a = [1, 2, 3]  # Creates list object
b = a          # b points to same object
b[0] = 10      # Modifies the shared object
print(a)       # [10, 2, 3] - a sees the change
```

## Problem 015
How are global and local variables managed in Python functions? Provide an example that demonstrates a `UnboundLocalError`.

**Solution:**
Local variables are created in function scope. Python decides at compile time whether a variable is local or global.

```python
x = 10

def func():
    print(x)  # UnboundLocalError
    x = 20    # This makes x local for entire function

# Fix with global keyword:
def func():
    global x
    print(x)
    x = 20
```

## Problem 016
Can two different variables refer to the same object in Python? How can you check this?

**Solution:**
Yes, multiple variables can reference the same object.

```python
a = [1, 2, 3]
b = a  # Both reference same object

# Check with:
print(a is b)      # True
print(id(a) == id(b))  # True
```

## Problem 017
When would you use the `None` data type? Give an example of a good use case.

**Solution:**
`None` represents absence of value. Common uses:

```python
def find_user(name):
    # Return None when not found
    if name not in users:
        return None
    return users[name]

# Initialize optional variables
result = None
if condition:
    result = calculate_something()
```

## Problem 018
Is it possible to store a function in a variable? Demonstrate how and why you might do this.

**Solution:**
Yes, functions are first-class objects in Python.

```python
def greet(name):
    return f"Hello, {name}!"

# Store function in variable
my_func = greet
print(my_func("Alice"))  # Hello, Alice!

# Useful for callbacks, function mapping
operations = {
    'add': lambda x, y: x + y,
    'multiply': lambda x, y: x * y
}
```

## Problem 019
How does Python's handling of large integers differ from other languages like Java or C++?

**Solution:**
Python has arbitrary precision integers - no fixed size limit. Other languages have fixed-size integers that overflow.

```python
# Python - no problem
big_num = 2**1000

# Java/C++ would overflow at 2^31 or 2^63
# They'd wrap around or throw exceptions
```
Python automatically allocates more memory as needed.

## Problem 020
What is the difference between single quotes (') and double quotes (") in Python string assignment?

**Solution:**
No functional difference - purely stylistic choice. Both create identical string objects.

```python
s1 = 'hello'
s2 = "hello"
print(s1 == s2)  # True
print(s1 is s2)  # True (interned)

# Useful for avoiding escaping:
text1 = "It's working"
text2 = 'He said "Hello"'
```
