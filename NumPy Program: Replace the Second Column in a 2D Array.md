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
```
import numpy as np

rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))
data = []
for i in range(rows):
    row = list(map(int, input(f"Enter {cols} elements for row {i + 1}: ").split()))
    data.append(row)

arr = np.array(data)
new_col = list(map(int, input(f"Enter {rows} elements for the new second column: ").split()))

arr_deleted = np.delete(arr, 1, axis=1)
updated_arr = np.insert(arr_deleted, 1, new_col, axis=1)

print("Original array:")
print(arr)
print("Updated array:")
print(updated_arr)
```
## Output
<img width="623" height="468" alt="Screenshot 2026-12-30 151148" src="https://github.com/user-attachments/assets/80eee698-6519-448e-a550-838fc09df46f" />

## Result
Thus the program has been executed successfully.
