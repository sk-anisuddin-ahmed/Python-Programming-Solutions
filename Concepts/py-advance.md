# Python Data Structures

---

## 1. Introduction

Data structures organize and store data for efficient access and modification. Python provides built-in structures and allows custom implementations for advanced use cases.

| Category | Structures | Use Case |
| --- | --- | --- |
| Linear | Array, Linked List, Stack, Queue | Sequential access |
| Non-Linear | Tree, Graph, Heap | Hierarchical/network data |
| Hash-Based | Hash Table, Set | Fast lookup O(1) |

---

## 2. Arrays

Contiguous memory storage with O(1) index access. Python uses `list` as dynamic array.

### 2.1 Python List as Array

```python
# Create array
arr = [10, 20, 30, 40, 50]

# Access by index — O(1)
print(arr[0])    # 10
print(arr[-1])   # 50 (last element)

# Modify — O(1)
arr[2] = 35
print(arr)       # [10, 20, 35, 40, 50]

# Length — O(1)
print(len(arr))  # 5
```

### 2.2 Array Operations

| Operation | Method | Time Complexity |
| --- | --- | --- |
| Access | `arr[i]` | O(1) |
| Search | `x in arr` | O(n) |
| Append | `arr.append(x)` | O(1) amortized |
| Insert | `arr.insert(i, x)` | O(n) |
| Delete | `arr.pop(i)` | O(n) |
| Delete last | `arr.pop()` | O(1) |

```python
arr = [1, 2, 3]

# Append — O(1)
arr.append(4)        # [1, 2, 3, 4]

# Insert at index — O(n)
arr.insert(1, 10)    # [1, 10, 2, 3, 4]

# Remove by value — O(n)
arr.remove(10)       # [1, 2, 3, 4]

# Pop by index — O(n)
arr.pop(1)           # [1, 3, 4]

# Pop last — O(1)
arr.pop()            # [1, 3]
```

### 2.3 Fixed-Size Array with `array` Module

```python
from array import array

# Create typed array (more memory efficient)
# Type codes: 'i' (int), 'f' (float), 'd' (double)
int_arr = array('i', [1, 2, 3, 4, 5])
float_arr = array('f', [1.0, 2.5, 3.7])

print(int_arr[0])       # 1
int_arr.append(6)
print(list(int_arr))    # [1, 2, 3, 4, 5, 6]
```

### 2.4 NumPy Arrays (for numerical computing)

```python
import numpy as np

# Create array
arr = np.array([1, 2, 3, 4, 5])

# 2D array (matrix)
matrix = np.array([[1, 2, 3], [4, 5, 6]])

# Operations
print(arr * 2)           # [2, 4, 6, 8, 10]
print(arr.sum())         # 15
print(matrix.shape)      # (2, 3)
print(matrix[0, 1])      # 2 (row 0, col 1)
```

### 2.5 Common Array Algorithms

```python
# Reverse array — O(n)
arr = [1, 2, 3, 4, 5]
arr.reverse()           # in-place
reversed_arr = arr[::-1]  # new array

# Rotate left by k positions
def rotate_left(arr, k):
    k = k % len(arr)
    return arr[k:] + arr[:k]

print(rotate_left([1,2,3,4,5], 2))  # [3, 4, 5, 1, 2]

# Find max/min — O(n)
arr = [3, 1, 4, 1, 5, 9]
print(max(arr))         # 9
print(min(arr))         # 1
print(arr.index(max(arr)))  # 5 (index of max)

# Two-pointer technique
def two_sum_sorted(arr, target):
    """Find two numbers that sum to target in sorted array."""
    left, right = 0, len(arr) - 1
    while left < right:
        curr_sum = arr[left] + arr[right]
        if curr_sum == target:
            return [left, right]
        elif curr_sum < target:
            left += 1
        else:
            right -= 1
    return []

print(two_sum_sorted([1,2,3,4,6], 6))  # [1, 3]
```

---

## 3. Linked List

Dynamic sequential structure where each node points to the next. No contiguous memory required.

### 3.1 Singly Linked List

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

