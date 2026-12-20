# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

```python
list1 = [10, 20, 30, 40]

try:
    print(list1[5])
except IndexError:
    print("You're out of list range")
```

Output:

```
You're out of list range
```

Result: The program tries to access an index beyond the list's range, catches the IndexError in the except block, and prints a custom message instead of crashing.
