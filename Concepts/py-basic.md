# Python Introduction and Data Types

---

## 1. Introduction

Python is a high-level, interpreted language emphasizing readability and rapid development. Supports procedural, object-oriented, and functional paradigms with a rich standard library.

**Key features:**
- Simple, readable syntax
- Cross-platform compatibility
- Large ecosystem of third-party libraries
- Dynamic typing with strong type enforcement

```python
print("Hello, world!")
```

---

## 2. Programming Paradigms

**Procedural** — Step-by-step functions that operate on data, similar to C.

```python
def add(a, b):
    return a + b
```

**Object-Oriented** — Data and behavior grouped into classes and objects, as in C++.

```python
class Counter:
    def __init__(self):
        self.value = 0

    def inc(self):
        self.value += 1
```

**Functional** — Pure functions, immutability, and higher-order functions.

```python
nums = [1, 2, 3]
squares = list(map(lambda x: x * x, nums))
```

---

## 3. Built-in Data Types

Each Python type maps to a familiar data structure from C/C++ and DSA.

| Python Type | DSA Equivalent | C++ Equivalent |
| --- | --- | --- |
| `list` | Dynamic array, vector | `std::vector` |
| `tuple` | Fixed-size array, record | `std::tuple` / `struct` |
| `dict` | Hash table, unordered map | `std::unordered_map` |
| `set` | Hash set, unordered set | `std::unordered_set` |
| `str` | String, character array | `std::string` |
| `range` | Iterable arithmetic range | `for (int i = 0; i < n; i++)` |

---

### 3.1 Numeric Types

| Type | Description |
| --- | --- |
| `int` | Integer with arbitrary precision (similar to C++ `long long`, but unbounded) |
| `float` | Floating-point number (similar to C++ `double`) |
| `complex` | Complex number with real and imaginary parts |
| `bool` | Boolean, either `True` or `False` |

```python
a = 10         # int
b = 3.14       # float
c = 2 + 3j     # complex
is_ok = True   # bool
```

> **Note:** Python `int` has no overflow — grows as large as memory allows. Unlike C/C++ fixed 4-byte `int`. `bool` is a subclass of `int`: `True + True` evaluates to `2`.

**Operators:**
- Arithmetic: `+`, `-`, `*`, `/`, `//`, `%`, `**`
- Bitwise (int only): `&`, `|`, `^`, `~`, `<<`, `>>`
- Comparison: `==`, `!=`, `<`, `<=`, `>`, `>=`
- Boolean logic: `and`, `or`, `not`

```python
# Arithmetic
x = 10 + 3       # 13 — addition
x = 10 - 3       # 7 — subtraction
x = 10 * 3       # 30 — multiplication
x = 10 / 3       # 3.333... — true division (always float)
x = 10 // 3      # 3 — floor division (integer result)
x = 10 % 3       # 1 — modulo (remainder)
x = 2 ** 3       # 8 — exponentiation (2 to the power 3)

# Bitwise (integers only)
a = 5 & 3        # 1 — AND (0101 & 0011 = 0001)
a = 5 | 3        # 7 — OR (0101 | 0011 = 0111)
a = 5 ^ 3        # 6 — XOR (0101 ^ 0011 = 0110)
a = ~5           # -6 — NOT (inverts all bits)
a = 5 << 1       # 10 — left shift (0101 << 1 = 1010)
a = 5 >> 1       # 2 — right shift (0101 >> 1 = 0010)

# Comparison
5 == 5           # True — equal
5 != 3           # True — not equal
5 > 3            # True — greater than
5 < 3            # False — less than
5 >= 5           # True — greater or equal
5 <= 3           # False — less or equal

# Boolean logic
True and False   # False
True or False    # True
not True         # False
```

**Methods:**

```python
n = 8
n.bit_length()       # 4 — minimum bits needed
f = 3.0
f.is_integer()       # True — no fractional part
z = 2 + 3j
z.conjugate()        # (2-3j)
```

> **Note:** `/` always returns `float` in Python 3 (`7 / 2` → `3.5`). Use `//` for floor division (`7 // 2` → `3`). Common pitfall for C/C++ programmers.

---

### 3.2 String

`str` stores Unicode text. Similar to C++ `std::string`, but supports Unicode by default.

**Operators:**
- Concatenation: `+`
- Repetition: `*`
- Indexing and slicing: `s[i]`, `s[a:b]`
- Membership: `in`, `not in`

```python
a = "Hello"
b = "World"
c = a + " " + b      # "Hello World" — concatenation
d = "Ha" * 3         # "HaHaHa" — repetition
e = a[0]             # "H" — indexing (first character)
f = a[1:4]           # "ell" — slicing (index 1 to 3)
g = "lo" in a        # True — membership check
h = "xyz" not in a   # True — not in check
```

**Methods:**

