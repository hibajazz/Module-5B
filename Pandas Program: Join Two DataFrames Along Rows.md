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
import pandas as pd

student_data1 = {
    'Name': ['Arun', 'Kumar'],
    'Age': [20, 21]
}

student_data2 = {
    'Name': ['Priya', 'Divya'],
    'Age': [19, 22]
}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)

result = pd.concat([df1, df2], axis=0)

print(result)

```

## Output
<img width="1152" height="506" alt="{590DC5D0-EBD8-4A82-BBB0-B1B9DB333693}" src="https://github.com/user-attachments/assets/e5f639f9-9fb5-49bd-8af4-b9b30d1279fa" />

## Result
Thus, the Python program using Pandas to join two DataFrames along rows using pd.concat() with axis=0 was executed successfully.
