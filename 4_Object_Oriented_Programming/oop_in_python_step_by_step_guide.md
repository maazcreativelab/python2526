# Object-Oriented Programming (OOP) in Python — Step by Step Guide

This guide explains OOP concepts in Python with simple beginner-friendly code examples.

---

## 1. Classes and Objects
A **class** is a blueprint, and an **object** is an instance of that class.

```python
class Car:
    def __init__(self, brand, model):
        self.brand = brand
        self.model = model

    def display_info(self):
        print(f"Car: {self.brand} {self.model}")

# Creating objects
car1 = Car("Toyota", "Corolla")
car2 = Car("Honda", "Civic")

car1.display_info()  # Car: Toyota Corolla
car2.display_info()  # Car: Honda Civic
```

---

## 2. `__init__` Method (Constructor)
- The `__init__` method is called automatically when an object is created.
- It initializes object attributes.

```python
class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def introduce(self):
        print(f"Hi, I'm {self.name} and I'm {self.age} years old.")

s1 = Student("Ali", 20)
s1.introduce()
```

---

## 3. Instance vs Class Variables
- **Instance variable:** Belongs to the object.
- **Class variable:** Shared among all objects.

```python
class Dog:
    species = "Mammal"  # Class variable

    def __init__(self, name):
        self.name = name  # Instance variable


d1 = Dog("Buddy")
d2 = Dog("Charlie")

print(d1.name, d1.species)
print(d2.name, d2.species)
```

---

## 4. Methods in Classes
- Methods are functions defined inside a class.

```python
class Calculator:
    def add(self, a, b):
        return a + b

    def multiply(self, a, b):
        return a * b

calc = Calculator()
print(calc.add(5, 3))       # 8
print(calc.multiply(4, 2))  # 8
```

---

## 5. Inheritance
Inheritance allows a class to use properties and methods of another class.

```python
# Parent Class
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        print(f"{self.name} makes a sound")

# Child Class
class Dog(Animal):
    def speak(self):
        print(f"{self.name} barks")

class Cat(Animal):
    def speak(self):
        print(f"{self.name} meows")

# Usage
d = Dog("Buddy")
c = Cat("Kitty")

d.speak()  # Buddy barks
c.speak()  # Kitty meows
```

---

## 6. Encapsulation
Encapsulation restricts direct access to some variables using underscores `_` or `__`.

```python
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance  # Private variable

    def deposit(self, amount):
        self.__balance += amount

    def get_balance(self):
        return self.__balance

acc = BankAccount(1000)
acc.deposit(500)
print(acc.get_balance())  # 1500
```

---

## 7. Polymorphism
Polymorphism means different classes can have methods with the same name but different behavior.

```python
class Bird:
    def sound(self):
        print("Chirp")

class Dog:
    def sound(self):
        print("Bark")

# Same method name, different outputs
for animal in (Bird(), Dog()):
    animal.sound()
```

---

✅ This covers **Classes, Objects, Constructor, Instance vs Class Variables, Methods, Inheritance, Encapsulation, and Polymorphism**.

Would you like me to also add **Abstraction** with an example (using `abc` module)?

