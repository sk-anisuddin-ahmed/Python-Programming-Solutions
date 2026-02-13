# File Handling - Challenges

## Problem 001: Read entire file content
Read and display the entire contents of a file.

**Input:**
```
sample.txt contains: "Hello, World!"
```

**Output:**
```
Hello, World!
```

**Solution:**
```python
with open("sample.txt", "r") as file:
    content = file.read()
    print(content)
```

---

## Problem 002: Read file line by line
Read a file and print each line separately.

**Input:**
```
data.txt contains:
Line 1
Line 2
Line 3
```

**Output:**
```
Line 1
Line 2
Line 3
```

**Solution:**
```python
with open("data.txt", "r") as file:
    for line in file:
        print(line.strip())
```

---

## Problem 003: Write data to a file
Write a string to a new file.

**Input:**
```python
text = "Python is awesome!"
```

**Output:**
```
File 'output.txt' created with content: Python is awesome!
```

**Solution:**
```python
text = "Python is awesome!"
with open("output.txt", "w") as file:
    file.write(text)
print("File written successfully")
```

---

## Problem 004: Append data to existing file
Add new content to the end of an existing file.

**Input:**
```
existing.txt contains: "First line"
Append: "Second line"
```

**Output:**
```
First line
Second line
```

**Solution:**
```python
with open("existing.txt", "a") as file:
    file.write("\nSecond line")
```

---

## Problem 005: Count lines in a file
Count the number of lines in a text file.

**Input:**
```
lines.txt contains:
Line 1
Line 2
Line 3
Line 4
```

**Output:**
```
4
```

**Solution:**
```python
with open("lines.txt", "r") as file:
    line_count = sum(1 for line in file)
    print(line_count)
```

---

## Problem 006: Count words in a file
Count the total number of words in a file.

**Input:**
```
text.txt contains: "Hello world this is Python"
```

**Output:**
```
5
```

**Solution:**
```python
with open("text.txt", "r") as file:
    content = file.read()
    word_count = len(content.split())
    print(word_count)
```

---

## Problem 007: Copy file content to another file
Copy contents from one file to another.

**Input:**
```
source.txt contains: "Copy this content"
```

**Output:**
```
destination.txt created with: "Copy this content"
```

**Solution:**
```python
with open("source.txt", "r") as src:
    content = src.read()

with open("destination.txt", "w") as dst:
    dst.write(content)
```

---

## Problem 008: Find and replace text in file
Replace all occurrences of a word in a file.

**Input:**
```
file.txt contains: "Hello World, Hello Python"
Replace: "Hello" with "Hi"
```

**Output:**
```
Hi World, Hi Python
```

**Solution:**
```python
with open("file.txt", "r") as file:
    content = file.read()

content = content.replace("Hello", "Hi")

with open("file.txt", "w") as file:
    file.write(content)
```

---

## Problem 009: Read specific lines from file
Read lines 2 to 4 from a file.

**Input:**
```
data.txt contains:
Line 1
Line 2
Line 3
Line 4
Line 5
```

**Output:**
```
Line 2
Line 3
Line 4
```

**Solution:**
```python
with open("data.txt", "r") as file:
    lines = file.readlines()
    for line in lines[1:4]:
        print(line.strip())
```

---

## Problem 010: Check if file exists
Verify if a file exists before reading.

**Input:**
```python
filename = "test.txt"
```

**Output:**
```
File exists: True/False
```

**Solution:**
```python
import os

filename = "test.txt"
exists = os.path.exists(filename)
print(f"File exists: {exists}")
```

---

## Problem 011: Get file size
Find the size of a file in bytes.

**Input:**
```python
filename = "data.txt"
```

**Output:**
```
File size: 1024 bytes
```

**Solution:**
```python
import os

filename = "data.txt"
size = os.path.getsize(filename)
print(f"File size: {size} bytes")
```

---

## Problem 012: Read file in reverse order
Print lines of a file in reverse order.

**Input:**
```
file.txt contains:
First
Second
Third
```

**Output:**
```
Third
Second
First
```

**Solution:**
```python
with open("file.txt", "r") as file:
    lines = file.readlines()
    for line in reversed(lines):
        print(line.strip())
```

---

## Problem 013: Merge multiple files
Combine contents of multiple files into one.

**Input:**
```
file1.txt: "Hello"
file2.txt: "World"
```

**Output:**
```
merged.txt: "Hello\nWorld"
```

**Solution:**
```python
files = ["file1.txt", "file2.txt"]
with open("merged.txt", "w") as outfile:
    for fname in files:
        with open(fname, "r") as infile:
            outfile.write(infile.read() + "\n")
```

---

## Problem 014: Remove blank lines from file
Remove all empty lines from a file.

**Input:**
```
file.txt contains:
Line 1

Line 2

Line 3
```

**Output:**
```
Line 1
Line 2
Line 3
```

**Solution:**
```python
with open("file.txt", "r") as file:
    lines = file.readlines()

with open("file.txt", "w") as file:
    for line in lines:
        if line.strip():
            file.write(line)
```

---

## Problem 015: Count character frequency in file
Count occurrences of each character in a file.

**Input:**
```
file.txt contains: "hello"
```

**Output:**
```
{'h': 1, 'e': 1, 'l': 2, 'o': 1}
```

**Solution:**
```python
from collections import Counter

with open("file.txt", "r") as file:
    content = file.read()
    freq = dict(Counter(content))
    print(freq)
```

---

## Problem 016: Read CSV file manually
Parse a CSV file without using csv module.

**Input:**
```
data.csv contains:
name,age,city
Alice,25,NYC
Bob,30,LA
```

**Output:**
```
[['name', 'age', 'city'], ['Alice', '25', 'NYC'], ['Bob', '30', 'LA']]
```

**Solution:**
```python
with open("data.csv", "r") as file:
    data = []
    for line in file:
        row = line.strip().split(",")
        data.append(row)
    print(data)
```

---

## Problem 017: Write list to file
Write a list of items to a file, one per line.

**Input:**
```python
items = ["apple", "banana", "cherry"]
```

**Output:**
```
fruits.txt contains:
apple
banana
cherry
```

**Solution:**
```python
items = ["apple", "banana", "cherry"]
with open("fruits.txt", "w") as file:
    for item in items:
        file.write(item + "\n")
```

---

## Problem 018: Find longest line in file
Find the longest line in a text file.

**Input:**
```
file.txt contains:
Short
This is a longer line
Medium line
```

**Output:**
```
This is a longer line
```

**Solution:**
```python
with open("file.txt", "r") as file:
    longest = max(file, key=len)
    print(longest.strip())
```

---

## Problem 019: Read binary file
Read and display bytes from a binary file.

**Input:**
```python
filename = "image.bin"
```

**Solution:**
```python
with open("image.bin", "rb") as file:
    content = file.read()
    print(f"Read {len(content)} bytes")
    print(content[:20])
```

---

## Problem 020: Filter lines containing keyword
Extract all lines containing a specific word.

**Input:**
```
log.txt contains:
INFO: Starting
ERROR: Connection failed
INFO: Processing
ERROR: Timeout
```

**Output:**
```
ERROR: Connection failed
ERROR: Timeout
```

**Solution:**
```python
keyword = "ERROR"
with open("log.txt", "r") as file:
    for line in file:
        if keyword in line:
            print(line.strip())
```