class LinkedList:
    def __init__(self):
        self.head = None

    def append(self, data):
        """Add node at end — O(n)"""
        new_node = Node(data)
        if not self.head:
            self.head = new_node
            return
        curr = self.head
        while curr.next:
            curr = curr.next
        curr.next = new_node

    def prepend(self, data):
        """Add node at beginning — O(1)"""
        new_node = Node(data)
        new_node.next = self.head
        self.head = new_node

    def delete(self, data):
        """Delete first occurrence — O(n)"""
        if not self.head:
            return
        if self.head.data == data:
            self.head = self.head.next
            return
        curr = self.head
        while curr.next and curr.next.data != data:
            curr = curr.next
        if curr.next:
            curr.next = curr.next.next

    def search(self, data):
        """Search for value — O(n)"""
        curr = self.head
        while curr:
            if curr.data == data:
                return True
            curr = curr.next
        return False

    def display(self):
        """Print all elements"""
        elements = []
        curr = self.head
        while curr:
            elements.append(curr.data)
            curr = curr.next
        print(" -> ".join(map(str, elements)))

# Usage
ll = LinkedList()
ll.append(1)
ll.append(2)
ll.append(3)
ll.prepend(0)
ll.display()      # 0 -> 1 -> 2 -> 3
ll.delete(2)
ll.display()      # 0 -> 1 -> 3
print(ll.search(1))  # True
```

### 3.2 Doubly Linked List

```python
class DNode:
    def __init__(self, data):
        self.data = data
        self.prev = None
        self.next = None

class DoublyLinkedList:
    def __init__(self):
        self.head = None
        self.tail = None

    def append(self, data):
        """Add at end — O(1)"""
        new_node = DNode(data)
        if not self.head:
            self.head = self.tail = new_node
            return
        new_node.prev = self.tail
        self.tail.next = new_node
        self.tail = new_node

    def prepend(self, data):
        """Add at beginning — O(1)"""
        new_node = DNode(data)
        if not self.head:
            self.head = self.tail = new_node
            return
        new_node.next = self.head
        self.head.prev = new_node
        self.head = new_node

    def delete(self, data):
        """Delete node — O(n)"""
        curr = self.head
        while curr:
            if curr.data == data:
                if curr.prev:
                    curr.prev.next = curr.next
                else:
                    self.head = curr.next
                if curr.next:
                    curr.next.prev = curr.prev
                else:
                    self.tail = curr.prev
                return
            curr = curr.next

    def display_forward(self):
        elements = []
        curr = self.head
        while curr:
            elements.append(curr.data)
            curr = curr.next
        print(" <-> ".join(map(str, elements)))

    def display_backward(self):
        elements = []
        curr = self.tail
        while curr:
            elements.append(curr.data)
            curr = curr.prev
        print(" <-> ".join(map(str, elements)))

# Usage
dll = DoublyLinkedList()
dll.append(1)
dll.append(2)
dll.append(3)
dll.display_forward()   # 1 <-> 2 <-> 3
dll.display_backward()  # 3 <-> 2 <-> 1
```

### 3.3 Linked List vs Array

| Operation | Array | Linked List |
| --- | --- | --- |
| Access by index | O(1) | O(n) |
| Insert at beginning | O(n) | O(1) |
| Insert at end | O(1)* | O(n) or O(1)** |
| Delete at beginning | O(n) | O(1) |
| Search | O(n) | O(n) |
| Memory | Contiguous | Scattered + pointers |

*Amortized, **O(1) with tail pointer

---

## 4. Stack

LIFO (Last In, First Out) structure. Like a stack of plates.

### 4.1 Stack Using List

```python
class Stack:
    def __init__(self):
        self.items = []

    def push(self, item):
        """Add to top — O(1)"""
        self.items.append(item)

    def pop(self):
        """Remove from top — O(1)"""
        if self.is_empty():
            raise IndexError("Stack is empty")
        return self.items.pop()

    def peek(self):
        """View top element — O(1)"""
        if self.is_empty():
            raise IndexError("Stack is empty")
        return self.items[-1]

    def is_empty(self):
        return len(self.items) == 0

    def size(self):
        return len(self.items)

