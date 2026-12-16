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

import numpy as np

x = np.array([10, 25, 30, 15, 40])

y = np.array([12, 25, 20, 18, 35])


greater_indices = np.where(x > y)

equal_indices = np.where(x == y)

ge_indices = np.where(x >= y)


print("Array x:", x)

print("Array y:", y)

print("\nIndices where x > y:", greater_indices[0])

print("Indices where x == y:", equal_indices[0])

print("Indices where x >= y:", ge_indices[0])

## Output
Array x: [10 25 30 15 40]

Array y: [12 25 20 18 35]

Indices where x > y: [2 4]

Indices where x == y: [1]

Indices where x >= y: [1 2 4]

## Result
Thus, the Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y' is verified and executed successfully.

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

import os

os.environ["OPENBLAS_NUM_THREADS"] = "1"

os.environ["OMP_NUM_THREADS"] = "1"

import ast

import pandas as pd

d1 = ast.literal_eval(input())

d2 = ast.literal_eval(input())

d3 = ast.literal_eval(input())

df1 = pd.DataFrame(d1)

df2 = pd.DataFrame(d2)

df3 = pd.DataFrame(d3)

print("Original DataFrames:")

print(df1)

print(df2)

print(df3)

result_data = pd.concat([df1,df2])

print("\nJoin first two said dataframes along rows:")

print(result_data)

final_merged = pd.merge(result_data,df3,on='s_id')

print("\nNow join the said result_data and df_exam_data along student_id:")

print(final_merged)

## Output
<img width="1291" height="681" alt="Screenshot 2026-12-16 181529" src="https://github.com/user-attachments/assets/be41303d-f1a9-4de0-9208-c88405f8070c" />


## Result
Thus, To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame is verified.