```python
s = "  Hello  "
s.lower()   # "  hello  "
s.upper()   # "  HELLO  "
s.replace("Hello", "Hi")    # "  Hi  "
s.strip()   # "Hello"
s.split()   # ["Hello"]
"apple,banana,cherry".split(",")    # ["apple", "banana", "cherry"]
len(s)  # 9
```

> **Note:** `strip()` removes characters from start and end only, not middle. Default: whitespace. Custom: `"xxHelloxx".strip("x")` → `"Hello"`.

> **Note:** Strings are immutable. All string methods return a new string — original unchanged. `s.lower()` returns a new lowercase copy, does not modify `s`.

> **Note:** Use f-strings for formatting: `name = "Alice"; f"Name: {name}"` → `"Name: Alice"`. Preferred over `%` or `.format()`.

---

### 3.3 List

Mutable, ordered sequence. Equivalent to a dynamic array or C++ `std::vector`.

**Operators:**
- Concatenation: `+`
- Repetition: `*`
- Indexing and slicing: `lst[i]`, `lst[a:b]`
- Membership: `in`, `not in`

```python
a = [1, 2, 3]
b = [4, 5]
c = a + b            # [1, 2, 3, 4, 5] — concatenation
d = [0] * 3          # [0, 0, 0] — repetition
e = a[0]             # 1 — indexing (first element)
f = a[-1]            # 3 — negative indexing (last element)
g = a[1:3]           # [2, 3] — slicing
h = a[::2]           # [1, 3] — slicing with step (every 2nd element)
i = 2 in a           # True — membership check
j = 10 not in a      # True — not in check

# Slicing with start, stop, step
d = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
d = d[1:8:2]         # [1, 3, 5, 7] — start at index 1, stop before 8, step 2
```

**Methods:**

```python
nums = [1, 2, 3]
nums.append(4)      # [1, 2, 3, 4]
nums.insert(0, 0)   # [0, 1, 2, 3, 4]
nums.pop()          # returns 4, list becomes [0, 1, 2, 3]
nums.remove(0)      # [1, 2, 3]
nums.extend([4, 5]) # [1, 2, 3, 4, 5]
nums.sort()         # sorts in place — [1, 2, 3, 4, 5]
nums.reverse()      # reverses in place — [5, 4, 3, 2, 1]
nums.index(3)       # 2 — index of first occurrence
nums.count(3)       # 1 — number of occurrences
nums[1:3]           # slicing — [4, 3]
len(nums)           # 5

# del keyword
nums = [0, 1, 2, 3, 4]
del nums[0]         # [1, 2, 3, 4] — delete by index
del nums[1:3]       # [1, 4] — delete slice
del nums            # deletes entire variable
```

> **Note:** `append()` adds single element; `extend()` adds each element from iterable. `nums.append([6, 7])` → nested `[..., [6, 7]]`; `nums.extend([6, 7])` → adds `6`, `7` separately.

> **Note:** `sort()` modifies list in place, returns `None`. For sorted copy: use `sorted(nums)`.

> **Note:** Negative indexing: `nums[-1]` → last element. Step slicing: `nums[::2]` → every second element.

**List Comprehension (Advanced):**

```python
# Basic list comprehension
squares = [x**2 for x in range(5)]           # [0, 1, 4, 9, 16]

# With condition
evens = [x for x in range(10) if x % 2 == 0] # [0, 2, 4, 6, 8]

# Nested comprehension (flatten 2D list)
matrix = [[1, 2], [3, 4], [5, 6]]
flat = [n for row in matrix for n in row]    # [1, 2, 3, 4, 5, 6]

# Transform elements
words = ["hello", "world"]
upper = [w.upper() for w in words]           # ["HELLO", "WORLD"]
```

---

### 3.4 Tuple

Immutable, ordered sequence. Equivalent to a fixed-size array or a C `struct` with ordered fields.

**Operators:**
- Concatenation: `+`
- Repetition: `*`
- Indexing and slicing: `t[i]`, `t[a:b]`
- Membership: `in`, `not in`

```python
a = (1, 2, 3)
b = (4, 5)
c = a + b            # (1, 2, 3, 4, 5) — concatenation
d = (0,) * 3         # (0, 0, 0) — repetition
e = a[0]             # 1 — indexing
f = a[-1]            # 3 — negative indexing
g = a[1:3]           # (2, 3) — slicing
h = 2 in a           # True — membership check
```

**Methods:**

```python
t = (1, 2, 2, 3)
t.count(2)     # 2 — number of occurrences
t.index(3)     # 3 — index of first occurrence
t[0]           # 1 — access by index
t[1:3]         # (2, 2) — slicing
len(t)         # 4
```

> **Note:** Single-element tuple requires trailing comma: `(1,)`. Without comma, `(1)` is just an integer.

> **Note:** Tuples are hashable — usable as dictionary keys. Lists are not hashable.

