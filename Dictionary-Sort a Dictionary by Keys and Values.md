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

```
# Define a dictionary
my_dict = {'banana': 'yellow', 'apple': 'red', 'grapes': 'green', 'orange': 'orange'}

# Sort dictionary by keys
sorted_by_keys = dict(sorted(my_dict.items()))

# Sort dictionary by values
sorted_by_values = dict(sorted(my_dict.items(), key=lambda item: item[1]))

# Display the dictionaries
print("Original Dictionary:", my_dict)
print("Dictionary sorted by keys:", sorted_by_keys)
print("Dictionary sorted by values:", sorted_by_values)
```

## Sample Output

<img width="752" height="472" alt="image" src="https://github.com/user-attachments/assets/0488cd9b-d742-4de7-ab2e-99efc25fde24" />


## Result
Thus, the Python program to sort a dictionary by keys and values in alphabetical order was executed successfully.

