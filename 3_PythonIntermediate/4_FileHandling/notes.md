# File handling
- Opening Files
```
file = open("demo.txt", "r")  # "r" for read
content = file.read()
file.close()
```
- Writing to a Files
```
file = open("demo.txt", "w")  # "w" for write (overwrites)
file.write("This is a test.")
file.close()
```
- Appending to a Files
```
file = open("demo.txt", "a")  # "a" for append
file.write("\nNew line added.")
file.close()
```
- Using with Statement (Best Practice)
```
with open("demo.txt", "r") as file:
    content = file.read()
    print(content)

# Automatically closes the file after use
```