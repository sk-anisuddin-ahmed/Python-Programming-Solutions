# Dictionaries - Worksheet

## Problem 001
**Create a dictionary to store roll numbers and names**

Create a dictionary to store the roll numbers (as keys) and names (as values) for 3 students.

**Expected Output:** `{101: 'Ravi', 102: 'Priya', 103: 'Amit'}`

**Solution:**
```python
students = {101: 'Ravi', 102: 'Priya', 103: 'Amit'}
print(students)
```

---

## Problem 002
**Duplicate keys in dictionary**

Suppose you write a dictionary with the same key twice. What value is stored?

**Input:** `d = {'x': 1, 'y': 2, 'x': 5}`

**Expected Output:** `{'x': 5, 'y': 2}`

**Solution:**
```python
d = {'x': 1, 'y': 2, 'x': 5}
print(d)
```

---

## Problem 003
**Check if key exists in dictionary**

How can you check if the key `'fruit'` exists in a dictionary called `d`?

**Input:** `d = {'fruit': 'apple', 'veg': 'carrot'}`

**Expected Output:** `True`

**Solution:**
```python
d = {'fruit': 'apple', 'veg': 'carrot'}
print('fruit' in d)
```

---

## Problem 004
**Count letter frequency**

Count the frequency of each letter in the string `"apple"`, store results in a dictionary, and print it.

**Input:** `"apple"`

**Expected Output:** `{'a': 1, 'p': 2, 'l': 1, 'e': 1}`

**Solution:**
```python
s = "apple"
freq = {}
for char in s:
    if char in freq:
        freq[char] += 1
    else:
        freq[char] = 1
print(freq)
```

---

## Problem 005
**Access dictionary value**

Given `marks = {'math': 75, 'science': 80}`, access and print the marks for `'science'`.

**Solution:**
```python
marks = {'math': 75, 'science': 80}
print(marks['science'])
```

---

## Problem 006
**Access non-existent key**

What happens if you try to access a key that doesn't exist in a dictionary?

**Input:** `marks = {'math': 75}`

**Expected Output:** A KeyError

**Solution:**
```python
marks = {'math': 75}
print(marks['english'])
```

---

## Problem 007
**Safe access with get()**

How can you safely access a value for key `'history'` in a dictionary without causing an error?

**Input:** `scores = {'math': 80, 'science': 90}`

**Expected Output:** `'Not found'`

**Solution:**
```python
scores = {'math': 80, 'science': 90}
result = scores.get('history', 'Not found')
print(result)
```

---

## Problem 008
**Print all key-value pairs**

Print all subjects and marks from this dictionary.

**Input:** `student = {'math': 90, 'english': 88, 'science': 92}`

**Solution:**
```python
student = {'math': 90, 'english': 88, 'science': 92}
for subject, mark in student.items():
    print(subject, mark)
```

---

## Problem 009
**Update dictionary value**

Update the age of `'Anil'` from 21 to 22.

**Input:** `ages = {'Anil': 21, 'Sunita': 20}`

**Solution:**
```python
ages = {'Anil': 21, 'Sunita': 20}
ages['Anil'] = 22
print(ages)
```

---

## Problem 010
**Change multiple values**

Change multiple values at once so that both `'a'` and `'b'` become 100.

**Input:** `info = {'a': 10, 'b': 20}`

**Solution:**
```python
info = {'a': 10, 'b': 20}
info['a'] = 100
info['b'] = 100
print(info)
```

---

## Problem 011
**Increase all values by 10%**

Increase every salary by 10%.

**Input:** `salaries = {'A': 20000, 'B': 30000}`

**Expected Output:** `{'A': 22000.0, 'B': 33000.0}`

**Solution:**
```python
salaries = {'A': 20000, 'B': 30000}
for key in salaries:
    salaries[key] = salaries[key] * 1.1
print(salaries)
```

---

## Problem 012
**Add new key to dictionary**

Assign a value to a key that doesn't exist. Add `'C': 25000` to `salaries`.

**Solution:**
```python
salaries = {'A': 20000, 'B': 30000}
salaries['C'] = 25000
print(salaries)
```

---

## Problem 013
**Add new item to dictionary**

Add `'Bangalore': 12000000` to the cities dictionary.

**Input:** `cities = {'Delhi': 18000000, 'Mumbai': 20000000}`

**Solution:**
```python
cities = {'Delhi': 18000000, 'Mumbai': 20000000}
cities['Bangalore'] = 12000000
print(cities)
```

---

## Problem 014
**Add key only if not exists**

Add a key `'status'` with value `'active'` only if it doesn't exist.

**Input:** `user = {'name': 'Riya'}`

**Solution:**
```python
user = {'name': 'Riya'}
if 'status' not in user:
    user['status'] = 'active'
print(user)
```

---

## Problem 015
**Create dictionary from list**

Given a list, create a dictionary with words as keys and their lengths as values.

**Input:** `['dog', 'cat', 'rabbit']`

**Expected Output:** `{'dog': 3, 'cat': 3, 'rabbit': 6}`

**Solution:**
```python
words = ['dog', 'cat', 'rabbit']
result = {word: len(word) for word in words}
print(result)
```

---

## Problem 016
**Merge two dictionaries**

Merge two dictionaries.

**Input:** `d1 = {'x': 1}` and `d2 = {'y': 2}`

**Expected Output:** `{'x': 1, 'y': 2}`

