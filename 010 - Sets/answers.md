# Sets - Challenges

## Problem 001: Find the size of a Set
You have a bag of unique toys. How many toys do you have?

**Input:**
```python
bag = {"ball", "car", "puzzle", "car", "yo-yo"}
```

**Output:**
```
4
```

**Solution:**
```python
bag = {"ball", "car", "puzzle", "car", "yo-yo"}
print(len(bag))
```

---

## Problem 002: Iterate over a set
You want to see every animal in your mini zoo, but the order doesn't matter.

**Input:**
```python
animals = {"lion", "tiger", "bear"}
```

**Solution:**
```python
animals = {"lion", "tiger", "bear"}
for animal in animals:
    print(animal)
```

---

## Problem 003: Maximum and Minimum in a Set
You played some games. What's your best and worst score?

**Input:**
```python
scores = {3, 7, 10, 2, 9}
```

**Output:**
```
Max: 10
Min: 2
```

**Solution:**
```python
scores = {3, 7, 10, 2, 9}
print(f"Max: {max(scores)}")
print(f"Min: {min(scores)}")
```

---

## Problem 004: Remove items from Set
You want to take out an old toy from your toy box.

**Input:**
```python
toys = {"robot", "car", "doll"}
# remove "doll"
```

**Output:**
```
{'robot', 'car'}
```

**Solution:**
```python
toys = {"robot", "car", "doll"}
toys.discard("doll")
print(toys)
```

---

## Problem 005: Check if two lists have at-least one element common
You and your friend want to see if you both like any of the same cartoons.

**Input:**
```python
my_favs = ["Tom", "Jerry", "Ben 10"]
friend_favs = ["Powerpuff", "Jerry", "Scooby"]
```

**Output:**
```
Yes! "Jerry" is common.
```

**Solution:**
```python
my_favs = ["Tom", "Jerry", "Ben 10"]
friend_favs = ["Powerpuff", "Jerry", "Scooby"]
common = set(my_favs) & set(friend_favs)
if common:
    print(f'Yes! "{list(common)[0]}" is common.')
else:
    print("No common elements.")
```

---

## Problem 006: Find common elements in three lists using sets
Three friends want to pick a movie everyone likes. Which ones do they all like?

**Input:**
```python
a = ["Toy Story", "Frozen", "Moana"]
b = ["Moana", "Coco", "Frozen"]
c = ["Frozen", "Moana", "Up"]
```

**Output:**
```
['Frozen', 'Moana']
```

**Solution:**
```python
a = ["Toy Story", "Frozen", "Moana"]
b = ["Moana", "Coco", "Frozen"]
c = ["Frozen", "Moana", "Up"]
common = set(a) & set(b) & set(c)
print(list(common))
```

---

## Problem 007: Find missing and additional values in two lists
You compared last week's and this week's homework lists. What's missing and what's new?

**Input:**
```python
old_hw = ["math", "science", "art"]
new_hw = ["math", "history", "science"]
```

**Output:**
```
Missing: art
Additional: history
```

**Solution:**
```python
old_hw = ["math", "science", "art"]
new_hw = ["math", "history", "science"]
missing = set(old_hw) - set(new_hw)
additional = set(new_hw) - set(old_hw)
print(f"Missing: {', '.join(missing)}")
print(f"Additional: {', '.join(additional)}")
```

---

## Problem 008: Find the difference between two lists
What games do you want to play this week that you didn't play last week?

**Input:**
```python
last_week = ["hide", "seek", "tag"]
this_week = ["hide", "seek", "jump", "run"]
```

**Output:**
```
['jump', 'run']
```

**Solution:**
```python
last_week = ["hide", "seek", "tag"]
this_week = ["hide", "seek", "jump", "run"]
new_games = set(this_week) - set(last_week)
print(list(new_games))
```

---

## Problem 009: Set difference to find lost element from a duplicated array
You had four marbles yesterday, now one is missing. Which one?

**Input:**
```python
yesterday = [1, 2, 3, 4]
today = [1, 4, 2]
```

**Output:**
```
3
```

**Solution:**
```python
yesterday = [1, 2, 3, 4]
today = [1, 4, 2]
lost = set(yesterday) - set(today)
print(lost.pop())
```

---

## Problem 010: Count number of vowels using sets in given string
You want to count the vowels in your secret code message.

**Input:**
```python
msg = "hello world"
```

**Output:**
```
3
```

**Solution:**
```python
msg = "hello world"
vowels = set("aeiouAEIOU")
count = sum(1 for char in msg if char in vowels)
print(count)
```

---

## Problem 011: Concatenated string with uncommon characters
You and your friend invent two words. Make a mashup with only letters not shared by both.

**Input:**
```python
word1 = "apple"
word2 = "orange"
```

**Output:**
```
plrgn
```

**Solution:**
```python
word1 = "apple"
word2 = "orange"
uncommon = set(word1) ^ set(word2)
result = ''.join(c for c in word1 + word2 if c in uncommon)
print(result)
```

---

## Problem 012: Accept strings which contain all vowels
Find all words that have a, e, i, o, and u!

**Input:**
```python
words = ["education", "python", "sequoia"]
```

**Output:**
```
['education', 'sequoia']
```

**Solution:**
```python
words = ["education", "python", "sequoia"]
vowels = set("aeiou")
result = [w for w in words if vowels <= set(w.lower())]
print(result)
```

---

## Problem 013: Check if a given string is binary string or not
Is your note just 0s and 1s?

