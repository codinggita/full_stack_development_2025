# Pandas

# **1. Learning Objectives**

By the end of this Class, students should be able to:

1. Understand what Pandas is and why it is used.
2. Create and work with Series and DataFrames.
3. Read real datasets from CSV and Excel files.
4. Inspect and understand the structure of a dataset.
5. Select specific rows and columns.
6. Filter records using one or multiple conditions.
7. Perform arithmetic, comparison and logical operations.
8. Add, update, rename and delete columns.
9. Work with missing values and duplicate records.
10. Convert and transform data types.
11. Perform statistical calculations.
12. Group data using `groupby()`.
13. Create pivot tables using `pivot_table()`.
14. Create cross-tabulations using `crosstab()`.
15. Combine multiple datasets using `concat()` and `merge()`.
16. Work with date and time columns.
17. Perform a complete analysis of a pharmaceutical dataset.

# **2. What Is Pandas?**

Imagine a hospital has records of 50,000 patients.

Every patient's record may contain:

- Patient ID
- Patient name
- Age
- Gender
- Weight
- Blood pressure
- Glucose level
- Diagnosis
- Medicine prescribed
- Date of admission

A small example might look like this:

| Patient ID | Name | Age | Gender | Diagnosis |
| --- | --- | --- | --- | --- |
| P101 | Rahul | 25 | Male | Fever |
| P102 | Priya | 32 | Female | Diabetes |
| P103 | Aman | 45 | Male | Hypertension |
| P104 | Neha | 29 | Female | Fever |

This is called **structured data** because information is organised into rows and columns.

Now imagine answering these questions :

- What is the average age of all patients?
- How many patients have diabetes?
- Which diagnosis appears most frequently?
- How many patients are older than 40?
- What is the average weight of male and female patients?

For a small table, we can calculate these values manually. But for thousands of records, manual calculations become difficult and time-consuming.

This is where Pandas becomes useful.

## **Definition**

Pandas is a powerful and popular Python library used for **data manipulation and data analysis**.

In simple words, Pandas helps us organise, access, modify, clean and analyse structured data.

### **What is data manipulation?**

Data manipulation means changing or organising data according to our requirements.

Examples:

- Adding a new column called `BMI`.
- Removing an unnecessary column.
- Correcting an incorrect age value.
- Changing a column's data type.
- Combining patient records with laboratory records.
- Selecting only the records we need.

### **What is data analysis?**

Data analysis means examining data to understand useful information from it.

Examples:

- Finding the average patient age.
- Counting patients by diagnosis.
- Finding the most frequently prescribed medicine.
- Comparing medicine sales across different months.
- Calculating average glucose levels.

**Important:** Pandas performs calculations and helps organise information. It does not independently decide whether a medical result is clinically correct. Clinical conclusions require appropriate medical knowledge and standards.

## **2.1 Why Do We Need Pandas?**

You already know Python lists and dictionaries.

Suppose we have five patient ages:

```
patient_ages = [25, 32, 45, 29, 38]

average_age = sum(patient_ages) / len(patient_ages)

print(average_age)
```

Output:

```
33.8
```

This is simple Python and works correctly.

But imagine we have 50,000 patients and 20 columns.

We may need to:

- Read information from Excel.
- Find patients with a particular diagnosis.
- Calculate average age by gender.
- Find missing laboratory results.
- Remove duplicate records.
- Compare medicine sales.
- Combine multiple files.

We can write these operations using basic Python, but the code becomes lengthy.

Pandas provides ready-made functions to perform these tasks more easily.

## **2.2 Where Is Pandas Used?**

| Field | Example |
| --- | --- |
| Healthcare | Analysing patient records |
| Pharmaceutical research | Analysing clinical trial data |
| Medical laboratories | Working with blood test results |
| Pharmacy management | Analysing medicine inventory |
| Drug discovery | Preparing experimental datasets |
| Data Science | Exploring and preparing datasets |
| Machine Learning | Preparing data before model training |

# **3. Importing Pandas**

A library contains reusable code written by developers. We import a library to use its functionality in our program.

In Google Colab, Pandas is already installed.

```
import pandas as pd
```

Understand each part:

| Code | Meaning |
| --- | --- |
| `import` | Loads a library |
| `pandas` | Name of the library |
| `as` | Gives the library another name |
| `pd` | Common short name for Pandas |

We use `pd` because writing `pandas` every time would be inconvenient.

From now on, use:

```
import pandas as pd
```

# **4. Understanding Pandas Data Structures**

Pandas mainly provides two important data structures:

1. Series
2. DataFrame

Before learning their syntax, understand the difference.

Imagine this table:

| Patient ID | Name | Age | Weight |
| --- | --- | --- | --- |
| P101 | Rahul | 25 | 65 |
| P102 | Priya | 32 | 58 |
| P103 | Aman | 45 | 72 |

If we select only the Age column, we get:

```
25
32
45
```

This single column can be represented using a Pandas Series.

The complete table can be represented using a Pandas DataFrame.

| Series | DataFrame |
| --- | --- |
| One-dimensional | Two-dimensional |
| Similar to one column | Similar to a complete table |
| Contains one sequence of values | Contains multiple columns |
| Has an index | Has row indexes and column labels |

Remember:

- **Series = One-dimensional labelled data.**
- **DataFrame = Two-dimensional labelled table.**

# **5. Pandas Series**

A Series is a one-dimensional labelled data structure in Pandas.

One-dimensional means that values are arranged in a single sequence.

## **5.1 Creating a Series**

```
import pandas as pd

patient_ages = pd.Series([25, 32, 45, 29, 38])

print(patient_ages)
```

Output:

```
0    25
1    32
2    45
3    29
4    38
dtype: int64
```

Let's understand this output:

| Output | Meaning |
| --- | --- |
| 0, 1, 2, 3, 4 | Index labels |
| 25, 32, 45, 29, 38 | Actual values |
| `dtype: int64` | Data type of the values |

Notice that we provided only five values, but Pandas automatically created index labels starting from zero.

## **5.2 What Is an Index?**

An index is a label used to identify a particular value in a Series or a row in a DataFrame.

| Index | Age |
| --- | --- |
| 0 | 25 |
| 1 | 32 |
| 2 | 45 |
| 3 | 29 |
| 4 | 38 |

We can access values using their index labels.

```
print(patient_ages.loc[0])
print(patient_ages.loc[2])
```

Output:

```
25
45
```

Here, `.loc[]` accesses data using index labels.

## **5.3 Creating a Series with Custom Index Labels**

Default indexes such as 0, 1 and 2 may not be meaningful in a patient dataset.

We can provide patient IDs as index labels.

```
patient_ages = pd.Series(
    [25, 32, 45, 29],
    index=["P101", "P102", "P103", "P104"]
)

print(patient_ages)
```

Output:

```
P101    25
P102    32
P103    45
P104    29
dtype: int64
```

Now we can access a patient's age using their patient ID.

```
print(patient_ages.loc["P103"])
```

Output:

```
45
```

Here:

- `P103` is the index label.
- `45` is the corresponding value.

## **5.4 Creating a Series from a Dictionary**

You already know that a Python dictionary stores key-value pairs.

```
patient_ages = {
    "P101": 25,
    "P102": 32,
    "P103": 45
}

age_series = pd.Series(patient_ages)

print(age_series)
```

Output:

```
P101    25
P102    32
P103    45
dtype: int64
```

Notice:

- Dictionary keys become Series indexes.
- Dictionary values become Series values.

## **5.5 Important Series Properties**

```
patient_ages = pd.Series(
    [25, 32, 45, 29, 38],
    index=["P101", "P102", "P103", "P104", "P105"]
)

print(patient_ages.values)
print(patient_ages.index)
print(patient_ages.dtype)
print(patient_ages.shape)
print(patient_ages.size)
```

Output:

```
[25 32 45 29 38]

Index(['P101', 'P102', 'P103', 'P104', 'P105'], dtype='object')

int64

(5,)

5
```

| Property | Meaning |
| --- | --- |
| `values` | Returns stored values |
| `index` | Returns index labels |
| `dtype` | Shows the data type |
| `shape` | Shows dimensions |
| `size` | Returns total elements |

Why does `shape` show `(5,)`?

Because a Series has one dimension containing five elements.

## **5.6 Basic Series Calculations**

```
patient_ages = pd.Series([25, 32, 45, 29, 38])

print(patient_ages.mean())
print(patient_ages.max())
print(patient_ages.min())
print(patient_ages.sum())
print(patient_ages.count())
```

Output:

```
33.8
45
25
169
5
```

| Method | Meaning |
| --- | --- |
| `mean()` | Calculates average |
| `max()` | Finds highest value |
| `min()` | Finds lowest value |
| `sum()` | Adds all values |
| `count()` | Counts non-missing values |

# **6. Pandas DataFrame**

A DataFrame is a two-dimensional labelled data structure.

It stores information in rows and columns, similar to an Excel spreadsheet.

For example:

| Patient ID | Name | Age | Gender | Weight |
| --- | --- | --- | --- | --- |
| P101 | Rahul | 25 | Male | 65 |
| P102 | Priya | 32 | Female | 58 |
| P103 | Aman | 45 | Male | 72 |
| P104 | Neha | 29 | Female | 54 |

Here:

- Each row represents one patient.
- Each column represents one attribute.
- The leftmost numbers are the row indexes.

## **6.1 Creating a DataFrame Using a Dictionary**

```
patient_data = {
    "Patient_ID": ["P101", "P102", "P103", "P104"],
    "Name": ["Rahul", "Priya", "Aman", "Neha"],
    "Age": [25, 32, 45, 29],
    "Gender": ["Male", "Female", "Male", "Female"],
    "Weight": [65, 58, 72, 54]
}

patients = pd.DataFrame(patient_data)

print(patients)
```

Output:

```
  Patient_ID   Name  Age  Gender  Weight
0       P101  Rahul   25    Male      65
1       P102  Priya   32  Female      58
2       P103   Aman   45    Male      72
3       P104   Neha   29  Female      54
```

Understand the code:

1. We created a Python dictionary.
2. Each dictionary key represents a column name.
3. Each list contains the values for that column.
4. `pd.DataFrame()` converts the dictionary into a DataFrame.
5. `print()` displays the result.

**Important rule:** All column lists must have the same number of values when creating a DataFrame from lists.

Incorrect:

```
data = {
    "Name": ["Rahul", "Priya", "Aman"],
    "Age": [25, 32]
}

df = pd.DataFrame(data)
```

This produces an error because the columns have different lengths.

Correct:

```
data = {
    "Name": ["Rahul", "Priya", "Aman"],
    "Age": [25, 32, 45]
}

df = pd.DataFrame(data)

print(df)
```

