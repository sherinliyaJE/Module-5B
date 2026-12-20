# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program
```
import pandas as pd

# Create the first DataFrame
data1 = {
    'student_id': ['S1', 'S2', 'S3', 'S4'],
    'name': ['Danniella Fenton', 'Ryder Storey', 'Bryce Jensen', 'Ed Bernal'],
    'marks': [200, 210, 190, 222]
}
student_data1 = pd.DataFrame(data1)

# Create the second DataFrame
data2 = {
    'student_id': ['S5', 'S6', 'S7', 'S8'],
    'name': ['Scarlette Fisher', 'Carla Williamson', 'Dante Morse', 'Kaiser William'],
    'marks': [201, 200, 198, 219]
}
student_data2 = pd.DataFrame(data2)

# Concatenate both DataFrames row-wise (axis=0)
combined_data = pd.concat([student_data1, student_data2], axis=0, ignore_index=True)

# Display the original and combined DataFrames
print("Student Data 1:")
print(student_data1)

print("\nStudent Data 2:")
print(student_data2)

print("\nCombined DataFrame (Row-wise Concatenation):")
print(combined_data)
```

## Output
<img width="931" height="675" alt="Screenshot 2026-12-20 221459" src="https://github.com/user-attachments/assets/e8f75fb1-ef60-4a95-a1fa-61a2c9ae2c33" />
<img width="660" height="650" alt="Screenshot 2026-12-20 221520" src="https://github.com/user-attachments/assets/ac2ab17b-519d-4603-9099-fd41b1ade05d" />

## Result
Thus, the Python program using Pandas to join two DataFrames along rows using pd.concat() with axis=0 and assign the combined data to a new DataFrame was successfully written and executed.
