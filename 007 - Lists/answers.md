# Lists - Worksheet

## Problem 001
**List Creation and Indexing**

- Create a list named `fruits` containing "apple", "banana", and "cherry".
- Print the second item in the list.
- Change the value from "banana" to "kiwi".
- Print the updated list.
- Determine the length of the list.

**Solution:**
```python
# Create a list
fruits = ["apple", "banana", "cherry"]
print(f"Original list: {fruits}")

# Print the second item (index 1)
print(f"Second item: {fruits[1]}")

# Change "banana" to "kiwi"
fruits[1] = "kiwi"

# Print the updated list
print(f"Updated list: {fruits}")

# Determine the length
print(f"Length of list: {len(fruits)}")
```

---

## Problem 002
**Adding and Removing Items**

- Append "orange" to the `fruits` list.
- Insert "mango" at the second position.
- Remove "apple" from the list.
- Use the `pop()` method to remove the last item.
- Clear the entire list.

**Solution:**
```python
fruits = ["apple", "banana", "cherry"]

# Append "orange"
fruits.append("orange")
print(f"After append: {fruits}")

# Insert "mango" at second position (index 1)
fruits.insert(1, "mango")
print(f"After insert: {fruits}")

# Remove "apple"
fruits.remove("apple")
print(f"After remove: {fruits}")

# Pop the last item
removed = fruits.pop()
print(f"Popped item: {removed}")
print(f"After pop: {fruits}")

# Clear the list
fruits.clear()
print(f"After clear: {fruits}")
```

---

## Problem 003
**Looping Through Lists**

- Create a list of numbers from 1 to 5.
- Use a `for` loop to print each number.
- Use a `while` loop to print each number.
- Use list comprehension to create a new list with each number squared.

**Solution:**
```python
# Create list of numbers
numbers = [1, 2, 3, 4, 5]

# Using for loop
print("For loop:")
for num in numbers:
    print(num)

# Using while loop
print("\nWhile loop:")
i = 0
while i < len(numbers):
    print(numbers[i])
    i += 1

# List comprehension for squares
squared = [num ** 2 for num in numbers]
print(f"\nSquared list: {squared}")
```

---

## Problem 004
**List Comprehension**

- Create a list of fruits: "apple", "banana", "cherry", "kiwi", "mango".
- Use list comprehension to create a new list containing fruits with the letter "a".
- Convert all fruit names to uppercase using list comprehension.
- Replace "banana" with "orange" using list comprehension.

**Solution:**
```python
fruits = ["apple", "banana", "cherry", "kiwi", "mango"]

# Fruits containing letter "a"
with_a = [fruit for fruit in fruits if 'a' in fruit]
print(f"Fruits with 'a': {with_a}")

# Convert to uppercase
uppercase = [fruit.upper() for fruit in fruits]
print(f"Uppercase: {uppercase}")

# Replace "banana" with "orange"
replaced = ["orange" if fruit == "banana" else fruit for fruit in fruits]
print(f"Replaced: {replaced}")
```

---

## Problem 005
**Sorting and Copying Lists**

- Create a list of numbers: [3, 1, 4, 2, 5].
- Sort the list in ascending order.
- Sort the list in descending order.
- Copy the sorted list to a new list.
- Print both lists to verify they are separate copies.

**Solution:**
```python
numbers = [3, 1, 4, 2, 5]

# Sort ascending
numbers.sort()
print(f"Ascending: {numbers}")

# Sort descending
numbers.sort(reverse=True)
print(f"Descending: {numbers}")

# Copy the list
numbers_copy = numbers.copy()
print(f"Original: {numbers}")
print(f"Copy: {numbers_copy}")

# Verify separate copies by modifying one
numbers[0] = 100
print(f"\nAfter modifying original:")
print(f"Original: {numbers}")
print(f"Copy: {numbers_copy}")
```

---

## Problem 006
**Joining and Extending Lists**

- Create two lists: `list1 = ["a", "b", "c"]` and `list2 = [1, 2, 3]`.
- Concatenate the two lists into a new list.
- Use the `extend()` method to add `list2` to `list1`.
- Print the final lists.

**Solution:**
```python
list1 = ["a", "b", "c"]
list2 = [1, 2, 3]

# Concatenate into new list
concatenated = list1 + list2
print(f"Concatenated: {concatenated}")

# Extend list1 with list2
list1.extend(list2)
print(f"Extended list1: {list1}")
print(f"list2 unchanged: {list2}")
```

---

## Problem 007
**List Methods Practice**

- Create a list: `colors = ["red", "green", "blue", "green"]`.
- Use the `count()` method to find how many times "green" appears.
- Use the `index()` method to find the position of "blue".
- Reverse the list using the `reverse()` method.
- Clear the list using the `clear()` method.

**Solution:**
```python
colors = ["red", "green", "blue", "green"]

# Count "green"
green_count = colors.count("green")
print(f"'green' appears {green_count} times")

# Find index of "blue"
blue_index = colors.index("blue")
print(f"'blue' is at index {blue_index}")

# Reverse the list
colors.reverse()
print(f"Reversed: {colors}")

# Clear the list
colors.clear()
print(f"Cleared: {colors}")
```
