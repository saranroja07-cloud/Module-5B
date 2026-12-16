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
import os

os.environ["OPENBLAS_NUM_THREADS"] = "1"

os.environ["OMP_NUM_THREADS"] = "1"

import ast

import numpy as np

arr = np.array(ast.literal_eval(input()))

print(f"Given array\n {arr}\n")

sorted_arr = np.sort(arr,axis=1)

print(sorted_arr)

## Output
<img width="682" height="442" alt="Screenshot 2026-12-16 180339" src="https://github.com/user-attachments/assets/d4d6606c-e76c-4423-a1a2-e44dc8af11a9" />


## Result
Thus, the **NumPy** program that sorts the elements in each column of a given 2D array in ascending order is verified and executed successfully.
