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
```
class Rectangle:
    def __init__(self):
        self.__length = 10
        self.__breadth = 5
        print("Length:", self.__length)
        print("Breadth:", self.__breadth)

r = Rectangle()
```
## Output
<img width="1917" height="1021" alt="{4B9460E5-1FD0-4CB7-AC33-280DE31F0FDC}" src="https://github.com/user-attachments/assets/f9fe0440-1760-47df-8aa8-adf9e8c2ed60" />

## Result
The Python program to demonstrate Encapsulation using private members *length and *breadth was executed successfully and the output was verified.
