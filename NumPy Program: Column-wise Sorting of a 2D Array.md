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
~~~ Python
import numpy as np

rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))

print("Enter the elements row-wise (space-separated):")
elements = []
for i in range(rows):
    row = list(map(int, input(f"Row {i + 1}: ").split()))
    elements.append(row)

arr = np.array(elements)
sorted_arr = np.sort(arr, axis=0)

print("\nOriginal Array:")
print(arr)

print("\nColumn-wise Sorted Array:")
print(sorted_arr)
~~~
## Output
~~~ Test
Enter number of rows: 3
Enter number of columns: 3
Enter the elements row-wise (space-separated):
Row 1: 9 2 5
Row 2: 3 8 1
Row 3: 6 4 7

Original Array:
[[9 2 5]
 [3 8 1]
 [6 4 7]]

Column-wise Sorted Array:
[[3 2 1]
 [6 4 5]
 [9 8 7]]
~~~

## Result
NumPy Column-wise Sorting: Thus, the NumPy program to sort each column of a given 2D array in ascending order using np.sort(..., axis=0) and display both the original and sorted arrays has been executed successfully.