## **6.2 Creating a DataFrame with a Custom Index**

```
patients = pd.DataFrame(
    {
        "Name": ["Rahul", "Priya", "Aman", "Neha"],
        "Age": [25, 32, 45, 29],
        "Weight": [65, 58, 72, 54]
    },
    index=["P101", "P102", "P103", "P104"]
)

print(patients)
```

Output:

```
       Name  Age  Weight
P101  Rahul   25      65
P102  Priya   32      58
P103   Aman   45      72
P104   Neha   29      54
```

Now patient IDs are the row labels.

# **7. Understanding DataFrame Properties**

Use this dataset:

```
patients = pd.DataFrame({
    "Patient_ID": ["P101", "P102", "P103", "P104"],
    "Name": ["Rahul", "Priya", "Aman", "Neha"],
    "Age": [25, 32, 45, 29],
    "Gender": ["Male", "Female", "Male", "Female"],
    "Weight": [65, 58, 72, 54]
})
```

## **7.1** `shape`

```
print(patients.shape)
```

Output:

```
(4, 5)
```

The first number represents rows, and the second number represents columns.

- 4 rows = 4 patient records.
- 5 columns = 5 attributes.

## **7.2** `columns`

```
print(patients.columns)
```

Returns all column labels.

## **7.3** `index`

```
print(patients.index)
```

Returns row index labels.

## **7.4** `head()`

```
print(patients.head())
```

Displays the first five rows by default.

We can also specify how many rows we want:

```
print(patients.head(2))
```

Displays the first two rows.

## **7.5** `tail()`

```
print(patients.tail(2))
```

Displays the last two rows.

## **7.6** `size`

```
print(patients.size)
```

Output:

```
20
```

A DataFrame with four rows and five columns contains 20 data elements.

## **7.7** `dtypes`

```
print(patients.dtypes)
```

Shows the data type of every column.

For example:

```
Patient_ID    object
Name          object
Age            int64
Gender        object
Weight         int64
dtype: object
```

## **7.8** `info()`

```
patients.info()
```

This provides information such as:

- Number of rows.
- Number of columns.
- Column names.
- Non-null values.
- Data types.
- Memory usage.

## **7.9** `describe()`

```
print(patients.describe())
```

Provides statistical information for numerical columns.

It commonly displays:

| Statistic | Meaning |
| --- | --- |
| `count` | Number of available values |
| `mean` | Average |
| `std` | Standard deviation |
| `min` | Minimum |
| `25%` | First quartile |
| `50%` | Median |
| `75%` | Third quartile |
| `max` | Maximum |

For categorical columns:

```
print(patients.describe(include="object"))
```

This can show the number of values, unique values, most frequent value and its frequency.

# **8. Reading Real Data with Pandas**

Until now, we have manually created datasets using dictionaries.

But in real-world projects, data usually comes from external files.

Examples:

- Hospital patient records in CSV.
- Pharmacy inventory in Excel.
- Laboratory test reports in CSV.
- Clinical trial records in Excel.
- Medicine sales reports in spreadsheets.

Pandas allows us to read these files directly.

## **8.1 What Is a CSV File?**

CSV stands for **Comma-Separated Values**.

It is a file format used to store tabular data.

Example of CSV content:

```
Patient_ID,Name,Age,Gender,Diagnosis
P101,Rahul,25,Male,Fever
P102,Priya,32,Female,Diabetes
P103,Aman,45,Male,Hypertension
```

Each line represents a row, and commas separate the values.

CSV files are commonly used because they are simple and can be opened by Excel, Google Sheets and Python.

## **8.2 What Is an Excel File?**

Excel files store data in worksheets.

Common file extensions include:

- `.xlsx`
- `.xls`

An Excel workbook can contain multiple sheets.

For example:

- Sheet 1: Patient Records
- Sheet 2: Medicine Inventory
- Sheet 3: Laboratory Results

## **8.3 Uploading a File in Google Colab**

To upload a file:

1. Open Google Colab.
2. Click the folder icon on the left.
3. Click the upload icon.
4. Select your CSV or Excel file.
5. Wait for the upload to finish.

Now the file is available in the Colab working environment.

Alternatively, use:

```
from google.colab import files

uploaded_files = files.upload()
```

This opens a file selection window.

## **8.4 Reading a CSV File**

Suppose we uploaded a file named `patients.csv`.

healthcare_dataset.csv

```
import pandas as pd

patients = pd.read_csv("patients.csv")

print(patients)
```

Explanation:

- `pd` refers to Pandas.
- `read_csv()` is used to read CSV files.
- `"patients.csv"` is the filename.
- The resulting DataFrame is stored in `patients`.

We can now use all Pandas operations on this dataset.

## **8.5 Reading an Excel File**

```
patients = pd.read_excel("patients.xlsx")

print(patients)
```

Pandas uses `read_excel()` to read Excel files.

If Colab reports that an Excel-reading engine is missing, install the required package:

```
!pip install openpyxl
```

In normal Colab environments, you may already have what you need.

## **8.6 Reading a Specific Excel Sheet**

Suppose the workbook contains three sheets:

- Patients
- Medicines
- Laboratory

We can select a particular sheet.

```
patients = pd.read_excel(
    "hospital_data.xlsx",
    sheet_name="Patients"
)

print(patients)
```

We can check available sheet names:

```
excel_file = pd.ExcelFile("hospital_data.xlsx")

print(excel_file.sheet_names)
```

## **8.7 Important** `read_csv()` **Parameters**

### `usecols`

Used to read only selected columns.

```
patients = pd.read_csv(
    "patients.csv",
    usecols=["Name", "Age", "Diagnosis"]
)
```

This avoids loading unnecessary columns.

### `nrows`

Used to read only a specific number of rows.

```
patients = pd.read_csv(
    "patients.csv",
    nrows=100
)
```

Reads only the first 100 rows.

### `skiprows`

Used to skip rows while reading.

```
patients = pd.read_csv(
    "patients.csv",
    skiprows=2
)
```

### `na_values`

Used to tell Pandas which values should be treated as missing.

```
patients = pd.read_csv(
    "patients.csv",
    na_values=["NA", "Not Available", "-"]
)
```

### `index_col`

Used to select a column as the DataFrame index.

```
patients = pd.read_csv(
    "patients.csv",
    index_col="Patient_ID"
)
```

## **8.8 The Correct Workflow After Reading a Dataset**

Never start analysing an unfamiliar dataset immediately.

First understand what it contains.

```
import pandas as pd

df = pd.read_csv("patients.csv")

print(df.head())
print(df.tail())
print(df.shape)
print(df.columns)
print(df.dtypes)
df.info()
print(df.describe(include="all"))
```

This gives us a basic understanding of the dataset.

**Teacher explanation:** Imagine receiving a patient's report. Before interpreting the results, we first check what information is present and whether anything is missing. We follow a similar process when exploring a dataset.

# **9. Selecting Columns from a DataFrame**

Now we will learn how to select the information we actually need.

Suppose a dataset contains:

| Patient_ID | Name | Age | Gender | Weight | Diagnosis |
| --- | --- | --- | --- | --- | --- |
| P101 | Rahul | 25 | Male | 65 | Fever |
| P102 | Priya | 32 | Female | 58 | Diabetes |
| P103 | Aman | 45 | Male | 72 | Hypertension |
| P104 | Neha | 29 | Female | 54 | Fever |
| P105 | Dev | 50 | Male | 80 | Diabetes |

Create it:

```
patients = pd.DataFrame({
    "Patient_ID": ["P101", "P102", "P103", "P104", "P105"],
    "Name": ["Rahul", "Priya", "Aman", "Neha", "Dev"],
    "Age": [25, 32, 45, 29, 50],
    "Gender": ["Male", "Female", "Male", "Female", "Male"],
    "Weight": [65, 58, 72, 54, 80],
    "Diagnosis": ["Fever", "Diabetes", "Hypertension", "Fever", "Diabetes"]
})
```

## **9.1 Selecting One Column**

```
print(patients["Name"])
```

Output:

```
0    Rahul
1    Priya
2     Aman
3     Neha
4      Dev
Name: Name, dtype: object
```

Here, `["Name"]` selects only the Name column.

The result is a Series.

## **9.2 Selecting Multiple Columns**

```
print(patients[["Name", "Age"]])
```

Output:

```
    Name  Age
0  Rahul   25
1  Priya   32
2   Aman   45
3   Neha   29
4    Dev   50
```

Notice the double square brackets.

- The outer brackets select DataFrame columns.
- The inner brackets contain a Python list of column names.

The result is a DataFrame.

## **9.3 Selecting All Columns Except One**

```
print(patients.drop(columns=["Weight"]))
```

This returns a DataFrame without the Weight column.

The original DataFrame remains unchanged unless we assign the result or use `inplace=True`.

# **10. Selecting Rows and Columns Using** `loc` **and** `iloc`

This is one of the most important topics in Pandas.

Sometimes we do not want an entire column or an entire dataset. We may want a specific patient record.

Pandas provides two important methods:

- `loc[]`
- `iloc[]`

## **10.1 What Is** `loc[]`**?**

`loc[]` is used to select data using index labels and column labels.

Syntax:

```
df.loc[row_label, column_label]
```

Example:

```
print(patients.loc[0, "Name"])
```

Output:

```
Rahul
```

Here:

- `0` is the row index label.
- `"Name"` is the column label.

Select a complete row:

```
print(patients.loc[0])
```

Select multiple rows:

```
print(patients.loc[0:2])
```

With `.loc[]`, the ending label is included when using a label slice.

Select particular rows and columns:

```
print(patients.loc[0:2, ["Name", "Age", "Diagnosis"]])
```

## **10.2 What Is** `iloc[]`**?**

`iloc[]` selects data using integer positions.

Syntax:

```
df.iloc[row_position, column_position]
```

Example:

```
print(patients.iloc[0, 1])
```

Output:

```
Rahul
```

Why?

- Row position `0` means the first row.
- Column position `1` means the second column.

Remember that Python indexing starts from zero.

Select the first row:

```
print(patients.iloc[0])
```

Select the first three rows:

```
print(patients.iloc[0:3])
```

Select the first two rows and first three columns:

```
print(patients.iloc[0:2, 0:3])
```

For `.iloc[]`, the ending position is excluded, just like Python slicing.

## **10.3 Difference Between** `loc` **and** `iloc`

| `loc[]` | `iloc[]` |
| --- | --- |
| Uses labels | Uses integer positions |
| Selects using index and column labels | Selects using row and column positions |
| Label-based selection | Position-based selection |
| Label slice generally includes the end | Position slice excludes the end |

