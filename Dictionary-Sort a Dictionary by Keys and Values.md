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

d = {'b': 2, 'a': 4, 'c': 1}

print("Original Dictionary:", d)

sort_key = dict(sorted(d.items()))

print("Sorted by Keys:", sort_key)

sort_value = dict(sorted(d.items(), key=lambda item: item[1]))

print("Sorted by Values:", sort_value)


## Sample Output
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f30f4275-df10-43d4-9588-9f7b1617bfd7" />


## Result
Thus, the Python program to sort a dictionary alphabetically by keys and values was successfully executed, and the expected output was obtained.