> **Note:** Tuple packing/unpacking: `a, b = (10, 20)` assigns `a = 10`, `b = 20`. Also applies to function returns: `return x, y` returns a tuple.

**Tuple Generation (Advanced):**

```python
# Wrap generator expression with tuple() — no direct tuple comprehension syntax
squares = tuple(x**2 for x in range(5))      # (0, 1, 4, 9, 16)

# Unpacking in loops
pairs = [(1, "a"), (2, "b"), (3, "c")]
for num, char in pairs:
    print(num, char)                          # 1 a, 2 b, 3 c

# Value swapping (no temp variable needed)
a, b = 1, 2
a, b = b, a                                   # a=2, b=1
```

---

### 3.5 Range

Immutable, lazy integer sequence used for iteration. Equivalent to a loop range in C.

**Operators:**
- Indexing: `r[i]`
- Slicing: `r[a:b]`
- Membership: `in`, `not in`
- Equality: `==`, `!=`

```python
r = range(0, 10, 2)   # represents 0, 2, 4, 6, 8

# Indexing
a = r[0]              # 0 — first element
b = r[-1]             # 8 — last element
c = r[2]              # 4 — third element

# Slicing (returns a new range)
d = r[1:3]            # range(2, 6, 2) — elements at index 1 and 2

# Membership
e = 4 in r            # True
f = 5 not in r        # True (5 is not in this range)

# Equality
g = range(5) == range(0, 5, 1)  # True — same sequence

# Other operations
len(r)                # 5 — number of elements
r.index(4)            # 2 — index of value 4
r.count(4)            # 1 — number of occurrences
```

> **Note:** `range()` generates values lazily on demand — not stored in memory. `range(1000000)` is memory-efficient; equivalent list would consume significant memory.

> **Note:** `range(start, stop, step)` excludes `stop`. `range(0, 5)` → `0, 1, 2, 3, 4`. Half-open interval: `[start, stop)`.

---

### 3.6 Dictionary

Mutable key-value mapping. Equivalent to a hash table or C++ `std::unordered_map`.

**Operators:**
- Access by key: `d[key]`
- Assignment: `d[key] = value`
- Membership: `in`, `not in` (checks keys)
- Merge (Python 3.9+): `|`, `|=`

```python
d = {"a": 1, "b": 2}
v = d["a"]           # 1 — access value by key
d["c"] = 3           # add new key-value pair
d["a"] = 10          # update existing value
x = "a" in d         # True — check if key exists
y = "z" not in d     # True — check if key does not exist

# Merge (Python 3.9+)
d1 = {"a": 1}
d2 = {"b": 2}
d3 = d1 | d2         # {"a": 1, "b": 2} — merge dicts
d1 |= d2             # d1 becomes {"a": 1, "b": 2} — in-place merge
```

**Methods:**

```python
d = {"a": 1, "b": 2}
d["c"] = 3              # add key — {"a": 1, "b": 2, "c": 3}
d["a"] = 10             # update value — {"a": 10, "b": 2, "c": 3}
d.pop("c")              # returns 3, removes key "c"
d.get("x", 0)           # 0 — safe access with default
list(d.keys())           # ["a", "b"]
list(d.values())         # [10, 2]
list(d.items())          # [("a", 10), ("b", 2)]
"a" in d                 # True — membership checks keys
len(d)                   # 2

# del keyword
d = {"a": 1, "b": 2, "c": 3}
del d["a"]              # {"b": 2, "c": 3} — delete by key
del d                   # deletes entire variable
```

> **Note:** `d[key]` on missing key raises `KeyError`. Use `d.get(key, default)` for safe access.

> **Note:** Dictionary keys must be hashable (immutable): strings, numbers, tuples. Lists and sets cannot be keys.

> **Note:** Dictionaries preserve insertion order (Python 3.7+).

**Dictionary Comprehension (Advanced):**

```python
# Basic dict comprehension
squares = {x: x**2 for x in range(5)}        # {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}

# With condition
even_sq = {x: x**2 for x in range(10) if x % 2 == 0}  # {0: 0, 2: 4, 4: 16, 6: 36, 8: 64}

# Swap keys and values
original = {"a": 1, "b": 2, "c": 3}
swapped = {v: k for k, v in original.items()} # {1: "a", 2: "b", 3: "c"}

# From two lists
keys = ["name", "age", "city"]
values = ["Alice", 30, "NYC"]
person = dict(zip(keys, values))              # {"name": "Alice", "age": 30, "city": "NYC"}

# Nested dict
students = {i: {"score": i*10} for i in range(3)}  # {0: {"score": 0}, 1: {"score": 10}, 2: {"score": 20}}
```

---

### 3.7 Set

Mutable, unordered collection of unique elements. Equivalent to a hash set or C++ `std::unordered_set`.

**Operators:**
- Union: `|`
- Intersection: `&`
- Difference: `-`
- Symmetric difference: `^`
- Subset: `<=`, `<`
- Superset: `>=`, `>`
- Membership: `in`, `not in`

