# OOP Internals

> ← Back to [Python cheat sheet](../python.md)

## TL;DR

- **MRO** uses C3 linearization: children before parents, declaration order respected, hierarchy consistent. Inspect with `Class.__mro__`.
- `__new__` creates the instance (use it for Singleton); `__init__` initializes it.
- **Metaclasses** customize class creation (how ORMs like SQLAlchemy/Django build models).
- **Dataclasses** auto-generate `__init__`, `__repr__`, `__eq__`.
- **Protocols** = structural typing (duck typing checked by type checkers), no inheritance needed.

**Contents**

- [MRO (Method Resolution Order)](#mro-method-resolution-order)
- [Metaclasses & `__new__` vs `__init__`](#metaclasses--__new__-vs-__init__)
- [Dataclasses & Protocols (Modern Python OOP)](#dataclasses--protocols-modern-python-oop)

---

## MRO (Method Resolution Order)

**1. What is MRO?**

Method Resolution Order (MRO) is the set of rules that Python uses to determine the order in which to search for a method or attribute in a hierarchy of classes. It becomes absolutely critical when you use Multiple Inheritance (when a class inherits from more than one parent class). If multiple parent classes have a method with the exact same name, MRO dictates which one Python will execute.

**2. The Algorithm: C3 Linearization**

Since Python 2.3, Python uses an algorithm called C3 Linearization to determine the MRO. You don't need to know the math behind it for an interview, but you should know its three core rules:

- **Children precede their parents:** A subclass is always checked before its superclass.
- **Order of declaration matters:** If a class inherits from multiple parents, they are checked in the exact order they are listed in the class definition (e.g., in `class D(B, C)`, Python checks `B` before `C`).
- **Monotonicity:** The hierarchy is respected globally. A parent class is only checked after all of its subclasses have been checked.

**3. The Classic Interview Question: "The Diamond Problem"**

Interviewers love to ask about the "Diamond Problem." This happens when Class B and Class C both inherit from Class A, and Class D inherits from both B and C. If Class D calls a method that exists in all of them, which one runs?

```py
class A:
    def process(self):
        print("Processing from A")

class B(A):
    def process(self):
        print("Processing from B")

class C(A):
    def process(self):
        print("Processing from C")

# D inherits from B first, then C
class D(B, C):
    pass

# Execution
obj = D()
obj.process()
# Output: Processing from B
```

Why? Because D inherited from B first (`class D(B, C)`). If it were written as `class D(C, B)`, it would have printed "Processing from C".

**4. How to Check MRO in Code**

You should never have to guess the MRO. Python provides a built-in way to see the exact search order for any class using the `.mro()` method or the `.__mro__` attribute.

```py
print(D.mro())
# Output: [<class '__main__.D'>, <class '__main__.B'>, <class '__main__.C'>, <class '__main__.A'>, <class 'object'>]
```

(Notice that `object` is at the very end. In Python 3, every class implicitly inherits from the base `object` class).

**Summary for the Interview:**

If an interviewer asks, "How does Python handle multiple inheritance conflicts?" You should answer: "Python handles it using the Method Resolution Order (MRO), which is calculated using the C3 Linearization algorithm. It ensures a consistent search order by checking subclasses before base classes, and by respecting the left-to-right order in which parent classes are declared. You can always view this exact path by calling the `.mro()` method on a class."

## Metaclasses & `__new__` vs `__init__`

Interviewers ask this to see if you understand how libraries like SQLAlchemy or Django ORM are built under the hood.

- `__init__` initializes an instance after it's created.
- `__new__` is the actual constructor that creates the instance.
- Metaclasses are the "classes of classes." They intercept the creation of a class itself.

```py
# ------------------------------------------
# 1. __new__ (Singleton Pattern)
# ------------------------------------------
class DatabaseConnection:
    _instance = None

    def __new__(cls, *args, **kwargs):
        # Intercepting creation to ensure only ONE instance ever exists
        if cls._instance is None:
            print("Creating new DB connection...")
            cls._instance = super().__new__(cls)
        return cls._instance

    def __init__(self):
        # This will run every time you call DatabaseConnection(),
        # even though the same instance is returned.
        self.connected = True

# ------------------------------------------
# 2. METACLASSES (Enforcing Class Standards)
# ------------------------------------------
class EnterpriseStandardMeta(type):
    # Intercepts the creation of the CLASS (not the instance)
    def __new__(mcs, name, bases, namespace):
        # Enforce that every class using this metaclass has a docstring
        if '__doc__' not in namespace or not namespace['__doc__']:
            raise TypeError(f"Class '{name}' must have a docstring.")

        return super().__new__(mcs, name, bases, namespace)

class ValidAPI(metaclass=EnterpriseStandardMeta):
    """This class will compile successfully."""
    pass

# class InvalidAPI(metaclass=EnterpriseStandardMeta):
#     pass  # Raises TypeError: Class 'InvalidAPI' must have a docstring.
```

## Dataclasses & Protocols (Modern Python OOP)

Senior Python developers are expected to know how to build clean, maintainable classes. Interviewers will look for your understanding of immutability, memory optimization, and modern typing paradigms like Protocols (Structural Subtyping).

### Dataclasses

Dataclasses automatically generate boilerplate methods like `__init__`, `__repr__`, and `__eq__`. In enterprise applications, you often use `frozen=True` to make the object immutable (thread-safe and hashable) and `slots=True` to optimize memory usage.

```py
from dataclasses import dataclass, field
from typing import List

# slots=True (Python 3.10+) drastically reduces memory usage
# frozen=True makes the instance immutable and hashable
@dataclass(frozen=True, slots=True)
class SystemUser:
    username: str
    role: str

    # INTERVIEW GOTCHA: Mutable Defaults
    # BAD: permissions: list = [] (This shares the same list across ALL instances!)
    # GOOD: Use default_factory to create a new list for each instance.
    permissions: List[str] = field(default_factory=list)

    # Exclude sensitive fields from being printed in logs via __repr__
    password_hash: str = field(repr=False, default="")

# ------------------------------------------
# Post Init Validation
# ------------------------------------------
@dataclass
class DatabaseConfig:
    host: str
    port: int
    connection_string: str = field(init=False) # Not passed in during initialization

    def __post_init__(self):
        # Runs immediately after the generated __init__.
        # Great for dependent fields or strict validation.
        if self.port not in range(1024, 65535):
            raise ValueError("Port must be in valid range.")

        self.connection_string = f"postgres://{self.host}:{self.port}"
```

### Protocols (Structural Subtyping / "Duck Typing")

Standard Object-Oriented Programming uses *Nominal Subtyping* (strict inheritance where a class must explicitly inherit from a Base Class). Modern Python prefers *Structural Subtyping* using Protocols.

If an object implements the required methods defined in a Protocol, it is considered a valid type—even if it doesn't explicitly inherit from it. This heavily decouples your code.

```py
from typing import Protocol

# 1. Define the Protocol (The Interface)
class MessageSender(Protocol):
    def send(self, target: str, body: str) -> bool:
        ... # Ellipsis indicates no implementation is required here

# 2. The implementations DO NOT inherit from MessageSender
class EmailService:
    def send(self, target: str, body: str) -> bool:
        print(f"Sending email to {target}")
        return True

class SMSService:
    def send(self, target: str, body: str) -> bool:
        print(f"Sending SMS to {target}")
        return True

# 3. Type hinting works perfectly because both classes structurally match the Protocol
def broadcast_alert(sender: MessageSender):
    sender.send("admin@company.com", "System down!")

# Execution:
# broadcast_alert(EmailService()) # Valid!
# broadcast_alert(SMSService())   # Valid!
```
