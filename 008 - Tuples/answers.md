# Tuples - Challenges

## Problem 001
**Remove Duplicates from Tuple**

*Description:* Write a function that accepts a tuple and returns a new tuple with only unique elements, preserving the original order.
This task is useful for removing duplicates from a tuple while ensuring the order of elements remains unchanged.

**Input:** `t = (1, 2, 2, 3, 1, 4)`

**Output:** `(1, 2, 3, 4)`

**Solution:**
```python
def remove_duplicates(t):
    unique_set = set(t)
    return tuple(unique_set)

t = (1, 2, 2, 3, 1, 4)
result = remove_duplicates(t)
print(result)
```

---

## Problem 002
**Remove Duplicate Tuples from List**

*Description:* Remove duplicate tuples from a list of tuples and print the unique tuples only.
This is important for ensuring data integrity and is frequently used in database and data analysis tasks.

**Input:** `lst = [(1, 2), (3, 4), (1, 2), (5, 6)]`

**Output:** `[(1, 2), (3, 4), (5, 6)]`

**Solution:**
```python
lst = [(1, 2), (3, 4), (1, 2), (5, 6)]

unique_set = set(lst)
unique = list(unique_set)
print(unique)
```

---

## Problem 003
**Custom Order Sorting of Tuples**

*Description:* Order a list of tuples using an external list that defines the custom order for sorting.
This skill is valuable for implementing custom sorting logic when default Python sorting isn't sufficient.

**Input:** `lst = [('b', 2), ('a', 1), ('c', 3)], order = ['a', 'b', 'c']`

**Output:** `[('a', 1), ('b', 2), ('c', 3)]`

**Solution:**
```python
lst = [('b', 2), ('a', 1), ('c', 3)]
order = ['a', 'b', 'c']

sorted_lst = sorted(lst, key=lambda x: order.index(x[0]))
print(sorted_lst)
```

---

## Problem 004
**Row-wise Sum of Tuple Matrix**

*Description:* Given a tuple matrix (tuple of tuples), add elements row-wise and print the result as a list.
This demonstrates processing multi-dimensional tuple data, a common need in scientific and tabular data analysis.

**Input:** `t = ((1, 2, 3), (4, 5, 6), (7, 8, 9))`

**Output:** `[6, 15, 24]`

**Solution:**
```python
t = ((1, 2, 3), (4, 5, 6), (7, 8, 9))

row_sums = [sum(row) for row in t]
print(row_sums)
```

---

## Problem 005
**Column-wise Average of Tuple Matrix**

*Description:* Calculate the average of each column in a tuple of tuples and display the result as a list.
This is helpful for column-wise statistics and is frequently seen in spreadsheet-like computations.

**Input:** `t = ((10, 10, 10, 12), (30, 45, 56, 45), (81, 80, 39, 32), (1, 2, 3, 4))`

**Output:** `[30.5, 34.25, 27.0, 23.25]`

**Solution:**
```python
t = ((10, 10, 10, 12), (30, 45, 56, 45), (81, 80, 39, 32), (1, 2, 3, 4))

num_rows = len(t)
num_cols = len(t[0])

col_avgs = [sum(col) / num_rows for col in zip(*t)]
print(col_avgs)
```

---

## Problem 006
**Flatten Tuple of Lists**

*Description:* Flatten a tuple that contains lists as elements into a single tuple containing all the items.
This helps in unifying data structures for easier processing and analysis.

**Input:** `t = ([1, 2], [3, 4], [5, 6])`

**Output:** `(1, 2, 3, 4, 5, 6)`

**Solution:**
```python
t = ([1, 2], [3, 4], [5, 6])

flattened = tuple(item for sublist in t for item in sublist)
print(flattened)
```

---

## Problem 007
**Convert Nested Tuple to Dictionary**

*Description:* Convert a nested tuple (tuple of tuples) into a dictionary with custom keys for each inner tuple.
Such conversion is useful for representing structured data with key-value mappings for clarity and access.

**Input:** `t = (('x', 1), ('y', 2), ('z', 3))`

**Output:** `{'x': 1, 'y': 2, 'z': 3}`

**Solution:**
```python
t = (('x', 1), ('y', 2), ('z', 3))

result = dict(t)
print(result)
```

---

## Problem 008
**String to Tuple of Characters**

*Description:* Given a string, convert it to a tuple of its characters, treating each character as an element.
This exercise is handy for data parsing and for character-level processing of strings.

**Input:** `s = "python"`

**Output:** `('p', 'y', 't', 'h', 'o', 'n')`

**Solution:**
```python
s = "python"

result = tuple(s)
print(result)
```

---

## Problem 009
**Count Elements Before First Tuple**

*Description:* Given a list of mixed types, count and print the number of elements before encountering a tuple in the list.
This teaches control flow and type checking within mixed-type data collections.

**Input:** `lst = [1, 2, 3, (4, 5), 6]`

**Output:** `3`

**Solution:**
```python
lst = [1, 2, 3, (4, 5), 6]

count = 0
for item in lst:
    if isinstance(item, tuple):
        break
    count += 1

print(count)
```

---

## Problem 010
**Remove All-None Tuples**

*Description:* Remove tuples from a list where every element is None, keeping only valid data tuples.
This is a real-world data cleaning task commonly required when working with incomplete or missing data.

**Input:** `lst = [(None, None), (1, 2), (None, 3), (4, 5), (None, None)]`

**Output:** `[(1, 2), (None, 3), (4, 5)]`

**Solution:**
```python
lst = [(None, None), (1, 2), (None, 3), (4, 5), (None, None)]

result = [t for t in lst if not all(item is None for item in t)]
print(result)
```
