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
import pandas as pd
import numpy as np

# Create dictionary
exam_data = {
    'name': ['Anastasia', 'Dima', 'Katherine', 'James'],
    'score': [12.5, 9, 16.5, np.nan],
    'attempts': [1, 3, 2, 3],
    'qualify': ['yes', 'no', 'yes', 'no']
}

# Create custom index labels
labels = ['a', 'b', 'c', 'd']

# Create DataFrame
df = pd.DataFrame(exam_data, index=labels)

# Display DataFrame
print(df)

```

## Output
<img width="1386" height="530" alt="{6CE74067-B087-4B86-9D92-FC364D50DED2}" src="https://github.com/user-attachments/assets/e862321b-be52-491a-8d4c-bf3c8bc67aa9" />


## Result
A Pandas DataFrame is successfully created from the dictionary with custom index labels a, b, c, and d.

