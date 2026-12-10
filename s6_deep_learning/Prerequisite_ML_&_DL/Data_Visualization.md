# 1. Introduction to Data Visualization

### What is Data Visualization?

Data Visualization means presenting data in a visual format, such as:

- Bar charts
- Line charts
- Histograms
- Box plots
- Scatter plots
- Heatmaps
- Pie charts

Instead of looking at hundreds or thousands of rows in a table, we use graphs to understand the information more easily.

### Example: Pharmaceutical Data

Suppose we have information about 100 patients:

| Patient ID | Medicine | Age | Dosage | Glucose Level |
| --- | --- | --- | --- | --- |
| P001 | Medicine A | 25 | 500 | 95 |
| P002 | Medicine B | 32 | 250 | 110 |
| P003 | Medicine A | 45 | 500 | 130 |
| P004 | Medicine C | 28 | 250 | 100 |

Looking at a few rows is easy. But imagine having 10,000 patient records.

It becomes difficult to identify:

- Which medicine is used most frequently?
- How are patient ages distributed?
- Are glucose readings spread across a wide range?
- Is there a relationship between dosage and glucose level?
- Are some observations unusually high or low?

Visualizations help us answer these questions.

### Why is Data Visualization important in Pharmaceutical Science?

Pharmaceutical professionals work with different kinds of data:

1. Patient health records
2. Medicine consumption data
3. Drug dosage information
4. Laboratory test results
5. Clinical trial observations
6. Drug manufacturing and batch data
7. Medicine inventory and sales records

Visualization helps us understand these datasets and communicate findings.

**Important:** A graph helps us explore and communicate data. It does not independently prove that a medicine is safe, effective, or responsible for a particular outcome.

---

# 2. Libraries Required for Data Visualization

Python has several libraries for creating graphs.

For this module, we will focus on two important libraries.

## 2.1 Matplotlib

Matplotlib is a Python library used to create graphs and charts.

It gives us control over:

1. **Graph Size:** Controls the overall width and height of a graph.

2. **Titles:** Describes what the graph represents.

3. **Axis Labels:** Names the X-axis and Y-axis to explain what data they represent.

4. **Colors:** Used to make different data elements easy to identify and understand.

5. **Legends:** Explains what different colors or lines in a graph represent.

6. **Grid Lines:** Horizontal and vertical lines that help us read and compare values easily.

7. **Chart Layout:** Controls how graph elements like the title, axes, legend, and labels are arranged.

## 2.2 Seaborn

Seaborn is another Python visualization library built on top of Matplotlib.

It makes statistical visualizations easier to create.

It provides useful charts such as:

- Distribution plots
- Box plots
- Scatter plots
- Heatmaps
- Count plots

### Difference between Matplotlib and Seaborn

| Matplotlib | Seaborn |
| --- | --- |
| General-purpose visualization library | Statistical visualization library |
| Provides detailed customization | Provides attractive statistical charts with less code |
| Useful for many types of charts | Especially useful for exploring statistical relationships |
| More manual control | Many visual defaults are provided |

We will use both libraries in this lecture.

---

# 3. Installing and Importing Libraries

If you are using Google Colab, most of these libraries are already available.

If you are using a local Python environment, install them using:

```
pip install matplotlib seaborn pandas numpy
```

### Import the libraries

