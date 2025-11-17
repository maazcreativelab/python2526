
# OOP in Python — Step-by-Step Guide (with Code & Explanations)

> A beginner-friendly, practical walkthrough of Object-Oriented Programming concepts in Python, with runnable examples.

---

## 0) What is OOP? When to use it
**Object-Oriented Programming (OOP)** organizes code around *objects* (data) and *methods* (behavior).
Use OOP when:
- You model real-world entities (Student, BankAccount, Order)
- You need reusable, extensible components (plugins, frameworks)
- You want to manage complexity via encapsulation and abstraction

---

## 1) Define a Class and Create Objects

```python
class Person:
    def __init__(self, name, age):
        self.name = name          # instance attribute
        self.age = age

    def greet(self):
        return f"Hi, I'm {self.name} and I'm {self.age} years old."

# Usage
p = Person("Aisha", 21)
print(p.greet())           # Hi, I'm Aisha and I'm 21 years old.
print(p.name, p.age)       # Aisha 21
```
**Key ideas:** `class`, `__init__` (constructor), `self` (the current object), instance attributes & methods.

---

## 2) Instance vs Class Attributes; Class & Static Methods

```python
class BankAccount:
    interest_rate = 0.10   # class attribute (shared by all objects)

    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance     # instance attribute

    def deposit(self, amount):     # instance method (uses self)
        self.balance += amount

    @classmethod
    def set_rate(cls, new_rate):   # class method (uses cls)
        cls.interest_rate = new_rate

    @staticmethod
    def is_valid_amount(x):        # static method (no self/cls)
        return x >= 0

# Usage
a = BankAccount("Ali", 1000)
a.deposit(500)
print(a.balance)                   # 1500

BankAccount.set_rate(0.12)
print(a.interest_rate)             # 0.12
print(BankAccount.is_valid_amount(10))  # True
```
**When to use:**
- **Instance method**: needs the object (self).
- **Class method**: modifies/reads class-level state (cls).
- **Static method**: utility function related to the class.

---

## 3) Encapsulation & Properties (`@property`)

```python
class Temperature:
    def __init__(self, celsius):
        self._celsius = celsius     # underscore: "internal" by convention

    @property
    def celsius(self):              # getter
        return self._celsius

    @celsius.setter
    def celsius(self, value):       # setter with validation
        if value < -273.15:
            raise ValueError("Below absolute zero!")
        self._celsius = value

    @property
    def fahrenheit(self):
        return (self._celsius * 9/5) + 32

t = Temperature(25)
print(t.celsius, t.fahrenheit)      # 25 77.0
t.celsius = 0
print(t.fahrenheit)                 # 32.0
```
**Why:** Hide internal details and validate inputs while keeping a clean attribute-like API.

---

## 4) Inheritance & `super()`; Method Overriding

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return "..."

class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)   # call parent constructor
        self.breed = breed

    def speak(self):             # override
        return "Woof!"

dog = Dog("Buddy", "Labrador")
print(dog.name, dog.breed)       # Buddy Labrador
print(dog.speak())               # Woof!
```
**Why:** Reuse and specialize behavior from a base class.

---

## 5) Polymorphism & Duck Typing

```python
class Circle:
    def __init__(self, r): self.r = r
    def area(self): return 3.14159 * self.r * self.r

class Rectangle:
    def __init__(self, w, h): self.w, self.h = w, h
    def area(self): return self.w * self.h

def total_area(shapes):
    return sum(s.area() for s in shapes)  # works for any object with .area()

print(total_area([Circle(2), Rectangle(3, 4)]))  # 12.56636 + 12 = 24.56636
```
**Duck typing:** “If it quacks like a duck…” — rely on methods/attributes rather than explicit types.

---

## 6) Abstract Base Classes (Interfaces) — `abc`

```python
from abc import ABC, abstractmethod

class Notifier(ABC):
    @abstractmethod
    def send(self, message): ...

class EmailNotifier(Notifier):
    def send(self, message):
        print(f"Email: {message}")