# Usage
stack = Stack()
stack.push(1)
stack.push(2)
stack.push(3)
print(stack.peek())   # 3
print(stack.pop())    # 3
print(stack.pop())    # 2
print(stack.size())   # 1
```

### 4.2 Stack Using `collections.deque`

```python
from collections import deque

stack = deque()
stack.append(1)      # push
stack.append(2)
stack.append(3)
print(stack.pop())   # 3
print(stack[-1])     # 2 (peek)
```

### 4.3 Stack Applications

```python
# Balanced parentheses checker
def is_balanced(expr):
    stack = []
    pairs = {')': '(', '}': '{', ']': '['}
    for char in expr:
        if char in '({[':
            stack.append(char)
        elif char in ')}]':
            if not stack or stack.pop() != pairs[char]:
                return False
    return len(stack) == 0

print(is_balanced("({[]})"))   # True
print(is_balanced("({[})"))    # False

# Reverse string using stack
def reverse_string(s):
    stack = list(s)
    return ''.join(stack.pop() for _ in range(len(stack)))

print(reverse_string("hello"))  # olleh

# Evaluate postfix expression
def eval_postfix(expr):
    stack = []
    for token in expr.split():
        if token.isdigit():
            stack.append(int(token))
        else:
            b, a = stack.pop(), stack.pop()
            if token == '+': stack.append(a + b)
            elif token == '-': stack.append(a - b)
            elif token == '*': stack.append(a * b)
            elif token == '/': stack.append(a // b)
    return stack[0]

print(eval_postfix("2 3 + 4 *"))  # 20 ((2+3)*4)
```

---

## 5. Queue

FIFO (First In, First Out) structure. Like a line at a store.

### 5.1 Queue Using `collections.deque`

```python
from collections import deque

class Queue:
    def __init__(self):
        self.items = deque()

    def enqueue(self, item):
        """Add to rear — O(1)"""
        self.items.append(item)

    def dequeue(self):
        """Remove from front — O(1)"""
        if self.is_empty():
            raise IndexError("Queue is empty")
        return self.items.popleft()

    def front(self):
        """View front element — O(1)"""
        if self.is_empty():
            raise IndexError("Queue is empty")
        return self.items[0]

    def is_empty(self):
        return len(self.items) == 0

    def size(self):
        return len(self.items)

# Usage
q = Queue()
q.enqueue(1)
q.enqueue(2)
q.enqueue(3)
print(q.front())      # 1
print(q.dequeue())    # 1
print(q.dequeue())    # 2
```

### 5.2 Priority Queue

Elements dequeued by priority, not insertion order.

```python
import heapq

class PriorityQueue:
    def __init__(self):
        self.heap = []

    def push(self, item, priority):
        """Add with priority — O(log n)"""
        heapq.heappush(self.heap, (priority, item))

    def pop(self):
        """Remove highest priority (lowest number) — O(log n)"""
        if self.is_empty():
            raise IndexError("Queue is empty")
        return heapq.heappop(self.heap)[1]

    def peek(self):
        """View highest priority item — O(1)"""
        return self.heap[0][1]

    def is_empty(self):
        return len(self.heap) == 0

# Usage
pq = PriorityQueue()
pq.push("low priority", 3)
pq.push("high priority", 1)
pq.push("medium priority", 2)
print(pq.pop())   # high priority
print(pq.pop())   # medium priority
```

**Using `queue.PriorityQueue` (thread-safe):**

```python
from queue import PriorityQueue

pq = PriorityQueue()
pq.put((2, "medium"))
pq.put((1, "high"))
pq.put((3, "low"))
print(pq.get()[1])  # high
```

### 5.3 Double-Ended Queue (Deque)

Insert and delete from both ends.

```python
from collections import deque

dq = deque()
dq.append(1)       # add right
dq.appendleft(0)   # add left
dq.append(2)       # [0, 1, 2]

print(dq.pop())        # 2 (remove right)
print(dq.popleft())    # 0 (remove left)

# Rotate
dq = deque([1, 2, 3, 4, 5])
dq.rotate(2)       # [4, 5, 1, 2, 3] (rotate right)
dq.rotate(-2)      # [1, 2, 3, 4, 5] (rotate left)
```

---

## 6. Hash Table (Dictionary)

Key-value storage with O(1) average lookup. Python's `dict` is a hash table.

### 6.1 Dictionary Operations

```python
# Create
d = {"name": "Alice", "age": 25}
d = dict(name="Alice", age=25)

# Access — O(1)
print(d["name"])        # Alice
print(d.get("city", "Unknown"))  # Unknown (default)

# Insert/Update — O(1)
d["city"] = "NYC"
d["age"] = 26

# Delete — O(1)
del d["city"]
removed = d.pop("age", None)  # returns value

# Check key — O(1)
if "name" in d:
    print("Key exists")

# Iterate
for key in d:
    print(key)
for key, val in d.items():
    print(f"{key}: {val}")
```

### 6.2 Custom Hash Table Implementation

```python
class HashTable:
    def __init__(self, size=10):
        self.size = size
        self.table = [[] for _ in range(size)]

    def _hash(self, key):
        """Hash function"""
        return hash(key) % self.size

    def put(self, key, value):
        """Insert or update — O(1) average"""
        idx = self._hash(key)
        for i, (k, v) in enumerate(self.table[idx]):
            if k == key:
                self.table[idx][i] = (key, value)
                return
        self.table[idx].append((key, value))

    def get(self, key):
        """Retrieve value — O(1) average"""
        idx = self._hash(key)
        for k, v in self.table[idx]:
            if k == key:
                return v
        raise KeyError(key)

    def remove(self, key):
        """Delete key — O(1) average"""
        idx = self._hash(key)
        for i, (k, v) in enumerate(self.table[idx]):
            if k == key:
                del self.table[idx][i]
                return
        raise KeyError(key)

# Usage
ht = HashTable()
ht.put("name", "Bob")
ht.put("age", 30)
print(ht.get("name"))  # Bob
ht.remove("age")
```

### 6.3 Common Hash Table Patterns

```python
# Frequency counter
def count_frequency(arr):
    freq = {}
    for item in arr:
        freq[item] = freq.get(item, 0) + 1
    return freq

print(count_frequency([1,2,2,3,3,3]))  # {1:1, 2:2, 3:3}

# Using Counter
from collections import Counter
freq = Counter([1,2,2,3,3,3])
print(freq.most_common(2))  # [(3, 3), (2, 2)]

# Two Sum using hash map
def two_sum(nums, target):
    seen = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []

print(two_sum([2,7,11,15], 9))  # [0, 1]

# Group anagrams
def group_anagrams(strs):
    groups = {}
    for s in strs:
        key = tuple(sorted(s))
        groups.setdefault(key, []).append(s)
    return list(groups.values())

print(group_anagrams(["eat","tea","tan","ate","nat","bat"]))
# [['eat', 'tea', 'ate'], ['tan', 'nat'], ['bat']]
```

---

## 7. Set

Unordered collection of unique elements. O(1) average lookup.

### 7.1 Set Operations

```python
# Create
s = {1, 2, 3}
s = set([1, 2, 2, 3])  # {1, 2, 3}

# Add — O(1)
s.add(4)

# Remove — O(1)
s.remove(2)      # raises KeyError if missing
s.discard(10)    # no error if missing

# Check membership — O(1)
print(3 in s)    # True

# Set operations
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}

