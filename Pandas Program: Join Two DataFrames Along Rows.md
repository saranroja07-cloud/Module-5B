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

