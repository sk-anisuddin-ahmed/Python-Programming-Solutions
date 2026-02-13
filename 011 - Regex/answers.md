# Regex - Challenges

## Problem 001: Find all words starting with a specific letter
Find all words in a string that start with the letter 'p'.

**Input:**
```python
text = "python programming is powerful and practical"
```

**Output:**
```
['python', 'programming', 'powerful', 'practical']
```

**Solution:**
```python
import re

text = "python programming is powerful and practical"
pattern = r'\bp\w*'
result = re.findall(pattern, text)
print(result)
```

---

## Problem 002: Extract all email addresses from text
Find all valid email addresses in a given string.

**Input:**
```python
text = "Contact us at support@example.com or sales@company.org for help"
```

**Output:**
```
['support@example.com', 'sales@company.org']
```

**Solution:**
```python
import re

text = "Contact us at support@example.com or sales@company.org for help"
pattern = r'[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}'
result = re.findall(pattern, text)
print(result)
```

---

## Problem 003: Validate a phone number format
Check if a phone number matches the format XXX-XXX-XXXX.

**Input:**
```python
phone = "123-456-7890"
```

**Output:**
```
Valid
```

**Solution:**
```python
import re

phone = "123-456-7890"
pattern = r'^\d{3}-\d{3}-\d{4}$'
if re.match(pattern, phone):
    print("Valid")
else:
    print("Invalid")
```

---

## Problem 004: Replace all digits with asterisks
Mask all digits in a string with asterisks.

**Input:**
```python
text = "My card number is 1234-5678-9012"
```

**Output:**
```
My card number is ****-****-****
```

**Solution:**
```python
import re

text = "My card number is 1234-5678-9012"
result = re.sub(r'\d', '*', text)
print(result)
```

---

## Problem 005: Split string by multiple delimiters
Split a string by comma, semicolon, or space.

**Input:**
```python
text = "apple,banana;cherry orange"
```

**Output:**
```
['apple', 'banana', 'cherry', 'orange']
```

**Solution:**
```python
import re

text = "apple,banana;cherry orange"
result = re.split(r'[,;\s]+', text)
print(result)
```

---

## Problem 006: Extract all numbers from a string
Find all numbers (integers) in a given string.

**Input:**
```python
text = "I have 3 apples, 5 bananas, and 12 oranges"
```

**Output:**
```
['3', '5', '12']
```

**Solution:**
```python
import re

text = "I have 3 apples, 5 bananas, and 12 oranges"
result = re.findall(r'\d+', text)
print(result)
```

---

## Problem 007: Validate an IP address
Check if a string is a valid IPv4 address.

**Input:**
```python
ip = "192.168.1.1"
```

**Output:**
```
Valid
```

**Solution:**
```python
import re

ip = "192.168.1.1"
pattern = r'^((25[0-5]|2[0-4]\d|1\d{2}|[1-9]?\d)\.){3}(25[0-5]|2[0-4]\d|1\d{2}|[1-9]?\d)$'
if re.match(pattern, ip):
    print("Valid")
else:
    print("Invalid")
```

---

## Problem 008: Find all words with exactly 4 letters
Extract all 4-letter words from a string.

**Input:**
```python
text = "The quick brown fox jumps over the lazy dogs"
```

**Output:**
```
['quick', 'brown', 'fox', 'jumps', 'over', 'the', 'lazy', 'dogs']
```

**Solution:**
```python
import re

text = "The quick brown fox jumps over the lazy dogs"
pattern = r'\b\w{4}\b'
result = re.findall(pattern, text)
print(result)
```

---

## Problem 009: Remove extra whitespace
Replace multiple spaces with a single space.

**Input:**
```python
text = "Hello    world   this   is    Python"
```

**Output:**
```
Hello world this is Python
```

**Solution:**
```python
import re

text = "Hello    world   this   is    Python"
result = re.sub(r'\s+', ' ', text)
print(result)
```

---

## Problem 010: Extract hashtags from text
Find all hashtags in a social media post.

**Input:**
```python
text = "Learning #Python is fun! #coding #programming"
```

**Output:**
```
['#Python', '#coding', '#programming']
```

**Solution:**
```python
import re

text = "Learning #Python is fun! #coding #programming"
result = re.findall(r'#\w+', text)
print(result)
```

