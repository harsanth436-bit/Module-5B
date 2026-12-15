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

```
# Pandas program to join two DataFrames row-wise

import pandas as pd

data1 = {
    'Name': ['Alice', 'Bob'],
    'Age': [21, 22]
}

data2 = {
    'Name': ['Charlie', 'David'],
    'Age': [23, 24]
}

df1 = pd.DataFrame(data1)
df2 = pd.DataFrame(data2)

# Row-wise concatenation
new_df = pd.concat([df1, df2], axis=0)

print("First DataFrame:")
print(df1)

print("\nSecond DataFrame:")
print(df2)

print("\nJoined DataFrame:")
print(new_df)
```

## Output
```
First DataFrame:
    Name  Age
0  Alice   21
1    Bob   22

Second DataFrame:
      Name  Age
0  Charlie   23
1    David   24

Joined DataFrame:
      Name  Age
0    Alice   21
1      Bob   22
0  Charlie   23
1    David   24
```
## Result
Thus, the Python program using Pandas to join two DataFrames along rows (row-wise concatenation) and assign the combined data to a new DataFrame was executed successfully, and the resulting DataFrame was displayed correctly.
