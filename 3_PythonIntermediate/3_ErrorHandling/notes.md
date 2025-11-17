# Error Handling in Python
What is an Error?
- Error: A problem in the code that stops execution.

Two main types:

- Syntax Errors – Mistakes in code structure (missing :, unclosed ())

- Runtime Errors – Errors that occur while the program is running (e.g., dividing by zero, accessing missing files)

# Common Runtime Errors
| Error Type          | Example                    |
| ------------------- | -------------------------- |
| `ZeroDivisionError` | `10 / 0`                   |
| `ValueError`        | `int("abc")`               |
| `TypeError`         | `"a" + 1`                  |
| `IndexError`        | `my_list[10]`              |
| `KeyError`          | `my_dict["missing_key"]`   |
| `FileNotFoundError` | `open("missing_file.txt")` |

# Try-Except Block
Used to handle errors gracefully without crashing the program.
```
try:
    a = int(input("Enter a number: "))
    result = 10 / a
    print(result)
except ZeroDivisionError:
    print("You can't divide by zero!")
except ValueError:
    print("Invalid input, please enter a number.")
```
# Using else and finally
else: Runs only if no exception occurs

finally: Always runs (used for cleanup)
```
try:
    f = open("data.txt")
    content = f.read()
except FileNotFoundError:
    print("File not found.")
else:
    print(content)
finally:
    print("Execution complete.")
```

#  Raising Custom Errors
You can raise your own exceptions using raise:
```
age = -5
if age < 0:
    raise ValueError("Age cannot be negative")
```

# Summary
- Use try–except to handle unexpected runtime errors.

- Add else for success logic and finally for guaranteed clean-up.

- Know common exceptions to catch specific problems.

- Use raise to throw custom exceptions if needed.
