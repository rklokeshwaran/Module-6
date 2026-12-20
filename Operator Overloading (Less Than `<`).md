# 🐍 Python OOP: Operator Overloading (Less Than `<`)

## 🎯 AIM

To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.

---

## 🧠 ALGORITHM

1. **Create Class `A`**:
   - Define the `__init__()` method to initialize the object with a value `a`.

2. **Overload the `<` Operator**:
   - Define the `__lt__()` method with logic:
     - If `self.a < o.a`, return `"ob1 is less than ob2"`
     - Else, return `"ob2 is less than ob1"`

3. **Create Objects**:
   - Instantiate two objects `ob1` and `ob2` with values.

4. **Use `<` Operator**:
   - Use `print(ob1 < ob2)` to trigger the overloaded behavior.

---

## 💻 Program
'''
class A:
    def __init__(self,a):
        self.a= a
    def __lt__(self,o):
        if self.a<o.a:
            return "ob1 is less than ob2"
        else:
            return "ob2 is less than ob1"
ob1=A(5)
ob2=A(10)
print(ob1<ob2)
'''
## Output
'''
PS C:\Users\acer\Desktop\python_projects\Module-6> & 'C:\Users\acer\AppData\Local\Programs\Python\Python314\python.exe' 'c:\Users\acer\Desktop\python_projects\Module-6\operator_overloading.py'
ob1 is less than ob2
'''
<img width="1177" height="76" alt="image" src="https://github.com/user-attachments/assets/481f2606-66e1-4526-8fd8-cf68ee2dd440" />

## Result
