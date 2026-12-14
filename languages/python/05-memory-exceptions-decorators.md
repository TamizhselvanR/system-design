# Memory, Exceptions, Decorators & Context Managers

> ← Back to [Python cheat sheet](../python.md)

## TL;DR

- Memory: **reference counting** frees objects at 0 refs; a **generational GC** cleans cycles. Leaks come from lingering references; `weakref` helps.
- Never use bare `except:`; chain exceptions with `raise NewError(...) from e` to keep the stack trace.
- A **decorator** wraps a function to add behavior; always use `@functools.wraps` to preserve metadata.
- **Context managers** guarantee cleanup: class-based (`__enter__`/`__exit__`) or generator-based (`@contextmanager` with `yield`).

**Contents**

- [Memory Management & Garbage Collection](#memory-management--garbage-collection)
- [Advanced Exception Handling & Chaining](#advanced-exception-handling--chaining)
- [Decorators](#decorators)
- [Context Managers](#context-managers)
- [Common Interview Questions](#common-interview-questions)

---

## Memory Management & Garbage Collection

You will be asked: "How does Python manage memory, and how do memory leaks happen in Python?"

Answer: Python uses Reference Counting (when a variable's reference count drops to 0, it is deleted) and a Generational Garbage Collector (to clean up circular references).

```py
import sys
import weakref

# ------------------------------------------
# 1. REFERENCE COUNTING
# ------------------------------------------
my_var = [1, 2, 3]
# Count is 2 (one for my_var, one for passing it into getrefcount)
print(sys.getrefcount(my_var))

# ------------------------------------------
# 2. CIRCULAR REFERENCES (The Memory Leak)
# ------------------------------------------
class Node:
    def __init__(self, value):
        self.value = value
        self.next = None

node1 = Node(1)
node2 = Node(2)

# node1 points to node2, and node2 points to node1.
# If they go out of scope, their reference counts never reach 0.
# The Garbage Collector (gc module) has to periodically sweep these up.
node1.next = node2
node2.next = node1

# ------------------------------------------
# 3. WEAK REFERENCES (The Fix)
# ------------------------------------------
# Using `weakref` allows you to reference an object WITHOUT increasing its reference count,
# preventing circular memory leaks (commonly used in caching).
class Cache:
    def __init__(self):
        self._data = weakref.WeakValueDictionary()
```

## Advanced Exception Handling & Chaining

Seniors do not use bare `except:` blocks. You must know how to chain exceptions to preserve stack traces.

```py
# ------------------------------------------
# 1. EXCEPTION CHAINING (`raise from`)
# ------------------------------------------
class DatabaseConnectionError(Exception):
    pass

def fetch_user(user_id: int):
    try:
        # Simulate a low-level DB failure
        raise ConnectionResetError("TCP connection dropped")

    except ConnectionResetError as e:
        # BAD: raise DatabaseConnectionError("DB Failed")
        # (This erases the original ConnectionResetError stack trace)

        # GOOD: Use `from` to chain them. The logs will show BOTH errors,
        # explaining exactly what triggered the high-level failure.
        raise DatabaseConnectionError(f"Failed to fetch user {user_id}") from e

# ------------------------------------------
# 2. THE FINALLY TRAP
# ------------------------------------------
def transaction_test():
    try:
        return "Success"
    finally:
        # INTERVIEW TRAP: A return inside a `finally` block OVERWRITES
        # the return or raised exception inside the `try` block.
        # Never put `return` in `finally`.
        return "Finally Block Executed"

# print(transaction_test())  # Outputs: "Finally Block Executed"
```

## Decorators

A decorator is a function that takes another function and extends its behavior without explicitly modifying it. In a senior interview, you must demonstrate the use of `functools.wraps`. Without it, the wrapped function loses its original name (`__name__`) and docstring (`__doc__`), which completely breaks debugging and auto-generated documentation (like FastAPI's Swagger UI).

```py
import time
from functools import wraps

# The Decorator
def measure_execution_time(func):
    @wraps(func)# CRITICAL: Preserves original function metadata
    def wrapper(*args, **kwargs):
        start_time = time.perf_counter()

        # Execute the actual function
        result = func(*args, **kwargs)

        end_time = time.perf_counter()
        print(f"[{func.__name__}] executed in {end_time - start_time:.4f} seconds")
        return result
    return wrapper

# Applying the decorator
@measure_execution_time
def analyze_first_30_minutes_volatility(ticker: str):
    """Calculates price action volatility during market open."""
    time.sleep(0.5) # Simulate processing time
    return {"ticker": ticker, "volatility": 1.2}

# Execution
# print(analyze_first_30_minutes_volatility("TMPV"))
# Output:
# [analyze_first_30_minutes_volatility] executed in 0.5005 seconds
# {'ticker': 'TMPV', 'volatility': 1.2}
```

## Context Managers

Context managers guarantee that resources are cleaned up properly, even if exceptions occur within the code block. They are heavily used for database connections, file I/O, and acquiring thread locks. You can build them in two ways: using a Class (`__enter__` and `__exit__`) or using a Generator (`@contextmanager`).

### Class-Based Context Managers

Requires implementing `__enter__` (setup) and `__exit__` (teardown). The `__exit__` method runs no matter what happens inside the `with` block.

```py
class TradingSession:
    def __init__(self, broker_url: str):
        self.broker_url = broker_url
        self.connection = None

    def __enter__(self):
        print(f"Connecting to {self.broker_url}...")
        self.connection = "Connected"
        return self # The object assigned to 'as' in the 'with' statement

    def __exit__(self, exc_type, exc_value, traceback):
        print("Closing broker connection safely.")
        self.connection = None
        # Returning False allows exceptions to bubble up. Returning True swallows them.
        return False

# Execution
# with TradingSession("wss://api.broker.com") as session:
#     print(f"Status: {session.connection}")
#     raise ValueError("Connection dropped!")
# Even with the error, __exit__ executes and closes the connection.
```

### Generator-Based Context Managers

A much cleaner way to write simple context managers without a full class. The `yield` statement splits the setup (before) and teardown (after).

```py
from contextlib import contextmanager

@contextmanager
def position_lock(ticker: str):
    print(f"Acquiring lock for {ticker} position calculation...")
    try:
        # Pass control back to the 'with' block
        yield {"status": "locked", "ticker": ticker}
    finally:
        # This acts as the __exit__ method and always runs
        print(f"Releasing lock for {ticker}.")

# Execution
# with position_lock("IDFCFIRSTB") as lock_state:
#     # Perform averaging down math safely without race conditions
#     current_qty, current_avg = 100, 85.0
#     new_qty, new_price = 50, 80.0
#     new_avg = ((current_qty * current_avg) + (new_qty * new_price)) / (current_qty + new_qty)
#     print(f"New average for {lock_state['ticker']}: {new_avg}")
```

## Common Interview Questions

- **Q: Why is `functools.wraps` important when writing a decorator?** *(Answer is in the text).*
- **Q: Can a decorator take arguments? How would you implement that?**
  - **A:** Yes. To pass arguments to a decorator, you need three nested functions instead of two. The outermost function takes the decorator arguments, the middle function takes the function being decorated, and the innermost function is the wrapper that executes the logic.
- **Q: What are the two built-in methods required to make a class function as a context manager?** *(Answer is in the text).*
- **Q: In a class-based context manager's `__exit__` method, what happens if you return `True`?**
  - **A:** Returning `True` tells Python that the exception has been successfully handled inside the `__exit__` method, and it should suppress the exception from bubbling up to the rest of the application. If you return `False` (or `None`), the exception will be raised normally after teardown.
- **Q: How does the `@contextmanager` decorator handle exceptions that occur inside the `with` block?**
  - **A:** When using `@contextmanager` with a generator, any exception raised inside the `with` block will be injected exactly at the `yield` statement. Because of this, you must wrap the `yield` statement in a `try...finally` block to ensure your teardown code actually runs.

## Related

- [JavaScript closures](../javascript/04-closures.md)
- [FastAPI `yield` dependencies (context-manager style)](../fastapi/03-dependency-injection.md)