print(a | b)     # {1,2,3,4,5,6} — union
print(a & b)     # {3, 4} — intersection
print(a - b)     # {1, 2} — difference
print(a ^ b)     # {1,2,5,6} — symmetric difference
```

### 7.2 Set Applications

```python
# Remove duplicates
arr = [1, 2, 2, 3, 3, 3]
unique = list(set(arr))  # [1, 2, 3]

# Find common elements
def intersection(arr1, arr2):
    return list(set(arr1) & set(arr2))

print(intersection([1,2,3], [2,3,4]))  # [2, 3]

# Check if subset
a = {1, 2}
b = {1, 2, 3, 4}
print(a.issubset(b))     # True
print(b.issuperset(a))   # True

# Find unique characters
def unique_chars(s):
    return len(set(s)) == len(s)

print(unique_chars("abcd"))   # True
print(unique_chars("abca"))   # False
```

---

## 8. Tree

Hierarchical structure with nodes connected by edges.

### 8.1 Binary Tree

```python
class TreeNode:
    def __init__(self, val):
        self.val = val
        self.left = None
        self.right = None

class BinaryTree:
    def __init__(self):
        self.root = None

    def insert_level_order(self, values):
        """Build tree from list (level order)"""
        if not values:
            return
        self.root = TreeNode(values[0])
        queue = [self.root]
        i = 1
        while queue and i < len(values):
            node = queue.pop(0)
            if i < len(values) and values[i] is not None:
                node.left = TreeNode(values[i])
                queue.append(node.left)
            i += 1
            if i < len(values) and values[i] is not None:
                node.right = TreeNode(values[i])
                queue.append(node.right)
            i += 1

