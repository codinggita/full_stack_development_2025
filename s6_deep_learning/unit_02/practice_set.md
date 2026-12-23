# Practice Tasks: Implement Neural Networks Using PyTorch

## Task 1: Predict Whether a Customer Will Purchase a Product

Create your own dataset containing at least 20 customer records.

### Input Features

1. Time spent on the website (in minutes).
2. Number of products viewed by the customer.
3. Number of times the customer visited the website.

### Target (Actual Result)

- 0 = Not Purchased
- 1 = Purchased

### Example Dataset

| Customer | Time Spent (Minutes) | Products Viewed | Website Visits | Actual Result |
|---|---:|---:|---:|---:|
| 1 | 5 | 1 | 1 | 0 |
| 2 | 10 | 2 | 2 | 0 |
| 3 | 15 | 3 | 2 | 0 |
| 4 | 20 | 5 | 3 | 1 |
| 5 | 30 | 6 | 4 | 1 |
| 6 | 40 | 8 | 5 | 1 |
| 7 | 12 | 2 | 1 | 0 |
| 8 | 35 | 7 | 4 | 1 |

Create at least 20 records yourself.

### Requirements

1. Create your own dataset containing input features and actual results.
2. Convert the dataset into PyTorch tensors.
3. Set random seed using `torch.manual_seed(42)`.
4. Normalize all input features using Min-Max Normalization.
5. Create a neural network with input, hidden and output layers.
6. Initialize hidden layer weights and biases using `torch.rand()`.
7. Initialize output layer weights and biases using `torch.rand()`.
8. Perform forward propagation manually using PyTorch operations.
9. Apply Leaky ReLU activation in the hidden layer.
10. Apply Sigmoid activation in the output layer.
11. Display Sigmoid probabilities and final predicted outputs.

### Example of Expected Predictions

| Customer | Sigmoid Probability | Predicted Output |
|---|---:|---|
| 1 | 0.25 | 0 (Not Purchased) |
| 2 | 0.82 | 1 (Purchased) |
| 3 | 0.63 | 1 (Purchased) |
| 4 | 0.35 | 0 (Not Purchased) |

Use a threshold of 0.5:

- Probability >= 0.5 → 1 (Purchased)
- Probability < 0.5 → 0 (Not Purchased)

12. Display actual results alongside predicted outputs.

---

## Task 2: Predict Whether a Customer Will Subscribe to a Premium Membership

Create your own dataset containing at least 20 customer records.

### Input Features

1. Number of days the customer used the free service.
2. Number of times the customer used premium features or explored premium options.

### Target (Actual Result)

- 0 = Not Subscribed
- 1 = Subscribed

### Example Dataset

| Customer | Free Service Usage (Days) | Premium Feature Interactions | Actual Result |
|---|---:|---:|---:|
| 1 | 2 | 1 | 0 |
| 2 | 5 | 2 | 0 |
| 3 | 7 | 1 | 0 |
| 4 | 10 | 5 | 1 |
| 5 | 15 | 7 | 1 |
| 6 | 20 | 9 | 1 |
| 7 | 4 | 2 | 0 |
| 8 | 18 | 8 | 1 |

Create at least 20 records yourself.

### Requirements

1. Create your own dataset containing input features and actual results.
2. Convert the dataset into PyTorch tensors.
3. Set random seed using `torch.manual_seed(42)`.
4. Normalize both input features using Min-Max Normalization.
5. Create a neural network with input, hidden and output layers.
6. Initialize hidden layer weights and biases using `torch.rand()`.
7. Initialize output layer weights and biases using `torch.rand()`.
8. Set `requires_grad=True` for all weights and biases.
9. Perform forward propagation manually using PyTorch operations.
10. Apply Leaky ReLU activation in the hidden layer.
11. Apply Sigmoid activation in the output layer.
12. Display Sigmoid probabilities and final predicted outputs.
13. Display actual results alongside predicted outputs.
14. Calculate Binary Cross Entropy loss using `torch.nn.BCELoss()`.

---

## Task 3: Predict Whether a Student Will Get a Scholarship

Create your own dataset containing at least 20 student records.

### Input Features

1. Previous examination percentage.
2. Attendance percentage.

### Target (Actual Result)