```python
a = {1, 2, 3}
b = {3, 4, 5}

c = a | b            # {1, 2, 3, 4, 5} — union
d = a & b            # {3} — intersection
e = a - b            # {1, 2} — difference (in a but not in b)
f = a ^ b            # {1, 2, 4, 5} — symmetric difference (in one but not both)

g = {1, 2} <= a      # True — subset check
h = {1, 2} < a       # True — proper subset (not equal)
i = a >= {1, 2}      # True — superset check
j = a > {1, 2}       # True — proper superset

k = 2 in a           # True — membership
l = 10 not in a      # True — not in check
```

**Methods:**

```python
s = {1, 2, 3}
s.add(4)               # {1, 2, 3, 4}
s.remove(2)            # {1, 3, 4} — raises error if missing
s.discard(99)          # no error if missing
s.pop()                # removes and returns an arbitrary element
s.union({4, 5})        # union — {1, 3, 4, 5}
s.intersection({3, 4}) # intersection — {3, 4}
s.difference({4})      # difference — {1, 3}
{1} <= {1, 2}          # True — subset check
3 in s                 # True — membership
len(s)                 # depends on current state
```

> **Note:** `{}` creates empty dict, not empty set. Use `set()` for empty set.

> **Note:** `remove()` raises `KeyError` if element missing. Use `discard()` to ignore missing elements.

> **Note:** Remove duplicates from list: `list(set([1, 2, 2, 3]))` → `[1, 2, 3]`. Order may change.

**Set Comprehension (Advanced):**

```python
# Basic set comprehension
squares = {x**2 for x in range(5)}            # {0, 1, 4, 9, 16}

# With condition
even_sq = {x**2 for x in range(10) if x % 2 == 0}  # {0, 4, 16, 36, 64}

# Remove duplicates while transforming
words = ["Hello", "HELLO", "hello", "World"]
unique_lower = {w.lower() for w in words}     # {"hello", "world"}

# Extract unique characters
text = "hello world"
chars = {c for c in text if c != " "}         # {'h', 'e', 'l', 'o', 'w', 'r', 'd'}
```

---

### 3.8 Frozenset

Immutable hash set. No direct C++ equivalent — conceptually similar to a `const` set that cannot be modified after creation.

**Operators:**
- Union: `|`
- Intersection: `&`
- Difference: `-`
- Symmetric difference: `^`
- Subset: `<=`, `<`
- Superset: `>=`, `>`
- Membership: `in`, `not in`

```python
f = frozenset([1, 2, 3])
g = frozenset([3, 4, 5])

# Set operations (return new frozenset)
f | g                  # frozenset({1, 2, 3, 4, 5}) — union
f & g                  # frozenset({3}) — intersection
f - g                  # frozenset({1, 2}) — difference
f ^ g                  # frozenset({1, 2, 4, 5}) — symmetric difference

# Comparison
frozenset({1, 2}) <= f # True — subset
f >= frozenset({1})    # True — superset

# Membership
2 in f                 # True
```

**Methods:**

```python
f = frozenset([1, 2, 3])
f.union({4, 5})        # frozenset({1, 2, 3, 4, 5})
f.intersection({2, 3}) # frozenset({2, 3})
f.difference({3})      # frozenset({1, 2})
f.symmetric_difference({2, 4})  # frozenset({1, 3, 4})
f.issubset({1, 2, 3, 4})        # True
f.issuperset({1, 2})            # True
f.copy()               # frozenset({1, 2, 3})
len(f)                 # 3
```

> **Note:** `frozenset` has no `add()`, `remove()`, `discard()`, `pop()` — immutable. All operations return new `frozenset`.

> **Note:** Hashable — usable as dictionary key: `{frozenset({1, 2}): "value"}`.

> **Note:** Usable as element inside another set: `{frozenset({1, 2}), frozenset({3, 4})}`. Regular sets cannot be nested.

---

### 3.9 Binary Types

| Type | Description |
| --- | --- |
| `bytes` | Immutable byte sequence (like `const unsigned char[]`) |
| `bytearray` | Mutable byte sequence (like `std::vector<uint8_t>`) |
| `memoryview` | Zero-copy view into binary data |

**Operators:**
- Concatenation: `+`
- Repetition: `*`
- Indexing and slicing: `b[i]`, `b[a:b]`
- Membership: `in`, `not in`

```python
b = b"AB"
c = b"CD"

# Concatenation
d = b + c            # b"ABCD"

# Repetition
e = b * 2            # b"ABAB"

# Indexing (returns integer, not byte)
f = b[0]             # 65 — ASCII value of 'A'

# Slicing (returns bytes)
g = b[0:1]           # b"A"

# Membership
h = 65 in b          # True — check if byte value exists
i = b"A" in b        # True — check if subsequence exists
```

**Methods:**

