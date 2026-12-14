# Data Structures & Mutability

> ← Back to [Python cheat sheet](../python.md)

## TL;DR

- Quick reference for built-ins: lists, dicts, sets, tuples, heaps (`heapq`, e.g. get n largest / keep a min-heap of size n).
- **Mutable** (`list`, `dict`, `set`): changed in place, same memory address.
- **Immutable** (`int`, `float`, `str`, `tuple`, `frozenset`): any change creates a new object.

---

## Data Structures & Built-ins Quick Reference

**Sets:**

```py
my_set = set([1, 2, 3])
my_set.add(4)
```

**Strings:**

```py
s = 'hehe'
s.lower()
s.isalnum()
s.capitalize()
s.count()
s.endswith()
s.find()
s.insert()
s.isalpha()
s.isdigit()
s.islower()
s.title()
```

**Heap:**

```py
import heapq

# Get n largest
heapq.nlargest(n, arr)

# Maintain a min-heap of size n
min_heap = []
for num in arr:
    heapq.heappush(min_heap, num)
    if len(min_heap) > n:
        heapq.heappop(min_heap)
```

**Dynamic Programming (DP):**

```py
dp = [[0] * (n + 1) for _ in range(m + 1)]
```

**Common Imports:**

```py
from collections import deque
from collections import defaultdict
from collections import Counter
from functools import cache
import heapq
import bisect
```

## Data Types: Mutable vs. Immutable Objects

- **Mutable Objects:** Content can be changed after creation (e.g., `list`, `dict`, `set`). In-place modifications alter the object directly without changing its memory address.
- **Immutable Objects:** Content cannot be changed once created (e.g., `int`, `float`, `string`, `tuple`, `frozenset`). Any operation that alters the value creates a brand new object in memory.
