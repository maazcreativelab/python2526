# What is a Module?
A module is simply a file containing Python code (.py) with functions, classes, and variables.

Helps in organizing code into smaller, reusable parts.

```
# my_module.py
def greet(name):
    print(f"Hello, {name}!")
```
# Types of Modules
- Built-in Modules – Already included with Python (e.g., math, random)

- User-defined Modules – Created by the programmer (e.g., my_module.py)

- Third-party Modules – Created by other developers and installed via pip (e.g., pandas, numpy, flask)


# Using a Module — import
You can import a module to use its functionality in another Python file.
```
# main.py
import my_module

my_module.greet("Ali")  # Output: Hello, Ali!
```
#  Types of Import
1. Import the whole module
```
import math
print(math.sqrt(16))  # Output: 4.0
```
2. Import with alias
```
import math as m
print(m.pi)  # Output: 3.141592653589793
```
3. Import specific items
```
from math import sqrt, pi
print(sqrt(25))  # Output: 5.0
print(pi)        # Output: 3.141592653589793
```
4. Import all (not recommended)
```
from math import *
print(sqrt(9))  # Output: 3.0
```

# Built-in Modules
Python includes many standard modules like:

- math: Mathematical operations

- random: Generate random numbers

- datetime: Work with dates and times

- os: Interact with the operating system

- sys: Access system-specific parameter

# Creating Your Own Module
Just save your code in a .py file and import it when needed.
```
# calculator.py
def add(a, b):
    return a + b
```
```
# main.py
import calculator
print(calculator.add(5, 3))  # Output: 8
```

# Third-Party Modules
Not included by default.

Must be installed using pip (Python package manager).
- Installing via pip:
bash
Copy
Edit

```
pip install pandas
```
- Using a third-party module:
```
import pandas as pd

data = pd.DataFrame({
    'Name': ['Ali', 'Sara'],
    'Age': [25, 22]
})
print(data)
```
# Popular Third-Party Modules:

| Module       | Usage Area          |
| ------------ | ------------------- |
| `numpy`      | Numerical computing |
| `pandas`     | Data analysis       |
| `matplotlib` | Plotting graphs     |
| `flask`      | Web development     |
| `requests`   | Web APIs & HTTP     |