---

## Problem 011: Validate a URL
Check if a string is a valid URL format.

**Input:**
```python
url = "https://www.example.com/path/page.html"
```

**Output:**
```
Valid
```

**Solution:**
```python
import re

url = "https://www.example.com/path/page.html"
pattern = r'^https?://[\w.-]+\.[a-zA-Z]{2,}(/[\w./-]*)?$'
if re.match(pattern, url):
    print("Valid")
else:
    print("Invalid")
```

---

## Problem 012: Find duplicate words in a string
Find words that appear more than once consecutively.

**Input:**
```python
text = "This is is a test test sentence"
```

**Output:**
```
['is', 'test']
```

**Solution:**
```python
import re

text = "This is is a test test sentence"
pattern = r'\b(\w+)\s+\1\b'
result = re.findall(pattern, text)
print(result)
```

---

## Problem 013: Extract date from string
Find dates in DD/MM/YYYY format.

**Input:**
```python
text = "The event is on 25/12/2024 and deadline is 01/01/2025"
```

**Output:**
```
['25/12/2024', '01/01/2025']
```

**Solution:**
```python
import re

text = "The event is on 25/12/2024 and deadline is 01/01/2025"
pattern = r'\d{2}/\d{2}/\d{4}'
result = re.findall(pattern, text)
print(result)
```

---

## Problem 014: Validate password strength
Check if password has at least 8 chars, one uppercase, one lowercase, one digit.

**Input:**
```python
password = "Secret123"
```

**Output:**
```
Strong
```

**Solution:**
```python
import re

password = "Secret123"
if (len(password) >= 8 and 
    re.search(r'[A-Z]', password) and 
    re.search(r'[a-z]', password) and 
    re.search(r'\d', password)):
    print("Strong")
else:
    print("Weak")
```

---

## Problem 015: Extract words between quotes
Find all text enclosed in double quotes.

**Input:**
```python
text = 'He said "Hello" and she replied "Hi there"'
```

**Output:**
```
['Hello', 'Hi there']
```

**Solution:**
```python
import re

text = 'He said "Hello" and she replied "Hi there"'
result = re.findall(r'"([^"]*)"', text)
print(result)
```

---

## Problem 016: Convert camelCase to snake_case
Transform camelCase strings to snake_case.

**Input:**
```python
text = "getUserName"
```

**Output:**
```
get_user_name
```

**Solution:**
```python
import re

text = "getUserName"
result = re.sub(r'([A-Z])', r'_\1', text).lower().lstrip('_')
print(result)
```

---

## Problem 017: Find all HTML tags
Extract all HTML tags from a string.

**Input:**
```python
html = "<div>Hello</div><p>World</p><span>Test</span>"
```

**Output:**
```
['<div>', '</div>', '<p>', '</p>', '<span>', '</span>']
```

**Solution:**
```python
import re

html = "<div>Hello</div><p>World</p><span>Test</span>"
result = re.findall(r'</?[a-zA-Z]+>', html)
print(result)
```

---

## Problem 018: Remove all punctuation
Strip all punctuation marks from a string.

**Input:**
```python
text = "Hello, World! How are you?"
```

**Output:**
```
Hello World How are you
```

**Solution:**
```python
import re

text = "Hello, World! How are you?"
result = re.sub(r'[^\w\s]', '', text)
print(result)
```

---

## Problem 019: Find words starting and ending with same letter
Find words that start and end with the same character.

**Input:**
```python
text = "bob level civic deed noon"
```

**Output:**
```
['bob', 'level', 'civic', 'deed', 'noon']
```

**Solution:**
```python
import re

text = "bob level civic deed noon"
pattern = r'\b(\w)\w*\1\b|\b\w\b'
result = re.findall(r'\b(\w)(\w*)\1\b', text)
words = [m[0] + m[1] + m[0] for m in result]
print(words)
```

---

## Problem 020: Extract domain from URL
Get the domain name from a URL.

**Input:**
```python
url = "https://www.example.com/path/page.html"
```

**Output:**
```
www.example.com
```

**Solution:**
```python
import re

url = "https://www.example.com/path/page.html"
pattern = r'https?://([^/]+)'
match = re.search(pattern, url)
if match:
    print(match.group(1))
```