# Build tree:      1
#                /   \
#               2     3
#              / \
#             4   5
tree = BinaryTree()
tree.insert_level_order([1, 2, 3, 4, 5])
```

### 8.2 Tree Traversals

```python
class BinaryTree:
    # ... (previous code)

    def inorder(self, node, result=None):
        """Left -> Root -> Right"""
        if result is None:
            result = []
        if node:
            self.inorder(node.left, result)
            result.append(node.val)
            self.inorder(node.right, result)
        return result

    def preorder(self, node, result=None):
        """Root -> Left -> Right"""
        if result is None:
            result = []
        if node:
            result.append(node.val)
            self.preorder(node.left, result)
            self.preorder(node.right, result)
        return result

    def postorder(self, node, result=None):
        """Left -> Right -> Root"""
        if result is None:
            result = []
        if node:
            self.postorder(node.left, result)
            self.postorder(node.right, result)
            result.append(node.val)
        return result

    def level_order(self):
        """BFS traversal"""
        if not self.root:
            return []
        result, queue = [], [self.root]
        while queue:
            node = queue.pop(0)
            result.append(node.val)
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        return result

# Usage
tree = BinaryTree()
tree.insert_level_order([1, 2, 3, 4, 5])
print(tree.inorder(tree.root))     # [4, 2, 5, 1, 3]
print(tree.preorder(tree.root))    # [1, 2, 4, 5, 3]
print(tree.postorder(tree.root))   # [4, 5, 2, 3, 1]
print(tree.level_order())          # [1, 2, 3, 4, 5]
```

### 8.3 Binary Search Tree (BST)

Left subtree < root < right subtree. O(log n) average operations.

```python
class BST:
    def __init__(self):
        self.root = None

    def insert(self, val):
        """Insert value — O(log n) average"""
        if not self.root:
            self.root = TreeNode(val)
            return
        self._insert_recursive(self.root, val)

    def _insert_recursive(self, node, val):
        if val < node.val:
            if node.left:
                self._insert_recursive(node.left, val)
            else:
                node.left = TreeNode(val)
        else:
            if node.right:
                self._insert_recursive(node.right, val)
            else:
                node.right = TreeNode(val)

    def search(self, val):
        """Search for value — O(log n) average"""
        return self._search_recursive(self.root, val)

    def _search_recursive(self, node, val):
        if not node or node.val == val:
            return node
        if val < node.val:
            return self._search_recursive(node.left, val)
        return self._search_recursive(node.right, val)

    def find_min(self):
        """Find minimum — O(log n)"""
        node = self.root
        while node.left:
            node = node.left
        return node.val

    def find_max(self):
        """Find maximum — O(log n)"""
        node = self.root
        while node.right:
            node = node.right
        return node.val

    def inorder(self):
        """Returns sorted elements"""
        result = []
        self._inorder(self.root, result)
        return result

    def _inorder(self, node, result):
        if node:
            self._inorder(node.left, result)
            result.append(node.val)
            self._inorder(node.right, result)