```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

Let's understand each import:

- `pandas`: Used to work with tabular data.
- `numpy`: Used for numerical operations.
- `matplotlib.pyplot`: Used to create and customize graphs.
- `seaborn`: Used to create statistical visualizations.

We commonly write `plt` for Matplotlib and `sns` for Seaborn.

These are just short names, also called aliases.

---

# 4. Create a Pharmaceutical Dataset

Before creating graphs, we need data.

We will create a small pharmaceutical dataset for learning purposes.

Imagine we have patient observations containing age, medicine, dosage, treatment duration, and glucose readings.

```
data = {
    "Patient_ID": ["P001", "P002", "P003", "P004", "P005",
                   "P006", "P007", "P008", "P009", "P010"],

    "Age": [25, 32, 45, 28, 52, 38, 41, 29, 60, 35],

    "Gender": ["Male", "Female", "Male", "Female", "Male",
               "Female", "Male", "Female", "Male", "Female"],

    "Medicine": ["A", "B", "A", "C", "B",
                 "A", "C", "B", "A", "C"],

    "Dosage_mg": [500, 250, 500, 250, 500,
                  500, 250, 250, 500, 250],

    "Treatment_Days": [10, 15, 12, 8, 20,
                       14, 10, 18, 16, 12],

    "Glucose_Level": [95, 110, 130, 100, 145,
                      105, 120, 115, 150, 108]
}

df = pd.DataFrame(data)

df
```

### Understand the dataset

- `Patient_ID`: Unique identifier for each patient.
- `Age`: Patient's age.
- `Gender`: Patient's gender category in this example.
- `Medicine`: Medicine category.
- `Dosage_mg`: Recorded dosage in milligrams.
- `Treatment_Days`: Number of recorded treatment days.
- `Glucose_Level`: Recorded glucose measurement.

These are illustrative observations created for learning. They are not real patient records or clinical reference values.

---

# 5. Understanding the Basic Structure of a Graph

Before creating different charts, understand the basic parts of a graph.

A typical graph contains:

1. **Title:** Explains what the graph represents.
2. **X-axis:** Usually represents categories or the independent variable.
3. **Y-axis:** Usually represents values or measurements.
4. **Labels:** Explain what each axis represents.
5. **Legend:** Explains different colors or groups when multiple groups are displayed.
6. **Grid:** Helps compare values visually.

Example:

```
plt.figure(figsize=(8, 5))

plt.title("Patient Age Distribution")
plt.xlabel("Patient Number")
plt.ylabel("Age (Years)")

plt.show()
```

### What does `figsize` mean?

```
figsize=(8, 5)
```

It controls the width and height of the graph in inches.

- First value: Width
- Second value: Height

### Why do we use `plt.show()`?

It displays the graph.

In notebooks, graphs sometimes appear automatically, but using `plt.show()` makes the code clearer and works well in regular Python scripts too.

---

# 6. Bar Chart

## What is a Bar Chart?

A bar chart is used to compare values across different categories.

It displays categories using rectangular bars.

The height of each bar represents a numerical value.

### Pharmaceutical Example

Suppose we want to know how many patients received each medicine.

This helps us compare the number of observations associated with different medicine categories.

### Step 1: Count the medicines

```
medicine_count = df["Medicine"].value_counts()

print(medicine_count)
```

Possible output:

```
Medicine
A    4
B    3
C    3
```

### Step 2: Create a bar chart

```
plt.figure(figsize=(7, 5))

plt.bar(medicine_count.index, medicine_count.values)

plt.title("Number of Patients by Medicine")
plt.xlabel("Medicine")
plt.ylabel("Number of Patients")

plt.show()
```

### Explanation of the code

- `plt.figure()`: Creates a new graph area.
- `plt.bar()`: Creates a bar chart.
- `medicine_count.index`: Provides medicine names.
- `medicine_count.values`: Provides their counts.
- `plt.title()`: Adds the graph title.
- `plt.xlabel()`: Adds the X-axis label.
- `plt.ylabel()`: Adds the Y-axis label.

### When should we use a Bar Chart?

Use it when comparing categories.

Pharmaceutical examples:

- Number of patients receiving each medicine.
- Number of medicines in different categories.
- Number of adverse-event reports by category.
- Number of products manufactured by different production lines.

**Remember:** Bar charts are useful for comparing categories, not for showing the continuous distribution of a numerical variable.

---

# 7. Line Chart

## What is a Line Chart?

A line chart connects data points using lines.

It is commonly used to understand how a value changes over time or across an ordered sequence.

### Pharmaceutical Example

Imagine we are recording a laboratory measurement every day.

We want to understand how the recorded measurement changes over time.

### Create a sample dataset

```
days = [1, 2, 3, 4, 5, 6, 7]