- 0 = Not Eligible
- 1 = Eligible

### Example Dataset

| Student | Examination Percentage | Attendance (%) | Actual Result |
|---|---:|---:|---:|
| 1 | 35 | 45 | 0 |
| 2 | 40 | 50 | 0 |
| 3 | 45 | 55 | 0 |
| 4 | 50 | 60 | 0 |
| 5 | 65 | 75 | 1 |
| 6 | 70 | 80 | 1 |
| 7 | 85 | 90 | 1 |
| 8 | 90 | 95 | 1 |

Create at least 20 records yourself.

### Requirements

1. Create your own dataset containing input features and actual results.
2. Convert the dataset into PyTorch tensors.
3. Set random seed using `torch.manual_seed(42)`.
4. Normalize both input features using Min-Max Normalization.
5. Create a neural network with input, hidden and output layers.
6. Initialize hidden layer weights and biases using `torch.rand()`.
7. Initialize output layer weights and biases using `torch.rand()`.
8. Set `requires_grad=True` for all weights and biases.
9. Perform forward propagation manually using PyTorch operations.
10. Apply Leaky ReLU activation in the hidden layer.
11. Apply Sigmoid activation in the output layer.
12. Display Sigmoid probabilities and final predicted outputs.

### Example of Expected Predictions

| Student | Sigmoid Probability | Predicted Output |
|---|---:|---|
| 1 | 0.25 | 0 (Not Eligible) |
| 2 | 0.82 | 1 (Eligible) |
| 3 | 0.63 | 1 (Eligible) |
| 4 | 0.35 | 0 (Not Eligible) |

Use a threshold of 0.5:

- Probability >= 0.5 → 1 (Eligible)
- Probability < 0.5 → 0 (Not Eligible)

13. Display actual results alongside predicted outputs.
14. Calculate Binary Cross Entropy loss using both methods.

**Method 1:**

```python
loss = torch.nn.functional.binary_cross_entropy(
    predictions,
    target_data
)

print("Loss:", loss.item())
```

**Method 2:**

```python
loss_function = torch.nn.BCELoss()

loss = loss_function(
    predictions,
    target_data
)

print("Loss:", loss.item())
```

15. Compare both loss values and check whether they are equal.

---

## Common Instructions

- Use PyTorch tensors and operations.
- Use `torch.manual_seed(42)`.
- Use `torch.rand()` for weight and bias initialization.
- Normalize input features using Min-Max Normalization.
- Use Leaky ReLU in the hidden layer.
- Use Sigmoid in the output layer.
- Implement forward propagation manually.
- Do not use `torch.nn.Linear`.
- Do not use predefined neural network models.
- Do not implement backpropagation.
- Do not use an optimizer.
- Do not update weights or biases.

### Important

For all three tasks, display:

1. Actual results from your dataset.
2. Sigmoid probabilities (values between 0 and 1).
3. Final predicted outputs (0 or 1).

For Tasks 2 and 3, also calculate Binary Cross Entropy loss using the actual results and predicted probabilities.


# Task 4: Predict Whether a Student Will Pass an Online Coding Challenge
 
## Objective
 
Implement a neural network using PyTorch to predict whether a student will pass an online coding challenge.
 
## Dataset
 
Download `coding_challenge.csv`.
 
### Input Features
 
1. Practice hours
2. Number of coding problems solved
3. Number of mock tests attempted
 
### Target
 
| Value | Meaning |
|:-----:|---------|
| 0 | Failed |
| 1 | Passed |
 
## Step-by-Step Instructions
 
### Step 1: Import Libraries
 
Import Pandas and PyTorch.
 
### Step 2: Read the Dataset
 
- Read the provided CSV file using `pd.read_csv()`.
- Store the dataset in a Pandas DataFrame.
 
**Note:** `pd.read_csv()` already returns a DataFrame, so `pd.DataFrame()` is not needed.
 
### Step 3: Explore and Check the Dataset
 
- Display the complete dataset.
- Display the first five records using `head()`.
- Check the number of rows and columns using `shape`.
- Check column names using `columns`.
- Check column data types and missing values using `info()`.
 
**Hints** (assuming your DataFrame is called `df`):
 
