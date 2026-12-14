# Ruby Data Structures

> ← Back to [Ruby cheat sheet](../ruby.md)

## TL;DR

- Interview-style Ruby recipes for loops/iteration, arrays and matrices, strings, numbers, hashes and counters, sets.
- Also covers queues and enumerators, trees / linked lists / graphs, and heaps (priority queues).
- Use it as a syntax reference when solving algorithm problems in Ruby.

**Contents**

- [Loops & Iteration](#loops--iteration)
- [Arrays & Matrices](#arrays--matrices)
- [Strings](#strings)
- [Numbers & Math](#numbers--math)
- [Hashes & Counters](#hashes--counters)
- [Sets](#sets)
- [Queues & Enumerators](#queues--enumerators)
- [Trees, Linked Lists & Graphs](#trees-linked-lists--graphs)
- [Heaps (Priority Queues)](#heaps-priority-queues)

---

## Loops & Iteration

```rb
array = [1, 2, 3]

# Array iteration
intervals.each_with_index do |interval, i|
  # ...
end

# Range iteration
(0...array.length).each do |i|  # EXCLUDES last index (0 to length-1)
  # ...
end

(0..array.length - 1).each do |i| # INCLUDES last index
  # ...
end

# Reverse iteration
(digits.length - 1).downto(0) do |i|
  # ...
end

# Times iteration
array.length.times do |i|
  # ...
end

n1.times do |i|
  print i
end
```

## Arrays & Matrices

```rb
# Initialization
result = Array.new(n, 1)            # Creates [1, 1, 1, 1...] (n times)
copy_array = Array.new(current_sub) # Creates a copy of an array

# Slicing
res = [1, 2, 3, 4, 5]
res[1..]   # => [2, 3, 4, 5] (Index 1 to the end)
res[1..2]  # => [2, 3]       (Index 1 to 2, inclusive)
res[1...2] # => [2]          (Index 1 to 2, exclusive)

# Common Methods
[1, 5].max                        # => 5
res.length                        # (or res.count) Length of array
res.reverse                       # Returns reversed array
res.join('-')                     # Joins elements into a string
res.sort()                        # Sorts the array ascending
prices.empty?                     # Checks if array is empty
array.include?(2)                 # Checks if 2 is in the array

# Zipping and Sorting (Great for multiple attributes)
cars = position.zip(speed).sort_by { |pos, _| -pos } # Sorts descending by position

# Matrix Iteration
board.each_with_index do |row_array, r|
  row_array.each_with_index do |val, c|
    # Sudoku block index trick (0-8)
    block_idx = (r / 3) * 3 + (c / 3)
  end
end
```

## Strings

```rb
s = "hehe"

# Iteration
s.each_char.with_index do |char, i|
  # ...
end

# Manipulation
s.split('').sort.join('') # Sorts characters alphabetically
s[i].downcase             # Converts to lowercase
s[i].upcase               # Converts to uppercase
s.to_i                    # Converts string to integer
```

## Numbers & Math

```rb
min_start = Float::INFINITY       # Useful for finding minimums

# Division and Floats
3.to_f / 2                        # => 1.5
3.fdiv(2)                         # => 1.5 (Cleaner way to do float division)

# Divmod (Returns [quotient, modulus])
row, col = mid.divmod(cols)

# Mathematical iterations
hours_needed = piles.sum { |p| p.fdiv(mid).ceil }
```

## Hashes & Counters

```rb
# Tally (Quick frequency map)
nums = [1, 2, 3, 4, 1]
nums.tally                        # => {1=>2, 2=>1, 3=>1, 4=>1}

# Manual Counter with Default Value
counter = Hash.new(0)             # Sets default value to 0
[1, 2, 2, 3].each { |num| counter[num] += 1 }

# Hash Methods
counter.keys                      # Returns array of keys
counter.values                    # Returns array of values
counter.key?(1)                   # Checks if 1 is a key in the hash
counter.value?(2)                 # Checks if 2 is a value in the hash

# Hash Sorting and Symbols
res = { "tam": 1, "sel": 2 }      # Evaluates to {:tam=>1, :sel=>2}
res.sort_by { |key, val| val }    # => [[:tam, 1], [:sel, 2]] (Returns array of arrays)
```

## Sets

```rb
require 'set'

sets = Set.new
sets.add(1)
sets.include?(1)                  # Checks if 1 is in the set

visit = Set.new
visit.add([r, c])                 # Useful for 2D matrix visited paths

# Convert array to set
num_set = nums.to_set
```

## Queues & Enumerators

```rb
queue = [1, 2, 3]
node = queue.shift                # Removes and returns the first element (FIFO)

vals = data.split(',').to_enum    # Converts array to enumerator (useful for tree serialization)
```

## Trees, Linked Lists & Graphs

```rb
# Linked List Node
class ListNode
  attr_accessor :val, :next
  def initialize(val = 0, _next = nil)
    @val = val
    @next = _next
  end
end

# Tree Node (Using Struct for concise definition)
TreeNode = Struct.new(:left, :right)

# Usage:
node = TreeNode.new(nil, nil)
node.left
node.right
```

## Heaps (Priority Queues)

```rb
require 'algorithms'              # Necessary for Containers

# Initialize MinHeap
min_heap = Containers::MinHeap.new(count.keys)

# Methods
min_heap.push(list_node.val, list_node) # push(priority, value)
min_heap.push(val)
min_heap.pop()                          # Removes and returns smallest element
min_heap.next                           # Returns smallest element without removing
min_heap.empty?                         # Checks if heap is empty
```
