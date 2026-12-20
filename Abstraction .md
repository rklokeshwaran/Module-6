# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program
'''
from abc import ABC,abstractmethod
class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass
class Rectangle(Shape):
    def calculate_area(self,l,b):
        print(l*b)
class Circle(Shape):
    def calculate_area(self,r):
        print(3.14*r**2)
c=Circle()
r=Rectangle()
c.calculate_area(10)
r.calculate_area(10,20)
'''
## Output
'''
PS C:\Users\acer\Desktop\python_projects\Module-6> & 'C:\Users\acer\AppData\Local\Programs\Python\Python314\python.exe' 'c:\Users\acer\Desktop\python_projects\Module-6\abstraction.py'
314.0
200
'''
<img width="1337" height="86" alt="image" src="https://github.com/user-attachments/assets/3a1c0ba5-69b3-49ca-bd7d-cfe19998cc25" />

## Result