Example with custom indexes:

```
df = pd.DataFrame(
    {
        "Name": ["Rahul", "Priya", "Aman"],
        "Age": [25, 32, 45]
    },
    index=["P101", "P102", "P103"]
)
```

Using labels:

```
print(df.loc["P102", "Name"])
```

Output:

```
Priya
```

Using positions:

```
print(df.iloc[1, 0])
```

Output:

```
Priya
```

Both return the same value, but they use different methods of selection.

# **11. Filtering DataFrame Records**

Filtering means selecting only those rows that satisfy a particular condition.

Imagine a hospital wants to find patients whose age is greater than 40.

Instead of manually checking every row, we can filter the DataFrame.

## **11.1 Filtering with One Condition**

```
result = patients[patients["Age"] > 40]

print(result)
```

Output:

| Patient_ID | Name | Age | Gender | Weight | Diagnosis |
| --- | --- | --- | --- | --- | --- |
| P103 | Aman | 45 | Male | 72 | Hypertension |
| P105 | Dev | 50 | Male | 80 | Diabetes |

Explanation:

```
patients["Age"] > 40
```

This compares every age with 40.

It produces a Boolean result:

```
0    False
1    False
2     True
3    False
4     True
```

Pandas keeps the rows where the condition is `True`.

## **11.2 Greater Than and Less Than**

```
patients[patients["Age"] > 30]
```

Finds patients older than 30.

```
patients[patients["Age"] < 30]
```

Finds patients younger than 30.

```
patients[patients["Age"] >= 30]
```

Finds patients aged 30 or above.

```
patients[patients["Age"] <= 30]
```

Finds patients aged 30 or below.

## **11.3 Equal To**

Use `==` to check equality.

```
patients[patients["Gender"] == "Female"]
```

Returns female patients.

**Remember:** `=` assigns a value, whereas `==` compares two values.

## **11.4 Not Equal To**

```
patients[patients["Diagnosis"] != "Fever"]
```

Returns patients whose diagnosis is not Fever.

## **11.5 Filtering with Multiple Conditions**

Suppose we want patients who:

- Are older than 30.
- Have diabetes.

We use the `&` operator.

```
result = patients[
    (patients["Age"] > 30) &
    (patients["Diagnosis"] == "Diabetes")
]

print(result)
```

Output:

```
  Patient_ID  Name  Age Gender  Weight Diagnosis
1       P102 Priya   32 Female      58  Diabetes
4       P105   Dev   50   Male      80  Diabetes
```

Important:

- `&` means AND.
- Both conditions must be true.
- Each condition should be placed inside parentheses.

## **11.6 Using OR**

Suppose we want patients diagnosed with either Fever or Diabetes.

```
result = patients[
    (patients["Diagnosis"] == "Fever") |
    (patients["Diagnosis"] == "Diabetes")
]

print(result)
```

Here `|` means OR.

At least one condition must be true.

## **11.7 Using NOT**

The `~` operator reverses a Boolean condition.

```
result = patients[
    ~(patients["Gender"] == "Male")
]

print(result)
```

This returns records where Gender is not Male.

## **11.8 Filtering Using** `isin()`

Suppose we want patients diagnosed with Fever or Diabetes.

```
result = patients[
    patients["Diagnosis"].isin(["Fever", "Diabetes"])
]

print(result)
```

`isin()` checks whether a value belongs to the supplied list.

It is useful when there are multiple possible values.

## **11.9 Filtering Using** `between()`

Suppose we want patients whose ages are between 25 and 40.

```
result = patients[
    patients["Age"].between(25, 40)
]

print(result)
```

By default, both boundary values are included.

## **11.10 Filtering Using** `query()`

Pandas also provides a readable way to filter data.

```
result = patients.query("Age > 30")

print(result)
```

Multiple conditions:

```
result = patients.query(
    "Age > 30 and Diagnosis == 'Diabetes'"
)

print(result)
```

`query()` can make some filtering expressions easier to read.

# **12. Sorting Data**

Sorting means arranging records in a particular order.

For example:

- Age from lowest to highest.
- Weight from highest to lowest.
- Medicine price from lowest to highest.

## **12.1 Sorting in Ascending Order**

```
result = patients.sort_values(by="Age")

print(result)
```

By default, sorting is ascending.

## **12.2 Sorting in Descending Order**

```
result = patients.sort_values(
    by="Age",
    ascending=False
)

print(result)
```

`ascending=False` arranges values from highest to lowest.

## **12.3 Sorting by Multiple Columns**

```
result = patients.sort_values(
    by=["Gender", "Age"],
    ascending=[True, False]
)

print(result)
```

This sorts:

1. Gender in ascending order.
2. Age in descending order within each gender.

# **13. Adding, Updating, Renaming and Deleting Columns**

A dataset may not contain all the information we need.

We can create new columns, update existing values and remove unnecessary columns.

## **13.1 Adding a New Column**

Suppose we want to add a column called Height.

```
patients["Height"] = [170, 160, 175, 155, 180]

print(patients)
```

A new Height column is created.

## **13.2 Creating a Column Using Existing Columns**

Suppose we have Weight and Height and want to calculate BMI.

BMI formula:

\[
BMI = \frac{Weight\ (kg)}{Height\ (m)^2}
\]

Our Height values are in centimetres, so we first convert them to metres.

```
patients["Height_M"] = patients["Height"] / 100

patients["BMI"] = (
    patients["Weight"] /
    (patients["Height_M"] ** 2)
)

print(patients[["Name", "Weight", "Height_M", "BMI"]])
```

Here:

- `/` performs division.
- `* 2` means power of 2.
- The calculation is performed for every row.

This is an example of creating a new column using existing columns.

**Clinical note:** BMI is only a screening measure and should not be treated as a complete clinical assessment.

## **13.3 Updating a Column**

```
patients["Weight"] = patients["Weight"] + 2
```

This adds 2 to every weight value in the column.

## **13.4 Updating a Specific Cell**

```
patients.loc[0, "Weight"] = 67

print(patients)
```

This updates the Weight value for the row with index label 0.

## **13.5 Renaming Columns**

```
patients = patients.rename(
    columns={
        "Patient_ID": "ID",
        "Weight": "Weight_KG"
    }
)

print(patients.columns)
```

We use `rename()` to change column names.

## **13.6 Deleting a Column**

```
patients = patients.drop(columns=["Height_M"])
```

This removes the selected column.

## **13.7 Deleting Multiple Columns**

```
patients = patients.drop(
    columns=["Height", "BMI"]
)
```

## **13.8 Deleting Rows**

```
patients = patients.drop(index=[0])
```

This removes the row whose index label is 0.

**Important:** Many Pandas operations return a new DataFrame. Assign the result back to a variable if you want to keep the change.

# **14. DataFrame Operations**

Pandas allows us to perform calculations directly on complete columns.

This is called vectorised operation.

Imagine that a pharmacy wants to calculate the total value of each medicine's stock.

Instead of using a Python loop for every medicine, we can multiply two columns directly.

Use this dataset:

```
medicines = pd.DataFrame({
    "Medicine": ["Paracetamol", "Amoxicillin", "Cetirizine", "ORS"],
    "Quantity": [100, 50, 75, 120],
    "Price": [2, 8, 5, 20]
})

print(medicines)
```

## **14.1 Arithmetic Operations**

### **Addition**

```
medicines["New_Quantity"] = medicines["Quantity"] + 10
```

Adds 10 to every quantity.

### **Subtraction**

```
medicines["Remaining"] = medicines["Quantity"] - 5
```

Subtracts 5 from every quantity.

### **Multiplication**

```
medicines["Stock_Value"] = (
    medicines["Quantity"] * medicines["Price"]
)

print(medicines)
```

Calculates stock value for each medicine.

### **Division**

```
medicines["Half_Quantity"] = medicines["Quantity"] / 2
```

Divides every quantity by 2.

### **Other useful operators**

| Operator | Meaning | Example |
| --- | --- | --- |
| `+` | Addition | `df["Age"] + 1` |
| `-` | Subtraction | `df["Age"] - 1` |
| `*` | Multiplication | `df["Quantity"] * 2` |
| `/` | Division | `df["Weight"] / 2` |
| `**` | Power | `df["Value"] ** 2` |
| `%` | Remainder | `df["Age"] % 2` |

## **14.2 Comparison Operations**

Comparison operations return Boolean values: `True` or `False`.

```
print(medicines["Quantity"] > 75)
```

Other examples:

```
medicines["Quantity"] >= 100
medicines["Price"] < 10
medicines["Quantity"] == 50
medicines["Price"] != 5
```

These results can be used for filtering.

## **14.3 Logical Operations**

```
result = medicines[
    (medicines["Quantity"] > 50) &
    (medicines["Price"] < 10)
]

print(result)
```

This selects medicines with quantity above 50 and price below 10.

## **14.4** `value_counts()`

This counts how many times each unique value appears.

```
patients["Diagnosis"].value_counts()
```

Example output:

```
Fever           2
Diabetes        2
Hypertension    1
```

Useful for understanding how frequently each diagnosis or medicine appears.

## **14.5** `unique()`

Returns the unique values in a column.

```
print(patients["Diagnosis"].unique())
```

Example:

```
['Fever' 'Diabetes' 'Hypertension']
```

## **14.6** `nunique()`

Returns the number of unique values.

```
print(patients["Diagnosis"].nunique())
```

Output:

```
3
```

Difference:

| Method | Result |
| --- | --- |
| `unique()` | Returns unique values |
| `nunique()` | Returns the number of unique values |
| `value_counts()` | Returns the frequency of each value |

# **15. String Operations**

Sometimes text data contains inconsistent formatting.

For example:

```
" fever "
"FEVER"
"Fever"
```

These values may represent the same diagnosis, but their formats are different.

Pandas provides string methods through `.str`.

Use this dataset:

```
data = pd.DataFrame({
    "Medicine": [
        " paracetamol ",
        "AMOXICILLIN",
        "Cetirizine",
        " paracetamol"
    ]
})
```

## **15.1** `str.lower()`

Converts text to lowercase.

```
data["Medicine"] = data["Medicine"].str.lower()

print(data)
```

## **15.2** `str.upper()`

Converts text to uppercase.

```
data["Medicine"] = data["Medicine"].str.upper()
```

## **15.3** `str.title()`

Converts the first letter of each word to uppercase.

```
data["Medicine"] = data["Medicine"].str.title()
```

## **15.4** `str.strip()`

Removes unnecessary spaces from the beginning and end.

```
data["Medicine"] = data["Medicine"].str.strip()
```

This is particularly useful when importing data from external files.

## **15.5** `str.contains()`