```python
b = b"AB"
b.hex()                # "4142"
b.decode("ascii")      # "AB"
b[0]                   # 65 — integer value of 'A'
b[0:1]                 # b"A" — slicing

ba = bytearray(b"AB")
ba.append(67)          # bytearray(b"ABC")
ba[0] = 90             # bytearray(b"ZBC")

mv = memoryview(b"AB")
mv.tobytes()           # b"AB"
```

> **Note:** `bytes` and `str` are distinct types. Use `.decode("utf-8")` for bytes→string, `.encode("utf-8")` for string→bytes. Essential for file and network operations.

> **Note:** `memoryview` slices binary data without copying — important for large buffer performance.

---

### 3.10 None Type

`NoneType` has a single value: `None`. Equivalent to `null` in C or `nullptr` in C++. Used to represent the absence of a value.

```python
result = None
result is None         # True
```

> **Note:** Use `is None` and `is not None` for `None` checks, not `== None`. `is` checks identity (same object), correct for singletons like `None`.

> **Note:** Functions without an explicit `return` statement return `None` by default.

---

## 4. Type Checking and Conversion

```python
x = 42
type(x)               # <class 'int'>
isinstance(x, int)    # True

# Conversion
int("123")            # 123
float(10)             # 10.0
str(3.14)             # "3.14"
list((1, 2))          # [1, 2]
tuple([1, 2])         # (1, 2)
set([1, 2, 2])        # {1, 2}
bool(0)               # False
bool(1)               # True
```

> **Note:** `type()` returns exact type; `isinstance()` checks inheritance chain. Prefer `isinstance()`: `isinstance(True, int)` → `True` since `bool` inherits from `int`.

> **Note:** Invalid conversions raise exceptions: `int("abc")` → `ValueError`. Validate input or use `try/except`.

> **Note:** Falsy values in Python: `0`, `0.0`, `""`, `[]`, `()`, `{}`, `set()`, `None`, `False`. Everything else is truthy.

---

## 5. Collection Types — Side-by-Side Comparison

| Feature | List `[]` | Tuple `()` | Dict `{k: v}` | Set `{}` | `frozenset()` |
| --- | --- | --- | --- | --- | --- |
| Mutability | Mutable | Immutable | Mutable | Mutable | Immutable |
| Add elements | `append`, `insert`, `extend` | — | `d[key] = value` | `add`, `update` | — |
| Remove elements | `remove`, `pop`, `del` | — | `pop`, `del` | `remove`, `discard`, `pop` | — |
| Modify elements | Assign by index | — | Update value by key | — | — |
| Duplicates | Allowed | Allowed | Keys unique, values repeat | Not allowed | Not allowed |
| Access method | Index-based | Index-based | Key-based | Membership (`in`) | Membership (`in`) |
| Ordering | Ordered | Ordered | Ordered (3.7+) | Unordered | Unordered |
| Avg lookup | O(1) by index | O(1) by index | O(1) by key | O(1) membership | O(1) membership |
| Avg insert/delete | Append O(1), middle O(n) | — | O(1) | O(1) | — |

### When to use each

| Type | Best for |
| --- | --- |
| List | Ordered data with frequent additions and removals |
| Tuple | Constant data, dictionary keys, function return values |
| Dict | Fast lookup by a unique key, mapping relationships |
| Set | Uniqueness checks, fast membership tests, set algebra |
| Frozenset | Immutable set needed as a dict key or inside another set |

### Memory notes

- Tuples consume less memory than lists because they are immutable.
- Dicts and sets use hash tables, trading memory for O(1) access speed.
- Lists store references to objects, not the objects themselves.

### Common mistakes

- `{}` creates a dict, not a set. Use `set()` for an empty set.
- A single-item tuple requires a trailing comma: `(1,)` not `(1)`.
- Sets are unordered — do not rely on element position or index access.

---

## 6. Mutable vs Immutable

| Category | Types |
| --- | --- |
| Immutable | `int`, `float`, `complex`, `bool`, `str`, `tuple`, `bytes`, `frozenset`, `range`, `NoneType` |
| Mutable | `list`, `dict`, `set`, `bytearray`, `memoryview` |

Immutable objects cannot be changed after creation. Any operation that appears to modify them creates a new object instead.

---

## 7. Conditional Expressions (Ternary Operator)

Python's inline conditional expression. Equivalent to C/C++ `condition ? value_if_true : value_if_false`.

**Syntax:**
```python
value_if_true if condition else value_if_false
```

**Basic Examples:**
```python
# Simple ternary
x = 10
result = "positive" if x > 0 else "non-positive"  # "positive"

# Direct print with ternary
print(1) if (2 == 1) else print(0)  # 0

# Ternary with function calls
def greet(): return "Hello!"
def bye(): return "Goodbye!"
print(greet() if True else bye())  # "Hello!"
```

