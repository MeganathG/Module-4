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

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
d = {'b': 'banana', 'a': 'apple', 'c': 'cherry'}

print("Keys in alphabetical order:")
for i in sorted(d.keys()):
    print(i)

print("Values in alphabetical order:")
for i in sorted(d.values()):
    print(i)

## Sample Output
<img width="1242" height="871" alt="image" src="https://github.com/user-attachments/assets/176226c4-ee8f-4401-bdd7-d8c9e381bd17" />

## Result
thus the Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order
was successfully exicuted.

