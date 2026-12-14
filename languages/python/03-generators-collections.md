# Generators, Iterators & Collections

> ← Back to [Python cheat sheet](../python.md)

## TL;DR

- **Generators** (`yield`) produce one item at a time, so a 10M-item pipeline uses almost no RAM; chain them like a conveyor belt.
- A list comprehension builds everything in memory; a generator expression `( ... )` is lazy.
- **Iterators** implement `__iter__` / `__next__` and raise `StopIteration` when done; use a class when you need custom state (e.g. paginated fetching).
- `collections`: `defaultdict` (auto-init keys), `Counter` (frequencies, `most_common`), `deque` (O(1) at both ends).

**Contents**

- [Generators vs. Iterators](#generators-vs-iterators)
  - [Generators](#generators)
  - [Iterators](#iterators)
- [Advanced Iteration & Memory Efficiency (Collections)](#advanced-iteration--memory-efficiency-collections)

---

## Generators vs. Iterators

### Generators

**1. The List Way (Causes Memory Bloat)**

In this example, Python computes all 10 million squares and tries to stuff them all into your RAM simultaneously before the function even finishes. If the number is large enough, your computer will freeze or crash.

```py
def get_squares_list(limit):
    # Allocates RAM for the entire dataset at once
    result = []
    for i in range(limit):
        result.append(i * i)
    return result

# Memory bloat happens immediately on this line.
# Your RAM spikes as it holds 10 million integers at the exact same time.
all_squares = get_squares_list(10_000_000)
```

**2. The Generator Way (Prevents Memory Bloat)**

In this example, the `yield` keyword turns the function into a generator. It does not compute all 10 million squares upfront. Instead, it computes them strictly one at a time, only when asked.

```py
def get_squares_generator(limit):
    # Computes and yields ONE item at a time, then pauses
    for i in range(limit):
        yield i * i

# NO memory bloat here.
# This line executes instantly and takes up almost zero RAM.
# The generator is just waiting with its instructions.
squares_gen = get_squares_generator(10_000_000)

# RAM stays low during processing because it only holds one integer at a time.
for square in squares_gen:
    # Process the square (e.g., save to DB, send to API)
    # Once the loop moves to the next number, the previous one is discarded from memory.
    pass
    
  next(squares_gen)
  
  def squares_gen:
	  #something
	  val = yield 40
  print(val) # returns 10
  
  squares_gen.send(10) # returns 40
```

**Real-world scenario: Data Pipelines (ETL - Extract, Transform, Load)**

Imagine you need to process a massive, 50GB server log file. Your goal is to:

1. Read the file.
2. Filter out only the "ERROR" logs.
3. Extract the IP address from those error logs.
4. Send that IP address to a firewall API to block it.

If you write all of this in a single for loop without generators, your code becomes a tangled, untestable mess. Generators allow you to break this into a clean, highly efficient "pipeline."

**1. The "Monolith" Way (Without Generators)**

If you don't use generators to separate your logic, you are forced to cram every single step—reading, filtering, parsing, and making API calls—into one giant loop.

```py
import requests

def process_and_block_ips(file_path):
    with open(file_path, "r") as file:
        for line in file:                                 # 1. EXTRACT
            if "ERROR" in line:                           # 2. FILTER
                # Assuming log format: "ERROR: [192.168.1.1] Connection failed"
                parts = line.split("[")
                if len(parts) > 1:
                    ip_address = parts[1].split("]")[0]   # 3. TRANSFORM (Parse IP)

                    # 4. LOAD (Network Call)
                    requests.post("https://firewall.local/block", json={"ip": ip_address})
                    print(f"Blocked: {ip_address}")

# Execution
process_and_block_ips("50GB_server_logs.txt")
```

Why this is bad in the real world:

- **Zero Reusability:** What if tomorrow you just want to count the errors instead of blocking the IPs? You can't. The IP-blocking logic is permanently glued to the file-reading logic.
- **Hard to Test:** You cannot test the IP extraction logic without actually creating a dummy file and running the whole function.

**2. The Pipeline Way (With Generators)**

By using `yield`, we can separate each step into its own isolated generator. They act like a conveyor belt in a factory, handing a single piece of data to the next station.

```py
import requests

# Station 1: Extract (Only cares about reading the file)
def read_logs(file_path):
    with open(file_path, "r") as file:
        for line in file:
            yield line

# Station 2: Filter (Only cares about finding errors)
def filter_errors(log_stream):
    for line in log_stream:
        if "ERROR" in line:
            yield line

# Station 3: Transform (Only cares about extracting the IP)
def extract_ips(error_stream):
    for line in error_stream:
        parts = line.split("[")
        if len(parts) > 1:
            yield parts[1].split("]")[0]

# --- THE EXECUTION (Connecting the pipeline together) ---

# We plug the output of one generator into the input of the next.
logs = read_logs("50GB_server_logs.txt")
errors = filter_errors(logs)
malicious_ips = extract_ips(errors)

# The data is pulled through the pipeline ONE line at a time.
# NO memory bloat, and highly modular.
for ip in malicious_ips:
    requests.post("https://firewall.local/block", json={"ip": ip})
    print(f"Blocked: {ip}")
```

Why this is a Software Engineering Superpower:

- **Lazy Evaluation is Maintained:** Even though there are three different functions, Python still only reads one line from the 50GB file at a time, passes it down the chain, blocks the IP, and then discards it from RAM.
- **Plug and Play:** Let's say your manager asks you to pull logs from an AWS S3 bucket instead of a local file. You don't have to touch the filtering or parsing logic. You just write a new `read_logs_from_s3()` generator and plug it into the pipeline.
- **Testability:** You can easily write a unit test for `extract_ips()` by just passing it a tiny, fake list of strings. You don't need to mock a file system or an API.

### Iterators

While generators (using `yield`) are great for simple data pipelines, creating a custom class-based Iterator (using `__iter__` and `__next__`) shines when you need Lazy Evaluation PLUS complex state management.

A perfect real-world example is fetching data from a Paginated API (like fetching thousands of users from a database or a service like GitHub). APIs usually return data in "pages" (e.g., 100 users per request) to prevent overwhelming the server. Here is a comparison between handling this with regular code vs. a custom Iterator class.

**1. The Regular Way (Causes Latency and Memory Bloat)**

In "regular" code, developers often try to fetch all the pages at once, compile them into a massive list, and return it.

```py
import requests

def fetch_all_users():
    all_users = []
    page = 1

    while True:
        # Fetching a page of 100 users
        response = requests.get(f"https://api.example.com/users?page={page}")
        data = response.json()

        if not data:  # Break loop if no more users
            break

        all_users.extend(data)
        page += 1

    # Returns a massive list containing thousands of users
    return all_users

# Execution:
# The program FREEZES here for 10 seconds while it downloads every single page.
# It then spikes your RAM by holding all 10,000 users in memory.
users = fetch_all_users()
for user in users:
    print(f"Processing {user['name']}")
```

Why this is bad:

- **High Latency:** Your for loop cannot start processing the first user until the last user is downloaded.
- **Memory Bloat:** You are holding every single user object in memory simultaneously.

**2. The Custom Iterator Way (Lazy & Stateful)**

By building a custom Iterator, we encapsulate the complex logic of "page tracking" inside a class. It only fetches a new page from the API when it runs out of items, and it feeds items to your loop one at a time.

```py
import requests

class PaginatedUserIterator:
    def __init__(self):
        self.page = 1
        self.current_page_data = []

    def __iter__(self):
        return self

    def __next__(self):
        # If we ran out of users in the current buffer, fetch the next page
        if not self.current_page_data:
            response = requests.get(f"https://api.example.com/users?page={self.page}")
            self.current_page_data = response.json()

            # If the API returns nothing, we are completely done
            if not self.current_page_data:
                raise StopIteration # doesnt raise error, just stops for loop

            self.page += 1 # Update state for the next time we need to fetch

        # Pop the first user off the current page's list and return it
        return self.current_page_data.pop(0)

# Execution: NO freezing. NO memory bloat.
user_iterator = PaginatedUserIterator()

# The loop starts INSTANTLY.
# It processes the first 100 users, then the Iterator automatically
# pauses to fetch page 2, processes them, fetches page 3, etc.
for user in user_iterator:
    print(f"Processing {user['name']}")
    
# since we use forloop the StopIteration doesnt raise error.

#But when used using next it crashes
# Option 1: Catch the StopIteration exception manually
try:
    user = next(user_iterator)
except StopIteration:
    print("No more users available!")

# Option 2: Provide a default fallback value (returns None instead of crashing)
user = next(user_iterator, None)
```

Why use an Iterator Class here instead of a Generator?

You could write the paginated API logic using a generator (`yield`), but a custom Iterator class is often preferred for this specific scenario because:

- **Object-Oriented Design (OOP):** You can add extra methods to the class, like `user_iterator.get_current_page_number()` or `user_iterator.retry_connection()`.
- **State Encapsulation:** The variables `self.page` and `self.current_page_data` are safely stored inside the object, making it easy to track complex states (like API tokens, rate-limit timers, or retry counters) without creating messy nested functions.

## Advanced Iteration & Memory Efficiency (Collections)

For a mid-to-senior Python role, interviewers care heavily about how you manage memory and write "Pythonic" code. They will test your knowledge of Generators vs. Iterators and the collections module.

```py
from collections import defaultdict, Counter, deque
import sys

# ------------------------------------------
# 1. COMPREHENSIONS (List, Dict, Set)
# ------------------------------------------
# Data context: Processing stock prices
prices = [("SBIN", 850.5), ("MARUTI", 12500.0), ("IDFCFIRSTB", 80.2), ("SBIN", 855.0)]

# Dict Comprehension: Transforming data cleanly
# Bad: Looping and initializing dictionaries manually
# Good:
ticker_lengths = {ticker: len(ticker) for ticker, price in prices}

# Set Comprehension: Getting unique elements (Fast O(1) lookups)
unique_tickers = {ticker for ticker, price in prices}

# ------------------------------------------
# 2. GENERATORS (Memory Optimization - Crucial Interview Topic)
# ------------------------------------------
# Interviewers will ask: "How do you process a 50GB file on a machine with 8GB RAM?"
# Answer: Generators. They yield one item at a time instead of loading everything into memory.

# List Comprehension (Loads everything into RAM - BAD for huge datasets)
# squares_list = [x * x for x in range(10_000_000)] # Consumes ~80MB

# Generator Expression (Uses parentheses instead of brackets - GOOD)
# Calculates values on the fly, consuming almost zero memory.
squares_gen = (x * x for x in range(10_000_000))
# sys.getsizeof(squares_gen) -> ~100 bytes!

# Using `yield` to create custom generator functions
def stream_market_data(tickers):
    for ticker in tickers:
        # Simulate network/DB call
        result = f"Data for {ticker}"

        # Pauses execution, returns the value, and resumes here on the next iteration
        yield result

# Usage:
data_stream = stream_market_data(["SBIN", "MARUTI", "IDFCFIRSTB"])
print(next(data_stream)) # => "Data for SBIN"
print(next(data_stream)) # => "Data for MARUTI"

# ------------------------------------------
# 3. THE `collections` MODULE
# ------------------------------------------
# Senior devs avoid standard dicts/lists for complex counting or queueing.

# defaultdict: Automatically initializes missing keys (No more KeyErrors!)
grouped_data = defaultdict(list)
for ticker, price in prices:
    grouped_data[ticker].append(price)
# grouped_data["SBIN"] => [850.5, 855.0]
# grouped_data["RELIANCE"] => [] (Doesn't throw an error, returns empty list)

# Counter: The absolute fastest way to count frequencies
trade_executions = ["BUY", "SELL", "BUY", "BUY", "HOLD"]
execution_counts = Counter(trade_executions)
# execution_counts => Counter({'BUY': 3, 'SELL': 1, 'HOLD': 1})
# execution_counts.most_common(1) => [('BUY', 3)]

# deque (Double-Ended Queue): O(1) appends and pops from BOTH ends.
# (Standard lists are O(N) when popping from the front because elements must shift).
recent_trades = deque(maxlen=3) # Automatically enforces a size limit
recent_trades.append("Trade 1")
recent_trades.append("Trade 2")
recent_trades.append("Trade 3")
recent_trades.append("Trade 4") # "Trade 1" is automatically pushed out
```

## Related

- [Memory management & context managers](05-memory-exceptions-decorators.md)
