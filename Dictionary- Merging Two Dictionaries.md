## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
dict1 = {'a': 10, 'b': 20}
dict2 = {'c': 30, 'd': 40}

dict1.update(dict2)

print("Merged Dictionary:", dict1)

## Output
<img width="1105" height="882" alt="image" src="https://github.com/user-attachments/assets/f6b97c62-0513-480b-923b-d56b45341b75" />


## Result
thus the Python program that merges **two dictionaries** and combines their key-value pairs was successfully exicuted.