lab_values = [140, 135, 130, 128, 120, 118, 115]
```

### Create a line chart

```
plt.figure(figsize=(8, 5))

plt.plot(days, lab_values, marker="o")

plt.title("Laboratory Measurement Over Time")
plt.xlabel("Day")
plt.ylabel("Recorded Measurement")

plt.grid(True)

plt.show()
```

### Explanation

- `plt.plot()`: Creates a line chart.
- `days`: Values displayed on the X-axis.
- `lab_values`: Values displayed on the Y-axis.
- `marker="o"`: Displays a circle at each observation.
- `plt.grid(True)`: Adds grid lines.

### How to interpret the graph?

We can observe whether the recorded measurement:

- Increases over time.
- Decreases over time.
- Remains relatively stable.
- Changes suddenly at a particular observation.

### When should we use a Line Chart?

- Daily laboratory measurements.
- Monthly medicine sales.
- Drug manufacturing temperature monitoring.
- Recorded patient measurements over time.
- Inventory levels over several weeks.

**Important:** A downward or upward trend does not automatically mean a treatment is working or failing. Interpretation requires appropriate clinical or experimental context.

---

# 8. Histogram

## What is a Histogram?

A histogram is used to understand the distribution of numerical data.

It groups numerical values into intervals called bins.

For example, if we have the ages of 100 patients, a histogram helps us understand how many observations fall within different age ranges.

### Difference between a Bar Chart and Histogram

| Bar Chart | Histogram |
| --- | --- |
| Used for categorical data | Used for numerical data |
| Compares categories | Shows numerical distribution |
| Bars generally have gaps | Bars generally touch |
| Example: Medicine A, B, C | Example: Patient ages |

### Pharmaceutical Example

Let's understand the distribution of patient ages.

```
plt.figure(figsize=(8, 5))

plt.hist(df["Age"], bins=5, edgecolor="black")

plt.title("Distribution of Patient Ages")
plt.xlabel("Age (Years)")
plt.ylabel("Number of Patients")

plt.show()
```

### What is `bins`?

Bins divide the numerical range into intervals.

For example:

If ages range from 20 to 60 and we use 4 bins, the histogram divides that range into four intervals.

The graph displays how many observations fall into each interval.

### How to interpret a Histogram?

Look for:

1. Where most observations are concentrated.
2. Whether values are spread across a wide range.
3. Whether the distribution is approximately symmetric.
4. Whether the distribution has a long tail.
5. Whether there are unusual observations.

### When should we use a Histogram?

- Patient age distribution.
- Distribution of drug dosages.
- Distribution of laboratory measurements.
- Tablet weight measurements.
- Manufacturing process measurements.

---

# 9. Box Plot

## What is a Box Plot?

A box plot is used to understand the spread of numerical data and identify observations that may be unusually high or low.

It summarizes data using five important values:

1. Minimum (within the whisker range)
2. First Quartile (Q1)
3. Median (Q2)
4. Third Quartile (Q3)
5. Maximum (within the whisker range)

It also displays potential outliers as individual points.

### Understand the Five-Number Summary

**Minimum:** The smallest value within the whisker range.

**Q1:** 25% of observations are at or below this value.

**Median:** The middle value of the ordered dataset.

**Q3:** 75% of observations are at or below this value.

**Maximum:** The largest value within the whisker range.

The box extends from Q1 to Q3, and the line inside the box represents the median.

### Pharmaceutical Example

Suppose we want to understand how patient glucose measurements are distributed.

```
plt.figure(figsize=(7, 5))

sns.boxplot(y=df["Glucose_Level"])

plt.title("Distribution of Recorded Glucose Measurements")
plt.ylabel("Recorded Glucose Measurement")

