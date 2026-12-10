**Libraries:** Pandas and NumPy

# PART A — DATA CLEANING

# 1. INTRODUCTION TO DATA CLEANING

## 1.1 Start with a Practical Situation

Imagine a pharmaceutical company collects patient information during a clinical study.

The company collects:

- Patient ID
- Age
- Gender
- Medicine name
- Dosage
- Weight
- Blood glucose level

After collecting information from different hospitals, the company combines all records into one Excel file.

But different hospitals may enter information differently.

For example:

| Patient ID | Age | Medicine | Weight |
| --- | --- | --- | --- |
| P001 | 25 | Paracetamol | 65 kg |
| P002 | 30 | paracetamol | 70 kg |
| P003 | 28 | PARACETAMOL | 62 kg |
| P004 | 35 | Ibuprofen | Missing |
| P005 | 230 | Amoxicillin | 80 kg |

 **Can we directly calculate the average patient age and weight from this data?**

No. We need to inspect the data first.

Why?

- Medicine names are inconsistent.
- One weight is missing.
- One age looks suspicious.
- Different hospitals may use different formats.

This is why Data Cleaning is required.

## 1.2 What Is Data Cleaning?

Data Cleaning is the process of identifying and handling errors, missing values, duplicate records and inconsistencies in a dataset.

In simple Hinglish:

"Jab hum kisi source se data collect karte hain, toh zaroori nahi ki data perfectly organized ho. Usme mistakes, missing values aur different formats ho sakte hain. Data Cleaning ka kaam hai in problems ko identify karke properly handle karna."

## 1.3 Why Do We Need Data Cleaning?

Suppose a pharmaceutical researcher wants to calculate the average age of patients.

The dataset contains:

```
25, 30, 28, 35, 230
```

If we calculate the average directly, the suspicious value of 230 affects the result.

Similarly, if one medicine is written in three different formats, the computer may count them as three different categories.

**Main concept:** Incorrect or inconsistent data can produce misleading analysis.

---

# 2. CREATE OUR PHARMACEUTICAL DATASET

Before starting, explain that we need a structured dataset to practise.

## 2.1 Import Libraries

```
import pandas as pd
import numpy as np
```

**Why Pandas?**

Pandas helps us work with tabular data, similar to Excel.

We can:

- Read CSV and Excel files.
- Organize information into rows and columns.
- Clean missing values.
- Calculate statistics.
- Group and summarize records.

**Why NumPy?**

NumPy provides numerical operations and special values such as `np.nan`, which we can use to represent missing numerical data.

## 2.2 Create a Dataset

```
data = {
    "Patient ID": [
        "P001", "P002", "P003", "P004",
        "P005", "P006", "P007", "P008",
        "P009", "P010", "P010", "P012"
    ],

    "Age": [
        25, 30, 28, 35, np.nan, 42,
        29, 230, 38, 45, 45, 32
    ],

    "Gender": [
        "Male", "female", "Male", "F",
        "Female", "male", "Female", "Male",
        "female", "Male", "Male", "Female"
    ],

    "Medicine": [
        "Paracetamol", "paracetamol", "Ibuprofen",
        "IBUPROFEN", "Amoxicillin", "Paracetamol",
        "Ibuprofen", "Amoxicillin", "paracetamol",
        "Ibuprofen", "Ibuprofen", "Amoxicillin"
    ],

    "Weight": [
        "65 kg", "70 kg", "62 kg", "58 kg",
        None, "80 kg", "55 kg", "75 kg",
        "68 kg", "72 kg", "72 kg", "60 kg"
    ],

    "Dosage": [
        "500 mg", "500mg", "400 mg", "0.4 g",
        "250 mg", "500 mg", "400mg", "250 mg",
        None, "400 mg", "400 mg", "250 mg"
    ],

    "Glucose": [
        95, 110, 105, 98, 120, 115,
        100, 130, np.nan, 108, 108, 102
    ]
}

raw = pd.DataFrame(data)

print(raw)
```

Explain:

- A dictionary contains the column names and their values.
- Each key becomes a column.
- Each list contains the records for that column.
- `pd.DataFrame()` converts the dictionary into a table.
- `raw` stores the original dataset.

---

# 3. INSPECT THE DATA BEFORE CLEANING

Before changing anything, we must understand what is inside the dataset.

Imagine a doctor gives you a medical report. You don't immediately change the values. First, you read and understand the report.

We do exactly the same thing with data.

## 3.1 Display the First Five Rows

```
raw.head()
```

**Why do we need it?**

A dataset may contain 10,000 records. Displaying everything is unnecessary when we just want to inspect its structure.

`head()` displays the first five rows by default.

We can also specify:

```
raw.head(3)
```

## 3.2 Check the Dataset Size

```
raw.shape
```

Suppose the output is:

```
(12, 7)
```

It means:

- 12 rows.
- 7 columns.

**Why do we need it?**

We need to understand how many records and variables we are working with.

## 3.3 Check Column Names

```
raw.columns
```

This shows all column names.

Why is this useful?

Sometimes datasets contain:

- Extra spaces.
- Different capitalization.
- Special characters.
- Inconsistent naming.

These issues can create problems when accessing columns.

## 3.4 Understand Data Types

```
raw.info()
```

This shows:

- Column names.
- Non-missing values.
- Data types.
- Memory usage.

Why do we need it?

Suppose Age should be numerical, but Pandas reads it as text.

Then numerical calculations may not work correctly.

We must identify such problems before analysis.

## 3.5 Statistical Summary

```
raw.describe()
```

This displays:

- Count
- Mean
- Standard deviation
- Minimum
- Maximum
- Quartiles

Why do we need it?

It helps us quickly understand numerical data and identify values that may need investigation.

For example, if the maximum patient age is 230, we should investigate that record.

## 3.6 Count Missing Values

```
raw.isna().sum()
```

Why do we need it?

Before cleaning, we should know which columns contain missing information and how much data is affected.

**Remember:** Inspection comes before correction.

---

# 4. CREATE A SAFE COPY

We should preserve our original data.

```
df = raw.copy()
```

Why?

Imagine we make a mistake while cleaning the dataset.

If we have the original data, we can compare it and start again.

- `raw` = original dataset.
- `df` = dataset we will clean.

In pharmaceutical data work, preserving the original information and documenting changes is especially important.

---

# 5. CLEAN COLUMN NAMES

Our dataset contains column names such as:

```
Patient ID
Age
Gender
```

Spaces in column names can make them inconvenient to use.

We can standardize them.

```
df.columns = (
    df.columns
    .str.strip()
    .str.lower()
    .str.replace(" ", "_")
)
```

Let's understand each operation.

### `str.strip()`

Removes spaces from the beginning and end.

### `str.lower()`

Converts column names into lowercase.

### `str.replace(" ", "_")`

Replaces spaces with underscores.

After cleaning:

```
patient_id
age
gender
medicine
weight
dosage
glucose
```

Why do we need this?

Consistent column names make code easier to read and reduce errors when accessing columns.

---

# 6. CLEAN TEXT AND CATEGORIES

## 6.1 Understand the Problem

Look at the Medicine column:

```
Paracetamol
paracetamol
PARACETAMOL
```

Humans understand that these represent the same medicine name.

But computers can treat them as different text values.

If we calculate medicine frequency, our results may become incorrect.

## 6.2 Convert Text into Lowercase

```
df["medicine"] = df["medicine"].str.lower()
```

Now the values become:

```
paracetamol
paracetamol
paracetamol
```

Why do we need this?

It helps standardize categories before counting, grouping or comparing them.

## 6.3 Remove Extra Spaces

```
df["medicine"] = df["medicine"].str.strip()
```

This removes unnecessary spaces around the text.

## 6.4 Standardize Gender Values

Our Gender column contains:

```
Male
male
Female
F
```

We can standardize the values:

```
df["gender"] = df["gender"].str.strip().str.lower()

df["gender"] = df["gender"].replace({
    "m": "male",
    "f": "female"
})
```