Finds rows where text contains a particular word or pattern.

```
result = data[
    data["Medicine"].str.contains(
        "para",
        case=False,
        na=False
    )
]

print(result)
```

Explanation:

- `"para"` is the text we want to find.
- `case=False` ignores uppercase/lowercase differences.
- `na=False` treats missing values as not matching.

## **15.6** `str.replace()`

Replaces one text value with another.

```
data["Medicine"] = data["Medicine"].str.replace(
    "para",
    "para"
)
```

The example above makes no visible change, but it demonstrates the syntax.

A useful example:

```
data["Medicine"] = data["Medicine"].str.replace(
    " ",
    "_"
)
```

Replaces spaces with underscores.

# **16. Handling Missing Values**

In real datasets, every row may not contain complete information.

For example:

| Patient_ID | Name | Age | Glucose |
| --- | --- | --- | --- |
| P101 | Rahul | 25 | 110 |
| P102 | Priya | 32 | NaN |
| P103 | Aman | 45 | 145 |
| P104 | Neha | NaN | 100 |

Here, some information is missing.

Pandas commonly represents missing numerical or unavailable values as `NaN`.

Missing values may occur because:

- A test was not performed.
- A value was not recorded.
- A file was entered incorrectly.
- Information was unavailable during data collection.

## **16.1 Creating a Dataset with Missing Values**

```
patients = pd.DataFrame({
    "Patient_ID": ["P101", "P102", "P103", "P104"],
    "Name": ["Rahul", "Priya", "Aman", "Neha"],
    "Age": [25, 32, 45, None],
    "Glucose": [110, None, 145, 100]
})

print(patients)
```

## **16.2** `isnull()` **and** `isna()`

Both methods identify missing values.

```
print(patients.isnull())
```

or:

```
print(patients.isna())
```

The result contains `True` wherever a value is missing.

## **16.3 Counting Missing Values**

```
print(patients.isnull().sum())
```

This tells us how many missing values exist in each column.

## **16.4 Checking Whether Any Value Is Missing**

```
print(patients.isnull().any())
```

Returns `True` for columns containing at least one missing value.

## **16.5** `notna()`

Identifies values that are not missing.

```
print(patients.notna())
```

## **16.6 Removing Missing Values Using** `dropna()`

```
cleaned_data = patients.dropna()

print(cleaned_data)
```

By default, `dropna()` removes rows containing at least one missing value.

We can remove rows only when every value is missing:

```
patients.dropna(how="all")
```

We can also remove rows where a particular column is missing:

```
patients.dropna(subset=["Age"])
```

## **16.7 Filling Missing Values Using** `fillna()`

Instead of deleting records, we may fill missing values.

```
patients["Age"] = patients["Age"].fillna(
    patients["Age"].mean()
)
```

This replaces missing Age values with the average Age.

For a categorical column:

```
patients["Diagnosis"] = patients["Diagnosis"].fillna(
    "Unknown"
)
```

## **16.8 Forward Fill and Backward Fill**

Forward fill uses the previous available value.

```
df = df.ffill()
```

Backward fill uses the next available value.

```
df = df.bfill()
```

These methods are more appropriate for certain ordered datasets, such as time-series records. They should not be applied blindly to patient measurements.

**Important teaching point:** Never automatically replace a missing medical measurement with an average without understanding why it is missing and whether that replacement is appropriate.

# **17. Duplicate Records**

A duplicate record means that the same information appears more than once.

Example:

| Patient_ID | Name | Age |
| --- | --- | --- |
| P101 | Rahul | 25 |
| P102 | Priya | 32 |
| P101 | Rahul | 25 |

Here, the record for P101 appears twice.

Duplicates can affect calculations and analysis.

## **17.1 Creating a Dataset with Duplicates**

```
data = pd.DataFrame({
    "Patient_ID": ["P101", "P102", "P101", "P103"],
    "Name": ["Rahul", "Priya", "Rahul", "Aman"],
    "Age": [25, 32, 25, 45]
})
```

## **17.2** `duplicated()`

```
print(data.duplicated())
```

Returns `True` for duplicate rows.

By default, Pandas marks later occurrences as duplicates.

## **17.3 Counting Duplicate Records**

```
print(data.duplicated().sum())
```

## **17.4** `drop_duplicates()`

```
cleaned_data = data.drop_duplicates()

print(cleaned_data)
```

Removes duplicate rows.

## **17.5 Checking Duplicates Based on One Column**

```
print(data.duplicated(subset=["Patient_ID"]))
```

This checks repeated Patient_ID values.

Remove duplicate patient IDs:

```
cleaned_data = data.drop_duplicates(
    subset=["Patient_ID"]
)
```

By default, the first occurrence is kept.

We can keep the last occurrence:

```
cleaned_data = data.drop_duplicates(
    subset=["Patient_ID"],
    keep="last"
)
```

**Important:** Two records with the same patient ID are not necessarily identical. Before removing them, understand whether they represent repeated measurements, different visits or genuine duplicate entries.

# **18. Data Types and Type Conversion**

Every column in a DataFrame has a data type.

Examples:

| Data | Possible data type |
| --- | --- |
| 25 | Integer |
| 65.5 | Float |
| Rahul | String/object |
| True | Boolean |
| 2026-11-19 | Datetime |

## **18.1 Checking Data Types**

```
print(df.dtypes)
```

## **18.2** `astype()`

Used to convert a column into another data type.

Example:

```
df["Age"] = df["Age"].astype(int)
```

This converts Age into integer values.

Convert a numerical column to string:

```
df["Patient_ID"] = df["Patient_ID"].astype(str)
```

**Important:** `astype(int)` fails if the column contains missing values or text that cannot be converted to integers. Check the data before conversion.

## **18.3** `pd.to_numeric()`

Useful when numbers are stored as text.

Suppose:

```
df = pd.DataFrame({
    "Age": ["25", "32", "45", "Unknown"]
})
```

Convert to numeric:

```
df["Age"] = pd.to_numeric(
    df["Age"],
    errors="coerce"
)
```

`errors="coerce"` converts values that cannot be interpreted as numbers into missing values.

## **18.4** `map()`

`map()` is used to transform values in a Series.

Example:

```
patients = pd.DataFrame({
    "Gender": ["Male", "Female", "Male", "Female"]
})

patients["Gender_Code"] = patients["Gender"].map({
    "Male": 1,
    "Female": 2
})

print(patients)
```

Output:

```
   Gender  Gender_Code
0    Male            1
1  Female            2
2    Male            1
3  Female            2
```

Here:

- Male becomes 1.
- Female becomes 2.

If a value does not match a dictionary key, the result is missing.

## **18.5** `replace()`

Used to replace specific values.

```
patients["Gender"] = patients["Gender"].replace({
    "Male": "M",
    "Female": "F"
})
```

Difference between `map()` and `replace()`:

| `map()` | `replace()` |
| --- | --- |
| Maps values according to a mapping | Replaces matching values |
| Unmapped values usually become missing | Unmatched values remain unchanged |
| Commonly used for value mapping | Commonly used for data correction |

## **18.6** `apply()`

`apply()` allows us to apply a function to a Series or DataFrame.

Example:

```
patients = pd.DataFrame({
    "Age": [20, 35, 50, 65]
})

def age_group(age):
    if age < 30:
        return "Young"
    elif age < 60:
        return "Middle"
    else:
        return "Senior"

patients["Age_Group"] = patients["Age"].apply(age_group)

print(patients)
```

Output:

```
   Age Age_Group
0   20     Young
1   35    Middle
2   50    Middle
3   65    Senior
```

Understand the process:

1. We define a function called `age_group`.
2. The function accepts one age value.
3. It checks the conditions.
4. It returns the appropriate category.
5. `apply()` runs the function for each value in the Age column.
6. The result is stored in a new column.

**Important:** `apply()` is useful for custom logic. For simple numerical and text operations, built-in Pandas methods are often more efficient and readable.

# **19. Conditional Column Creation,** `where()` **and** `mask()`

Sometimes we want to create a new column based on a condition.

## **19.1 Conditional Column Creation**

Suppose we want to classify medicine stock.

```
medicines = pd.DataFrame({
    "Medicine": ["Paracetamol", "Amoxicillin", "Cetirizine"],
    "Quantity": [100, 10, 45]
})

medicines["Stock_Status"] = medicines["Quantity"].apply(
    lambda quantity: "Low Stock" if quantity < 20 else "Available"
)

print(medicines)
```

Here:

- Quantity below 20 becomes Low Stock.
- Other quantities become Available.

## **19.2 Using** `where()`

`where()` keeps values that satisfy a condition and replaces values that do not satisfy it.

```
medicines["Stock_Check"] = medicines["Quantity"].where(
    medicines["Quantity"] >= 20,
    other=0
)

print(medicines)
```

If quantity is less than 20, the result becomes 0.

## **19.3 Using** `mask()`

`mask()` works in the opposite direction.

It replaces values where the condition is true.

```
medicines["Stock_Check"] = medicines["Quantity"].mask(
    medicines["Quantity"] < 20,
    other=0
)
```

In this example, quantities below 20 are replaced with 0.

# **20. Statistical Operations in Pandas**

Statistical operations help us understand numerical data.

In pharmaceutical and healthcare datasets, we may need to calculate:

- Average age.
- Average glucose level.
- Highest medicine price.
- Lowest recorded temperature.
- Total medicine quantity.
- Variation in laboratory measurements.

Consider:

```
lab_data = pd.DataFrame({
    "Patient_ID": ["P101", "P102", "P103", "P104", "P105"],
    "Glucose": [110, 125, 145, 100, 130],
    "Temperature": [98.6, 99.1, 100.2, 98.4, 99.5],
    "Weight": [65, 58, 72, 54, 80]
})
```

## **20.1 Mean**

Mean means average.

Formula:

\[
Mean = \frac{\text{Sum of all values}}{\text{Number of values}}
\]

```
print(lab_data["Glucose"].mean())
```

## **20.2 Median**

Median is the middle value after arranging data in order.

```
print(lab_data["Glucose"].median())
```

If there are an even number of values, the median is the average of the two middle values.

## **20.3 Mode**

Mode is the most frequently occurring value.

```
print(lab_data["Glucose"].mode())
```

There may be more than one mode.

## **20.4 Sum**

```
print(lab_data["Glucose"].sum())
```

Adds all glucose values.

## **20.5 Count**

```
print(lab_data["Glucose"].count())
```

Counts non-missing values.

## **20.6 Minimum and Maximum**

```
print(lab_data["Glucose"].min())
print(lab_data["Glucose"].max())
```

## **20.7 Standard Deviation**

Standard deviation measures how spread out the values are around the mean.