plt.show()
```

### What can we understand?

- The median represents the middle observation.
- The box represents the middle 50% of observations.
- The whiskers show the range under the box plot's rule.
- Individual points beyond the whiskers may be potential outliers.

### What is IQR?

IQR means Interquartile Range.

```
IQR = Q3 - Q1
```

It represents the spread of the middle 50% of observations.

A commonly used box plot rule flags observations below:

```
Q1 - 1.5 × IQR
```

or above:

```
Q3 + 1.5 × IQR
```

These are potential outliers, not automatically incorrect records.

### When should we use Box Plots?

- Comparing laboratory measurements between groups.
- Understanding variation in tablet weights.
- Comparing manufacturing batch measurements.
- Identifying unusual observations for further investigation.

**Important:** Never remove a patient measurement or manufacturing observation just because it appears as an outlier. First investigate whether it is a genuine observation, a measurement issue, or a data-entry error.

---

# 10. Scatter Plot

## What is a Scatter Plot?

A scatter plot displays the relationship between two numerical variables.

Each dot represents one observation.

It helps us understand whether two variables appear to move together.

### Pharmaceutical Example

Suppose we want to explore the relationship between patient age and recorded glucose measurement.

```
plt.figure(figsize=(8, 5))

plt.scatter(df["Age"], df["Glucose_Level"])

plt.title("Age vs Recorded Glucose Measurement")
plt.xlabel("Age (Years)")
plt.ylabel("Recorded Glucose Measurement")

plt.show()
```

### How to interpret a Scatter Plot?

Look at the general pattern of dots.

**Positive relationship:**

As one variable increases, the other variable also tends to increase.

**Negative relationship:**

As one variable increases, the other variable tends to decrease.

**No clear relationship:**

There is no obvious increasing or decreasing pattern.

### Pharmaceutical Applications

- Exploring dosage and measured response.
- Exploring age and laboratory measurements.
- Exploring storage temperature and product stability measurements.
- Exploring concentration and experimental response.

### Important Concept: Correlation does not mean Causation

Suppose a scatter plot shows that two variables increase together.

We cannot immediately conclude that one variable caused the other to increase.

Other factors may be involved.

A relationship in a graph is a starting point for investigation, not proof of cause and effect.

---

# 11. Count Plot

## What is a Count Plot?

A count plot displays the number of observations in each category.

It is especially useful when we want to compare categorical variables.

Seaborn makes it easy to create count plots.

### Pharmaceutical Example

We want to count the number of patients in each medicine category.

```
plt.figure(figsize=(7, 5))

sns.countplot(data=df, x="Medicine")

plt.title("Patient Count by Medicine")
plt.xlabel("Medicine")
plt.ylabel("Number of Patients")

plt.show()
```

### Difference between Bar Chart and Count Plot

A bar chart can display values that we have calculated ourselves.

A count plot directly counts how many rows belong to each category.

For example:

- Bar chart: We calculate medicine counts using Pandas and pass the counts to Matplotlib.
- Count plot: Seaborn counts the category occurrences from the dataset.

### When should we use it?

- Number of patients by medicine.
- Number of products by category.
- Number of reports by adverse-event category.
- Number of samples by manufacturing batch.

---

# 12. Grouped Bar Chart

## What is a Grouped Bar Chart?

A grouped bar chart compares multiple groups across the same categories.

For example, we may want to compare the number of male and female observations for each medicine.

### Pharmaceutical Example

```
gender_medicine = pd.crosstab(
    df["Medicine"],
    df["Gender"]
)

gender_medicine.plot(
    kind="bar",
    figsize=(8, 5)
)

plt.title("Medicine Distribution by Gender")
plt.xlabel("Medicine")
plt.ylabel("Number of Patients")

plt.xticks(rotation=0)

