# 🐍 Python OOP: Operator Overloading (Less Than `<`)

## 🎯 AIM

To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`) operator** using a custom class.

## 🧠 ALGORITHM

1. Create a class named `A`.
2. Define the `__init__()` method to initialize the object with a value `a`.
3. Define the `__lt__()` method to overload the less than (`<`) operator.
4. Compare the values of two objects using `self.a < o.a`.
5. If the condition is true, return `"ob1 is less than ob2"`.
6. Otherwise, return `"ob2 is less than ob1"`.
7. Create two objects, `ob1` and `ob2`, with different values.
8. Use the less than (`<`) operator to compare the objects.
9. Display the result using the `print()` statement.

## 💻 PROGRAM

```python
class A:
    def __init__(self, a):
        self.a = a

    def __lt__(self, o):
        if self.a < o.a:
            return "ob1 is less than ob2"
        else:
            return "ob2 is less than ob1"


ob1 = A(10)
ob2 = A(20)

print(ob1 < ob2)
```

## 📤 OUTPUT

```text
ob1 is less than ob2
```

## ✅ RESULT

Thus, the Python program to demonstrate **operator overloading using the less than (`<`) operator** was successfully executed, and the expected output was obtained.