```
print(lab_data["Glucose"].std())
```

A larger standard deviation generally means the values are more spread out.

## **20.8 Variance**

Variance is another measure of data spread.

```
print(lab_data["Glucose"].var())
```

## **20.9 Summary of Statistical Functions**

| Function | Meaning |
| --- | --- |
| `mean()` | Average |
| `median()` | Middle value |
| `mode()` | Most frequent value |
| `sum()` | Total |
| `count()` | Number of non-missing values |
| `min()` | Smallest value |
| `max()` | Largest value |
| `std()` | Standard deviation |
| `var()` | Variance |
| `quantile()` | Calculates a specified percentile |

Example:

```
print(lab_data["Glucose"].quantile(0.25))
print(lab_data["Glucose"].quantile(0.75))
```

These calculate the 25th and 75th percentiles.

# **21. GroupBy in Pandas**

This is one of the most useful concepts for data analysis.

Imagine a hospital has 1,000 patient records.

We want to answer:

- What is the average age of male patients?
- What is the average age of female patients?
- How many patients have each diagnosis?
- What is the average glucose level for each diagnosis?

Instead of manually separating the data, we can use `groupby()`.

## **21.1 What Is GroupBy?**

`groupby()` divides data into groups based on one or more columns.

We can then perform calculations on each group.

A simple way to understand it:

**Split → Apply → Combine**

1. Split: Divide records into groups.
2. Apply: Perform calculations on each group.
3. Combine: Display the results together.

Use this dataset:

```
patients = pd.DataFrame({
    "Name": ["Rahul", "Priya", "Aman", "Neha", "Dev", "Riya"],
    "Gender": ["Male", "Female", "Male", "Female", "Male", "Female"],
    "Age": [25, 32, 45, 29, 50, 35],
    "Diagnosis": ["Fever", "Diabetes", "Hypertension", "Fever", "Diabetes", "Fever"],
    "Glucose": [110, 150, 130, 105, 160, 115]
})
```

## **21.2 Grouping by One Column**

```
result = patients.groupby("Gender")

print(result)
```

This creates a GroupBy object. It does not yet display a useful summary.

We need to apply an operation.

## **21.3 Average Age by Gender**

```
result = patients.groupby("Gender")["Age"].mean()

print(result)
```

This calculates average age separately for each gender group.

## **21.4 Counting Patients by Gender**

```
result = patients.groupby("Gender")["Name"].count()

print(result)
```

This counts the number of records in each gender group, assuming Name is present for each record.

A more direct alternative is:

```
print(patients.groupby("Gender").size())
```

`size()` counts rows in each group.

## **21.5 Grouping by Diagnosis**

```
result = patients.groupby("Diagnosis")["Glucose"].mean()

print(result)
```

This calculates average glucose values for each diagnosis group.

## **21.6 Multiple Aggregations**

Sometimes we need more than one calculation.

For example, for each diagnosis, we want:

- Number of patients.
- Average age.
- Highest glucose.
- Lowest glucose.

We can use `agg()`.

```
result = patients.groupby("Diagnosis").agg({
    "Age": ["mean", "min", "max"],
    "Glucose": ["mean", "min", "max"],
    "Name": "count"
})

print(result)
```

This performs multiple calculations for each group.

## **21.7 Grouping by Multiple Columns**

Suppose we want to group patients by Gender and Diagnosis.

```
result = patients.groupby(
    ["Gender", "Diagnosis"]
)["Glucose"].mean()

print(result)
```

Pandas creates groups using both columns.

## **21.8 Named Aggregation**

Named aggregation allows us to give meaningful names to result columns.

```
result = patients.groupby("Diagnosis").agg(
    Average_Age=("Age", "mean"),
    Average_Glucose=("Glucose", "mean"),
    Patient_Count=("Name", "count")
)

print(result)
```

This produces cleaner column names.

**When should we use GroupBy?**

Use it when you want to compare or summarise data by categories such as:

- Gender.
- Diagnosis.
- Medicine.
- Department.
- Trial group.
- Product category.

# **22. Pivot Tables in Pandas**

A pivot table is used to summarise data and compare values across different categories.

You may have seen pivot tables in Microsoft Excel.

Pandas provides the `pivot_table()` function to create similar summaries using Python.

## **22.1 Why Do We Need Pivot Tables?**

Imagine a pharmaceutical company records medicine sales.

It has hundreds of sales records.

The company wants to know:

- How much Paracetamol was sold in each city?
- How much Amoxicillin was sold in each city?
- What is the total quantity sold for each medicine?
- What is the average sale value by city?

A normal DataFrame contains individual transactions.

A pivot table converts those individual records into a summarised table.

## **22.2 Create a Sales Dataset**

```
sales = pd.DataFrame({
    "City": ["Delhi", "Delhi", "Mumbai", "Mumbai", "Delhi", "Mumbai", "Delhi", "Mumbai"],
    "Medicine": ["Paracetamol", "Amoxicillin", "Paracetamol", "Amoxicillin", "Cetirizine", "Cetirizine", "Paracetamol", "Amoxicillin"],
    "Quantity": [100, 50, 150, 70, 80, 90, 120, 60],
    "Sales": [200, 400, 300, 560, 400, 450, 240, 480]
})

print(sales)
```

## **22.3 Basic Pivot Table**

```
pivot = pd.pivot_table(
    sales,
    values="Quantity",
    index="City",
    columns="Medicine"
)

print(pivot)
```

Let's understand the arguments:

| Argument | Meaning |
| --- | --- |
| `sales` | DataFrame we want to summarise |
| `values` | Column whose values we want to calculate |
| `index` | Column used for rows |
| `columns` | Column used for output columns |

By default, `pivot_table()` calculates the mean.

So this example displays average quantity for each city and medicine combination.

## **22.4 Calculating Total Quantity**

```
pivot = pd.pivot_table(
    sales,
    values="Quantity",
    index="City",
    columns="Medicine",
    aggfunc="sum"
)

print(pivot)
```

Here:

- `aggfunc="sum"` means calculate the total.
- `index="City"` creates city rows.
- `columns="Medicine"` creates medicine columns.

## **22.5 Calculating Average Sales**

```
pivot = pd.pivot_table(
    sales,
    values="Sales",
    index="City",
    columns="Medicine",
    aggfunc="mean"
)

print(pivot)
```

This calculates average sales for each city-medicine combination.

## **22.6 Multiple Aggregation Functions**

```
pivot = pd.pivot_table(
    sales,
    values="Quantity",
    index="City",
    columns="Medicine",
    aggfunc=["sum", "mean", "max"]
)

print(pivot)
```

This produces multiple summaries:

- Total quantity.
- Average quantity.
- Maximum quantity.

## **22.7 Pivot Table with Multiple Index Columns**

```
pivot = pd.pivot_table(
    sales,
    values="Sales",
    index=["City", "Medicine"],
    aggfunc="sum"
)

print(pivot)
```

Here we use both City and Medicine as row groupings.

## **22.8 Handling Missing Combinations with** `fill_value`

Some cities may not have sales for every medicine.

Pandas may show missing values for those combinations.

We can replace missing summary values with zero:

```
pivot = pd.pivot_table(
    sales,
    values="Quantity",
    index="City",
    columns="Medicine",
    aggfunc="sum",
    fill_value=0
)

print(pivot)
```

## **22.9 Adding Grand Totals with** `margins`

```
pivot = pd.pivot_table(
    sales,
    values="Quantity",
    index="City",
    columns="Medicine",
    aggfunc="sum",
    fill_value=0,
    margins=True
)

print(pivot)
```

`margins=True` adds totals for rows and columns.

### **Pivot Table Syntax Summary**

```
pd.pivot_table(
    data,
    values="column_to_calculate",
    index="row_group",
    columns="column_group",
    aggfunc="sum",
    fill_value=0,
    margins=True
)
```

| Argument | Purpose |
| --- | --- |
| `data` | Original DataFrame |
| `values` | Column to summarise |
| `index` | Row categories |
| `columns` | Column categories |
| `aggfunc` | Calculation to perform |
| `fill_value` | Value used for missing combinations |
| `margins` | Adds totals |

**When should we use a pivot table?**

Use it when you want a compact summary comparing two or more categories.

Examples:

- Medicine quantity by city.
- Sales by month and product.
- Average laboratory result by treatment group.
- Patient count by gender and diagnosis.

# **23. Crosstab in Pandas**

`crosstab()` is another useful Pandas function for summarising data.

Crosstab stands for **cross-tabulation**.

It creates a frequency table that shows how often combinations of categories occur.

## **23.1 Why Do We Need Crosstab?**

Imagine a clinical research dataset.

We want to understand:

- How many male patients have diabetes?
- How many female patients have diabetes?
- How many patients have fever?
- How many patients belong to each gender and diagnosis combination?

We can answer these questions using `pd.crosstab()`.

## **23.2 Create a Patient Dataset**

```
patients = pd.DataFrame({
    "Patient_ID": ["P101", "P102", "P103", "P104", "P105", "P106", "P107", "P108"],
    "Gender": ["Male", "Female", "Male", "Female", "Male", "Female", "Male", "Female"],
    "Diagnosis": ["Diabetes", "Fever", "Fever", "Diabetes", "Hypertension", "Fever", "Diabetes", "Hypertension"]
})

print(patients)
```

## **23.3 Basic Crosstab**

```
result = pd.crosstab(
    patients["Gender"],
    patients["Diagnosis"]
)

print(result)
```

Explanation:

- First argument: Gender becomes the rows.
- Second argument: Diagnosis becomes the columns.
- Each cell contains the number of records for that combination.

## **23.4 Understanding the Output**

A cross-tabulation might look like this:

| Gender | Diabetes | Fever | Hypertension |
| --- | --- | --- | --- |
| Female | 1 | 2 | 1 |
| Male | 2 | 1 | 1 |

Read the table like this:

- Two male records have Diabetes.
- One female record has Diabetes.
- Two female records have Fever.
- One male record has Hypertension.

## **23.5 Adding Row and Column Totals**

```
result = pd.crosstab(
    patients["Gender"],
    patients["Diagnosis"],
    margins=True
)

print(result)
```

`margins=True` adds row and column totals.

## **23.6 Crosstab with Percentages**

Sometimes counts are not enough. We want percentages.

```
result = pd.crosstab(
    patients["Gender"],
    patients["Diagnosis"],
    normalize="index"
) * 100

print(result)
```

`normalize="index"` calculates percentages within each row.

Other options:

```
pd.crosstab(
    patients["Gender"],
    patients["Diagnosis"],
    normalize="columns"
)
```

This calculates percentages within each column.

