# A4-Python-lab
Python Lab 4 – NumPy and Pandas

Overview

This repository contains three Python practical exercises from Lab 4, covering NumPy operations, feature preprocessing, and data cleaning using Pandas.

Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Google Colab

---

Question 1: NumPy Array Operations

Aim

To create a NumPy array and perform basic mathematical and slicing operations.

Concepts Used

- NumPy array creation
- "np.max()" – Finds the maximum element.
- "np.min()" – Finds the minimum element.
- "np.mean()" – Calculates the average.
- Array slicing – Extracts selected elements.
- Vectorized operations – Performs operations on all array elements.

Code

import numpy as np

# Read number of elements
n = int(input())

# Read integers
numbers = list(map(int, input().split()))

# Create NumPy array
arr = np.array(numbers)

# Display maximum and minimum
print("Maximum:", np.max(arr))
print("Minimum:", np.min(arr))

# Display mean
print("Mean:", np.mean(arr))

# Display elements at indices 1, 3, 5, ...
print("Sliced Array:", arr[1::2])

# Add 5 to every element
new_arr = arr + 5

# Display updated array
print("Updated Array:", new_arr)

Output

Maximum: 10
Minimum: 10
Mean: 10.00
Sliced Array: []
Updated Array: [15]

---

Question 2: Feature Preprocessing

Aim

To perform feature preprocessing on a dataset using Scikit-learn's StandardScaler and OneHotEncoder.

Concepts Used

- StandardScaler: Standardizes numerical features.
- OneHotEncoder: Converts categorical values into numerical format.
- ColumnTransformer: Applies different preprocessing techniques to different columns.
- train_test_split(): Divides the dataset into training and testing sets.
- fit_transform(): Learns preprocessing parameters and transforms training data.
- transform(): Applies the learned preprocessing to testing data.

Working

1. Load the dataset using Pandas.
2. Drop unnecessary columns such as student ID and target columns.
3. Identify numerical and categorical columns.
4. Split the dataset into 80% training and 20% testing data.
5. Apply StandardScaler to numerical columns.
6. Apply OneHotEncoder to categorical columns.
7. Combine both preprocessing techniques using ColumnTransformer.
8. Fit the transformer on training data and transform the testing data.

Result

- Numerical columns: 8
- Categorical columns: 5
- Training data transformed shape: (320, 21)
- Testing data transformed shape: (80, 21)

Conclusion

Successfully performed feature preprocessing by standardizing numerical data and encoding categorical data. The processed features were prepared for further machine learning tasks.

---

Question 3: Handling Missing Values Using Pandas

Aim

To create a Pandas DataFrame, identify missing values, replace them using category-wise mean, and calculate category-wise averages.

Concepts Used

- "pd.DataFrame()" – Creates a DataFrame.
- "pd.to_numeric()" – Converts values into numeric format.
- "isna().sum()" – Counts missing values.
- "groupby()" – Groups data by categories.
- "transform()" – Applies operations to groups.
- "fillna()" – Fills missing values.
- "mean()" – Calculates average.
- "sort_index()" – Sorts categories alphabetically.
- "to_csv()" – Saves data into a CSV file.

Code

import pandas as pd

# Read number of records
n = int(input())

# Read category and value
records = []

for i in range(n):
    category, value = input().split()

    records.append({
        "category": category,
        "value": value
    })

# Create DataFrame
df = pd.DataFrame(records)

# Convert values into numeric format
df["value"] = pd.to_numeric(
    df["value"], errors="coerce"
)

# Count missing values
missing_count = df["value"].isna().sum()

# Fill missing values with category-wise mean
df["value"] = df.groupby("category")["value"].transform(
    lambda x: x.fillna(x.mean())
)

# Display number of missing values filled
print("Missing Values Filled:", missing_count)

# Calculate category-wise averages
averages = df.groupby("category")["value"].mean().sort_index()

# Display averages in alphabetical order
for category, average in averages.items():
    print(f"{category}: {average:.2f}")

# Save cleaned data
df.to_csv("cleaned_data.csv", index=False)

Sample Input

6
Math 80
Science NA
Math NA
Science 90
English 70
English NA

Output

Missing Values Filled: 3

English: 70.00
Math: 80.00
Science: 90.00

Conclusion

Successfully identified and handled missing values using category-wise mean, calculated category-wise averages, and saved the cleaned dataset into a CSV file.

---

Overall Learning Outcomes

Through these three practical exercises, the following skills were developed:

1. Creating and manipulating NumPy arrays.
2. Performing mathematical and vectorized operations.
3. Understanding numerical and categorical feature preprocessing.
4. Applying StandardScaler and OneHotEncoder.
5. Creating and manipulating Pandas DataFrames.
6. Identifying and handling missing values.
7. Performing category-wise grouping and aggregation.
8. Saving processed datasets in CSV format.

Repository Structure

Python-Lab-4/
│
├── lab4_q1.ipynb
├── lab4_q2.ipynb
├── lab4_q3.ipynb
└── README.md

Final Conclusion

Python Lab 4 provided practical experience with NumPy, Pandas, and Scikit-learn. These exercises helped develop foundational skills in numerical computing, data preprocessing, data cleaning, and data analysis, which are important for Data Science and Machine Learning.

Tools: Google Colab | Python | NumPy | Pandas | Scikit-learn