**Chained Ternary (Nested):**
```python
# Multiple conditions (like else-if chain)
score = 70
grade = "A" if score >= 90 else "B" if score >= 75 else "C"
print(grade)  # "C"

# Equivalent expanded form:
# if score >= 90:
#     grade = "A"
# elif score >= 75:
#     grade = "B"
# else:
#     grade = "C"
```

**With Membership Test:**
```python
# Check if element exists
print("Yes") if "a" in "cat" else print("No")  # "Yes"

# Assignment with membership
contains = True if "x" in [1, 2, 3] else False  # False
```

**C/C++ Comparison:**
| C/C++ | Python |
| --- | --- |
| `x > 0 ? 1 : 0` | `1 if x > 0 else 0` |
| `a > b ? a : b` | `a if a > b else b` |
| `cond ? f1() : f2()` | `f1() if cond else f2()` |

> **Note:** C/C++ `?:` is right-associative; Python ternary is left-associative. Chained expressions evaluate left to right.

> **Note:** For boolean result, prefer direct expression: `contains = "x" in [1,2,3]` instead of `contains = True if "x" in [1,2,3] else False`.

**Alternative Patterns:**

*Dictionary-Based:*
```python
a = 10
b = 20
# Key is boolean result of condition, value is selected
m1 = {True: a, False: b}[a > b]
print(m1)  # 20 (since a > b is False, selects b)

# General pattern: {True: val1, False: val2}[condition]
max_val = {True: a, False: b}[a > b]  # returns larger value
```

*Tuple-Based:*
```python
n = 7
# Index 0 if condition False, index 1 if condition True
res = ("Odd", "Even")[n % 2 == 0]
print(res)  # "Odd" (7 % 2 == 0 is False → index 0)

# General pattern: (value_if_false, value_if_true)[condition]
# Boolean False = 0, True = 1 (used as index)
parity = ("Odd", "Even")[10 % 2 == 0]  # "Even"
```

> **Note:** Dictionary/tuple patterns evaluate BOTH branches before selection. Standard ternary uses short-circuit evaluation — only selected branch runs. Use standard ternary for side effects or expensive operations.

---

## 8. Functions

Functions are first-class objects — assignable to variables, passable as arguments, returnable from other functions.

**Definition:**
```python
# Standard function
def greet():
    return "Hello!"

# Single-line function
def bye(): return "Goodbye!"

# Function with parameters
def add(x, y):
    return x + y
```

**Lambda (Anonymous Functions):**

Inline function definition. Equivalent to C++11 lambda `[](params){return expr;}`.

```python
# Syntax: lambda arguments: expression

# Basic lambda
square = lambda x: x ** 2
print(square(5))  # 25

# Lambda with multiple parameters
add = lambda x, y: x + y
print(add(3, 4))  # 7

# Lambda with ternary
max_val = lambda x, y: x if (x > y) else y
print(max_val(10, 20))  # 20
```

**Higher-Order Functions:**

Functions accepting functions as arguments or returning functions.

```python
# Function accepting another function as argument
def my_fun(x, y, func):
    print(func(x, y))

# Define a function to pass
def max_func(x, y):
    return x if (x > y) else y

# Pass named function
my_fun(10, 20, max_func)  # 20

# Pass lambda directly
my_fun(10, 20, lambda x, y: x if (x > y) else y)  # 20

# Pass lambda for different operations
my_fun(10, 20, lambda x, y: x + y)  # 30
my_fun(10, 20, lambda x, y: x * y)  # 200
```

**Built-in Higher-Order Functions:**
```python
nums = [1, 2, 3, 4, 5]

# map() - apply function to each element
squared = list(map(lambda x: x**2, nums))  # [1, 4, 9, 16, 25]

# filter() - keep elements where function returns True
evens = list(filter(lambda x: x % 2 == 0, nums))  # [2, 4]

# reduce() - accumulate values (requires functools)
from functools import reduce
total = reduce(lambda acc, x: acc + x, nums)  # 15
```

**C/C++ Comparison:**
| C/C++ | Python |
| --- | --- |
| `int add(int x, int y) { return x+y; }` | `def add(x, y): return x + y` |
| `auto f = [](int x) { return x*2; };` | `f = lambda x: x * 2` |
| `void apply(int x, int (*f)(int))` | `def apply(x, f): return f(x)` |
| Function pointers | Functions as first-class objects |

> **Note:** Lambda contains only a single expression, not statements. Use `def` for complex logic.

> **Note:** Python functions are dynamically typed — no type declarations required. Optional type hints supported: `def add(x: int, y: int) -> int:`.

**Function Parameters (Advanced):**