**Solution:**
```python
d1 = {'x': 1}
d2 = {'y': 2}
d1.update(d2)
print(d1)
```

---

## Problem 017
**Remove key using del**

Remove key `'math'` using `del`.

**Input:** `marks = {'math': 80, 'science': 85}`

**Solution:**
```python
marks = {'math': 80, 'science': 85}
del marks['math']
print(marks)
```

---

## Problem 018
**Remove key using pop()**

Use `.pop()` to remove `'name'` and print the value removed.

**Input:** `info = {'name': 'Amit', 'city': 'Pune'}`

**Solution:**
```python
info = {'name': 'Amit', 'city': 'Pune'}
removed = info.pop('name')
print(removed)
print(info)
```

---

## Problem 019
**Clear all items**

Remove all items from the dictionary.

**Input:** `d = {'x': 1, 'y': 2}`

**Solution:**
```python
d = {'x': 1, 'y': 2}
d.clear()
print(d)
```

---

## Problem 020
**Remove key only if exists**

Remove key `'z'` only if it exists.

**Input:** `d = {'x': 1, 'y': 2}`

**Expected Output:** `'Key not found'`

**Solution:**
```python
d = {'x': 1, 'y': 2}
if 'z' in d:
    del d['z']
else:
    print('Key not found')
```

---

## Problem 021
**Loop through keys**

Loop and print all keys.

**Input:** `d = {'a': 10, 'b': 20, 'c': 30}`

**Solution:**
```python
d = {'a': 10, 'b': 20, 'c': 30}
for key in d:
    print(key)
```

---

## Problem 022
**Loop through values**

Loop and print all values.

**Input:** `d = {'a': 10, 'b': 20, 'c': 30}`

**Solution:**
```python
d = {'a': 10, 'b': 20, 'c': 30}
for value in d.values():
    print(value)
```

---

## Problem 023
**Loop through key-value pairs**

Loop and print each key and its value together.

**Input:** `d = {'a': 10, 'b': 20, 'c': 30}`

**Solution:**
```python
d = {'a': 10, 'b': 20, 'c': 30}
for key, value in d.items():
    print(key, value)
```

---

## Problem 024
**Filter by value**

Print only the subjects with marks above 60.

**Input:** `scores = {'math': 75, 'science': 55, 'english': 82}`

**Expected Output:** `math`, `english`

**Solution:**
```python
scores = {'math': 75, 'science': 55, 'english': 82}
for subject, mark in scores.items():
    if mark > 60:
        print(subject)
```

---

## Problem 025
**Shallow copy**

Make a shallow copy and print it.

**Input:** `d = {'p': 2, 'q': 3}`

**Solution:**
```python
d = {'p': 2, 'q': 3}
d_copy = d.copy()
print(d_copy)
```

---

## Problem 026
**Reference vs copy**

Show what happens when you do `b = a` and then modify `b`.

**Input:** `a = {'x': [1, 2]}`

**Solution:**
```python
a = {'x': [1, 2]}
b = a
b['x'].append(3)
print(a)
print(b)
```

---

## Problem 027
**Copy and modify independently**

Create a copy, change it, and show original remains unchanged.

**Input:** `original = {'car': 'red', 'bike': 'blue'}`

**Solution:**
```python
original = {'car': 'red', 'bike': 'blue'}
copy_dict = original.copy()
copy_dict['car'] = 'green'
print("Original:", original)
print("Copy:", copy_dict)
```

---

## Problem 028
**Shallow vs deep copy**

Explain the difference between shallow copy and deep copy with a nested dictionary.

**Solution:**
```python
import copy

original = {'a': [1, 2, 3]}

shallow = original.copy()
deep = copy.deepcopy(original)

original['a'].append(4)

print("Original:", original)
print("Shallow:", shallow)
print("Deep:", deep)
```

---

## Problem 029
**Nested dictionary for students**

Represent student info with name, age, and marks dictionary for two students.

**Solution:**
```python
students = {
    'Rahul': {'age': 16, 'marks': {'math': 90, 'english': 88}},
    'Simran': {'age': 15, 'marks': {'math': 95, 'english': 92}}
}
print(students)
```

---

## Problem 030
**Access nested value**

Access and print the `english` marks of `'Rahul'`.

**Expected Output:** `88`

**Solution:**
```python
students = {
    'Rahul': {'age': 16, 'marks': {'math': 90, 'english': 88}},
    'Simran': {'age': 15, 'marks': {'math': 95, 'english': 92}}
}
print(students['Rahul']['marks']['english'])
```

---

## Problem 031
**Loop nested dictionary**

For each student, print the name and all subject marks.

**Solution:**
```python
students = {
    'Rahul': {'age': 16, 'marks': {'math': 90, 'english': 88}},
    'Simran': {'age': 15, 'marks': {'math': 95, 'english': 92}}
}
for name, info in students.items():
    print(name)
    for subject, mark in info['marks'].items():
        print(f"  {subject}: {mark}")
```

---

## Problem 032
**Add to nested dictionary**

Add `'science': 93` to `'Simran'`'s marks.

**Solution:**
```python
students = {
    'Rahul': {'age': 16, 'marks': {'math': 90, 'english': 88}},
    'Simran': {'age': 15, 'marks': {'math': 95, 'english': 92}}
}
students['Simran']['marks']['science'] = 93
print(students['Simran'])
```
