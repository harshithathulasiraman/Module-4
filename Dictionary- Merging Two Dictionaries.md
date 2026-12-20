## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

```python
dict1 = {'a': 10, 'b': 20, 'c': 30}
dict2 = {'c': 40, 'd': 50, 'e': 60}

def merge(d1, d2):
    return {**d1, **d2}

print(merge(dict1, dict2))
```

Output:

```
{'a': 10, 'b': 20, 'c': 40, 'd': 50, 'e': 60}
```

Result: The program merges two dictionaries using the `**` unpacking operator. The key 'c' appears in both, so the value from `dict2` (40) overwrites the one from `dict1`.
