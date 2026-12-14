# Enumerables, Searching & Stacks/Queues

> ← Back to [Ruby cheat sheet](../ruby.md)

## TL;DR

- `Enumerable` methods to transform, filter and aggregate; plus searching and boolean checks.
- Array utilities: sets, cleaning, slicing.
- Stacks (LIFO) and queues (FIFO), including a multithreading example: `Thread.new` starts a thread immediately, `.join` / `.map(&:value)` waits for all.

**Contents**

- [Enumerables (Transform, Filter, & Aggregate)](#enumerables-transform-filter--aggregate)
- [Searching & Boolean Checks](#searching--boolean-checks)
- [Advanced Array Utilities (Sets, Cleaning, Slicing)](#advanced-array-utilities-sets-cleaning-slicing)
- [Stacks (LIFO) & Queues (FIFO) Mechanics](#stacks-lifo--queues-fifo-mechanics)
- [🔑 Key Takeaways from this Example](#-key-takeaways-from-this-example)

---

## Enumerables (Transform, Filter, & Aggregate)

```rb
arr = [1, 2, 3, 4, 5]

# Select / Filter (Keep elements that evaluate to true)
arr.select { |n| n.even? }          # => [2, 4]

# Reject (Remove elements that evaluate to true)
arr.reject { |n| n.even? }          # => [1, 3, 5]

# Map / Collect (Transform each element)
arr.map { |n| n * 2 }               # => [2, 4, 6, 8, 10]
arr.map.with_index { |n, i| n * i } # Map while keeping track of the index

# Flat Map (Maps and then flattens the result by 1 level)
[[1, 2], [3, 4]].flat_map { |e| e } # => [1, 2, 3, 4]

# Reduce / Inject (Aggregate values down to a single result)
arr.reduce(0) { |sum, n| sum + n }  # => 15 (Starts at 0, adds each n)
arr.reduce(:+)                      # => 15 (Shorthand for the above)
arr.reduce(:*)                      # => 120 (Factorial/Product)
```

## Searching & Boolean Checks

Ruby

```rb
arr = [1, 2, 3, 4, 5]

# Boolean Checks
arr.any? { |n| n > 3 }      # => true (Returns true if ANY element matches)
arr.all? { |n| n > 0 }      # => true (Returns true if ALL elements match)
arr.none? { |n| n < 0 }     # => true (Returns true if NO elements match)

# Finding Elements
arr.find { |n| n.even? }    # => 2 (Returns the FIRST element that matches)
arr.find_index(3)           # => 2 (Returns the INDEX of the first match)
arr.find_index { |n| n > 3} # => 3 (Can also take a block)

# Min/Max Utilities
arr.minmax                  # => [1, 5] (Returns an array of [min, max])
```

```rb
# ==============================================================================
# 11. ENUMERABLES (Transform, Filter, & Aggregate)
# ==============================================================================
data = [1, 2, 3, 4, 5, 6]

# --- Transformation ---
data.map { |n| n * 2 }                  #=> [2, 4, 6, 8, 10, 12] (Same as #collect)
data.flat_map { |n| [n, -n] }           #=> [1, -1, 2, -2, 3, -3, ...] (Maps then flattens 1 level)

# filter_map is the Staff-standard replacement for `.map.compact` (Fast, 1 pass)
data.filter_map { |n| n * 2 if n > 3 }  #=> [8, 10, 12] 

# --- Filtering ---
data.select { |n| n.even? }             #=> [2, 4, 6] (Same as #filter)
data.reject { |n| n.even? }             #=> [1, 3, 5] (Opposite of select)
data.partition { |n| n.even? }          #=> [[2, 4, 6], [1, 3, 5]] (Returns [true_array, false_array])

# --- Aggregation & Grouping ---
data.reduce(0) { |sum, n| sum + n }     #=> 21 (Same as #inject. Best for immutable primitives)
data.sum                                #=> 21 (C-optimized, exponentially faster than reduce for numbers)

# each_with_object is the Staff-standard for mutable accumulators (Hashes/Arrays)
data.each_with_object({}) do |n, hash|
  hash[n] = n.to_s
end                                     #=> {1=>"1", 2=>"2", 3=>"3", ...}

words = %w[ruby is awesome ruby rocks]
words.group_by { |w| w.length }         #=> {4=>["ruby", "ruby"], 2=>["is"], 7=>["awesome"], 5=>["rocks"]}
words.tally                             #=> {"ruby"=>2, "is"=>1, "awesome"=>1, "rocks"=>1} (Frequency counter)
words.zip(data)                         #=> [["ruby", 1], ["is", 2], ["awesome", 3], ["ruby", 4], ["rocks", 5]]

# ==============================================================================
# 12. SEARCHING & BOOLEAN CHECKS
# ==============================================================================
users = [
  { id: 1, role: 'admin', active: true },
  { id: 2, role: 'user',  active: false },
  { id: 3, role: 'user',  active: true }
]

# --- Searching ---
users.find { |u| u[:role] == 'user' }   #=> {id: 2, ...} (Returns FIRST match. Same as #detect)
users.index { |u| u[:id] == 3 }         #=> 2 (Returns the integer index of the first match)

# max_by / min_by (Uses O(N) scan. Passing an integer uses an O(N log K) Min-Heap)
users.max_by { |u| u[:id] }             #=> {id: 3, ...} 
users.max_by(2) { |u| u[:id] }          #=> [{id: 3, ...}, {id: 2, ...}] (Uses Min-Heap under the hood)

# Binary Search (Requires SORTED array. O(log N) instead of O(N))
sorted_ids = [10, 20, 30, 40, 50]
sorted_ids.bsearch { |id| id >= 30 }    #=> 30 (Finds minimum value satisfying the condition)

# --- Boolean Checks (All short-circuit immediately upon proving/disproving condition) ---
users.any? { |u| u[:role] == 'admin' }  #=> true  (Stops iterating at index 0)
users.all? { |u| u[:active] }           #=> false (Stops iterating at index 1)
users.none? { |u| u[:id] > 10 }         #=> true  (Scans whole array since no match breaks it)
users.one? { |u| u[:role] == 'admin' }  #=> true  (Scans whole array to ensure EXACTLY 1 match exists)

# --- Include / Key Checks ---
[1, 2, 3].include?(2)                   #=> true (Array check, O(N). Set is O(1))
users.first.key?(:role)                 #=> true (Hash key check, O(1). Same as #has_key?)
users.first.value?('admin')             #=> true (Hash value check, O(N). Same as #has_value?)
```

## Advanced Array Utilities (Sets, Cleaning, Slicing)

```rb
# Set-like operations on Arrays
a = [1, 2, 3]
b = [3, 4, 5]

a & b  # Intersection => [3] (Elements in BOTH)
a | b  # Union => [1, 2, 3, 4, 5] (Unique elements from BOTH)
a - b  # Difference => [1, 2] (Elements in 'a' but NOT in 'b')

# Cleaning Arrays
[1, nil, 2, nil].compact    # => [1, 2] (Removes nil values)
[1, 1, 2, 2, 3].uniq        # => [1, 2, 3] (Removes duplicates)
[[1, 2], [3, [4]]].flatten  # => [1, 2, 3, 4] (Flattens all nested arrays)

# Slicing / Chunking
[1, 2, 3, 4].each_slice(2).to_a # => [[1, 2], [3, 4]] (Great for pairing up data)
```

## Stacks (LIFO) & Queues (FIFO) Mechanics

```rb
# Stack Operations (Last In, First Out)
stack = []
stack.push(1)      # Adds to end (or use stack << 1)
stack.push(2)
last = stack.pop   # Removes and returns last element => 2

# Queue Operations (First In, First Out)
queue = []
queue.push(1)      # Adds to end
queue.push(2)
first = queue.shift # Removes and returns first element => 1

# Deque Operations (Double-ended Queue)
deque = [2, 3]
deque.unshift(1)   # Adds element to the FRONT => [1, 2, 3]
deque.shift        # Removes from the FRONT => 1
deque.push(4)      # Adds to the BACK => [2, 3, 4]
deque.pop          # Removes from the BACK => 4
```

MultiThreading

```rb
# List of tasks to simulate concurrent work (e.g., API endpoints)
endpoints = ["/users", "/posts", "/comments"]

puts "Main thread: Starting background requests..."

# Spawn a new thread for each endpoint
threads = endpoints.map do |endpoint|
  Thread.new do
    puts "  [Thread #{Thread.current.object_id}] Fetching #{endpoint}..."

    sleep(2) # Simulate network I/O delay (releases the GVL here!)

    puts "  [Thread #{Thread.current.object_id}] Finished #{endpoint}!"
    "Data for #{endpoint}" # Return value from the thread
  end
end

# Wait for all threads to finish using .join (or .map(&:value))
results = threads.map(&:value)

puts "Main thread: All requests complete!"
puts "Results received: #{results.inspect}"
```

## 🔑 Key Takeaways from this Example

1. **`Thread.new`**: Spawns a new concurrent execution thread. It starts running immediately.
2. **`sleep(2)` & I/O**: While a thread hits `sleep` (or makes a real database/HTTP request), it releases the GVL, allowing other threads to run. If you run 3 threads with a 2-second sleep, **the whole script finishes in \~2 seconds**, rather than 6 seconds sequentially.
3. **`threads.map(&:value)`**: This acts as a synchronization barrier. It calls `.join` under the hood on every thread, pausing the main script until all background threads have finished and safely collecting their return values.
