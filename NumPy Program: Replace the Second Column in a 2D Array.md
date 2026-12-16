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

import os

os.environ["OPENBLAS_NUM_THREADS"] = "1"

os.environ["OMP_NUM_THREADS"] = "1"

import ast

import numpy as np 

array = np.array(ast.literal_eval(input()))

newRow = np.array(ast.literal_eval(input()))

print(f"Before inserting new row\n {array}")

updated_arr = np.vstack((array,newRow))

print(f"After inserting new row\n {updated_arr}")

## Output
<img width="682" height="442" alt="Screenshot 2026-12-16 180339" src="https://github.com/user-attachments/assets/2c9c1f1a-9c22-41bd-921e-1d156316419a" />


## Result
Thus, the **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position is verified and executed succcessfully.
