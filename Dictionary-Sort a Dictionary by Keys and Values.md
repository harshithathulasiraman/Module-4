# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

```python
d = {'banana': 'yellow', 'apple': 'red', 'cherry': 'dark red', 'grape': 'purple'}

sorted_by_keys = dict(sorted(d.items()))
sorted_by_values = dict(sorted(d.items(), key=lambda item: item[1]))

print("Original:", d)
print("Sorted by keys:", sorted_by_keys)
print("Sorted by values:", sorted_by_values)
```

Sample Output:

```
Original: {'banana': 'yellow', 'apple': 'red', 'cherry': 'dark red', 'grape': 'purple'}
Sorted by keys: {'apple': 'red', 'banana': 'yellow', 'cherry': 'dark red', 'grape': 'purple'}
Sorted by values: {'cherry': 'dark red', 'grape': 'purple', 'apple': 'red', 'banana': 'yellow'}
```

Result: The program sorts the dictionary alphabetically by keys and by values using `sorted()` with `dict()`, and displays the original and both sorted dictionaries.

