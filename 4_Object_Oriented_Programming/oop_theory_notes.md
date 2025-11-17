# Object-Oriented Programming (OOP) in Python – Theory Notes

Object-Oriented Programming (OOP) is a programming paradigm based on the concept of **objects**, which can contain **data** (attributes) and **methods** (functions that act on the data).

---

## 1. **Class**
- A **class** is a blueprint for creating objects.
- Defines the structure (attributes) and behavior (methods) that the objects created from it will have.

Example conceptually: `Car` can be a class with attributes like `color`, `model` and methods like `drive()`.

---

## 2. **Object (Instance)**
- An **object** is an instance of a class.
- When a class is defined, no memory is allocated until an object is created.

Example: `car1 = Car()` creates an object of the `Car` class.

---

## 3. **Attributes and Methods**
- **Attributes**: Variables inside a class that hold data (state of the object).
- **Methods**: Functions inside a class that define behaviors.

---

## 4. **Encapsulation**
- Bundling of attributes and methods into a single unit (class).
- Provides control over how data is accessed or modified.
- In Python, access modifiers:
  - Public: accessible everywhere.
  - Private (`__var`): accessible only inside the class.
  - Protected (`_var`): by convention, should not be accessed outside class (but not strictly enforced).

---

## 5. **Inheritance**
- Mechanism by which one class (child) can acquire properties and methods of another class (parent).
- Promotes reusability and extensibility.
- Types in Python:
  - Single Inheritance: One child inherits from one parent.
  - Multiple Inheritance: One child inherits from multiple parents.
  - Multilevel Inheritance: Child → Parent → Grandparent.
  - Hierarchical Inheritance: Multiple children inherit from the same parent.

---

## 6. **Polymorphism**
- Ability of an object to take many forms.
- Same method name can have different behaviors depending on the object.
- Achieved via:
  - **Method overriding** (same method in child class redefines parent’s method).
  - **Method overloading** (not directly supported in Python, but can be simulated using default arguments or `*args`).

---

## 7. **Abstraction**
- Hiding implementation details and showing only the necessary features.
- Helps reduce complexity.
- In Python, implemented using `abc` (Abstract Base Classes) module.
- Abstract class cannot be instantiated; only its child classes can be.

---

## 8. **Self keyword**
- Refers to the instance of the class.
- Used to access attributes and methods within the class.

---

## 9. **Constructor (`__init__` method)**
- Special method automatically called when a new object is created.
- Used to initialize object attributes.

---

## 10. **Destructor (`__del__` method)**
- Special method called when an object is about to be destroyed.
- Used to clean up resources.

---

## Key Benefits of OOP
1. Code reusability.
2. Modularity – separation of concerns.
3. Easier maintenance and scalability.
4. Real-world modeling (mapping real-world entities into code).

---

✅ With OOP, Python allows building scalable and maintainable applications by organizing code around objects rather than actions or logic.