```
pd.crosstab(
    patients["Gender"],
    patients["Diagnosis"],
    normalize="all"
)
```

This calculates percentages across the entire table.

## **23.7 Crosstab with Another Numerical Column**

Suppose we want to calculate the average glucose level for each Gender-Diagnosis combination.

```
patients = pd.DataFrame({
    "Gender": ["Male", "Female", "Male", "Female", "Male", "Female"],
    "Diagnosis": ["Diabetes", "Fever", "Fever", "Diabetes", "Diabetes", "Fever"],
    "Glucose": [150, 105, 110, 145, 160, 115]
})

result = pd.crosstab(
    patients["Gender"],
    patients["Diagnosis"],
    values=patients["Glucose"],
    aggfunc="mean"
)

print(result)
```

Here:

- `values` specifies the numerical data to calculate.
- `aggfunc="mean"` calculates the average.

### **Difference Between GroupBy, Pivot Table and Crosstab**

| GroupBy | Pivot Table | Crosstab |
| --- | --- | --- |
| Groups records and performs calculations | Creates a summarised table with row and column categories | Creates a frequency table of category combinations |
| Useful for grouped summaries | Useful for comparisons across categories | Useful for counting category combinations |
| Uses `groupby()` | Uses `pd.pivot_table()` | Uses `pd.crosstab()` |

A simple way to remember:

- GroupBy: Group and calculate.
- Pivot table: Summarise and compare.
- Crosstab: Count category combinations.

# **24. Combining Multiple DataFrames**

In real projects, information is often stored in different files.

For example:

**File 1 – Patient Information**

| Patient_ID | Name | Age |
| --- | --- | --- |
| P101 | Rahul | 25 |
| P102 | Priya | 32 |
| P103 | Aman | 45 |

**File 2 – Laboratory Information**

| Patient_ID | Glucose |
| --- | --- |
| P101 | 110 |
| P102 | 150 |
| P103 | 130 |

We may want to combine these datasets.

Pandas provides:

- `concat()`
- `merge()`

## **24.1** `concat()`

`concat()` combines DataFrames along rows or columns.

### **Combining Rows**

```
df1 = pd.DataFrame({
    "Name": ["Rahul", "Priya"],
    "Age": [25, 32]
})

df2 = pd.DataFrame({
    "Name": ["Aman", "Neha"],
    "Age": [45, 29]
})

result = pd.concat([df1, df2])

print(result)
```

This places the rows of `df2` below the rows of `df1`.

### **Resetting the Index**

```
result = pd.concat(
    [df1, df2],
    ignore_index=True
)

print(result)
```

`ignore_index=True` creates a new continuous index.

### **Combining Columns**

```
result = pd.concat(
    [df1, df2],
    axis=1
)

print(result)
```

`axis=1` combines DataFrames horizontally, side by side.

Remember:

| Axis | Meaning |
| --- | --- |
| `axis=0` | Combine rows vertically |
| `axis=1` | Combine columns horizontally |

## **24.2** `merge()`

`merge()` combines DataFrames using a common column or key.

Example:

```
patients = pd.DataFrame({
    "Patient_ID": ["P101", "P102", "P103"],
    "Name": ["Rahul", "Priya", "Aman"],
    "Age": [25, 32, 45]
})

lab_results = pd.DataFrame({
    "Patient_ID": ["P101", "P102", "P103"],
    "Glucose": [110, 150, 130],
    "Cholesterol": [180, 210, 190]
})
```

Both datasets contain Patient_ID.

We can combine them:

```
result = pd.merge(
    patients,
    lab_results,
    on="Patient_ID"
)

print(result)
```

Here:

- First DataFrame contains patient details.
- Second DataFrame contains laboratory results.
- `on="Patient_ID"` tells Pandas to match records using Patient_ID.

## **24.3 Types of Merge**

### **Inner Join**

Returns only matching records from both DataFrames.

```
pd.merge(
    patients,
    lab_results,
    on="Patient_ID",
    how="inner"
)
```

### **Left Join**

Returns all records from the left DataFrame and matching records from the right DataFrame.

```
pd.merge(
    patients,
    lab_results,
    on="Patient_ID",
    how="left"
)
```

### **Right Join**

Returns all records from the right DataFrame and matching records from the left DataFrame.

```
pd.merge(
    patients,
    lab_results,
    on="Patient_ID",
    how="right"
)
```

### **Outer Join**

Returns all records from both DataFrames. Non-matching values are represented as missing.

```
pd.merge(
    patients,
    lab_results,
    on="Patient_ID",
    how="outer"
)
```

### **Join Types Summary**

| Join | What it returns |
| --- | --- |
| Inner | Only matching keys |
| Left | All left records and matching right records |
| Right | All right records and matching left records |
| Outer | All records from both DataFrames |

**Important:** Before merging, check whether the joining key is unique when you expect one row per patient. If a key appears multiple times in both datasets, a merge can produce multiple combinations and increase the number of rows.

# **25. Date and Time Operations**

Dates are important in pharmaceutical and healthcare datasets.

Examples:

- Patient admission date.
- Medicine purchase date.
- Medicine expiry date.
- Laboratory test date.
- Clinical trial visit date.
- Prescription date.

Pandas provides date and time functionality to work with these values.

## **25.1 Creating a Dataset with Dates**

```
data = pd.DataFrame({
    "Patient_ID": ["P101", "P102", "P103"],
    "Test_Date": ["2026-01-10", "2026-02-15", "2026-03-20"]
})

print(data)
```

At this stage, the dates may be stored as text.

## **25.2 Converting Text into Datetime**

```
data["Test_Date"] = pd.to_datetime(data["Test_Date"])

print(data.dtypes)
```

`pd.to_datetime()` converts suitable date values into Pandas datetime data.

## **25.3 Extracting Year**

```
data["Year"] = data["Test_Date"].dt.year
```

## **25.4 Extracting Month**

```
data["Month"] = data["Test_Date"].dt.month
```

## **25.5 Extracting Day**

```
data["Day"] = data["Test_Date"].dt.day
```

## **25.6 Extracting Day Name**

```
data["Day_Name"] = data["Test_Date"].dt.day_name()
```

## **25.7 Filtering by Date**

```
result = data[
    data["Test_Date"] >= "2026-02-01"
]

print(result)
```

## **25.8 Calculating Date Differences**

Suppose we have admission and discharge dates.

```
patients = pd.DataFrame({
    "Patient_ID": ["P101", "P102", "P103"],
    "Admission_Date": ["2026-01-01", "2026-01-05", "2026-01-10"],
    "Discharge_Date": ["2026-01-04", "2026-01-09", "2026-01-15"]
})

patients["Admission_Date"] = pd.to_datetime(
    patients["Admission_Date"]
)

patients["Discharge_Date"] = pd.to_datetime(
    patients["Discharge_Date"]
)

patients["Stay_Days"] = (
    patients["Discharge_Date"] -
    patients["Admission_Date"]
).dt.days

print(patients)
```

This calculates the difference in days between the two dates.

# **26. Working with Indexes**

We have already learned that an index identifies rows.

Pandas provides functions to manage indexes.

## **26.1** `set_index()`

Used to make an existing column the DataFrame index.

```
patients = patients.set_index("Patient_ID")

print(patients)
```

## **26.2** `reset_index()`

Used to convert the current index back into a normal column and create a default index.

```
patients = patients.reset_index()

print(patients)
```

## **26.3 Checking the Index**

```
print(patients.index)
```

Remember that indexes are labels used for identifying rows. They are not necessarily unique unless you enforce uniqueness yourself.

# **27. Exporting Data to CSV and Excel**

After analysing data, we may want to save the results.

Pandas provides functions to export DataFrames.

## **27.1 Exporting to CSV**

```
patients.to_csv(
    "analysed_patients.csv",
    index=False
)
```

`index=False` prevents Pandas from adding the DataFrame index as an extra column.

## **27.2 Exporting to Excel**

```
patients.to_excel(
    "analysed_patients.xlsx",
    index=False
)
```

If needed, install the Excel engine:

```
!pip install openpyxl
```

## **27.3 Downloading Files from Google Colab**

```
from google.colab import files

files.download("analysed_patients.csv")
```

For Excel:

```
files.download("analysed_patients.xlsx")
```

# **28. Complete Practical Project – Pharmaceutical Data Analysis**

Now we will combine the concepts we have learned.

The objective is to work with a dataset containing patient information, laboratory results and diagnosis details.

**Important:** The dataset below is fictional classroom data. It is not real patient data and must not be used for medical decisions.

## **28.1 Project Objective**

We want to analyse:

1. Patient records.
2. Age and gender distribution.
3. Diagnosis frequency.
4. Average glucose level.
5. Missing values.
6. Duplicate records.
7. Group-wise statistics.
8. Pivot tables.
9. Crosstabs.
10. Exporting the final dataset.

## **28.2 Step 1 – Import Pandas**

```
import pandas as pd
```

## **28.3 Step 2 – Create the Dataset**

```
patient_data = {
    "Patient_ID": [
        "P101", "P102", "P103", "P104", "P105",
        "P106", "P107", "P108", "P109", "P110",
        "P111", "P112"
    ],

    "Name": [
        "Rahul", "Priya", "Aman", "Neha", "Dev",
        "Riya", "Karan", "Anjali", "Vikas", "Meera",
        "Arjun", "Sneha"
    ],

    "Age": [
        25, 32, 45, 29, 50,
        35, 41, 27, 55, 38,
        48, 31
    ],

    "Gender": [
        "Male", "Female", "Male", "Female", "Male",
        "Female", "Male", "Female", "Male", "Female",
        "Male", "Female"
    ],

    "Diagnosis": [
        "Fever", "Diabetes", "Hypertension", "Fever",
        "Diabetes", "Fever", "Hypertension", "Diabetes",
        "Diabetes", "Fever", "Hypertension", "Diabetes"
    ],

    "Glucose": [
        110, 150, 130, 105, 160,
        115, 140, 155, 170, 108,
        135, 148
    ],

    "Weight": [
        65, 58, 72, 54, 80,
        60, 75, 56, 82, 62,
        78, 57
    ],

    "Test_Date": [
        "2026-01-05", "2026-01-08", "2026-01-10",
        "2026-01-15", "2026-01-20", "2026-01-25",
        "2026-02-01", "2026-02-05", "2026-02-10",
        "2026-02-15", "2026-02-20", "2026-02-25"
    ]
}

patients = pd.DataFrame(patient_data)

print(patients)
```

## **28.4 Step 3 – Inspect the Dataset**

```
print(patients.head())
print(patients.shape)
print(patients.columns)
print(patients.dtypes)

patients.info()
```

Ask students:

- How many patient records are present?
- How many columns are present?
- Which columns contain numerical data?
- Which columns contain text?
- Which column contains dates?

## **28.5 Step 4 – Calculate Basic Statistics**

```
print(patients["Age"].mean())
print(patients["Glucose"].mean())
print(patients["Weight"].mean())
```

Ask students:

- What is the average age?
- What is the average glucose value?
- What is the average weight?

## **28.6 Step 5 – Count Diagnoses**

```
print(patients["Diagnosis"].value_counts())
```

This tells us how frequently each diagnosis appears in this fictional dataset.

## **28.7 Step 6 – Filter Patients Above 40**

```
result = patients[
    patients["Age"] > 40
]

print(result)
```

Ask students to explain why only certain rows are returned.

## **28.8 Step 7 – Filter Patients with Diabetes**

```
result = patients[
    patients["Diagnosis"] == "Diabetes"
]

print(result)
```

## **28.9 Step 8 – Filter Using Multiple Conditions**

Find patients older than 40 with Diabetes.

```
result = patients[
    (patients["Age"] > 40) &
    (patients["Diagnosis"] == "Diabetes")
]

print(result)
```

## **28.10 Step 9 – Sort Patients by Age**

```
result = patients.sort_values(
    by="Age",
    ascending=False
)

print(result)
```

## **28.11 Step 10 – Create a New Column**

Create an age group.

```
patients["Age_Group"] = patients["Age"].apply(
    lambda age: "Below 40" if age < 40 else "40 and Above"
)

print(patients)
```

## **28.12 Step 11 – GroupBy Diagnosis**

Calculate the average age and glucose level for each diagnosis.

```
result = patients.groupby("Diagnosis").agg(
    Average_Age=("Age", "mean"),
    Average_Glucose=("Glucose", "mean"),
    Patient_Count=("Patient_ID", "count")
)

print(result)
```

## **28.13 Step 12 – Pivot Table**

Compare average glucose by Gender and Diagnosis.

```
pivot = pd.pivot_table(
    patients,
    values="Glucose",
    index="Gender",
    columns="Diagnosis",
    aggfunc="mean",
    fill_value=0
)

print(pivot)
```

## **28.14 Step 13 – Crosstab**

Count patients by Gender and Diagnosis.

```
result = pd.crosstab(
    patients["Gender"],
    patients["Diagnosis"],
    margins=True
)

print(result)
```

## **28.15 Step 14 – Date Analysis**

Convert Test_Date into datetime.

```
patients["Test_Date"] = pd.to_datetime(
    patients["Test_Date"]
)
```

Extract month:

```
patients["Month"] = patients["Test_Date"].dt.month
```

Group the records by month:

```
result = patients.groupby("Month").agg(
    Patient_Count=("Patient_ID", "count"),
    Average_Glucose=("Glucose", "mean")
)

print(result)
```

## **28.16 Step 15 – Export the Final Dataset**

```
patients.to_csv(
    "pharmaceutical_analysis.csv",
    index=False
)
```

Download:

```
from google.colab import files

files.download("pharmaceutical_analysis.csv")
```

# **29. Working with an Actual External Dataset**

The previous project uses fictional data so students can understand each operation without worrying about missing or complicated columns.

Now students should practise using an actual external dataset.

The workflow is:

1. Find a public dataset.
2. Download its CSV or Excel file.
3. Upload it to Google Colab.
4. Read it using Pandas.
5. Inspect the columns and data types.
6. Identify missing and duplicate values.
7. Select and filter records.
8. Calculate statistics.
9. Group records.
10. Create pivot tables and crosstabs where the columns support them.
11. Export the analysed results.

## **29.1 Example: Load a Downloaded Dataset**

```
import pandas as pd

df = pd.read_csv("your_dataset.csv")

print(df.head())
print(df.shape)
print(df.columns)
df.info()
```

Replace `"your_dataset.csv"` with the actual uploaded filename.

## **29.2 Understand the Dataset Before Analysis**

```
print(df.head(10))
print(df.tail(5))
print(df.describe(include="all"))
print(df.isnull().sum())
print(df.duplicated().sum())
```

Students should answer:

- What does each row represent?
- What does each column represent?
- Which columns contain numbers?
- Which columns contain categories?
- Are there missing values?
- Are there duplicate rows?
- What type of analysis can be performed?

## **29.3 Select Relevant Columns**

```
df = df[["column_1", "column_2", "column_3"]]
```

Replace the example names with actual column names from the dataset.

## **29.4 Filter Relevant Records**

```
result = df[df["column_1"] > 10]

print(result)
```

This is only an example. The actual condition depends on the dataset.

## **29.5 Group and Summarise**

```
result = df.groupby("category_column")["numeric_column"].mean()

print(result)
```

## **29.6 Create a Pivot Table**

```
pivot = pd.pivot_table(
    df,
    values="numeric_column",
    index="category_column_1",
    columns="category_column_2",
    aggfunc="mean"
)

print(pivot)
```

## **29.7 Create a Crosstab**

```
result = pd.crosstab(
    df["category_column_1"],
    df["category_column_2"]
)

print(result)
```

**Important:** These are templates. Students must replace the example column names with the actual columns in their downloaded dataset. A dataset may not contain every type of column needed for every analysis.

## **29.8 Data Privacy**

When working with healthcare datasets:

- Use public, properly licensed datasets.
- Do not upload identifiable patient records to public services.
- Do not share patient names, phone numbers, addresses or hospital IDs.
- Follow institutional data privacy rules.
- Do not assume that removing names alone makes a dataset anonymous.

# **30. Important Pandas Functions – Quick Reference**

| Function / Property | Purpose |
| --- | --- |
| `pd.Series()` | Creates a Series |
| `pd.DataFrame()` | Creates a DataFrame |
| `pd.read_csv()` | Reads CSV files |
| `pd.read_excel()` | Reads Excel files |
| `df.head()` | Displays first rows |
| `df.tail()` | Displays last rows |
| `df.shape` | Returns dimensions |
| `df.columns` | Returns column names |
| `df.index` | Returns row indexes |
| `df.dtypes` | Displays data types |
| `df.info()` | Displays DataFrame information |
| `df.describe()` | Generates statistical summary |
| `df.loc[]` | Selects by labels |
| `df.iloc[]` | Selects by positions |
| `df.sort_values()` | Sorts values |
| `df.drop()` | Removes rows or columns |
| `df.rename()` | Renames labels |
| `df.isna()` | Identifies missing values |
| `df.notna()` | Identifies available values |
| `df.dropna()` | Removes missing-value rows or columns |
| `df.fillna()` | Fills missing values |
| `df.duplicated()` | Identifies duplicates |
| `df.drop_duplicates()` | Removes duplicates |
| `df.astype()` | Converts data types |
| `pd.to_numeric()` | Converts values to numbers |
| `pd.to_datetime()` | Converts values to dates |
| `df.map()` | Maps Series values |
| `df.replace()` | Replaces values |
| `df.apply()` | Applies a function |
| `df.where()` | Keeps values satisfying a condition |
| `df.mask()` | Replaces values satisfying a condition |
| `df.groupby()` | Groups records |
| `df.agg()` | Performs aggregations |
| `pd.pivot_table()` | Creates pivot tables |
| `pd.crosstab()` | Creates frequency tables |
| `pd.concat()` | Combines DataFrames |
| `pd.merge()` | Joins DataFrames |
| `df.to_csv()` | Exports CSV |
| `df.to_excel()` | Exports Excel |

# **31. Student Coding Exercises**

Students need to solve the following problems in Google Colab.

## **Exercise 1 – Create a Patient DataFrame**

Create a DataFrame with these records:

| Patient ID | Name | Age | Gender | Diagnosis |
| --- | --- | --- | --- | --- |
| P201 | Arjun | 24 | Male | Fever |
| P202 | Meera | 30 | Female | Diabetes |
| P203 | Kabir | 42 | Male | Hypertension |
| P204 | Riya | 27 | Female | Fever |
| P205 | Dev | 36 | Male | Diabetes |

Tasks:

1. Create the DataFrame.
2. Display the first three records.
3. Display the shape.
4. Display the column names.
5. Display the data types.

## **Exercise 2 – Column Selection**

Using Exercise 1:

1. Display only the Name column.
2. Display Name and Age.
3. Display Patient ID and Diagnosis.

## **Exercise 3 – Row Selection**

1. Display the first row using `iloc`.
2. Display the third row using `iloc`.
3. Display the Name of the patient at index 2 using `loc`.
4. Display the first three rows using `loc`.

## **Exercise 4 – Filtering**

1. Find patients older than 30.
2. Find patients younger than 30.
3. Find female patients.
4. Find patients with Diabetes.
5. Find patients older than 30 with Diabetes.
6. Find patients with either Fever or Hypertension.

## **Exercise 5 – Sorting**

1. Sort patients by Age in ascending order.
2. Sort patients by Age in descending order.
3. Sort by Gender and then Age.

## **Exercise 6 – Create New Columns**

1. Add a column called Weight.
2. Add a column called Height.
3. Calculate BMI.
4. Create an Age_Group column.
5. Display only Name, Age, BMI and Age_Group.

## **Exercise 7 – String Operations**

Create a DataFrame containing medicine names with inconsistent formatting.

Tasks:

1. Convert all names to lowercase.
2. Remove extra spaces.
3. Convert names to uppercase.
4. Find medicine names containing `"para"`.
5. Replace spaces with underscores.

## **Exercise 8 – Missing Values**

Create a DataFrame with missing Age and Glucose values.

Tasks:

1. Display the missing-value locations.
2. Count missing values in each column.
3. Remove rows with missing values.
4. Fill missing Age values using the mean.
5. Replace missing Diagnosis values with `"Unknown"`.

## **Exercise 9 – Duplicate Records**

Create a DataFrame containing duplicate medicine records.

Tasks:

1. Identify duplicate rows.
2. Count duplicate rows.
3. Remove duplicate rows.
4. Remove duplicate records based on Medicine ID.

## **Exercise 10 – GroupBy**

Create a dataset containing Gender, Diagnosis, Age and Glucose.

Tasks:

1. Calculate average Age by Gender.
2. Count patients by Diagnosis.
3. Calculate average Glucose by Diagnosis.
4. Calculate minimum and maximum Glucose by Diagnosis.
5. Group by Gender and Diagnosis.

## **Exercise 11 – Pivot Table**

Use a medicine sales dataset containing City, Medicine, Quantity and Sales.

Tasks:

1. Calculate total Quantity by City and Medicine.
2. Calculate average Sales by City and Medicine.
3. Calculate maximum Quantity by City and Medicine.
4. Add totals using `margins=True`.
5. Replace missing combinations with zero.