```python
# Default arguments
def greet(name, msg="Hello"):
    return f"{msg}, {name}!"
greet("Alice")              # "Hello, Alice!"
greet("Bob", "Hi")          # "Hi, Bob!"

# Keyword arguments
def info(name, age, city):
    return f"{name}, {age}, {city}"
info(age=30, name="Alice", city="NYC")  # order doesn't matter

# *args — variable positional arguments (tuple)
def sum_all(*args):
    return sum(args)
sum_all(1, 2, 3, 4)         # 10

# **kwargs — variable keyword arguments (dict)
def print_info(**kwargs):
    for k, v in kwargs.items():
        print(f"{k}: {v}")
print_info(name="Alice", age=30)  # name: Alice, age: 30

# Combined (no defaults — mandatory)
def func(a, b, *args, **kwargs):
    print("a:", a, "b:", b, "args:", args, "kwargs:", kwargs)

func(1, 2)                 # a=1, b=2, args=(), kwargs={}
func(1, 2, 3, 4, x=100)    # a=1, b=2, args=(3,4), kwargs={'x':100}
func(1)                    # TypeError: missing required positional argument 'b'
func()                     # TypeError: missing 'a' and 'b'

# Combined (with defaults — optional)
def func(a=10, b=20, *args, **kwargs):
    print("a:", a, "b:", b, "args:", args, "kwargs:", kwargs)

func()                     # a=10, b=20, args=(), kwargs={}
func(1)                    # a=1, b=20, args=(), kwargs={}
func(1, 2, 3, 4, x=100)    # a=1, b=2, args=(3,4), kwargs={'x':100}
```

> **Note:** Parameter order: positional → `*args` → keyword-only → `**kwargs`.

> **Note:** Default values evaluated once at function definition, not each call. Avoid mutable defaults: use `def f(x=None): x = x or []`.

---

## 9. Iteration Tools

Common built-in functions for efficient iteration.

**enumerate():**

```python
fruits = ["apple", "banana", "cherry"]

# Get index and value together
for i, fruit in enumerate(fruits):
    print(i, fruit)
# 0 apple
# 1 banana
# 2 cherry

# Start from different index
for i, fruit in enumerate(fruits, start=1):
    print(i, fruit)  # 1 apple, 2 banana, 3 cherry

# Convert to list of tuples
list(enumerate(fruits))  # [(0, "apple"), (1, "banana"), (2, "cherry")]
```

**zip():**

```python
names = ["Alice", "Bob", "Charlie"]
ages = [25, 30, 35]
cities = ["NYC", "LA", "Chicago"]

# Combine multiple iterables
for name, age in zip(names, ages):
    print(f"{name}: {age}")
# Alice: 25
# Bob: 30
# Charlie: 35

# Multiple iterables
for name, age, city in zip(names, ages, cities):
    print(f"{name}, {age}, {city}")

# Convert to list/dict
list(zip(names, ages))        # [("Alice", 25), ("Bob", 30), ("Charlie", 35)]
dict(zip(names, ages))        # {"Alice": 25, "Bob": 30, "Charlie": 35}

# Unzip with *
pairs = [(1, "a"), (2, "b"), (3, "c")]
nums, chars = zip(*pairs)     # nums=(1,2,3), chars=("a","b","c")
```

> **Note:** `zip()` stops at shortest iterable. Use `itertools.zip_longest()` to continue until longest.

> **Note:** `zip()` returns iterator, not list. Wrap with `list()` to materialize.

---

## 10. Unpacking Operators

`*` and `**` operators for unpacking sequences and dictionaries.

**Sequence Unpacking (*):**

```python
# Unpack list/tuple into variables
a, b, c = [1, 2, 3]           # a=1, b=2, c=3

# Capture remaining elements
first, *rest = [1, 2, 3, 4]   # first=1, rest=[2, 3, 4]
*start, last = [1, 2, 3, 4]   # start=[1, 2, 3], last=4
first, *mid, last = [1, 2, 3, 4, 5]  # first=1, mid=[2, 3, 4], last=5

# Merge lists
list1 = [1, 2]
list2 = [3, 4]
merged = [*list1, *list2]     # [1, 2, 3, 4]
merged = [*list1, 5, *list2]  # [1, 2, 5, 3, 4]

# Unpack in function call
def add(a, b, c):
    return a + b + c
nums = [1, 2, 3]
add(*nums)                    # 6 — same as add(1, 2, 3)
```

**Dictionary Unpacking (**):**

```python
# Merge dictionaries
d1 = {"a": 1, "b": 2}
d2 = {"c": 3, "d": 4}
merged = {**d1, **d2}         # {"a": 1, "b": 2, "c": 3, "d": 4}

# Override values (later wins)
d1 = {"a": 1, "b": 2}
d2 = {"b": 99, "c": 3}
merged = {**d1, **d2}         # {"a": 1, "b": 99, "c": 3}

# Unpack in function call
def greet(name, age):
    return f"{name} is {age}"
info = {"name": "Alice", "age": 30}
greet(**info)                 # "Alice is 30" — same as greet(name="Alice", age=30)
```

