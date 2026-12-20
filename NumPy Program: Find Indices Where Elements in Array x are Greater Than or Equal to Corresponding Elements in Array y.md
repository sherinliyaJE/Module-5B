# # NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
To write a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

## 🧠 Algorithm
1. **Import NumPy**: Import the NumPy library.
2. **Define Arrays**: Define two NumPy arrays, `x` and `y`, with the same shape (i.e., same number of elements).
3. **Use Boolean Indexing**: 
   - `x > y` gives a boolean array where elements of `x` are greater than `y`.
   - `x == y` gives a boolean array where elements of `x` are equal to `y`.
4. **Find Indices**: Use `np.where()` to get the indices where the conditions `x >= y` are satisfied.
5. **Print Indices**: Print the indices where the condition holds true.

## 🧾 Program
```
import numpy as np

# Define two NumPy arrays of the same shape
x = np.array([10, 5, 8, 12, 3])
y = np.array([7, 5, 10, 12, 9])

# Find indices where elements in x are greater than or equal to elements in y
indices = np.where((x > y) | (x == y))

# Note: You can also write this directly as np.where(x >= y)

# Display the arrays and the resulting indices
print("Array x:", x)
print("Array y:", y)
print("Indices where x >= y:", indices[0])
```
## Output
<img width="927" height="542" alt="Screenshot 2026-12-20 220645" src="https://github.com/user-attachments/assets/9b79e733-60bc-43b1-85eb-84ade92d30a6" />
<img width="390" height="197" alt="Screenshot 2026-12-20 220649" src="https://github.com/user-attachments/assets/bbb849cb-57e5-439b-92fa-762962cfaa80" />

## Result
Thus, the Python program using NumPy to find the indices where elements in array x are greater than or equal to their corresponding elements in array y using np.where() was successfully written and executed.
