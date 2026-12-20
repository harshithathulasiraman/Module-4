# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

```python
count = 0

with open("story.txt", "r") as f:
    for line in f:
        if line[0] != 'T':
            count += 1

print(count)
```

Output (if story.txt contains: "The sun", "A bird", "Tea time", "Good day"):

```
2
```

Result: The program reads story.txt line by line, counts the lines that do not start with 'T', and prints the count.
