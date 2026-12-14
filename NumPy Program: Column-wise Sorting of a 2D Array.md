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
```
import numpy as np

# Define two NumPy arrays
x = np.array([10, 20, 30, 40, 50])
y = np.array([15, 20, 25, 35, 60])

# Find indices where elements of x are greater than or equal to y
indices = np.where(x >= y)

# Print the indices
print("Indices:", indices[0])

```
## Output
```
Indices: [1 2 3]

```
## Result
The indices where elements of array x are greater than or equal to the corresponding elements of array y are 1, 2, and 3.