Now we have consistent categories.

## 6.5 Check Unique Values

```
df["gender"].unique()
```

Why do we need this?

It helps us identify all different values present in a column.

We can also count them:

```
df["gender"].value_counts()
```

This tells us how frequently each category occurs.

**Pharma application:** We can use this to understand the number of records belonging to different treatment categories, medicine types or patient groups.

**Important:** Standardizing capitalization is safe, but correcting an incorrect medicine name must be verified against an approved source.

---

# 7. CORRECT DATA TYPES AND UNITS

## 7.1 What Are Data Types?

A data type tells Python what kind of value is stored.

Examples:

```
age = 25
weight = 65.5
medicine = "paracetamol"
```

- `25` is an integer.
- `65.5` is a decimal.
- `"paracetamol"` is text.

Why do data types matter?

Because Python performs different operations depending on the type.

For example:

```
print(100 + 200)
```

Output:

```
300
```

But:

```
print("100" + "200")
```

Output:

```
100200
```

The first performs addition. The second joins text.

## 7.2 Check Data Types

```
df.dtypes
```

This displays the type of each column.

## 7.3 Convert Text to Numbers

Suppose numerical values are stored as strings.

```
values = pd.Series(["10", "20", "30"])
```

Convert them:

```
values = pd.to_numeric(values)
```

If some values are invalid:

```
values = pd.to_numeric(
    values,
    errors="coerce"
)
```

`errors="coerce"` converts values that cannot be interpreted as numbers into missing numerical values.

Why do we need this?

We cannot reliably calculate averages, sums or other numerical statistics if our measurements are stored as inconsistent text.

## 7.4 Why Is Unit Conversion Important?

Consider:

```
0.4 g
400 mg
```

Both represent the same mass.

But their numerical values are different.

Before calculating averages or comparing measurements, we need to convert them into a common unit.

Remember:

- 1 g = 1000 mg
- 1 mg = 1000 mcg
- 1 kg = 1000 g

## 7.5 Convert Dosage into Milligrams

```
parts = df["dosage"].str.extract(
    r"(\d+\.?\d*)\s*(mg|g)",
    expand=True
)

conversion = {
    "mg": 1,
    "g": 1000
}

number = pd.to_numeric(
    parts[0],
    errors="coerce"
)

factor = parts[1].map(conversion)

df["dosage_mg"] = number * factor
```

Why do we need this?

Suppose a researcher wants to compare the dosage values of different records.

If one value is 0.4 g and another is 400 mg, they should be represented consistently before comparison.

**Important:** The source unit must be verified. Unit conversion alone does not establish clinical dose equivalence or appropriateness.

---

# 8. HANDLE MISSING VALUES

## 8.1 What Are Missing Values?

Suppose a patient's weight was not recorded.

The cell is blank.

That is a missing value.

Missing data is common in pharmaceutical datasets because:

- A measurement may not have been performed.
- A patient may not have provided information.
- A value may not have been entered.
- Data may have been lost during collection or transfer.

## 8.2 Find Missing Values

```
df.isna().sum()
```

Why do we need this?

We need to understand how much information is missing before choosing a cleaning method.

## 8.3 Calculate Missing Percentage

```
missing_percent = (
    df.isna().sum() / len(df)
) * 100

print(missing_percent)
```

This tells us the percentage of missing records in each column.

## 8.4 Understand Mean, Median and Mode

Before filling missing values, students must understand three basic concepts.

**Mean:** Average of all values.

```
values = [10, 20, 30, 40]

print(np.mean(values))
```

Output:

```
25.0
```

**Median:** Middle value after arranging values in order.

```
values = [10, 20, 30, 40, 100]

print(np.median(values))
```

Output:

```
30.0
```

**Mode:** Most frequently occurring value.

```
values = pd.Series([10, 20, 20, 30, 40])

print(values.mode())
```

Output:

```
20
```

Why are these useful?

They help summarize data and can sometimes be used for justified missing-value imputation.

## 8.5 Fill Missing Values

For a suitable practice numerical dataset:

```
import pandas as pd
import numpy as np

data = {
    "Patient ID": [
        "P001", "P002", "P003", "P004",
        "P005", "P006", "P007", "P008",
        "P009", "P010", "P010", "P012"
    ],

    "Patient Age": [
        25, 30, 28, 35, np.nan, 42,
        29, 230, 38, 45, 45, 32
    ],

    "Gender": [
        "Male", "female", "Male", "F",
        "Female", "male", "Female", "Male",
        "female", "Male", "Male", "Female"
    ],

    "Medicine": [
        "Paracetamol", "paracetamol", "Ibuprofen",
        "IBUPROFEN", "Amoxicillin", "Paracetamol",
        "Ibuprofen", "Amoxicillin", "paracetamol",
        "Ibuprofen", "Ibuprofen", "Amoxicillin"
    ],

    "Weight": [
        "65 kg", "70 kg", "62 kg", "58 kg",
        None, "80 kg", "55 kg", "75 kg",
        "68 kg", "72 kg", "72 kg", "60 kg"
    ],

    "Dosage": [
        "500 mg", "500mg", "400 mg", "0.4 g",
        "250 mg", "500 mg", "400mg", "250 mg",
        None, "400 mg", "400 mg", "250 mg"
    ],

    "Glucose": [
        95, 110, 105, 98, 120, 115,
        100, 130, np.nan, 108, 108, 102
    ]
}

raw = pd.DataFrame(data)
df = raw.copy()
df.columns = (
    df.columns
    .str.strip()
    .str.lower()
    .str.replace(" ", "_")
)
df["medicine"] = df["medicine"].str.lower()
df["medicine"] = df["medicine"].str.strip()
df["gender"] = df["gender"].str.strip().str.lower()
df["gender"] = df["gender"].replace({
    "f" :"female",
    "m" :"male"
})

df["weight"] = df["weight"].str.replace(" kg", "").str.strip()
df["weight"] = pd.to_numeric(df["weight"])
print(np.nanmedian(df["weight"]))

```

```
weights = pd.Series([50, 60, np.nan, 70, 80])

median_weight = weights.median()

weights = weights.fillna(median_weight) 
```

For categorical data:

```
gender = pd.Series([
    "male", "female", np.nan, "female"
])

gender = gender.fillna(gender.mode()[0])
```

However, in pharmaceutical work, never blindly fill a missing patient weight, dosage or laboratory result.

For actual patient measurements, first check the source record. If imputation is justified for a specific analysis, document the method and preserve an indicator of which values were originally missing.

**Remember:** Missing and zero are not the same thing.

---

# 9. DUPLICATE RECORDS

A duplicate is a repeated record.

Why is it a problem?

Imagine a hospital has 100 patient records, but 10 are accidentally repeated.

If we count all rows, we may incorrectly report 110 records.

Identify duplicates:

```
df.duplicated().sum()
```

Display them:

```
df[df.duplicated(keep=False)]
```

Remove confirmed exact duplicates:

```
df = df.drop_duplicates()
```

Important: A patient can visit multiple times. A repeated Patient ID does not automatically mean a duplicate.

Understand what one row represents before removing any record.

---

# 10. INVALID VALUES AND OUTLIERS

## 10.1 What Is an Invalid Value?

A value that violates a known data-quality rule.

Examples:

- Negative age.
- Negative body weight.
- A date before the manufacturing date when the record is meant to describe a valid product lifecycle.

Identify suspicious ages:

```
df[df["age"] > 120]
```

This is an illustrative screening rule, not a clinical threshold.

## 10.2 What Is an Outlier?

An outlier is a value that is unusually different from the other values.

Example:

```
50, 52, 54, 55, 56, 58, 120
```

Most values are between 50 and 58, while 120 is much higher.

But does that mean 120 is incorrect?

Not necessarily.

It may be a genuine observation.

---

# PART B — EXPLORATORY DATA ANALYSIS AND BASIC STATISTICS

# 11. WHAT IS EDA?

Imagine you work in a pharmaceutical research team.

You have collected information about 500 patients.

