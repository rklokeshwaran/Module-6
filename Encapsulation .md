# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program
'''
class Rectangle:
    def __init__(self,length,breadth):
        self.__length=length
        self.__breadth=breadth
        print(self.__length)
        print(self.__breadth)
r=Rectangle(20,30)
'''
## Output
'''
PS C:\Users\acer\Desktop\python_projects\Module-6> & 'C:\Users\acer\AppData\Local\Programs\Python\Python314\python.exe' 'c:\Users\acer\Desktop\python_projects\Module-6\encapsulation.py'
20
30
'''
<img width="1315" height="87" alt="image" src="https://github.com/user-attachments/assets/7064dded-d9b9-4f38-910c-588fab439678" />

## Result
