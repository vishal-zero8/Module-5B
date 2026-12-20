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
~~~ Python
import numpy as np

rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))

print("Enter the 2D array elements row-wise (space-separated):")
elements = []
for i in range(rows):
    row = list(map(int, input(f"Row {i + 1}: ").split()))
    elements.append(row)

arr = np.array(elements)

new_col = np.array(
    list(map(int, input(f"Enter {rows} elements for the new second column: ").split()))
)

temp_arr = np.delete(arr, 1, axis=1)
updated_arr = np.insert(temp_arr, 1, new_col, axis=1)

print("\nOriginal Array:")
print(arr)

print("\nUpdated Array (Second Column Replaced):")
print(updated_arr)
~~~

## Output
~~~ Test
Enter number of rows: 3
Enter number of columns: 3
Enter the 2D array elements row-wise (space-separated):
Row 1: 1 2 3
Row 2: 4 5 6
Row 3: 7 8 9
Enter 3 elements for the new second column: 20 50 80

Original Array:
[[1 2 3]
 [4 5 6]
 [7 8 9]]

Updated Array (Second Column Replaced):
[[ 1 20  3]
 [ 4 50  6]
 [ 7 80  9]]
~~~

## Result
NumPy Replace Second Column: Thus, the NumPy program to delete the second column of a 2D array using np.delete() and insert a new column at index 1 using np.insert() has been executed successfully.  