Your manager asks:

1. What is the average age of the patients?
2. Which medicine was recorded most frequently?
3. What is the average body weight?
4. Which group has the highest average measurement?
5. Are two numerical variables related?

You have a dataset, but simply looking at rows and columns will not answer all these questions.

You need to explore the data.

That is called Exploratory Data Analysis.

## 11.2 What Is EDA?

Exploratory Data Analysis is the process of examining and summarizing a dataset to understand its structure, patterns, distributions and relationships.

In simple Hinglish:

"EDA ka matlab hai data ko explore karna, uske andar patterns find karna, different values compare karna aur data se useful information nikalna."

## 11.3 Difference Between Data Cleaning and EDA

| Data Cleaning | EDA |
| --- | --- |
| Identifies data-quality problems | Understands patterns in data |
| Handles missing values | Calculates averages |
| Removes confirmed duplicates | Counts categories |
| Standardizes units | Compares groups |
| Corrects verified errors | Examines relationships |

Simple example:

- Data Cleaning: Make sure all weights are in kilograms.
- EDA: Calculate the average patient weight.

**Important:** EDA is not just calculating numbers. It is understanding what those numbers mean.

**2. Types of EDA**

There are three common types of analysis:

**1. Univariate Analysis**

Analysis of a single variable.

Example: Understanding the age distribution of patients.

**2. Bivariate Analysis**

Analysis of two variables together.

Example: Comparing age groups with glucose levels.

**3. Multivariate Analysis**

Analysis of more than two variables together.

Example: Comparing gender, medicine, and glucose levels.

---

# 12. UNDERSTANDING BASIC STATISTICS

Statistics helps us understand and summarize data.

Suppose a pharmaceutical researcher records the weights of five patients:

```
weights = [50, 55, 60, 65, 70]
```

Instead of examining every value separately, we can calculate statistical summaries.

There are two important groups of statistics for this beginner session:

1. Measures of Central Tendency.
2. Measures of Dispersion.

---

# 13. MEASURES OF CENTRAL TENDENCY

Central tendency helps us understand the central or typical value of a dataset.

The three most important measures are:

- Mean
- Median
- Mode

## 13.1 MEAN

Mean is the average of all numerical values.

Formula:

$$
Mean = \frac{\text{Sum of all values}}{\text{Number of values}}
$$

Example:

```
50, 60, 70, 80, 90
```

Calculation:

$$
Mean = \frac{50+60+70+80+90}{5}=70
$$

Python:

```
weights = [50, 60, 70, 80, 90]

mean_weight = np.mean(weights)

print(mean_weight)
```

Output:

```
70.0
```

Pandas:

```
df["weight_kg"].mean()
```

### Why Do We Need Mean in Pharma?

Imagine a researcher wants to know the average weight of patients enrolled in a study.

Instead of reading every patient record, we calculate the mean.

Mean is useful for:

- Average patient age.
- Average body weight.
- Average tablet weight.
- Average assay result.
- Average laboratory measurement.

### Important Limitation

Mean can be strongly affected by extreme values.

Example:

```
weights = [50, 55, 60, 65, 200]

print(np.mean(weights))
```

The value 200 pulls the average upward.

Therefore, we should not interpret the mean without understanding the data.

---

## 13.2 MEDIAN

Median is the middle value after arranging observations in ascending order.

Example:

```
10, 20, 30, 40, 50
```

Median = 30.

What if there are an even number of values?

```
10, 20, 30, 40
```

Median:

$$
\frac{20+30}{2}=25
$$

Python:

```
values = [10, 20, 30, 40, 50]

print(np.median(values))
```

Pandas:

```
df["weight_kg"].median()
```

### Why Do We Need Median?

Imagine patient weights are:

```
50, 55, 60, 65, 200
```

Mean = 86.

Median = 60.

The median gives a better representation of the middle patient weight in this small example because the extreme value does not pull it upward.

Median is especially useful when:

- Data contains extreme values.
- Data is skewed.
- We want the middle observation.

---

## 13.3 MODE