plt.show()
```

### Understand the code

- `pd.crosstab()`: Creates a frequency table between two categorical variables.
- `plot(kind="bar")`: Creates a bar chart from the table.
- `rotation=0`: Keeps the category labels horizontal.

### Why is this useful?

Instead of viewing medicine counts separately, we can compare the gender categories for each medicine.

We can use the same method to compare:

- Product categories across manufacturing units.
- Adverse-event categories across study groups.
- Medicine consumption across different departments.

Remember that the graph shows the distribution in this dataset. It does not establish why a group received a particular medicine.

---

# 13. Heatmap

## What is a Heatmap?

A heatmap represents numerical values using different color intensities.

It is useful when we want to understand a table of values quickly.

One common application is visualizing correlations between numerical variables.

### What is Correlation?

Correlation describes how strongly two numerical variables move together in a linear pattern.

Its value ranges from -1 to +1.

| Correlation | Meaning |
| --- | --- |
| +1 | Perfect positive linear relationship |
| 0 | No linear relationship |
| -1 | Perfect negative linear relationship |

A correlation near zero does not rule out every possible relationship; it means there is little or no linear association.

### Pharmaceutical Example

We want to explore correlations between:

- Age
- Dosage
- Treatment duration
- Glucose measurement

### Step 1: Calculate correlation

```
numeric_df = df[
    ["Age", "Dosage_mg", "Treatment_Days", "Glucose_Level"]
]

correlation = numeric_df.corr()

print(correlation)
```

### Step 2: Create a Heatmap

```
plt.figure(figsize=(8, 6))

sns.heatmap(
    correlation,
    annot=True,
    cmap="coolwarm",
    fmt=".2f"
)

plt.title("Correlation Between Pharmaceutical Dataset Variables")

plt.show()
```

### Explanation

- `sns.heatmap()`: Creates the heatmap.
- `correlation`: Provides the correlation matrix.
- `annot=True`: Displays numerical values inside the cells.
- `cmap="coolwarm"`: Uses a color palette.
- `fmt=".2f"`: Displays values up to two decimal places.

### How to interpret it?

- Positive values indicate a positive linear association.
- Negative values indicate a negative linear association.
- Values near zero indicate a weak linear association.

### Pharmaceutical Applications

- Exploring relationships between laboratory measurements.
- Exploring relationships among manufacturing process variables.
- Understanding associations between experimental measurements.

**Important:** Correlation does not prove causation. Also, a correlation heatmap is only meaningful for variables where numerical correlation is appropriate.

---

# 14. Adding Titles, Labels, Legends and Customization

A graph should not only look good; it should communicate information clearly.

Let's understand some commonly used customization features.

## 14.1 Add a Title

```
plt.title("Patient Age Distribution")
```

A title explains what the graph represents.

## 14.2 Add Axis Labels

```
plt.xlabel("Age (Years)")
plt.ylabel("Number of Patients")
```

Axis labels explain what the numbers and categories represent.

## 14.3 Change Figure Size

```
plt.figure(figsize=(10, 6))
```

This creates a graph with a width of 10 inches and height of 6 inches.

## 14.4 Add Grid Lines

```
plt.grid(True)
```

Grid lines make it easier to compare values.

## 14.5 Add a Legend

A legend explains which line, color, or group represents which category.

Example:

```
days = [1, 2, 3, 4, 5]

medicine_a = [100, 105, 110, 108, 115]
medicine_b = [95, 100, 102, 107, 109]

plt.figure(figsize=(8, 5))

plt.plot(days, medicine_a, marker="o", label="Medicine A")
plt.plot(days, medicine_b, marker="o", label="Medicine B")

plt.title("Illustrative Measurements Over Time")
plt.xlabel("Day")
plt.ylabel("Recorded Measurement")

plt.legend()
plt.grid(True)

