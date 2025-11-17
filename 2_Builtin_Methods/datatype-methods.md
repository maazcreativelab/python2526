# Useful Methods for Python Data Types

This file lists useful methods for different Python data types with short explanations and examples.

---

## 1. String Methods
- **len()** → Returns length of string  
  ```python
  text = "hello"
  print(len(text))  # 5
  ```

- **upper() / lower()** → Change case  
  ```python
  print("python".upper())  # PYTHON
  print("PYTHON".lower())  # python
  ```

- **strip()** → Removes leading/trailing spaces  
  ```python
  print("   hi  ".strip())  # "hi"
  ```

- **replace()** → Replace substring  
  ```python
  print("I like cats".replace("cats","dogs"))  # I like dogs
  ```

---

## 2. Number Functions
- **abs()** → Absolute value  
  ```python
  print(abs(-10))  # 10
  ```

- **round()** → Rounds number  
  ```python
  print(round(3.14159, 2))  # 3.14
  ```

- **pow()** → Exponentiation  
  ```python
  print(pow(2,3))  # 8
  ```

- **divmod()** → Returns quotient and remainder  
  ```python
  print(divmod(10,3))  # (3,1)
  ```

---

## 3. Boolean Functions
- **bool()** → Converts values to True/False  
  ```python
  print(bool(""))   # False
  print(bool("hi")) # True
  ```

- **any()** → True if at least one element is True  
  ```python
  print(any([0,0,1]))  # True
  ```

- **all()** → True if all elements are True  
  ```python
  print(all([1,2,3]))  # True
  ```

---

## 4. List Methods
- **append()** → Add element at end  
  ```python
  nums = [1,2]
  nums.append(3)
  print(nums)  # [1,2,3]
  ```

- **extend()** → Add multiple elements  
  ```python
  nums.extend([4,5])
  print(nums)  # [1,2,3,4,5]
  ```

- **insert()** → Insert at position  
  ```python
  nums.insert(1, 99)
  print(nums)  # [1,99,2,3,4,5]
  ```

- **remove()** → Remove first match  
  ```python
  nums.remove(99)
  print(nums)
  ```

- **pop()** → Remove by index (default last)  
  ```python
  nums.pop()
  print(nums)
  ```

- **sort() / sorted()** → Sort list  
  ```python
  nums.sort()
  print(nums)
  ```

---

## 5. Tuple Methods
(Tuples are immutable, fewer methods)

- **count()** → Count occurrences  
  ```python
  tup = (1,2,2,3)
  print(tup.count(2))  # 2
  ```

- **index()** → First index of value  
  ```python
  print(tup.index(3))  # 3
  ```

---

## 6. Dictionary Methods
- **keys() / values() / items()**  
  ```python
  d = {"a":1,"b":2}
  print(d.keys())    # dict_keys(['a','b'])
  print(d.values())  # dict_values([1,2])
  ```

- **get()** → Safe value access  
  ```python
  print(d.get("a"))  # 1
  print(d.get("z", "not found"))  # not found
  ```

- **update()** → Add or update key-value  
  ```python
  d.update({"c":3})
  print(d)
  ```

- **pop()** → Remove by key  
  ```python
  d.pop("a")
  print(d)
  ```

---

## 7. Set Methods
- **add()** → Add element  
  ```python
  s = {1,2}
  s.add(3)
  print(s)
  ```

- **update()** → Add multiple  
  ```python
  s.update([4,5])
  print(s)
  ```

- **remove() / discard()** → Remove element  
  ```python
  s.remove(2)
  print(s)
  ```

- **union() / intersection() / difference()**  
  ```python
  a = {1,2,3}
  b = {3,4,5}
  print(a.union(b))        # {1,2,3,4,5}
  print(a.intersection(b)) # {3}
  print(a.difference(b))   # {1,2}
  ```

---

## 8. Generic Built-in Functions
- **type()** → Type of variable  
  ```python
  print(type(3))      # <class 'int'>
  print(type("hi"))   # <class 'str'>
  ```

- **len()** → Length of object  
  ```python
  print(len([1,2,3]))  # 3
  ```

- **sorted()** → Returns new sorted list  
  ```python
  print(sorted([3,1,2]))  # [1,2,3]
  ```

- **sum()** → Sum of numbers  
  ```python
  print(sum([1,2,3]))  # 6
  ```

- **max() / min()**  
  ```python
  print(max([3,7,2]))  # 7
  print(min([3,7,2]))  # 2
  ```