Mode is the most frequently occurring value.

Example:

```
Paracetamol, Ibuprofen, Paracetamol, Amoxicillin, Paracetamol
```

Paracetamol appears three times.

Therefore, the mode is Paracetamol.

Python:

```
medicines = pd.Series([
    "Paracetamol",
    "Ibuprofen",
    "Paracetamol",
    "Amoxicillin",
    "Paracetamol"
])

print(medicines.mode())
```

Pandas:

```
df["medicine"].mode()
```

### Why Do We Need Mode in Pharma?

It helps identify:

- Most frequently recorded medicine.
- Most common treatment category.
- Most common patient category.
- Most frequently occurring laboratory classification.

Mode can return more than one value if there is a tie.

---

# 14. MEASURES OF DISPERSION

Now students understand mean, median and mode.

But there is another important question:

**How spread out are the values?**

Consider two groups.

Group A:

```
48, 49, 50, 51, 52
```

Group B:

```
20, 35, 50, 65, 80
```

Both have a mean of 50.

But their values are distributed very differently.

Group A values are close together.

Group B values are spread out.

We need measures of dispersion to understand this.

## 14.1 RANGE

Range is the difference between the maximum and minimum values.

Formula:

$$
Range = Maximum-Minimum
$$

Python:

```
values = [20, 35, 50, 65, 80]

result = max(values) - min(values)

print(result)
```

Output:

```
60
```

Pandas:

```
df["weight_kg"].max() - df["weight_kg"].min()
```

Why do we need range?

It tells us how far apart the smallest and largest observations are.

Limitation: It only uses two values and can be strongly affected by extreme observations.

## 14.2 VARIANCE

Variance tells us how much numerical values spread around the mean.

In simple language:

"Mean se values kitni door spread hain, usko understand karne ke liye variance use karte hain."

For a population:

$$
Variance = \frac{\sum(x-\mu)^2}{N}
$$

For a sample, the denominator is (n-1).

In Pandas, `var()` calculates sample variance by default.

```
df["weight_kg"].var()
```

Why do we need it?

It helps quantify variability between observations.

For example, a researcher may want to compare variation in tablet weight between batches.

## 14.3 STANDARD DEVIATION

Standard deviation is the square root of variance.

$$
SD = \sqrt{Variance}
$$

It tells us how spread out values are around the mean, in the same unit as the original data.

Python:

```
df["weight_kg"].std()
```

### Why Do We Need Standard Deviation?

Imagine two pharmaceutical batches have these tablet weights:

Batch A:

```
498, 499, 500, 501, 502
```

Batch B:

```
450, 475, 500, 525, 550
```

Both have the same average weight.

But Batch B has much greater variation.

Standard deviation helps quantify this variation.

Important: The standard deviation alone does not establish whether a batch passes or fails quality specifications. The applicable product specification and quality procedure determine acceptance.

---

# 15. DESCRIPTIVE STATISTICS USING PANDAS

Now combine what students have learned.

```
df["weight_kg"].mean()
df["weight_kg"].median()
df["weight_kg"].mode()
df["weight_kg"].std()
df["weight_kg"].var()
df["weight_kg"].min()
df["weight_kg"].max()
```

Instead of writing each command separately, use:

```
df["weight_kg"].describe()
```

This provides:

- Count
- Mean
- Standard deviation
- Minimum
- 25th percentile
- Median
- 75th percentile
- Maximum

### Why Is `describe()` Useful?

When a researcher receives a dataset, this command gives a quick numerical summary.

But students should understand that `describe()` is a starting point, not a complete analysis.

---

# 16. FREQUENCY ANALYSIS

## 16.1 What Is Frequency?

Frequency means how many times a particular value occurs.

Imagine a study includes:

```
Paracetamol
Ibuprofen
Paracetamol
Amoxicillin
Ibuprofen
Paracetamol
```

Frequency:

| Medicine | Frequency |
| --- | --- |
| Paracetamol | 3 |
| Ibuprofen | 2 |
| Amoxicillin | 1 |

Why do we need this?

A researcher may want to know:

- Which medicine appears most frequently?
- How many records belong to each treatment?
- How many patients are in each category?

## 16.2 Use `value_counts()`

```
df["medicine"].value_counts()
```

This counts the occurrence of each medicine.

## 16.3 Count Unique Values

```
df["medicine"].nunique()
```

This returns the number of distinct medicine categories.

## 16.4 Display Unique Values

```
df["medicine"].unique()
```

This displays the different medicine names.

### Difference Between These Functions

| Function | Purpose |
| --- | --- |
| `unique()` | Shows distinct values |
| `nunique()` | Counts distinct values |
| `value_counts()` | Counts the frequency of each value |

---

# 17. GROUPBY — ANALYSING DATA BY CATEGORY

This is one of the most useful Pandas concepts for practical pharmaceutical analysis.

## 17.1 Understand the Real-Life Problem

Suppose we have patient records containing medicine and body weight.

Our researcher asks:

"What is the average patient weight for each medicine group?"

We could manually filter the data for each medicine, but that would be inefficient.

Instead, we use `groupby()`.

## 17.2 What Is GroupBy?

`groupby()` divides records into groups based on a particular column.

Then we can calculate statistics for each group.

In simple Hinglish:

"GroupBy ka matlab hai data ko kisi category ke basis par groups mein divide karna, aur phir har group ka separately analysis karna."

## 17.3 Group by Medicine

```
df.groupby("medicine")["weight_kg"].mean()
```

Understand the code:

- `groupby("medicine")` creates groups for each medicine.
- `["weight_kg"]` selects the weight column.
- `.mean()` calculates the average weight in each group.

Why do we need it?

We may want to compare average measurements across treatment groups.

## 17.4 Count Records in Each Group

```
df.groupby("medicine")["patient_id"].count()
```

This counts available patient ID values in each medicine group.

## 17.5 Calculate Multiple Statistics

```
df.groupby("medicine")["weight_kg"].agg([
    "mean",
    "median",
    "min",
    "max",
    "std"
])
```

This calculates multiple summary statistics for each medicine.

### Pharmaceutical Applications

- Average tablet weight by batch.
- Average assay by product.
- Patient age by treatment group.
- Number of records by medicine.
- Average laboratory measurements by group.

**Important:** Group comparisons describe the observed data. They do not automatically prove that one treatment causes a different result.

---

# 18. PIVOT TABLE

A pivot table helps summarize information in a table format.

Suppose we want to calculate average weight for each medicine.

```
pd.pivot_table(
    df,
    values="weight_kg",
    index="medicine",
    aggfunc="mean"
)
```

Understand:

- `df`: Dataset.
- `values`: Numerical column to summarize.
- `index`: Column used to create groups.
- `aggfunc`: Calculation to perform.

Why do we need it?

It provides a compact summary that can be easier to compare across categories.

Another example:

```
pd.pivot_table(
    df,
    values="glucose",
    index="gender",
    columns="medicine",
    aggfunc="mean"
)
```

This summarizes average glucose values across gender and medicine categories.

Only interpret this if the grouping variables and dataset design make the comparison meaningful.

---

# 19. CROSSTAB

A crosstab counts combinations of categorical variables.

Example:

A researcher wants to understand how many male and female patient records appear under each medicine category.

```
pd.crosstab(
    df["medicine"],
    df["gender"]
)
```

Why do we need it?

It helps us understand how categorical variables are distributed together.

Difference:

- `groupby()` is useful for grouped calculations, including numerical summaries.
- `crosstab()` is particularly useful for counting combinations of categories.

---

# 20. CORRELATION

## 20.1 Understand the Concept

Imagine a researcher collects:

- Patient age.
- Patient weight.
- Blood glucose level.

The researcher wants to understand whether two numerical variables tend to move together.

For example:

"When patient weight increases, does blood glucose also tend to increase in this dataset?"

This is where correlation can help.

## 20.2 What Is Correlation?

Correlation measures the strength and direction of a linear relationship between two numerical variables.

The correlation coefficient ranges from -1 to +1.