plt.show()
```

### Why do we use `label` and `legend`?

- `label`: Gives a name to a plotted line.
- `plt.legend()`: Displays those names on the graph.

This is helpful when comparing multiple groups.

---

# 15. Choosing the Right Chart

This is one of the most important things students should learn.

Do not select a graph just because it looks attractive. Select it based on the question you want to answer.

| What do you want to understand? | Recommended chart | Pharma example |
| --- | --- | --- |
| Compare categories | Bar Chart | Patients by medicine |
| Show changes over time | Line Chart | Daily lab measurements |
| Understand numerical distribution | Histogram | Patient age distribution |
| Understand spread and potential outliers | Box Plot | Tablet weight variation |
| Explore two numerical variables | Scatter Plot | Age vs measured glucose |
| Count category observations | Count Plot | Number of patients by medicine |
| Compare categories across groups | Grouped Bar Chart | Medicine by gender |
| Explore numerical correlations | Heatmap | Correlation between measurements |

### A simple rule to remember

- Category comparison → Bar Chart
- Change over time → Line Chart
- Numerical distribution → Histogram
- Spread and potential outliers → Box Plot
- Relationship between two numerical variables → Scatter Plot
- Correlation matrix → Heatmap

---

# 16. Practical Pharmaceutical Visualization Exercise

Now students will use the dataset created earlier and create multiple visualizations.

## Task 1: Medicine Distribution

Question: Which medicine category has the highest number of observations?

```
medicine_count = df["Medicine"].value_counts()

plt.figure(figsize=(7, 5))
plt.bar(medicine_count.index, medicine_count.values)

plt.title("Medicine Distribution")
plt.xlabel("Medicine")
plt.ylabel("Number of Patients")

plt.show()
```

Student should identify which category has the highest count.

## Task 2: Patient Age Distribution

Question: How are patient ages distributed?

```
plt.figure(figsize=(8, 5))

plt.hist(df["Age"], bins=5, edgecolor="black")

plt.title("Patient Age Distribution")
plt.xlabel("Age")
plt.ylabel("Frequency")

plt.show()
```

Student should identify where most observations are concentrated.

## Task 3: Glucose Measurement Distribution

Question: What is the spread of the recorded glucose measurements?

```
plt.figure(figsize=(7, 5))

sns.boxplot(y=df["Glucose_Level"])

plt.title("Glucose Measurement Distribution")
plt.ylabel("Recorded Measurement")

plt.show()
```

Student should identify the median, middle 50% range, and any potential outliers.

## Task 4: Age and Glucose Relationship

Question: Do age and recorded glucose measurements show a visible relationship?

```
plt.figure(figsize=(8, 5))

sns.scatterplot(
    data=df,
    x="Age",
    y="Glucose_Level"
)

plt.title("Age vs Glucose Measurement")
plt.xlabel("Age")
plt.ylabel("Recorded Glucose Measurement")

plt.show()
```

Student should describe the visible pattern without claiming causation.

## Task 5: Correlation Heatmap

Question: Which numerical variables show stronger positive or negative linear associations?

```
numeric_df = df[
    ["Age", "Dosage_mg", "Treatment_Days", "Glucose_Level"]
]

correlation = numeric_df.corr()

plt.figure(figsize=(8, 6))

sns.heatmap(
    correlation,
    annot=True,
    cmap="coolwarm",
    fmt=".2f"
)

plt.title("Pharmaceutical Data Correlation")