# Usage
bst = BST()
for val in [5, 3, 7, 1, 4, 6, 8]:
    bst.insert(val)

print(bst.inorder())       # [1, 3, 4, 5, 6, 7, 8]
print(bst.search(4).val)   # 4
print(bst.find_min())      # 1
print(bst.find_max())      # 8
```

### 8.4 Tree Properties

```python
def tree_height(node):
    """Height of tree — O(n)"""
    if not node:
        return 0
    return 1 + max(tree_height(node.left), tree_height(node.right))

def count_nodes(node):
    """Count total nodes — O(n)"""
    if not node:
        return 0
    return 1 + count_nodes(node.left) + count_nodes(node.right)

def is_balanced(node):
    """Check if height-balanced — O(n)"""
    def check(node):
        if not node:
            return 0
        left = check(node.left)
        right = check(node.right)
        if left == -1 or right == -1 or abs(left - right) > 1:
            return -1
        return 1 + max(left, right)
    return check(node) != -1
```

---

## 9. Heap

Complete binary tree where parent is greater (max-heap) or smaller (min-heap) than children.

### 9.1 Min-Heap Using `heapq`

```python
import heapq

# Create min-heap
heap = []
heapq.heappush(heap, 3)
heapq.heappush(heap, 1)
heapq.heappush(heap, 4)
heapq.heappush(heap, 1)
heapq.heappush(heap, 5)

print(heap[0])           # 1 (min element)
print(heapq.heappop(heap))  # 1
print(heapq.heappop(heap))  # 1

# Convert list to heap — O(n)
arr = [3, 1, 4, 1, 5, 9]
heapq.heapify(arr)
print(arr)               # [1, 1, 4, 3, 5, 9]

# Get n smallest/largest — O(n log k)
nums = [3, 1, 4, 1, 5, 9, 2, 6]
print(heapq.nsmallest(3, nums))  # [1, 1, 2]
print(heapq.nlargest(3, nums))   # [9, 6, 5]
```

### 9.2 Max-Heap (Negate Values)

```python
import heapq

# Max-heap by negating values
max_heap = []
for val in [3, 1, 4, 1, 5]:
    heapq.heappush(max_heap, -val)

print(-max_heap[0])         # 5 (max element)
print(-heapq.heappop(max_heap))  # 5
```

### 9.3 Heap Applications

```python
import heapq

# Kth largest element
def kth_largest(nums, k):
    heap = nums[:k]
    heapq.heapify(heap)
    for num in nums[k:]:
        if num > heap[0]:
            heapq.heapreplace(heap, num)
    return heap[0]

print(kth_largest([3,2,1,5,6,4], 2))  # 5

# Merge k sorted lists
def merge_k_lists(lists):
    heap = []
    for i, lst in enumerate(lists):
        if lst:
            heapq.heappush(heap, (lst[0], i, 0))

    result = []
    while heap:
        val, list_idx, elem_idx = heapq.heappop(heap)
        result.append(val)
        if elem_idx + 1 < len(lists[list_idx]):
            next_val = lists[list_idx][elem_idx + 1]
            heapq.heappush(heap, (next_val, list_idx, elem_idx + 1))
    return result

lists = [[1,4,5], [1,3,4], [2,6]]
print(merge_k_lists(lists))  # [1, 1, 2, 3, 4, 4, 5, 6]

# Heap sort — O(n log n)
def heap_sort(arr):
    heapq.heapify(arr)
    return [heapq.heappop(arr) for _ in range(len(arr))]

print(heap_sort([3, 1, 4, 1, 5, 9]))  # [1, 1, 3, 4, 5, 9]
```

---

## 10. Graph

Collection of vertices (nodes) connected by edges.

### 10.1 Graph Representation

```python
# Adjacency List (most common)
graph = {
    'A': ['B', 'C'],
    'B': ['A', 'D', 'E'],
    'C': ['A', 'F'],
    'D': ['B'],
    'E': ['B', 'F'],
    'F': ['C', 'E']
}