| Correlation | Meaning |
| --- | --- |
| +1 | Perfect positive linear relationship |
| Near +1 | Strong positive linear relationship |
| Near 0 | Weak or no linear relationship |
| Near -1 | Strong negative linear relationship |
| -1 | Perfect negative linear relationship |

## 20.3 Positive Correlation

When one variable increases, the other tends to increase.

Example:

```
Variable A increases.
Variable B also tends to increase.
```

## 20.4 Negative Correlation

When one variable increases, the other tends to decrease.

Example:

```
Variable A increases.
Variable B tends to decrease.
```

## 20.5 Calculate Correlation in Pandas

```
df[["age", "weight_kg", "glucose"]].corr()
```

This calculates pairwise correlations between the selected numerical columns.

Why do we need it?

It helps us explore possible relationships in pharmaceutical and patient datasets.

### Very Important: Correlation Does Not Mean Causation

Suppose two variables are correlated.

That does not prove one variable causes the other to change.

Other factors may influence both variables.

Correlation is a starting point for investigation, not proof of a clinical relationship.

---

# 21. COMPLETE PRACTICAL: PHARMACEUTICAL DATA ANALYSIS

Now students will apply both parts of the lecture.

Assume we have a pharmaceutical patient dataset that has already been cleaned and validated.

Use the `df` dataset prepared in Part A.

## Practical 1: Find the Average Patient Age

```
df["age"].mean()
```

Question:

What is the average age of the patients with available age values?

## Practical 2: Find the Median Patient Weight

```
df["weight_kg"].median()
```

Question:

What is the middle patient weight?

## Practical 3: Find the Most Common Medicine

```
df["medicine"].value_counts()
```

Question:

Which medicine appears most frequently?

## Practical 4: Find Average Glucose

```
df["glucose"].mean()
```

Question:

What is the average recorded glucose value?

Remember to understand the measurement unit and the source's clinical context before interpreting the result.

## Practical 5: Compare Average Weight by Medicine

```
df.groupby("medicine")["weight_kg"].mean()
```

Question:

Which medicine group has the highest average recorded patient weight?

This is a descriptive comparison, not evidence that the medicine affects body weight.

## Practical 6: Calculate Multiple Statistics

```
df.groupby("medicine")["glucose"].agg([
    "count",
    "mean",
    "median",
    "std",
    "min",
    "max"
])
```

Question:

How do glucose measurements differ across medicine categories in this dataset?

## Practical 7: Explore Correlation

```
df[["age", "weight_kg", "glucose"]].corr()
```

Question:

Which pair of numerical variables has the strongest observed linear relationship?

Remember that correlation does not prove causation.

---

# 22. FINAL REVISION

## Data Cleaning

| Function | Purpose |
| --- | --- |
| `head()` | View first rows |
| `shape` | Dataset dimensions |
| `info()` | Data types and non-null values |
| `describe()` | Numerical summary |
| `isna()` | Find missing values |
| `value_counts()` | Count categories |
| `copy()` | Preserve original dataset |
| `str.strip()` | Remove extra spaces |
| `str.lower()` | Standardize text |
| `replace()` | Replace specific values |
| `to_numeric()` | Convert numerical data |
| `to_datetime()` | Convert dates |
| `duplicated()` | Find duplicates |
| `drop_duplicates()` | Remove confirmed duplicates |
| `fillna()` | Fill missing values |
| `quantile()` | Calculate percentiles |

## EDA and Statistics

| Concept / Function | Purpose |
| --- | --- |
| `mean()` | Average |
| `median()` | Middle value |
| `mode()` | Most frequent value |
| `min()` | Minimum |
| `max()` | Maximum |
| `std()` | Standard deviation |
| `var()` | Variance |
| `value_counts()` | Frequency |
| `unique()` | Unique categories |
| `nunique()` | Number of unique categories |
| `groupby()` | Group-based analysis |
| `agg()` | Multiple calculations |
| `pivot_table()` | Summarized table |
| `crosstab()` | Category combination counts |
| `corr()` | Correlation |