**Input:**
```python
note = "101010"
```

**Output:**
```
Yes
```

**Solution:**
```python
note = "101010"
if set(note) <= {'0', '1'}:
    print("Yes")
else:
    print("No")
```

---

## Problem 014: Check if string is panagram
Does your sentence use every letter in the alphabet?

**Input:**
```python
sentence = "The quick brown fox jumps over a lazy dog"
```

**Output:**
```
Yes
```

**Solution:**
```python
sentence = "The quick brown fox jumps over a lazy dog"
alphabet = set("abcdefghijklmnopqrstuvwxyz")
if alphabet <= set(sentence.lower()):
    print("Yes")
else:
    print("No")
```

---

## Problem 015: Check whether a given string is Heterogram or not
Does your word have only different letters, no repeats?

**Input:**
```python
word = "lamp"
```

**Output:**
```
Yes
```

**Solution:**
```python
word = "lamp"
letters = [c for c in word.lower() if c.isalpha()]
if len(set(letters)) == len(letters):
    print("Yes")
else:
    print("No")
```

---

## Problem 016: Convert Set into Tuple and Tuple into Set
You line up your toys (tuple—order matters), then put them in a toy box (set—order doesn't matter).

**Input:**
```python
toys_set = {"teddy", "robot", "ball"}
```

**Output:**
```
('teddy', 'robot', 'ball')
```

**Solution:**
```python
toys_set = {"teddy", "robot", "ball"}
toys_tuple = tuple(toys_set)
print(toys_tuple)
toys_back = set(toys_tuple)
print(toys_back)
```

---

## Problem 017: Convert set into a list
You pour your collection of badges (set) out into a row (list) to show your friends.

**Input:**
```python
badges = {"star", "moon", "heart"}
```

**Output:**
```
['star', 'moon', 'heart']
```

**Solution:**
```python
badges = {"star", "moon", "heart"}
badges_list = list(badges)
print(badges_list)
```

---

## Problem 018: Convert Set to String
You turn your collection of letters into a cool code word.

**Input:**
```python
letters = {"A", "B", "C"}
```

**Output:**
```
ABC
```

**Solution:**
```python
letters = {"A", "B", "C"}
result = ''.join(sorted(letters))
print(result)
```

---

## Problem 019: Convert String to Set
Find all different letters in your name!

**Input:**
```python
myname = "samantha"
```

**Output:**
```
{'s', 'a', 'm', 'n', 't', 'h'}
```

**Solution:**
```python
myname = "samantha"
unique_letters = set(myname)
print(unique_letters)
```

---

## Problem 020: Convert a set into dictionary
Give each pet a number for your pet show.

**Input:**
```python
pets = {"dog", "cat", "fish"}
```

**Output:**
```
{'dog': 0, 'cat': 1, 'fish': 2}
```

**Solution:**
```python
pets = {"dog", "cat", "fish"}
pet_dict = {pet: i for i, pet in enumerate(pets)}
print(pet_dict)
```

---

## Problem 021: Find union of n arrays
Collect favorite colors from all your classmates—what are all the colors?

**Input:**
```python
friends_colors = [
  ["red", "blue"],
  ["green", "red"],
  ["yellow", "blue"]
]
```

**Output:**
```
{'red', 'blue', 'green', 'yellow'}
```

**Solution:**
```python
friends_colors = [
  ["red", "blue"],
  ["green", "red"],
  ["yellow", "blue"]
]
all_colors = set()
for colors in friends_colors:
    all_colors |= set(colors)
print(all_colors)
```

---

## Problem 022: Intersection of two lists
Which stickers do you and your friend both have?

**Input:**
```python
mine = ["dino", "star", "moon"]
yours = ["star", "rocket", "moon"]
```

**Output:**
```
{'star', 'moon'}
```

**Solution:**
```python
mine = ["dino", "star", "moon"]
yours = ["star", "rocket", "moon"]
common = set(mine) & set(yours)
print(common)
```

---

## Problem 023: Get all subsets of given size of a set
How many different teams of 3 can you make from 5 kids?

**Input:**
```python
kids = {"Amy", "Bob", "Cara", "Dan", "Eva"}
size = 3
```

**Solution:**
```python
from itertools import combinations

kids = {"Amy", "Bob", "Cara", "Dan", "Eva"}
size = 3
teams = list(combinations(kids, size))
for team in teams:
    print(team)
```

---

## Problem 024: Minimum number of subsets with distinct elements using Counter
You have lots of marbles. How many bags do you need so that no bag has two marbles of the same color?

**Input:**
```python
marbles = ["red", "blue", "red", "green", "blue", "red"]
```

**Output:**
```
3
```

**Solution:**
```python
from collections import Counter

marbles = ["red", "blue", "red", "green", "blue", "red"]
counts = Counter(marbles)
print(max(counts.values()))
```

---

## Problem 025: Pairs of complete strings in two sets
Pick a word from each basket to make a pair that covers all 26 letters!

**Input:**
```python
A = {"abcdefghijklm", "xyz"}
B = {"nopqrstuvwxyz", "abc"}
```

**Solution:**
```python
A = {"abcdefghijklm", "xyz"}
B = {"nopqrstuvwxyz", "abc"}
alphabet = set("abcdefghijklmnopqrstuvwxyz")
count = 0
for a in A:
    for b in B:
        if set(a) | set(b) >= alphabet:
            print(f"Pair: {a}, {b}")
            count += 1
print(f"Total pairs: {count}")
```