plt.show()
```

Student should identify positive and negative correlations and explain what they mean.

---

# 17. Important Mistakes to Avoid in Data Visualization

### Mistake 1: Choosing the wrong chart

Do not use a line chart just because you want to compare categories.

Choose a chart according to the type of data and the question.

### Mistake 2: Not adding axis labels

A graph without labels can be confusing.

Always explain what the X-axis and Y-axis represent.

### Mistake 3: Using too many colors

Too many colors can make a graph difficult to understand.

Use colors consistently and only when they add meaning.

### Mistake 4: Ignoring units

For pharmaceutical data, units are extremely important.

For example:

- Dosage (mg)
- Weight (kg)
- Temperature (°C)
- Time (days)

Always mention the correct unit.

### Mistake 5: Misinterpreting outliers

An unusual point is not necessarily a wrong value.

It may represent a genuine observation or a measurement issue that needs investigation.

### Mistake 6: Assuming correlation means causation

Two variables moving together does not prove that one causes the other.

### Mistake 7: Using misleading axes

Always choose an appropriate axis scale. For bar charts, starting the numerical axis at zero is generally important because bar lengths represent magnitude.

---

# 18. Final Assignment – Pharmaceutical Data Visualization

## Assignment: Visual Analysis of Pharmaceutical Data

Create a dataset containing at least 30 fictional patient observations.

Your dataset should contain:

- Patient ID
- Age
- Gender
- Medicine
- Dosage (mg)
- Treatment Duration (days)
- Laboratory Measurement

### Part A: Data Preparation

1. Create a Pandas DataFrame.
2. Display the first five rows.
3. Check the dataset shape.
4. Check numerical columns.
5. Make sure the data types are appropriate.

### Part B: Create Visualizations

Create the following graphs:

1. Bar Chart – Number of patients by medicine.
2. Histogram – Distribution of patient ages.
3. Line Chart – A sample measurement recorded over time.
4. Box Plot – Distribution of laboratory measurements.
5. Scatter Plot – Relationship between age and laboratory measurement.
6. Count Plot – Number of observations by gender.
7. Heatmap – Correlation between numerical variables.

### Part C: Interpretation

After creating each graph, answer:

1. What does this graph represent?
2. Why did you choose this particular graph?
3. What is the main pattern you can observe?
4. What information can a pharmaceutical professional understand from it?
5. What limitations should be considered before making conclusions?

### Submission Requirements

- Python code for every visualization.
- Output graph for every task.
- A short explanation below each graph.
- Correct titles, axis labels, and units.

---

# 19. Quick Revision

| Concept | What students should remember |
| --- | --- |
| Data Visualization | Representing data graphically |
| Matplotlib | General-purpose graph creation and customization |
| Seaborn | Statistical visualization |
| Bar Chart | Comparing categories |
| Line Chart | Understanding changes over time |
| Histogram | Understanding numerical distribution |
| Box Plot | Understanding spread and potential outliers |
| Scatter Plot | Exploring relationships between numerical variables |
| Count Plot | Counting categorical observations |
| Grouped Bar Chart | Comparing categories across groups |
| Heatmap | Visualizing numerical matrices and correlations |
| Legend | Explaining groups or plotted lines |
| Axis Labels | Explaining what each axis represents |

---

# 20. Closing Explanation for Students

Today, we learned how to convert pharmaceutical data into visual information.

Earlier, we learned how to clean data and perform basic statistical analysis. Now, we can use visualizations to understand that data more clearly.

For example:

- If we want to compare medicine categories, we can use a bar chart.
- If we want to understand patient age distribution, we can use a histogram.
- If we want to explore changes in laboratory measurements over time, we can use a line chart.
- If we want to understand the spread of measurements, we can use a box plot.
- If we want to explore relationships between two numerical variables, we can use a scatter plot.
- If we want to explore correlations among several numerical variables, we can use a heatmap.

Remember, the goal is not just to create graphs. The goal is to understand what the data is communicating.

**A good data analyst does not just show a graph. A good data analyst explains what the graph means, what it does not mean, and what should be investigated next.**

**Practical Assignment: Data Visualization**

Level: Beginner 

**Part 1: Line Chart**

**Exercise 1: Daily Temperature Monitoring**

A pharmaceutical storage room records its temperature every hour.

```
hours = [9, 10, 11, 12, 1, 2, 3, 4]
temperature = [22, 23, 25, 26, 28, 27, 24, 23]
```

**Tasks:**

1. Create a line chart showing temperature changes.
2. Add markers to the line.
3. Add chart title and axis labels.
4. Identify the highest temperature.

**Exercise 2: Weekly Medicine Production**

A pharmaceutical company records the number of medicine units produced each day.

```
days = ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"]
production = [100, 120, 150, 130, 180, 160, 200]
```

**Tasks:**

1. Create a line chart.
2. Show how production changes throughout the week.
3. Identify the day with maximum production.