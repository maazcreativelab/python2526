# 📝 To-Do List Manager (File Handling Example)

This is a **mini real-time Python application** that demonstrates how
**file handling** is used in practice.\
It saves tasks to a file, loads them on startup, and allows users to
manage their to-do list.

------------------------------------------------------------------------

## 🚀 Code with Explanations

``` python
# Simple To-Do List Manager using File Handling

FILENAME = "tasks.txt"

# Function to load tasks from file
def load_tasks():
    try:
        # open() -> opens a file
        # "r" -> read mode
        with open(FILENAME, "r") as file:
            # .readlines() -> reads all lines into a list
            # .strip() -> removes 
 (newline character)
            tasks = [line.strip() for line in file.readlines()]
    except FileNotFoundError:
        # If file doesn't exist, return empty list
        tasks = []
    return tasks

# Function to save tasks into file
def save_tasks(tasks):
    # "w" -> write mode (overwrites file)
    with open(FILENAME, "w") as file:
        for task in tasks:
            # .write() -> writes text to file
            file.write(task + "\n")

# Function to display tasks
def show_tasks(tasks):
    if not tasks:
        print("✅ No tasks found!")
    else:
        print("\nYour Tasks:")
        # enumerate() -> returns index & value together
        for i, task in enumerate(tasks, 1):
            print(f"{i}. {task}")

# Main application
def todo_app():
    # Load existing tasks from file
    tasks = load_tasks()

    while True:
        print("\n--- To-Do List ---")
        print("1. Show Tasks")
        print("2. Add Task")
        print("3. Mark Task Done")
        print("4. Exit")

        choice = input("Enter choice: ")

        if choice == "1":
            show_tasks(tasks)
        elif choice == "2":
            new_task = input("Enter new task: ")
            tasks.append(new_task)  # append() -> adds item to list
            save_tasks(tasks)
            print("✅ Task added!")
        elif choice == "3":
            show_tasks(tasks)
            task_no = int(input("Enter task number to mark done: ")) - 1
            if 0 <= task_no < len(tasks):
                tasks.pop(task_no)  # pop() -> removes item by index
                save_tasks(tasks)
                print("✅ Task marked done!")
            else:
                print("❌ Invalid task number!")
        elif choice == "4":
            print("👋 Exiting To-Do App...")
            break
        else:
            print("❌ Invalid choice!")

# Run the app
todo_app()
```

------------------------------------------------------------------------

## 📌 Methods & Functions Used

-   **open(filename, mode)** → Opens file in read (`"r"`) or write
    (`"w"`) mode.\
-   **with** → Ensures file closes automatically after reading/writing.\
-   **readlines()** → Reads all lines from a file into a list.\
-   **strip()** → Removes leading/trailing spaces or newline
    characters.\
-   **write()** → Writes a string into a file.\
-   **append()** → Adds a new item to a list.\
-   **pop(index)** → Removes an item at a specific index.\
-   **enumerate()** → Returns index and value while looping.

------------------------------------------------------------------------

✅ This app demonstrates how **persistent storage** works in Python
using file handling.
