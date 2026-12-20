# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
```
import numpy as np

# Get dimensions of the 2D array from the user
rows = int(input("Enter the number of rows: "))
cols = int(input("Enter the number of columns: "))

# Accept 2D array elements from the user
print(f"Enter the elements row-wise ({cols} space-separated numbers per row):")
elements = []
for i in range(rows):
    row = list(map(int, input(f"Row {i + 1}: ").split()))
    elements.append(row)

# Convert the list into a 2D NumPy array
original_array = np.array(elements)

# Sort each column in ascending order (axis=0)
sorted_array = np.sort(original_array, axis=0)

# Display the original and sorted arrays
print("\nOriginal Array:")
print(original_array)

print("\nColumn-wise Sorted Array (Ascending):")
print(sorted_array)
```

## Output
<img width="931" height="677" alt="Screenshot 2026-12-20 220434" src="https://github.com/user-attachments/assets/5aac78e1-3213-440c-8e07-223e10cff2f9" />
<img width="710" height="557" alt="Screenshot 2026-12-20 220421" src="https://github.com/user-attachments/assets/1189d488-395c-4a44-bc82-44888edf8f06" />

## Result
Thus, the NumPy program to sort the elements in each column of a given 2D array in ascending order using np.sort() with axis=0 was successfully written and executed.
