# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

```python
class cse:
    def mech(self, r):
        area = 3.14 * r * r
        print(area)

r = float(input())
obj = cse()
obj.mech(r)
```

Output:

```
5
78.5
```

Result: The program defines a class `cse` with a method `mech` that calculates the area of a circle using the formula pi * r^2 and prints it.
