# What is Code Reusability?
Code reusability means writing code once and using it multiple times, rather than repeating it. This improves efficiency, reduces errors, and makes code easier to manage.

# Why Use Functions?
- Avoid code repetition

- Improve modularity and readability

- Make code easier to debug and maintain

- Allow code reuse across different parts of the program or other programs

# Defining a Function in Python

```
def greet(name):
    print("Hello", name)
```    
- def is the keyword to define a function

- greet is the function name

- name is a parameter

- print("Hello", name) is the block of code that gets reused

# Calling a Function
```
greet("Ali")
greet("Sara")
```
# Output
- Hello Ali
- Hello Sara

# Built-in vs User-defined Functions
- Built-in: Already available in Python (e.g., len(), sum(), print())
- User-defined: Functions you create (e.g., def greet(name): ...)

# *args (Non-Keyword Arguments)
- Allows multiple positional arguments
- Returns a tuple of all arguments
```
def add_numbers(*args):
    total = 0
    for num in args:
        total += num
    print("Total:", total)

add_numbers(2, 4, 6)
```
- You can use any name instead of args, but * is required (e.g., *numbers)
# **kwargs (Keyword Arguments)
- Accepts multiple keyword arguments
- Returns a dictionary
```
def print_info(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")

print_info(name="Ali", age=22, city="Lahore")
```
- You can use any name instead of kwargs, but ** is required (e.g., **data)

# Lambda Functions (Anonymous Functions)
- Short, one-line functions using lambda
```
square = lambda x: x * x
print(square(5))  # Output: 25
```