# Using defaultdict
from collections import defaultdict

graph = defaultdict(list)
edges = [('A','B'), ('A','C'), ('B','D'), ('B','E'), ('C','F'), ('E','F')]
for u, v in edges:
    graph[u].append(v)
    graph[v].append(u)  # undirected

# Adjacency Matrix
# 0 = no edge, 1 = edge exists
#     A  B  C  D
# A [[0, 1, 1, 0],
# B  [1, 0, 0, 1],
# C  [1, 0, 0, 0],
# D  [0, 1, 0, 0]]
```

### 10.2 Graph Class

```python
from collections import defaultdict, deque

class Graph:
    def __init__(self, directed=False):
        self.graph = defaultdict(list)
        self.directed = directed

    def add_edge(self, u, v, weight=1):
        self.graph[u].append((v, weight))
        if not self.directed:
            self.graph[v].append((u, weight))

    def bfs(self, start):
        """Breadth-First Search — O(V + E)"""
        visited = set([start])
        queue = deque([start])
        result = []

        while queue:
            node = queue.popleft()
            result.append(node)
            for neighbor, _ in self.graph[node]:
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append(neighbor)
        return result

    def dfs(self, start):
        """Depth-First Search — O(V + E)"""
        visited = set()
        result = []

        def _dfs(node):
            visited.add(node)
            result.append(node)
            for neighbor, _ in self.graph[node]:
                if neighbor not in visited:
                    _dfs(neighbor)

        _dfs(start)
        return result

    def dfs_iterative(self, start):
        """DFS using stack"""
        visited = set()
        stack = [start]
        result = []

        while stack:
            node = stack.pop()
            if node not in visited:
                visited.add(node)
                result.append(node)
                for neighbor, _ in self.graph[node]:
                    if neighbor not in visited:
                        stack.append(neighbor)
        return result

# Usage
g = Graph()
g.add_edge('A', 'B')
g.add_edge('A', 'C')
g.add_edge('B', 'D')
g.add_edge('B', 'E')
g.add_edge('C', 'F')
g.add_edge('E', 'F')

print(g.bfs('A'))  # ['A', 'B', 'C', 'D', 'E', 'F']
print(g.dfs('A'))  # ['A', 'B', 'D', 'E', 'F', 'C']
```

### 10.3 Shortest Path Algorithms

```python
import heapq
from collections import deque

def dijkstra(graph, start):
    """Shortest path from start to all nodes — O((V+E) log V)"""
    distances = {node: float('inf') for node in graph}
    distances[start] = 0
    heap = [(0, start)]

    while heap:
        curr_dist, curr_node = heapq.heappop(heap)
        if curr_dist > distances[curr_node]:
            continue
        for neighbor, weight in graph[curr_node]:
            distance = curr_dist + weight
            if distance < distances[neighbor]:
                distances[neighbor] = distance
                heapq.heappush(heap, (distance, neighbor))
    return distances

# BFS for unweighted graph (shortest path)
def bfs_shortest_path(graph, start, end):
    """Find shortest path in unweighted graph"""
    if start == end:
        return [start]

    visited = {start}
    queue = deque([(start, [start])])

    while queue:
        node, path = queue.popleft()
        for neighbor in graph[node]:
            if neighbor == end:
                return path + [neighbor]
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append((neighbor, path + [neighbor]))
    return []