- `print(df)` may cut off long tables. Use `df.to_string()` to see every row.
- `head()` is a method, so it needs parentheses. It returns 5 rows by default.
- `shape` and `columns` are attributes, so use no parentheses. `shape` gives `(rows, columns)`.
- `info()` prints its own output, so `print()` isn't needed. Compare each column's "Non-Null Count" with the total number of rows to find missing values.
 
### Step 4: Separate Input Features and Target
 
- Select input features (`X`) from the DataFrame.
- Select the target column (`y`) from the DataFrame.
 
**Hints:**
 
- Run `print(df.columns)` first to get the exact column names.
- For `X`, pass a list of names (double brackets): `df[["col_a", "col_b", "col_c"]]`
- For `y`, `df["target_col"]` gives a 1D Series, while `df[["target_col"]]` gives a 2D DataFrame. The 2D form is usually better here, because the network output has shape `(n, 1)`.
- Replace the placeholder names with those in your file, and leave any student ID or name column out of `X`.
- Check that `X.shape` is `(n, 3)` and `y.shape` is `(n, 1)`, where `n` is the number of students.
 
### Code for Steps 1 to 4
 
Change the column names to match those in your CSV file.
 
```python
import pandas as pd
import torch
 
# Read the dataset
df = pd.read_csv("coding_challenge.csv")
 
# Step 3: Explore and check the dataset
print(df.to_string())
print(df.head())
print("Rows and columns:", df.shape)
print("Column names:", df.columns.tolist())
df.info()
 
# Step 4: Separate input features and target
feature_columns = ["practice_hours", "problems_solved", "mock_tests"]
target_column = "passed"
 
X = df[feature_columns]
y = df[[target_column]]
 
print("Shape of X:", X.shape)
print("Shape of y:", y.shape)
```
 
### Step 5: Convert Data into PyTorch Tensors
 
- Convert `X` and `y` into PyTorch tensors.
- Use `torch.float32` as the data type.
- Check the shape of both tensors.
 
```python
X = torch.tensor(X.values, dtype=torch.float32)
y = torch.tensor(y.values, dtype=torch.float32)
 
print(X.shape, y.shape)
```
 
### Step 6: Set Random Seed
 
Use `torch.manual_seed(42)`.
 
### Step 7: Normalize Input Features
 
Apply Min-Max Normalization to all input features.
 
### Step 8: Create Neural Network
 
Create a neural network containing:
 
- Input layer
- Hidden layer
- Output layer
 
### Step 9: Initialize Weights and Biases
 
- Initialize hidden layer weights and biases using `torch.rand()`.
- Initialize output layer weights and biases using `torch.rand()`.
 
### Step 10: Perform Forward Propagation
 
Calculate the hidden layer output manually using PyTorch operations.
 
### Step 11: Apply Tanh Activation
 
Use `torch.tanh()` in the hidden layer.
 
### Step 12: Calculate Output Layer
 
Calculate the output layer using the hidden layer output, output weights and output bias.
 
### Step 13: Apply Sigmoid Activation
 
Use `torch.sigmoid()` to generate probabilities between 0 and 1.
 
### Step 14: Generate Final Predictions
 
Use a threshold of 0.5:
 
- Probability >= 0.5 → `1` (Passed)
- Probability < 0.5 → `0` (Failed)
 
### Step 15: Display Final Results
 
Display the results in the following format:
 
| Student | Actual Result | Sigmoid Probability | Predicted Output |
|:-------:|:-------------:|:-------------------:|:----------------:|
| 1 | 0 | Generated value | 0 or 1 |
| 2 | 0 | Generated value | 0 or 1 |
 
## Common Instructions
 
### Do
 
- Use Pandas for reading and exploring the dataset.
- Use PyTorch for tensor operations and neural network calculations.
- Use `torch.rand()` for weight and bias initialization.
- Use Min-Max Normalization.
- Use Tanh in the hidden layer.
- Use Sigmoid in the output layer.
- Implement forward propagation manually.
 
### Do Not
 
- Do not use `torch.nn.Linear`.
- Do not use predefined neural network models.
- Do not use `requires_grad=True`.
- Do not calculate loss.
- Do not implement backpropagation.
- Do not use an optimizer.
- Do not update weights or biases.
 