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