> **Note:** `{**d1, **d2}` equivalent to `d1 | d2` (Python 3.9+), but unpacking works in all Python 3 versions.

---

## 11. Exception Handling

Handle runtime errors gracefully. Equivalent to C++ `try/catch`.

**Basic Syntax:**

```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero")
```

**Multiple Exceptions:**

```python
try:
    value = int("abc")
except ValueError:
    print("Invalid integer")
except TypeError:
    print("Type error")
except (ValueError, TypeError) as e:  # catch multiple
    print(f"Error: {e}")
```

**Full Structure:**

```python
try:
    f = open("file.txt")
    data = f.read()
except FileNotFoundError:
    print("File not found")
except Exception as e:        # catch all other exceptions
    print(f"Error: {e}")
else:
    print("Success")          # runs if no exception
finally:
    f.close()                 # always runs (cleanup)
```

**Raising Exceptions:**

```python
def divide(a, b):
    if b == 0:
        raise ValueError("Divisor cannot be zero")
    return a / b

# Re-raise current exception
try:
    risky_operation()
except Exception:
    log_error()
    raise                     # re-raises the caught exception
```

**C/C++ Comparison:**
| C/C++ | Python |
| --- | --- |
| `try { } catch(...) { }` | `try: ... except: ...` |
| `throw exception;` | `raise Exception()` |
| `catch (std::exception& e)` | `except Exception as e:` |

> **Note:** Use specific exceptions, not bare `except:`. Bare `except` catches everything including `KeyboardInterrupt` and `SystemExit`.

> **Note:** Common exceptions: `ValueError`, `TypeError`, `KeyError`, `IndexError`, `FileNotFoundError`, `ZeroDivisionError`, `AttributeError`.

---

## 12. Context Managers

Automatic resource management using `with` statement. Ensures cleanup even if exceptions occur.

**File Handling:**

```python
# Without context manager (manual cleanup)
f = open("file.txt")
try:
    data = f.read()
finally:
    f.close()

# With context manager (automatic cleanup)
with open("file.txt") as f:
    data = f.read()
# f.close() called automatically

# Multiple resources
with open("in.txt") as f_in, open("out.txt", "w") as f_out:
    f_out.write(f_in.read())
```

**Common Context Managers:**

```python
import threading

# Thread lock
lock = threading.Lock()
with lock:
    # critical section — lock released automatically
    pass

# Database connection (conceptual)
with db.connect() as conn:
    conn.execute(query)
# connection closed automatically
```

**Custom Context Manager:**

```python
from contextlib import contextmanager

@contextmanager
def timer():
    import time
    start = time.time()
    yield                     # code inside 'with' runs here
    print(f"Elapsed: {time.time() - start:.2f}s")

with timer():
    # some operation
    pass
```

> **Note:** `with` ensures `__exit__()` is called even if exception occurs inside the block.

> **Note:** Use `with` for files, locks, database connections, network sockets — any resource requiring cleanup.

---

## 13. Decorators

Functions that modify other functions. Syntactic sugar for wrapping functions.

**Basic Concept:**

```python
# A decorator is a function that takes a function and returns a modified function
def my_decorator(func):
    def wrapper():
        print("Before")
        func()
        print("After")
    return wrapper

# Without @ syntax
def say_hello():
    print("Hello!")
say_hello = my_decorator(say_hello)

# With @ syntax (equivalent)
@my_decorator
def say_hello():
    print("Hello!")

say_hello()
# Before
# Hello!
# After
```

**Decorator with Arguments:**

```python
import functools

def my_decorator(func):
    @functools.wraps(func)    # preserves function metadata
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}")
        result = func(*args, **kwargs)
        print(f"Finished {func.__name__}")
        return result
    return wrapper

@my_decorator
def add(a, b):
    return a + b

add(2, 3)  # Calling add → returns 5 → Finished add
```

**Common Built-in Decorators:**

```python
class MyClass:
    @staticmethod             # no self parameter
    def static_method():
        return "static"
    
    @classmethod              # cls instead of self
    def class_method(cls):
        return cls.__name__
    
    @property                 # access method like attribute
    def value(self):
        return self._value
    
    @value.setter
    def value(self, v):
        self._value = v

obj = MyClass()
obj.value = 10                # calls setter
print(obj.value)              # calls getter → 10
```

> **Note:** Use `@functools.wraps(func)` in custom decorators to preserve `__name__`, `__doc__` of wrapped function.

> **Note:** Multiple decorators stack bottom-up: `@a @b def f()` is equivalent to `f = a(b(f))`.

---

## 14. Summary

Python provides built-in types for numbers, text, sequences, mappings, sets, and binary data. Each type corresponds to familiar C/C++ and DSA structures, enabling direct application of existing knowledge.

Python provides built-in types for numbers, text, sequences, mappings, sets, and binary data. Each type corresponds to familiar C/C++ and DSA structures, enabling direct application of existing knowledge.
