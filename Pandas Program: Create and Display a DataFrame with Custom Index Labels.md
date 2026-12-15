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
```
# Create and display a Pandas DataFrame from a dictionary
# with custom index labels

import pandas as pd

data = {
    'Name': ['Alice', 'Bob', 'Charlie'],
    'Age': [21, 22, 23],
    'City': ['Chennai', 'Mumbai', 'Delhi']
}

df = pd.DataFrame(data, index=['A', 'B', 'C'])

print("DataFrame:")
print(df)
```

## Output
```
DataFrame:
      Name  Age     City
A    Alice   21  Chennai
B      Bob   22   Mumbai
C  Charlie   23    Delhi
```
## Result

Thus, the Python program to create and display a DataFrame using the Pandas library from a dictionary and apply specific index labels to the rows was executed successfully, and the DataFrame was displayed correctly.