# notifier = Notifier()  # ❌ TypeError (abstract)
EmailNotifier().send("Hello")  # ✅ Email: Hello
```
**Why:** Define a contract that subclasses must implement.

---

## 7) Composition (Has-a) vs Inheritance (Is-a)

```python
class Engine:
    def start(self): return "Engine started"

class Car:                  # Car has-an Engine (composition)
    def __init__(self): self.engine = Engine()
    def drive(self): return self.engine.start() + " → Car moving"

print(Car().drive())        # Engine started → Car moving
```
Prefer composition when you **use** another object rather than **being** it.

---

## 8) Data Classes — Less Boilerplate

```python
from dataclasses import dataclass, field

@dataclass
class User:
    username: str
    active: bool = True
    tags: list[str] = field(default_factory=list)

u = User("sara")
print(u)             # User(username='sara', active=True, tags=[])
u.tags.append("admin")
print(u.username, u.active, u.tags)
```
Options: `@dataclass(frozen=True)` for immutability, `slots=True` for memory optimizations (3.10+).

---

## 9) Special (Dunder) Methods — Make Classes Feel Native

```python
class Vector:
    def __init__(self, *coords):
        self.coords = tuple(coords)

    def __repr__(self):
        return f"Vector{self.coords}"   # unambiguous debug string

    def __len__(self):
        return len(self.coords)

    def __iter__(self):
        return iter(self.coords)

    def __add__(self, other):
        return Vector(*(a + b for a, b in zip(self.coords, other.coords)))

    def __eq__(self, other):
        return self.coords == other.coords

v1 = Vector(1, 2, 3)
v2 = Vector(4, 5, 6)
print(v1, len(v1))          # Vector(1, 2, 3) 3
print(list(v1))             # [1, 2, 3]
print(v1 + v2)              # Vector(5, 7, 9)
print(v1 == Vector(1, 2, 3))  # True
```
Other useful dunders: `__str__`, `__lt__/__le__/__gt__/__ge__`, `__getitem__/__setitem__`, `__call__`, `__enter__/__exit__`.

---

## 10) Context Managers — `with` Protocol

```python
import time

class Timer:
    def __enter__(self):
        self.start = time.perf_counter()
        return self
    def __exit__(self, exc_type, exc, tb):
        self.end = time.perf_counter()
        self.elapsed = self.end - self.start
        print(f"Took {self.elapsed:.4f}s")

with Timer():
    sum(x*x for x in range(100_000))
```
**Why:** Manage resources (files, locks, timers) safely and cleanly.

---

## 11) Type Hints, Docstrings & Best Practices

```python
class Repository:
    """Simple in-memory repository for strings."""
    def __init__(self) -> None:
        self._items: list[str] = []

    def add(self, item: str) -> None:
        self._items.append(item)

    def get_all(self) -> list[str]:
        return self._items.copy()
```
- Use **type hints** for readability & tooling.
- Use **docstrings** to document intent.
- Keep attributes **private** (by convention `_name`) unless they’re part of the public API.

---

## 12) Small OOP Exercise Ideas
1. **Library System**: `Book`, `Member`, `Library` with borrow/return.
2. **E-Commerce Cart**: `Item`, `Cart`, `Checkout` with totals & discounts.
3. **Geometry**: `Shape` (ABC), `Circle`, `Rectangle` with `area()`/`perimeter()`.
4. **Logger**: Context manager that writes to a file on enter/exit.
5. **Task Manager**: `Task`, `Project`, `Board` with composition and filters.

---

## 13) Quick Checklist
- [ ] Class with `__init__` and a method
- [ ] Class & instance attributes
- [ ] `@property` with validation
- [ ] Inheritance + overriding + `super()`
- [ ] Polymorphism (duck typing) or ABC
- [ ] Data class for simple models
- [ ] One dunder method (`__repr__` or `__add__`)
- [ ] Type hints & docstrings

---

### Appendix: Private by Name-Mangling
```python
class Secret:
    def __init__(self):
        self.__token = "xyz"     # name-mangled to _Secret__token

s = Secret()
# print(s.__token)    # ❌ AttributeError
print(s._Secret__token)  # ⚠️ Works but breaks encapsulation convention
```
Python relies on **convention** for privacy (`_name`, `__name`), not hard enforcement.

---

Happy building! 🧱
