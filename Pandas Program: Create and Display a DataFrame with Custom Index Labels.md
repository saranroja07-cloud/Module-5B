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
import os

os.environ["OPENBLAS_NUM_THREADS"] = "1"

os.environ["OMP_NUM_THREADS"] = "1"

import ast

import pandas as pd

names = ast.literal_eval(input())

ages = ast.literal_eval(input())

designations = ast.literal_eval(input())

df = pd.DataFrame({
    'Name': names,
    'Age': ages,
    'Designation': designations
})

print(df)

print(df.sort_values(by='Age'))

## Output
<img width="943" height="272" alt="Screenshot 2026-12-16 181213" src="https://github.com/user-attachments/assets/3d05c9df-ccd4-49a8-96e3-413c66b70930" />


## Result
Thus, to create and display a **DataFrame** using the **Pandas** library in Python from a given dictionary, and apply specific index labels to the rows is verified.