# Usage
graph = {
    'A': [('B', 1), ('C', 4)],
    'B': [('A', 1), ('C', 2), ('D', 5)],
    'C': [('A', 4), ('B', 2), ('D', 1)],
    'D': [('B', 5), ('C', 1)]
}
print(dijkstra(graph, 'A'))  # {'A': 0, 'B': 1, 'C': 3, 'D': 4}
```

### 10.4 Cycle Detection

```python
def has_cycle_undirected(graph):
    """Detect cycle in undirected graph using DFS"""
    visited = set()

    def dfs(node, parent):
        visited.add(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                if dfs(neighbor, node):
                    return True
            elif neighbor != parent:
                return True
        return False

    for node in graph:
        if node not in visited:
            if dfs(node, None):
                return True
    return False

def has_cycle_directed(graph):
    """Detect cycle in directed graph"""
    WHITE, GRAY, BLACK = 0, 1, 2
    color = {node: WHITE for node in graph}

    def dfs(node):
        color[node] = GRAY
        for neighbor in graph[node]:
            if color[neighbor] == GRAY:
                return True
            if color[neighbor] == WHITE and dfs(neighbor):
                return True
        color[node] = BLACK
        return False

    for node in graph:
        if color[node] == WHITE:
            if dfs(node):
                return True
    return False
```

### 10.5 Topological Sort

```python
from collections import deque

def topological_sort(graph, num_nodes):
    """Kahn's algorithm — O(V + E)"""
    in_degree = {i: 0 for i in range(num_nodes)}
    for node in graph:
        for neighbor in graph[node]:
            in_degree[neighbor] += 1

    queue = deque([n for n in in_degree if in_degree[n] == 0])
    result = []

    while queue:
        node = queue.popleft()
        result.append(node)
        for neighbor in graph.get(node, []):
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)

    return result if len(result) == num_nodes else []  # empty if cycle

# Usage (DAG represented as adjacency list)
graph = {0: [1, 2], 1: [3], 2: [3], 3: []}
print(topological_sort(graph, 4))  # [0, 1, 2, 3] or [0, 2, 1, 3]
```

---

## 11. Trie (Prefix Tree)

Tree for efficient string prefix operations.

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):
        """Insert word — O(m) where m is word length"""
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True

    def search(self, word):
        """Check if word exists — O(m)"""
        node = self._find_node(word)
        return node is not None and node.is_end

    def starts_with(self, prefix):
        """Check if any word starts with prefix — O(m)"""
        return self._find_node(prefix) is not None

    def _find_node(self, prefix):
        node = self.root
        for char in prefix:
            if char not in node.children:
                return None
            node = node.children[char]
        return node

    def get_words_with_prefix(self, prefix):
        """Get all words with given prefix"""
        node = self._find_node(prefix)
        if not node:
            return []
        words = []
        self._collect_words(node, prefix, words)
        return words

    def _collect_words(self, node, prefix, words):
        if node.is_end:
            words.append(prefix)
        for char, child in node.children.items():
            self._collect_words(child, prefix + char, words)

# Usage
trie = Trie()
words = ["apple", "app", "application", "banana", "ball"]
for word in words:
    trie.insert(word)

print(trie.search("app"))           # True
print(trie.search("ap"))            # False
print(trie.starts_with("app"))      # True
print(trie.get_words_with_prefix("app"))  # ['app', 'apple', 'application']
```

---

## 12. Summary

| Data Structure | Access | Search | Insert | Delete | Use Case |
| --- | --- | --- | --- | --- | --- |
| Array | O(1) | O(n) | O(n) | O(n) | Index-based access |
| Linked List | O(n) | O(n) | O(1)* | O(1)* | Frequent insert/delete |
| Stack | O(n) | O(n) | O(1) | O(1) | LIFO, undo/redo |
| Queue | O(n) | O(n) | O(1) | O(1) | FIFO, BFS |
| Hash Table | — | O(1) | O(1) | O(1) | Fast lookup |
| Set | — | O(1) | O(1) | O(1) | Unique elements |
| BST | O(log n) | O(log n) | O(log n) | O(log n) | Sorted data |
| Heap | O(1)** | O(n) | O(log n) | O(log n) | Priority queue |
| Graph | — | O(V+E) | O(1) | O(E) | Networks, paths |
| Trie | — | O(m) | O(m) | O(m) | String prefixes |

*At known position, **Min/max only

### When to Use What

| Problem Type | Best Structure |
| --- | --- |
| Fast lookup by key | Hash Table (`dict`) |
| Unique elements | Set |
| LIFO operations | Stack |
| FIFO operations | Queue |
| Priority-based | Heap |
| Hierarchical data | Tree |
| Network/path finding | Graph |
| Autocomplete/prefix | Trie |
| Sorted data with fast insert | BST |
