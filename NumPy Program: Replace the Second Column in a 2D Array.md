# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program
```
import numpy as np

# Get dimensions of the 2D array from the user
rows = int(input("Enter the number of rows: "))
cols = int(input("Enter the number of columns (minimum 2): "))

# Accept 2D array elements from the user
print(f"Enter the elements row-wise ({cols} space-separated numbers per row):")
elements = []
for i in range(rows):
    row = list(map(int, input(f"Row {i + 1}: ").split()))
    elements.append(row)

original_array = np.array(elements)

# Accept the new column elements from the user
print(f"\nEnter {rows} space-separated elements for the new column:")
new_col = np.array(list(map(int, input("New column: ").split())))

# Delete the second column (index 1, axis=1)
temp_array = np.delete(original_array, 1, axis=1)

# Insert the new column at index 1 (axis=1)
updated_array = np.insert(temp_array, 1, new_col, axis=1)

# Display the original and updated arrays
print("\nOriginal Array:")
print(original_array)

print("\nUpdated Array (after replacing the 2nd column):")
print(updated_array)
```
## Output
<img width="947" height="661" alt="Screenshot 2026-12-20 221020" src="https://github.com/user-attachments/assets/57a0d68f-4262-453d-95d8-84536a97bd46" />
<img width="750" height="617" alt="Screenshot 2026-12-20 221030" src="https://github.com/user-attachments/assets/9f3b89c2-8922-4b67-ba53-040e5544b689" />

## Result
Thus, the NumPy program to delete the second column from a given 2D array and insert a new column at the same position using np.delete() and np.insert() was successfully written and executed.