## **Exercise 12 – Crosstab**

Use a patient dataset containing Gender and Diagnosis.

Tasks:

1. Create a frequency table.
2. Add row and column totals.
3. Calculate percentages by Gender.
4. Calculate percentages by Diagnosis.
5. Explain what the results tell us.

## **Exercise 13 – Merge**

Create two DataFrames:

- Patient information.
- Laboratory information.

Tasks:

1. Merge them using Patient_ID.
2. Perform an inner join.
3. Perform a left join.
4. Perform an outer join.
5. Explain why the row counts may differ.

## **Exercise 14 – Real Dataset**

Download a public CSV dataset and upload it to Google Colab.

Tasks:

1. Read the dataset.
2. Inspect its structure.
3. Find missing values.
4. Find duplicate rows.
5. Select relevant columns.
6. Filter records.
7. Calculate statistics.
8. Group the data.
9. Create a pivot table if suitable columns exist.
10. Create a crosstab if suitable categorical columns exist.
11. Export the final result.

# **32. Practice Exercise – Answer Key**

Students should attempt the exercises first. Share these solutions after they have tried.

## **Solution 1 – Create a DataFrame**

```
import pandas as pd

patients = pd.DataFrame({
    "Patient_ID": ["P201", "P202", "P203", "P204", "P205"],
    "Name": ["Arjun", "Meera", "Kabir", "Riya", "Dev"],
    "Age": [24, 30, 42, 27, 36],
    "Gender": ["Male", "Female", "Male", "Female", "Male"],
    "Diagnosis": ["Fever", "Diabetes", "Hypertension", "Fever", "Diabetes"]
})

print(patients.head(3))
print(patients.shape)
print(patients.columns)
print(patients.dtypes)
```

## **Solution 2 – Column Selection**

```
print(patients["Name"])

print(patients[["Name", "Age"]])

print(patients[["Patient_ID", "Diagnosis"]])
```

## **Solution 3 – Row Selection**

```
print(patients.iloc[0])

print(patients.iloc[2])

print(patients.loc[2, "Name"])

print(patients.loc[0:2])
```

## **Solution 4 – Filtering**

```
print(patients[patients["Age"] > 30])

print(patients[patients["Age"] < 30])

print(patients[patients["Gender"] == "Female"])

print(patients[patients["Diagnosis"] == "Diabetes"])

print(
    patients[
        (patients["Age"] > 30) &
        (patients["Diagnosis"] == "Diabetes")
    ]
)

print(
    patients[
        patients["Diagnosis"].isin(["Fever", "Hypertension"])
    ]
)
```

## **Solution 5 – Sorting**

```
print(patients.sort_values(by="Age"))

print(
    patients.sort_values(
        by="Age",
        ascending=False
    )
)

print(
    patients.sort_values(
        by=["Gender", "Age"],
        ascending=[True, True]
    )
)
```

## **Solution 6 – New Columns**

```
patients["Weight"] = [68, 55, 75, 59, 70]

patients["Height"] = [170, 160, 175, 158, 172]

patients["BMI"] = (
    patients["Weight"] /
    ((patients["Height"] / 100) ** 2)
)

patients["Age_Group"] = patients["Age"].apply(
    lambda age: "Below 30" if age < 30 else "30 and Above"
)

print(
    patients[
        ["Name", "Age", "BMI", "Age_Group"]
    ]
)
```

## **Solution 7 – String Operations**

```
medicines = pd.DataFrame({
    "Medicine": [
        " Paracetamol ",
        "AMOXICILLIN",
        "Cetirizine",
        " paracetamol"
    ]
})

medicines["Medicine"] = medicines["Medicine"].str.lower()

medicines["Medicine"] = medicines["Medicine"].str.strip()

medicines["Medicine"] = medicines["Medicine"].str.upper()

print(
    medicines[
        medicines["Medicine"].str.contains(
            "PARA",
            na=False
        )
    ]
)

medicines["Medicine"] = medicines["Medicine"].str.replace(
    " ",
    "_"
)

print(medicines)
```

## **Solution 8 – Missing Values**

```
data = pd.DataFrame({
    "Name": ["Rahul", "Priya", "Aman", "Neha"],
    "Age": [25, 32, None, 29],
    "Glucose": [110, None, 145, 100],
    "Diagnosis": ["Fever", "Diabetes", None, "Fever"]
})

print(data.isnull())

print(data.isnull().sum())

print(data.dropna())

data["Age"] = data["Age"].fillna(
    data["Age"].mean()
)

data["Diagnosis"] = data["Diagnosis"].fillna(
    "Unknown"
)

print(data)
```

## **Solution 9 – Duplicate Records**

```
data = pd.DataFrame({
    "Medicine_ID": [101, 102, 101, 103],
    "Medicine": ["Paracetamol", "Amoxicillin", "Paracetamol", "Cetirizine"]
})

print(data.duplicated())

print(data.duplicated().sum())

print(data.drop_duplicates())

print(
    data.drop_duplicates(
        subset=["Medicine_ID"]
    )
)
```

## **Solution 10 – GroupBy**

```
data = pd.DataFrame({
    "Gender": ["Male", "Female", "Male", "Female", "Male"],
    "Diagnosis": ["Fever", "Diabetes", "Fever", "Diabetes", "Hypertension"],
    "Age": [25, 32, 45, 29, 50],
    "Glucose": [110, 150, 130, 145, 160]
})

print(data.groupby("Gender")["Age"].mean())

print(data.groupby("Diagnosis").size())

print(data.groupby("Diagnosis")["Glucose"].mean())

print(
    data.groupby("Diagnosis")["Glucose"].agg(
        ["min", "max"]
    )
)

print(
    data.groupby(["Gender", "Diagnosis"])["Glucose"].mean()
)
```

## **Solution 11 – Pivot Table**

```
sales = pd.DataFrame({
    "City": ["Delhi", "Delhi", "Mumbai", "Mumbai"],
    "Medicine": ["Paracetamol", "Amoxicillin", "Paracetamol", "Amoxicillin"],
    "Quantity": [100, 50, 150, 70],
    "Sales": [200, 400, 300, 560]
})

print(
    pd.pivot_table(
        sales,
        values="Quantity",
        index="City",
        columns="Medicine",
        aggfunc="sum",
        fill_value=0,
        margins=True
    )
)

print(
    pd.pivot_table(
        sales,
        values="Sales",
        index="City",
        columns="Medicine",
        aggfunc="mean",
        fill_value=0
    )
)

print(
    pd.pivot_table(
        sales,
        values="Quantity",
        index="City",
        columns="Medicine",
        aggfunc="max",
        fill_value=0
    )
)
```

## **Solution 12 – Crosstab**

```
patients = pd.DataFrame({
    "Gender": ["Male", "Female", "Male", "Female", "Male", "Female"],
    "Diagnosis": ["Fever", "Diabetes", "Fever", "Diabetes", "Hypertension", "Fever"]
})

print(
    pd.crosstab(
        patients["Gender"],
        patients["Diagnosis"],
        margins=True
    )
)

print(
    pd.crosstab(
        patients["Gender"],
        patients["Diagnosis"],
        normalize="index"
    ) * 100
)

print(
    pd.crosstab(
        patients["Gender"],
        patients["Diagnosis"],
        normalize="columns"
    ) * 100
)
```

## **Solution 13 – Merge**

```
patients = pd.DataFrame({
    "Patient_ID": ["P101", "P102", "P103"],
    "Name": ["Rahul", "Priya", "Aman"]
})

lab = pd.DataFrame({
    "Patient_ID": ["P101", "P102", "P104"],
    "Glucose": [110, 150, 130]
})

print(
    pd.merge(
        patients,
        lab,
        on="Patient_ID",
        how="inner"
    )
)

print(
    pd.merge(
        patients,
        lab,
        on="Patient_ID",
        how="left"
    )
)

print(
    pd.merge(
        patients,
        lab,
        on="Patient_ID",
        how="outer"
    )
)
```

# **34. Common Errors**

| Error | Possible reason | Solution |
| --- | --- | --- |
| `NameError: pd is not defined` | Pandas was not imported as `pd` | Run `import pandas as pd` |
| `KeyError: 'Age'` | Column name does not exist | Check `df.columns` |
| `FileNotFoundError` | File is not in the current location | Check the filename and upload the file |
| `ValueError` during conversion | Some values cannot be converted | Inspect the column and use `pd.to_numeric()` when appropriate |
| `TypeError` during calculation | Incompatible data types | Check `df.dtypes` |
| `SyntaxError` | Incorrect Python syntax | Check brackets, quotes and indentation |
| `AttributeError` | Incorrect method or object | Check spelling and whether the object is a Series or DataFrame |

### **Useful debugging steps**

When students face an error, ask them to run:

```
print(df.head())
print(df.columns)
print(df.dtypes)
print(df.shape)
```

These four checks often help identify the problem.

# **35. Final Homework – Pharmaceutical Data Analysis Assignment**

**Assignment: Analyse a Pharmaceutical Dataset Using Pandas**

Students must create or obtain a dataset containing at least 50 records.

The dataset should include suitable columns such as:

- Patient ID
- Age
- Gender
- Diagnosis
- Medicine
- Quantity
- Price
- Glucose
- Test Date

Students must complete the following tasks.

**Part A – Data Understanding**

1. Read the dataset using Pandas.
2. Display the first 10 records.
3. Display the last 5 records.
4. Find the total number of rows and columns.
5. Display column names and data types.
6. Generate a statistical summary.

**Part B – Data Selection**

1. Select three relevant columns.
2. Select the first five rows using `iloc`.
3. Select a particular record using `loc`.
4. Filter records using at least three different conditions.

**Part C – Data Operations**

1. Sort the dataset by Age.
2. Create a new calculated column.
3. Rename at least one column.
4. Remove an unnecessary column.
5. Perform at least three string operations.

**Part D – Data Quality**

1. Identify missing values.
2. Count missing values.
3. Handle missing values appropriately.
4. Identify duplicate records.
5. Remove duplicates only after checking their meaning.

**Part E – Data Analysis**

1. Calculate mean, median and mode.
2. Calculate minimum and maximum values.
3. Calculate standard deviation.
4. Group records by Diagnosis.
5. Calculate average values for each group.
6. Create a pivot table.
7. Create a crosstab.

**Part F – Combining and Exporting**

1. Create a second DataFrame.
2. Merge both DataFrames using a common key.
3. Export the final analysed dataset to CSV or Excel.

**Submission requirements:**

- Submit the Google Colab notebook.
- Include the code for every task.
- Include the output.
- Write a short explanation of the findings.
- Use fictional or properly anonymised/public data only.