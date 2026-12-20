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
~~~ Python
import pandas as pd

student_data1 = {
    "student_id": ["S1", "S2", "S3", "S4"],
    "name": ["Ananya", "Karthik", "Divya", "Rohan"],
    "marks": [88, 92, 79, 85],
}

student_data2 = {
    "student_id": ["S5", "S6", "S7"],
    "name": ["Meera", "Siddharth", "Pooja"],
    "marks": [91, 76, 94],
}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)

combined_df = pd.concat([df1, df2], axis=0, ignore_index=True)

print("First DataFrame:")
print(df1)

print("\nSecond DataFrame:")
print(df2)

print("\nCombined DataFrame (Row-wise):")
print(combined_df)
~~~
## Output
~~~ Test
First DataFrame:
  student_id     name  marks
0         S1   Ananya     88
1         S2  Karthik     92
2         S3    Divya     79
3         S4    Rohan     85

Second DataFrame:
  student_id       name  marks
0         S5      Meera     91
1         S6  Siddharth     76
2         S7      Pooja     94

Combined DataFrame (Row-wise):
  student_id       name  marks
0         S1     Ananya     88
1         S2    Karthik     92
2         S3      Divya     79
3         S4      Rohan     85
4         S5      Meera     91
5         S6  Siddharth     76
6         S7      Pooja     94
~~~

## Result
Pandas Concatenate DataFrames Row-wise: Thus, the Pandas program to join two DataFrames along rows using pd.concat(..., axis=0) and display the combined DataFrame has been executed successfully.
