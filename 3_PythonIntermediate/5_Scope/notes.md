# 🔍 What is Scope?
Scope refers to the region of the code where a variable is defined and can be accessed.

Think of it like this:

- Where can I see or use this variable?

# 🧱 Types of Scope in Python — LEGB Rule
Python uses the LEGB rule to decide the order in which namespaces are checked when you access a variable.

| Level | Scope Name    | Description                                       |
| ----- | ------------- | ------------------------------------------------- |
| L     | **Local**     | Inside the current function                       |
| E     | **Enclosing** | Inside outer functions (nested functions)         |
| G     | **Global**    | Top-level of a script or module                   |
| B     | **Built-in**  | Python's built-in names like `len`, `print`, etc. |

# 1. Local Scope
Variables defined inside a function:

```
def greet():
    name = "Alice"
    print(name)  # Local scope

greet()
# print(name)  # ❌ Error: name is not defined
```

# 2. Enclosing Scope (Nonlocal)
Used when you have nested functions:
```
def outer():
    x = "outer value"

    def inner():
        print(x)  # Enclosing scope (found in outer)

    inner()

outer()
```
You can even modify it using nonlocal:

```
def outer():
    msg = "Hello"
    def inner():
        nonlocal msg
        msg = "Hi"
    inner()
    print(msg)  # Hi
```    
# 3. Global Scope
Defined outside all functions, accessible throughout the file:

```
x = 100  # Global variable

def show():
    print(x)  # Accesses global x

show()
```
To modify a global variable inside a function, use the global keyword:
```
count = 0

def increment():
    global count
    count += 1

increment()
print(count)  # 1
```
# 4. Built-in Scope
Predefined in Python — available everywhere:

```
print(len("hello"))  # Built-in len function
```
You can check all built-in names using:

```
import builtins
print(dir(builtins))
```
# 🔄 Summary Table
| Scope     | Defined Where?                    | Accessed Where?           |
| --------- | --------------------------------- | ------------------------- |
| Local     | Inside function                   | Only inside that function |
| Enclosing | Outer function of nested function | Inner function            |
| Global    | At module level                   | Anywhere in module        |
| Built-in  | Python itself                     | Anywhere                  |

