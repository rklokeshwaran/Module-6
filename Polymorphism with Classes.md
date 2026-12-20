# # 🐍 Python OOP: Polymorphism with Classes

## 🎯 AIM

To create two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

---

## 🧠 ALGORITHM

1. **Create Class `Beans`**:
   - Define `type()` method that prints `"Vegetable"`.
   - Define `color()` method that prints `"Green"`.

2. **Create Class `Mango`**:
   - Define `type()` method that prints `"Fruit"`.
   - Define `color()` method that prints `"Yellow"`.

3. **Define Generic Function `func(obj)`**:
   - Call `obj.type()` and `obj.color()` — this works with both `Beans` and `Mango` objects, showcasing **polymorphism**.

4. **Create Objects**:
   - Instantiate `Beans` and `Mango`.
   - Pass them to `func()` and execute the program.

---

## 💻 Program
'''
class Beans:
    def type():
        print("Vegetable")
    def color():
        print("Green")
class Mango:
    def type():
        print("Fruit")
    def color():
        print("yellow")
def func(obj):
    obj.type()
    obj.color()
func(Beans)
func(Mango)
'''
## Output
'''
PS C:\Users\acer\Desktop\python_projects\Module-6> & 'C:\Users\acer\AppData\Local\Programs\Python\Python314\python.exe' 'c:\Users\acer\Desktop\python_projects\Module-6\polymorphism.py'
Vegetable
Green
Fruit
yellow
'''
<img width="1168" height="133" alt="image" src="https://github.com/user-attachments/assets/a2665144-556e-49f2-9b6b-e919563a2072" />

## Result
