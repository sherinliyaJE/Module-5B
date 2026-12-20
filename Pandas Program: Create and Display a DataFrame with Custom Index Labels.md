# Pandas Program: Create and Display a DataFrame with Custom Index Labels

## 🎯 Aim

To create and display a **DataFrame** using the **Pandas** library in Python from a given dictionary, and apply specific index labels to the rows.

---

## 🧠 Algorithm

1. **Import Libraries**: Import the required libraries – `pandas` and `numpy`.
2. **Create Dictionary**: Define a dictionary `exam_data` with keys: `'name'`, `'score'`, `'attempts'`, and `'qualify'`.
3. **Index Labels**: Create a list of custom index labels called `labels`.
4. **Create DataFrame**: Use `pd.DataFrame()` to create the DataFrame by passing the dictionary and index labels.
5. **Display Output**: Display the DataFrame using `print()` or by simply calling the DataFrame variable.

---

## 💻 Program
```
import numpy as np
import pandas as pd

# Create the dictionary with sample exam data
exam_data = {
    'name': ['Anastasia', 'Dima', 'Katherine', 'James', 'Emily', 'Michael', 'Matthew', 'Laura', 'Kevin', 'Jonas'],
    'score': [12.5, 9, 16.5, np.nan, 9, 20, 14.5, np.nan, 8, 19],
    'attempts': [1, 3, 2, 3, 2, 3, 1, 1, 2, 1],
    'qualify': ['yes', 'no', 'yes', 'no', 'no', 'yes', 'yes', 'no', 'no', 'yes']
}

# Define custom index labels
labels = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j']

# Create the DataFrame with the dictionary and custom index labels
df = pd.DataFrame(exam_data, index=labels)

# Display the DataFrame
print("DataFrame with Custom Index Labels:")
print(df)
```
## Output
<img width="908" height="657" alt="Screenshot 2026-12-20 221218" src="https://github.com/user-attachments/assets/dba1fe16-3e5b-46fa-95cf-e1236366d28a" />
<img width="483" height="481" alt="Screenshot 2026-12-20 221226" src="https://github.com/user-attachments/assets/e056cb70-5867-46fb-98af-0745ebd83f23" />


## Result
Thus, the Python program to create and display a Pandas DataFrame from a dictionary with custom index labels was successfully written and executed.
